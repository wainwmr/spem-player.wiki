# Refactor Report: packages/pwa/src/test/score.test.ts

- **Generated:** 2026-06-13 19:26 UTC
- **Updated:** 2026-06-13 19:26 UTC
- **Commit:** 5b25a8c
- **Scope:** packages/pwa/src/test/score.test.ts
- **Target file hash:** 65762f8dafba2b805a95d1f7891e602a56d8c74ba796ca125aac57bdda09d023

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 2
- False Positives: 0
- Dispositions: open 4, fixed 0, accepted 0, resolved 2
- Bugs filed: 0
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

## Defects

None identified.

## 7. Tech Debt

1. **`elem.scrollTo = vi.fn()` is repeated in every test.** `open`
   Move the mock into `beforeEach` and remove the 25 individual assignments.

2. **Cross-file pattern `scrollTo = vi.fn()` is not documented.** `open`
   The mock is required because jsdom does not implement `HTMLElement.scrollTo()`. The pattern is currently local to `score.test.ts`; if it spreads to other custom-element tests, document it in `tests-local/architecture-test.md` or extract a shared helper.

3. **`handleScoreLoaded` assertions skip falsy expected values (re-triaged from [#608](https://github.com/wainwmr/spem-player/issues/608)).** `open`
   Lines 41-57 guard with `if (expectedChoir)` / `if (expectedBar)`, so a `0` expectation is silently skipped and choir/bar 0 go unverified. The suite passes (25/25), so this is weak coverage, not a broken test: rr-only tech debt per the fix-worthiness principles (CONTRIBUTING.md, added in [#595](https://github.com/wainwmr/spem-player/issues/595)), not a board ticket. Fix: guard on `!== null` and drop the placeholder comment at line 42.

4. **Stale-loader test leaks `MusicScore.testSvgLoader` on assertion failure (re-triaged from [#609](https://github.com/wainwmr/spem-player/issues/609)).** `open`
   Lines 693-739 restore the static loader only at the end of the test body; an assertion failure before line 738 would leak the custom loader to later tests. No assertion fails today, so this is latent fragility, not a broken test: rr-only tech debt per the fix-worthiness principles (CONTRIBUTING.md, added in [#595](https://github.com/wainwmr/spem-player/issues/595)). Fix: wrap the body in `try`/`finally`.

## 8. Investigations

- Item [#493](https://github.com/wainwright1000/spem-tools/issues/493) — Investigate fixtureScore fallback masking invalid score-type handling. `resolved`

  **Resolved 2026-06-16:** Tech Debt (refactor-report only). Question 2 (broken?): No. Production is safe: `setScoreType` (MusicScore.ts:466) clamps an unknown type to `config.scores[0]` ("modern") before loading, so an invalid `score-type` loads modern and fires `music-score-loaded`; the stale-SVG, no-event failure the item describes is what production would do without this clamp, which is present and works. The test weakness is real, though: the "Changing score type to a bad one works" test (lines 287 to 308) sets `score-type="frog"` and only asserts the event fires and an SVG exists, so it would pass even if the clamp regressed, because `makeFixtureSvg` (fixtureScore.ts:33) independently falls back to "modern" for any unknown type. The fixture, not the verified production clamp, makes the test green. This is weak coverage, not a broken test (suite passes) or a production defect. Disposition: refactor report only, no ticket; rr-only per the fix-worthiness principles (CONTRIBUTING.md, added in [#595](https://github.com/wainwmr/spem-player/issues/595)), matching the #608/#609 weak-test precedent in this report. The strengthening (already noted in section 4 "Should test") is to assert the clamp directly, for example `expect(elem.scoreType).toBe("modern")` after setting a bad type, so the test exercises the production path rather than the fixture fallback.
- Item [#494](https://github.com/wainwright1000/spem-tools/issues/494) — Investigate uncovered MusicScore.ts defensive branches in score.test.ts. `resolved`

  **Resolved 2026-06-16:** Tech Debt (refactor-report only). Question 2 (broken?): No. All three branches are real and uncovered, but each guards against input the application never generates in normal use and degrades gracefully without throwing. `clusters.length !== 5` (line 435) warns and hides the highlight when an SVG lacks exactly five staff clusters; `!cluster` (line 444) hides the highlight when the part index is out of range; the missing-grandparent check in `getBars()` (line 515) returns 0 for a numeric `tspan` outside the expected `g > text > tspan` nesting, and that 0 is filtered out (`bar > 6`), leaving the bars array usable. Reachability: the keyboard `switch` (index.ts:329) guarantees `setPart` receives 0 to 4, and app-generated URLs and positions are valid, so in normal use `voicePart` is `"all"` or 0 to 4; past the `clusters.length === 5` gate `clusters[0..4]` always exist, so line 444 is reachable only via a hand-edited `?part=N` URL (not normal use), where it is load-bearing because it prevents the following `cluster.minY` access from throwing. Disposition: refactor report only, no ticket. Adding fixtures to pin these is optional, low-value defensive coverage (near-zero harm removed) and would be a separate `work` task, not part of this read-only investigation. Related observation: `setPart` (index.ts:135) does not clamp its argument the way `setChoir` and `setBar` do; the behaviour is still defended (line 444 does the clamp's job at the consumer), so this is a consistency nit, not a defect.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
- [#307](https://github.com/wainwmr/spem-player/issues/307) — (closed — completed) score.test.ts all-bars test times out under full Vitest suite load.
- [#298](https://github.com/wainwmr/spem-player/issues/298) — (closed — completed) Centre playhead on current note.
- [#320](https://github.com/wainwmr/spem-player/issues/320) — (closed — completed) scoreClicked intro-region routing.
- [#391](https://github.com/wainwmr/spem-player/issues/391) — (closed — completed) Cancel stale score loads on rapid choir switching.
- [#608](https://github.com/wainwmr/spem-player/issues/608) — (closed — not_planned) `handleScoreLoaded` assertions skip falsy expected values. Re-triaged as rr-only tech debt per the §595 fix-worthiness principles (weak test, passes now); see § 7.
- [#609](https://github.com/wainwmr/spem-player/issues/609) — (closed — not_planned) Stale-loader test leaks `MusicScore.testSvgLoader` on assertion failure. Re-triaged as rr-only tech debt per the §595 fix-worthiness principles (latent, passes now); see § 7.
- Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) — (closed — completed) Redesign `waitForEvent` to closure-based expectations.
