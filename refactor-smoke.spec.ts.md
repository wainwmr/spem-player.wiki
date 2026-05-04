# Refactor Report: smoke.spec.ts

- **Generated:** 2026-05-04
- **Commit:** e28015d
- **Target file hash:** ad8c61b561f2e62f39467acbc66f725c7c0d9289

## File-level summary

`e2e/smoke.spec.ts` (96 lines) contains seven Playwright end-to-end smoke tests verifying basic application functionality: page load with custom elements, dark mode toggle, help panel open/close, URL parameter initialisation, keyboard digit selection, bar input validation, and keyboard shortcut leak prevention.

## Code character

Low error proneness. The tests are minimal and focused. The dominant risk is insufficient coverage of critical user paths.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Missing audio playback test:** No test verifies that play/pause controls work or that audio loads. Attack vector: break the audio source path and observe that all smoke tests still pass.
- **Missing canvas interaction test:** No test verifies canvas hover or click behaviour. Attack vector: break `handleCanvasHover` or `handleCanvasClick` and observe that all smoke tests still pass.
- **Missing score load test:** No test waits for or verifies SVG score loading. Attack vector: corrupt all SVG files and observe that page-load smoke test still passes (it only checks visibility, not content).
- **Keyboard test is minimal:** Only digit "4" is tested. Attack vector: break handling for digits 1–3 or 5–8 and observe the smoke test still passes.
- **Bar input validation tested:** `fill("999")` and `fill("-5")` verify clamping to max and min bar values. Attack vector: remove clamping in `#handleControlsChanged()` and observe the test fails.
- **Keyboard leak tested:** `fill("2")` on the bar input verifies choir does not change. Attack vector: remove `class="control"` from the bar input and observe the test fails.

## Test coverage

- **File:** `e2e/smoke.spec.ts` itself.
- **Status:** 7 tests pass when run against a working build.
- **Coverage:** N/A (e2e tests are excluded from Vitest coverage reporting).

## Call frequency

- `test.describe` block — executed once per `npm run test:e2e` invocation by the Playwright test runner.
- `page.goto("/")` — called at the start of every test to load the application.
- `page.keyboard.press` — called in the keyboard digit test to simulate user input.
- `page.locator(...).click` — called in dark mode and help panel tests to simulate user interaction.
- All tests run against the local preview server (`http://localhost:4173`) configured in `playwright.config.ts`.

## Refactor items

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

## Investigation items

None identified.

## Already tracked

None.
