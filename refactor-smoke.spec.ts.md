- **Generated:** 2026-05-18 21:37 UTC
- **Updated:** 2026-05-18 21:37 UTC
- **Commit:** c0b846e
- **Scope:** e2e/smoke.spec.ts
- **Target file hash:** d24a205dc40a07c82e972f765464ece2dc56914459f5a4f275ceb9f2d2924cec

## File-level summary

`e2e/smoke.spec.ts` (116 lines) contains eight Playwright end-to-end smoke tests verifying basic application functionality: page load with custom elements, dark mode toggle, help panel open/close, help panel header overlap, URL parameter initialisation, keyboard digit selection, bar input validation, and keyboard shortcut leak prevention.

## Code character

Low error proneness. The tests are minimal and focused. The dominant risk is insufficient coverage of critical user paths and boundary conditions.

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
- **URL params test is shallow:** Only tests `/?choir=3&part=2&bar=10`. Attack vector: break handling for `part=all`, `bar=0`, `bar=139`, or `recording=1` and observe the smoke test still passes.
- **Dark mode test assumes initial state:** Expects body to start without `light-theme` class. Attack vector: set system preference or localStorage to light mode and observe the test fails.

## Test coverage

- **File:** `e2e/smoke.spec.ts` itself.
- **Status:** 8 tests pass when run against a working build on Chromium. Firefox and WebKit browsers are not installed in this environment.
- **Coverage:** N/A (e2e tests are excluded from Vitest coverage reporting).

## Call frequency

- `test.describe` block — executed once per `npm run test:e2e` invocation by the Playwright test runner.
- `page.goto("/")` — called at the start of every test to load the application.
- `page.keyboard.press` — called in the keyboard digit test to simulate user input.
- `page.locator(...).click` — called in dark mode and help panel tests to simulate user interaction.
- All tests run against the local preview server (`http://localhost:4173`) configured in `playwright.config.ts`.

## Static analysis findings

None. No lint errors. Playwright types resolve correctly.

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

### 4. URL parameters test is shallow

**Location:** Lines 67–75.

The URL params test only exercises `/?choir=3&part=2&bar=10`. It does not test boundary values (`bar=0`, `bar=139`), string values (`part=all`), recording selection (`recording=1`), or invalid inputs (non-numeric, negative, too large).

**Recommended fix:** add assertions for `part=all`, boundary bar values, and invalid param handling.

### 5. Keyboard digit test is shallow

**Location:** Lines 77–86.

Only digit "4" is tested. Digits 0, 1, 8 (boundaries) and 9 (out of range) are not covered.

**Recommended fix:** add assertions for boundary digits and verify that out-of-range digits are ignored.

### 6. Dark mode test assumes initial state

**Location:** Lines 13–28.

The test assumes the body starts without the `light-theme` class. If the user's system preference is light mode, or if localStorage persists a previous selection, the test will fail.

**Recommended fix:** reset localStorage/state before the test, or make the assertion conditional on the expected initial state.

### 7. Bar input clamping test may document incorrect behaviour

**Location:** Lines 102–115.

The test expects `bar="137"` when `999` is entered. However, `bar-navigation.spec.ts` confirms that bar 139 is valid and accessible via URL parameters. The clamping to 137 is derived from `barCount = 138` in `lily.ts`, which may be an off-by-one error.

**Recommended fix:** verify whether `barCount` in `lily.ts` should be 140 (bars 0–139). If so, update the smoke test expectation to `bar="139"` and fix the clamping logic in `MusicControls.ts`.

## Investigation items

### I1. Bar input max value discrepancy

**Location:** `e2e/smoke.spec.ts` lines 102–115 (assertion); `src/ts/lily.ts` line 340 (`barCount` calculation); `src/ts/MusicControls.ts` lines 161–163 (clamping).

The smoke test asserts that bar input clamps to 137, and `bar-navigation.spec.ts` confirms bar 139 is valid. `barCount` is computed as `Math.floor(max_pos) - 1` where `max_pos` comes from LilyPond parsing. The maximum `pos` appears to be 139, yielding `barCount = 138` and clamped max = 137.

**Evidence needed:** determine whether the piece should have 140 bars (0–139) or 138 bars (0–137). If 140, `barCount` is undercounting by 1 or 2. Compare `barCount` against `config.barno[0][config.barno[0].length - 1]` and the LilyPond source to verify the true bar count.

**Resolved 2026-05-27:** False positive. `processLilypond()` only parses the Hugh Keyte edition; OUP files are never loaded. The `intro_beats` array is audio timing (`barno`/`bartime`), not score parsing. The actual off-by-one (`Math.floor(barCount) - 1`) was fixed in board ticket [#315](https://github.com/wainwmr/spem-player/issues/315). Item [#54](https://github.com/wainwright1000/spem-tools/issues/54).

**Related:** Item #54 (barCount off-by-one for different intro bar lengths).

## Already tracked

- [#238](https://github.com/wainwmr/spem-player/issues/238) — (closed — completed) Configure Playwright outputDir to use a descriptive directory name.
- [#239](https://github.com/wainwmr/spem-player/issues/239) — (closed — completed) Playwright e2e tests pass against stale build when preview server is already running.
- Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) — (closed — completed) Bar input clamps to 137 but bar 139 is valid
