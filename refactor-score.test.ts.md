# Refactor Report: score.test.ts

- **Generated:** 2026-05-18 02:50 UTC
- **Updated:** 2026-05-25
- **Commit:** 2bfcfdf
- **Scope:** packages/pwa/src/test/score.test.ts
- **Target file hash:** cbcbced88b9e47a76b18982f4eab004fd1d9b25c

## 1. File-level summary

`packages/pwa/src/test/score.test.ts` contains Vitest unit tests for the `MusicScore` custom element. It verifies score loading, bar highlighting, score type switching, click handling, clef overlay creation, and part dimming.

Consumption path:

- `npm test` → Vitest discovers `packages/pwa/src/test/*.test.ts`
- `npm run coverage` → includes this file in coverage report

## 2. Code character

The test file is 563 lines with 19 test cases. It follows a repetitive pattern: set up a `music-score` element, wait for the `music-score-loaded` event, then assert on DOM state. Each test is self-contained but shares a `waitForEvent` helper and `handleScoreLoaded` callback at module scope.

Emotional indicators: none.

## 3. Markers and attack vectors

Mapped markers:

- `HACK` (line 21): duplicated `waitForEvent` helper — fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343); the helper now lives in `packages/pwa/src/test/helpers.ts`

Unmapped markers: none.

Attack vectors:

- Module-level mutable state (`expectedBar`, `expectedChoir`, `expectedPart`) shared across async tests.
- Test loads 8 full SVG scores sequentially, making it I/O bound and slow.
- Tests exercise actual DOM and SVG parsing rather than mocking.

## 4. Test coverage

This file is itself a test file. It exercises `MusicScore.ts` but does not achieve full coverage of that module.

Added 2026-05-28: regression test for [#320](https://github.com/wainwmr/spem-player/issues/320) — `scoreClicked` routes the intro region (clicks left of `bars[1]`) to bar 0, and the boundary at `bars[1]` is pinned (4 click positions cover x=0, 50, 99 → bar 0; 100 → bar 2).

Coverage gaps in the tests themselves:

- The `expectedBar` parameter in `handleScoreLoaded` is broken (checks `position.choir` instead of `position.bar`) and never triggered because `0` is falsy.
- No test for `scoreClicked` with clicks outside the score area.
- No test for `disconnectedCallback` cleanup.
- No test for rapid attribute changes (choir switching race conditions).

## 5. Call frequency

This file runs on every `npm test` and `npm run coverage` invocation. Under CI, it runs with the full suite. Individual tests take 800-2300ms each; the full file takes ~48s in isolation and causes a timeout when run with the full suite.

`waitForEvent` is invoked from 19 call sites, all within the `MusicScore custom element` describe block. The `music-score-loaded` event handler (`handleScoreLoaded`) is registered once per test invocation.

## 6. Static analysis findings

No syntax errors. File encoding is ASCII with LF line terminators. ESLint ignores test files.

`waitForEvent` is called from 19 call sites within this file, all in the `MusicScore custom element` describe block. It is never called from outside this file.

`handleScoreLoaded` is passed as the handler to every `waitForEvent` call. It is not exported and has no external consumers.

Logic error in `handleScoreLoaded` (line 75): `expect(d.position.choir).toBe(expectedBar)` should be `expect(d.position.bar).toBe(expectedBar)`. The guard `if (expectedBar)` also prevents the assertion from running when `expectedBar` is `0`, which is the only value ever passed.

## 7. Refactor items

1. **`handleScoreLoaded` checks `position.choir` against `expectedBar` (line 75).**
   Copy-paste error from line 73. The assertion should read `expect(d.position.bar).toBe(expectedBar)`. The `if (expectedBar)` guard is also wrong because `0` is falsy; use `expectedBar !== null` or similar.

2. **`elem.scrollTo = vi.fn()` repeated in every test.**
   Should be moved to `beforeEach` to reduce boilerplate.

3. **Module-level mutable state (`expectedBar`, `expectedChoir`, `expectedPart`).**
   These are `var` declarations at module scope, shared across all test invocations. If a test fails to clean up or an async callback fires late, state leaks to subsequent tests. Convert to parameters or local variables.

4. **Typo in test names (lines 236, 264).**
   "highligt" should be "highlight"; "highlited" should be "highlighted".

5. **"Changing score type to a bad one works" is misleading (line 213).**
   The test sets `score-type="frog"` but `MusicScore.setScoreType` falls back to `config.scores[0]` ("modern"). The name suggests error handling is being tested, but it actually tests fallback behaviour. Rename to something like "Changing score type to an invalid value falls back to modern".

6. **The "all scores have the same number of bars" test is I/O bound and slow (lines 118-144).**
   Loads 8 SVG scores sequentially. Under full suite CPU contention this exceeds the 20s timeout. Consider reducing to a sample of choirs, mocking SVG loading, or moving this validation to the build pipeline.

## 8. Investigation items

1. **Why does full-suite load make this test 2-3× slower?**
   In isolation the all-bars test takes ~7s. With the full suite it exceeds 20s. Is this CPU contention, jsdom accumulation, or Vitest concurrency behaviour?
   Tracked as [#307](https://github.com/wainwmr/spem-player/issues/307) and Item [#211](https://github.com/wainwright1000/spem-tools/issues/211).

   **Resolved 2026-05-21:** Confirmed worker-contention issue. `packages/pwa/vite.config.ts` previously had `maxWorkers: 4` and `testTimeout: 10000` (added in commit `5789502` to fix [#215](https://github.com/wainwmr/spem-player/issues/215)), but these were accidentally reverted in commit `451ee0e` (PR #175). With 8 logical cores and no cap, Vitest spawns 8 fork workers; DOM-heavy tests starve each other. Full-suite run shows the test timing out at 20 000 ms after 21 191 ms. Isolation run shows the same test passing in ~32 s. Restoring `maxWorkers: 4` and `testTimeout: 10000` is the minimal fix. Ticket [#307](https://github.com/wainwmr/spem-player/issues/307) also recommends splitting the 8-choir loop into separate `it()` blocks for granular timeouts.

## 9. Already tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
- [#307](https://github.com/wainwmr/spem-player/issues/307) — (closed — completed) score.test.ts all-bars test times out under full Vitest suite load. Root cause (`maxWorkers`/`testTimeout` revert) addressed by PR [#345](https://github.com/wainwmr/spem-player/pull/345); revisit to confirm closability.
- [#298](https://github.com/wainwmr/spem-player/issues/298) — (closed — completed) Centre playhead on current note. Fixed in PR [#342](https://github.com/wainwmr/spem-player/pull/342). Two new tests added: `clef overlay does not contain highlight elements` extended to assert `#hPosMask` is absent; `mask rect width matches highlightPosition width` asserts the cut-out tracks the indicator width across all loaded scores.
- Item [#90](https://github.com/wainwright1000/spem-tools/issues/90) — (closed — completed) Investigate score.test.ts timeout under full Vitest suite load
