# Refactor Report: packages/pwa/src/test/score.test.ts

- **Generated:** 2026-06-23 20:04 UTC
- **Updated:** 2026-06-23 20:04 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/test/score.test.ts
- **Target file hash:** 65762f8dafba2b805a95d1f7891e602a56d8c74ba796ca125aac57bdda09d023
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 8
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17
- 2026-06-23 re-hunt (TELE): file BYTE-IDENTICAL (hash unchanged; "stale" was commit-axis only, #1064). 3 reviewers re-run, 0 defects (silent-failure verified the MusicScore guards empirically vs all 16 real SVGs). +2 RR-TD (items 7-8) from pr-test; the 6 prior items stand.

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

1. **`elem.scrollTo = vi.fn()` is repeated in every test.**
   Move the mock into `beforeEach` and remove the 25 individual assignments.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q6-qualifying (countable simplification: removes ~25 duplicate assignments), but the change is local to one test file and not worth a standalone ticket.

2. **Cross-file pattern `scrollTo = vi.fn()` is not documented.**
   The mock is required because jsdom does not implement `HTMLElement.scrollTo()`. The pattern is currently local to `score.test.ts`; if it spreads to other custom-element tests, document it in `tests-local/architecture-test.md` or extract a shared helper.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (documents a specific jsdom workaround), but a one-line note is trivial and rides along with item 1.

3. **`handleScoreLoaded` assertions skip falsy expected values (re-triaged from [#608](https://github.com/wainwmr/spem-player/issues/608)).**
   Lines 41-57 guard with `if (expectedChoir)` / `if (expectedBar)`, so a `0` expectation is silently skipped and choir/bar 0 go unverified. The suite passes (25/25), so this is weak coverage, not a broken test.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (a `!== null` guard would pin the bar/choir 0 cases and catch a regression), but the fix is a one-line guard change and rides along with item 1.

4. **Stale-loader test leaks `MusicScore.testSvgLoader` on assertion failure (re-triaged from [#609](https://github.com/wainwmr/spem-player/issues/609)).**
   Lines 693-739 restore the static loader only at the end of the test body; an assertion failure before line 738 would leak the custom loader to later tests. No assertion fails today, so this is latent fragility, not a broken test.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (a `try`/`finally` removes a specific way to pollute later tests), but the change is local and rides along with item 1.

5. **Fixture fallback masks invalid `score-type` handling (resolved from Item [#493](https://github.com/wainwright1000/spem-tools/issues/493)).**
   The "Changing score type to a bad one works" test sets `score-type="frog"` and only asserts the event fires and an SVG exists, so it passes even if the production clamp in `setScoreType` regressed, because `makeFixtureSvg` independently falls back to "modern" for any unknown type. The production clamp is present and works, so this is weak coverage, not a broken test.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (asserting `elem.scoreType === "modern"` would exercise the production path rather than the fixture fallback), but the strengthening is a small test edit and rides along with item 1.

6. **Uncovered `MusicScore.ts` defensive branches (resolved from Item [#494](https://github.com/wainwright1000/spem-tools/issues/494)).**
   Three defensive branches in `MusicScore.ts` are uncovered by this test file. All guard against input the application never generates in normal use and degrade gracefully without throwing.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying in principle (pinning the branches would make future changes safer), but the branches are defensive against hand-edited URLs and malformed SVGs, not normal-use paths, so the coverage value is low. Optional low-value defensive coverage; not worth a standalone ticket.

7. **Vacuous "load works" tests — `music-score-loaded` fires before the SVG is validated.**
   `MusicScore.ts` fires `music-score-loaded` on raw-content arrival (lines 201/212), *before* `innerHTML` is written and the `<svg>` is queried/validated (line 236). So the "Changing score type works" (lines 264-285) and "...to a bad one works" (287-308) tests assert only that an event fired and *some* `<svg>` exists in the document — which can be the previous score's SVG. The bad-score-type test never asserts the production fallback (`expect(elem.scoreType).toBe(config.scores[0])`), so the one test of that fallback verifies none of its stated behaviour.

   **Tech Debt (RR-only).** Real, not broken (production fallback works; `setScoreType` clamps). Q7-qualifying: adding `expect(elem.scoreType).toBe(config.scores[0])` and asserting post-load state would pin the real behaviour rather than event-fired-ness. Sharpens item 5 (the fixture-fallback masking). pr-test + silent-failure, 2026-06-23.

8. **Covered-but-unasserted rendering geometry (clef-overlay width, fractional-bar opacity, scroll position).**
   Three pieces of real rendering logic execute under test but no test checks their output: the clef-overlay width fallback (`overlayWidth < 10 → 100`, `MusicScore.ts:488-490`) — the test (470-490) asserts the overlay exists but never reads `overlay.style.width`; the `highlight` fractional-bar branch (`bar > 1 ? "0.05" : "0"`, `MusicScore.ts:368-370`) — never exercised (the "When playing" test never sets a fractional bar); and `scrollSmooth`'s computed position-x / `scrollLeft` (`MusicScore.ts:333-345`) — `elem.scrollTo` is mocked to `vi.fn()` in every test, so the position-indicator placement a singer sees while playing has zero value-coverage.

   **Tech Debt (RR-only).** Real, not broken. Q7-qualifying: asserting the overlay width, the fractional-bar opacity, and the scroll x would catch a regression in the rendering math. pr-test, 2026-06-23.

9. **loaded→ready waiter pairs can catch the FIRST load's still-pending rAF `ready` event.**
   In tests that load a score, then attach a `music-score-ready` waiter and trigger a second load (for example "Changing score type results in different highlighted bar"), the waiter can be satisfied by the first load's rAF-deferred `ready` rather than the second's. Harmless today because the element position is identical when both events fire, so no assertion can be misled; the structure predates #777 (its migration surfaced it, spem-domain lens, Vera gate cycle 1, 2026-07-07).

   **Tech Debt (RR-only).** Real, not broken. Q7-qualifying: disambiguating (for example by awaiting the ready event only after the attribute write that triggers the second load) would remove a way for a future test with differing positions to pass against the wrong event.

## 8. Investigations

None identified.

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
