# Refactor Report: packages/pwa/src/test/score.test.ts

- **Generated:** 2026-06-13 19:26 UTC
- **Updated:** 2026-06-13 19:26 UTC
- **Commit:** 5b25a8c
- **Scope:** packages/pwa/src/test/score.test.ts
- **Target file hash:** 65762f8dafba2b805a95d1f7891e602a56d8c74ba796ca125aac57bdda09d023

## Summary

- Refactor items: 2
- Investigation items: 2
- Bugs filed: 0
- Tooling bugs filed: 2
- Audited: 2026-06-13

## 1. File-level summary

`packages/pwa/src/test/score.test.ts` contains Vitest unit tests for the `MusicScore` custom element. It verifies score loading, bar highlighting, score-type switching, click-to-seek, clef overlay creation, and part dimming.

Consumption path:

- `pnpm run test:unit` → Vitest discovers `packages/pwa/src/test/*.test.ts`
- `pnpm run coverage` → includes this file in the coverage report

## 2. Code character

The file is 740 lines with 25 test cases. Each test follows a repetitive pattern: create a `music-score` element, mock `scrollTo`, await the `music-score-loaded` event via `waitForEvent`, then assert on DOM state. The helper `handleScoreLoaded` is shared across all event waits but relies on module-level mutable globals set by `waitForEvent`.

## 3. Markers and attack vectors

Mapped markers:

- #307 (closed) — `score.test.ts` all-bars test times out under full Vitest suite load.
- #320 (closed) — `scoreClicked` routes intro-region clicks to bar 0 and pins the boundary at `bars[1]`.
- #298 (closed) — centre playhead on current note; mask rect width tracks indicator width.
- #115 (closed) — extracted duplicated `waitForEvent` helper to `packages/pwa/src/test/helpers.ts`.
- #391 (closed) — cancel stale score loads on rapid choir switching.

Unmapped markers / attack vectors:

- `handleScoreLoaded` guards skip falsy expected values, so bar 0 and choir 0 assertions are effectively no-ops. Probe `probes/probe-score-handle-loaded-guard.cjs` confirms wrong values pass undetected.
- `elem.scrollTo = vi.fn()` is duplicated in every test.
- The #391 stale-load test mutates `MusicScore.testSvgLoader` without a `finally` cleanup.
- The fixture loader masks invalid `score-type` handling.
- Three defensive branches in `MusicScore.ts` are uncovered by this test file.

## 4. Test coverage

This file is itself a test file. It exercises `MusicScore.ts` but does not achieve full coverage of that module.

Coverage from `pnpm exec vitest run --coverage packages/pwa/src/test/score.test.ts` (2026-06-13):

- `MusicScore.ts`: 88.12% statements, 66.03% branches, 89.28% functions, 90.29% lines.
- `MusicElement.ts`: 80.55% statements, 70.58% branches.
- `common.ts`: 29.16% statements.
- `config.ts`: 0% statements (plain object-literal export not instrumented by v8).

Untested `MusicScore.ts` branches:

- Line 435-438: `clusters.length !== 5` in `#updatePartHighlight()`.
- Line 444-447: `!cluster` in `#updatePartHighlight()`.
- Line 515-516: missing `tspan` grandparent in `getBars()`.

**Must test:** the three uncovered defensive branches above.

**Should test:** invalid `score-type` handling via the production import path, not the fixture fallback.

**Skip:** DOMPoint polyfill remains required because jsdom does not provide native DOMPoint.

## 5. Call frequency

This file is invoked by Vitest when running `pnpm run test:unit` or `pnpm run coverage`. The `music-score-loaded` event handler (`handleScoreLoaded`) is registered once per test by `waitForEvent`, and `waitForEvent` is called from 25 test cases. No production code calls this test file.

## 6. Static analysis findings

No syntax errors. File encoding is UTF-8 with LF line terminators. ESLint ignores test files.

Logic issues:

- `handleScoreLoaded` (lines 41-57) uses `if (expectedBar)`, `if (expectedChoir)`, and `if (expectedPart)` guards. Because every current `waitForEvent` call passes `0, null, 0`, the bar and choir assertions are skipped.
- `MusicScore.testSvgLoader` is replaced in the #391 stale-load test (lines 700-739) but is only restored at the end of the test; an early assertion failure would leak the custom loader.

## 7. Refactor items

1. **`elem.scrollTo = vi.fn()` is repeated in every test.**
   Move the mock into `beforeEach` and remove the 25 individual assignments.

2. **Cross-file pattern `scrollTo = vi.fn()` is not documented.**
   The mock is required because jsdom does not implement `HTMLElement.scrollTo()`. The pattern is currently local to `score.test.ts`; if it spreads to other custom-element tests, document it in `tests-local/architecture-test.md` or extract a shared helper.

## 8. Investigation items

- Item [#493](https://github.com/wainwright1000/spem-tools/issues/493) — Investigate fixtureScore fallback masking invalid score-type handling.
- Item [#494](https://github.com/wainwright1000/spem-tools/issues/494) — Investigate uncovered MusicScore.ts defensive branches in score.test.ts.

## 9. Already tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
- [#307](https://github.com/wainwmr/spem-player/issues/307) — (closed — completed) score.test.ts all-bars test times out under full Vitest suite load.
- [#298](https://github.com/wainwmr/spem-player/issues/298) — (closed — completed) Centre playhead on current note.
- [#320](https://github.com/wainwmr/spem-player/issues/320) — (closed — completed) scoreClicked intro-region routing.
- [#391](https://github.com/wainwmr/spem-player/issues/391) — (closed — completed) Cancel stale score loads on rapid choir switching.
- [#608](https://github.com/wainwmr/spem-player/issues/608) — (Todo) `handleScoreLoaded` assertions skip falsy expected values.
- [#609](https://github.com/wainwmr/spem-player/issues/609) — (Todo) Stale-loader test leaks `MusicScore.testSvgLoader` on assertion failure.
- Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) — Redesign `waitForEvent` to closure-based expectations.
