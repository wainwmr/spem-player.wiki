- **Generated:** 2026-06-13 08:27 UTC
- **Updated:** 2026-06-17 00:00 UTC
- **Commit:** e363b75
- **Scope:** packages/pwa/e2e/smoke.spec.ts
- **Target file hash:** 10a754a7a83f127671da4a358529097d759e449b5c8b673fd70e32169534a27e

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/e2e/smoke.spec.ts` (138 lines) contains nine Playwright end-to-end smoke tests verifying basic application functionality: page load with custom elements, dark mode toggle, help panel open/close, help panel header overlap, URL parameter initialisation, keyboard digit selection, bar input validation, bar input clamping, and initial scroll landing on a target bar.

The file is consumed by `pnpm run e2e` (`playwright test`), which runs against a preview server started automatically by the Playwright configuration.

## Code character

Low error proneness. The tests are minimal and focused. The dominant risk is insufficient coverage of critical user paths and boundary conditions.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Missing audio playback test:** No test verifies that play/pause controls work or that audio loads. Attack vector: break the audio source path and observe that all smoke tests still pass.
- **Missing canvas interaction test:** No test verifies canvas hover or click behaviour. Attack vector: break `handleCanvasHover` or `handleCanvasClick` and observe that all smoke tests still pass.
- **Missing score load test:** No test waits for or verifies SVG score loading. Attack vector: corrupt all SVG files and observe the page-load smoke test still passes (it only checks visibility, not content).
- **Keyboard test is minimal:** Only digit "4" is tested. Attack vector: break handling for digits 1–3 or 5–8 and observe the smoke test still passes.
- **URL params test is shallow:** Only tests `/?choir=3&part=2&bar=10`. Attack vector: break handling for `part=all`, `bar=0`, `bar=139`, or `recording=1` and observe the smoke test still passes.
- **Initial scroll test has a weak assertion:** The test named "initial scroll lands on the target bar" only asserts `scrollLeft > 0`, not that the score is scrolled to bar 40. Attack vector: scroll to any non-zero position and observe the test passes.
- **Dark mode initial-state assumption is valid:** The app defaults to dark mode (`packages/pwa/src/ts/url.ts` line 23), so the test expectation that the body starts without `light-theme` is correct.

## Test coverage

- **File:** `packages/pwa/e2e/smoke.spec.ts` itself.
- **Status:** 9 tests pass when run against a working build on Chromium.
- **Coverage:** N/A (e2e tests are excluded from Vitest coverage reporting).

## Call frequency

- `test.describe` block — executed once per `npm run test:e2e` invocation by the Playwright test runner.
- `page.goto("/")` — called at the start of every test to load the application.
- `page.keyboard.press` — called in the keyboard digit test to simulate user input.
- `page.locator(...).click` — called in the dark mode and help panel tests to simulate user interaction.
- All tests run against the local preview server (`http://localhost:4173` plus the worktree offset) configured in `packages/pwa/playwright.config.ts`.

## Static analysis findings

None. No lint errors. Playwright types resolve correctly.

## Defects

None identified.

## Tech Debt

**Classification (BT-v2) — all six are RR-only Tech Debt.** Every item is a
coverage gap in the *smoke* suite (items 1–5) or a smoke assertion weaker than its
test name (item 6). None is broken: the application works, the tests pass, and the
underlying behaviours (playback, canvas interaction, keyboard, URL params, score
load) are exercised by the unit/integration suites — an e2e **smoke** suite is
deliberately a breadth-of-basic-checks layer, not exhaustive depth, so the missing
depth is by design rather than a defect. Adding smoke depth would mostly duplicate
unit coverage, so these do not clear the worth-the-cost bar under #484 → they ride
along RR-only. Item 6 (the scroll test asserting only `scrollLeft > 0` under the
name "lands on the target bar") is a genuine test-honesty nit — the cheapest fix is
to rename the test; still RR-only. The strongest standalone candidate is item 2
(no e2e playback check at all); if the team later decides e2e must cover the
critical playback path, that is the one to ticket — recorded here, not filed.

### 1. Smoke tests do not verify score content

**Location:** Lines 4–11.

The page-load test checks that custom elements are visible or attached, but does not verify that the score SVG has loaded or that bars were parsed correctly.

**Recommended fix:** add an assertion that `music-score` contains an `<svg>` element with at least one `<g>` child.

### 2. No audio or playback test

**Location:** Missing.

No test clicks the play button or verifies audio state. This is the most critical user path and is completely uncovered by e2e tests.

**Recommended fix:** add a smoke test that clicks play, waits briefly, and verifies the pause icon is visible (or that `music-controls` has `playing="true"`).

### 3. No canvas interaction test

**Location:** Missing.

No test simulates hover or click on the canvas.

**Recommended fix:** add a smoke test that clicks a canvas cell and verifies the bar and choir update in `music-controls`.

### 4. URL parameters test is shallow

**Location:** Lines 67–75.

The URL params test only exercises `/?choir=3&part=2&bar=10`. It does not test boundary values (`bar=0`, `bar=139`), string values (`part=all`), recording selection (`recording=1`), or invalid inputs (non-numeric, negative, too large).

**Recommended fix:** add assertions for `part=all`, boundary bar values, and invalid param handling.

### 5. Keyboard digit test is shallow

**Location:** Lines 77–86.

Only digit "4" is tested. Digits 0, 1, 8 (boundaries) and 9 (out of range) are not covered.

**Recommended fix:** add assertions for boundary digits and verify that out-of-range digits are ignored.

### 6. Initial scroll test assertion is weaker than its name

**Location:** Lines 117–136.

The test "initial scroll lands on the target bar" asserts only `scrollLeft > 0`. It does not verify that the scroll position corresponds to bar 40.

**Recommended fix:** assert that the scroll position is at least the offset of bar 40, or rename the test to reflect that it only checks for any non-zero scroll.

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#238](https://github.com/wainwmr/spem-player/issues/238) — (closed — completed) Configure Playwright outputDir to use a descriptive directory name.
- [#239](https://github.com/wainwmr/spem-player/issues/239) — (closed — completed) Playwright e2e tests pass against stale build when preview server is already running.
- [#315](https://github.com/wainwmr/spem-player/issues/315) — (closed — completed) Bar input clamps to 137 but bar 139 is valid.
- Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) — (closed — completed) Bar input clamps to 137 but bar 139 is valid.
