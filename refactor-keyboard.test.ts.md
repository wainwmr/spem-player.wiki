- **Generated:** 2026-05-19 07:21 UTC
- **Updated:** 2026-06-10 09:10 UTC
- **Commit:** 2f6aa2e
- **Scope:** src/test/keyboard.test.ts
- **Target file hash:** 307518b4892fd9af9618205d0ca5925549a1e4633a7c28b9220189ce8587a080

## Summary

- Refactor items: 5
- Investigation items: 1
- Bugs filed: 1
- Audited: 2026-06-10

## File-level summary

`src/test/keyboard.test.ts` (172 lines) is an integration test that loads the full application (`index.ts`, `MusicCanvas`, `MusicScore`, `MusicControls`, `MusicCanvasWatcher`) and tests keyboard shortcut handling. It verifies that Space toggles play/pause when the document body is focused, and that Space and certain digit/letter keys are suppressed when input-like elements are focused.

## Code character

Integration-style test with a heavy `beforeAll` that constructs the full DOM and imports all modules. The 38 tests (8 original + 30 added across PR #395 and PR #482) focus on keyboard shortcut handling including scroll-key swallowing, modifier guards, and auto-repeat suppression. Dominant risk is coverage: the vast majority of keyboard shortcuts are untested at the unit level.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Keyboard shortcut coverage gap:** `keyboardTapped` in `index.ts` handles ~20 shortcuts; only 4 distinct codes are tested (Space, Digit2, KeyD, and the implicit absence of action on input-like elements).
- **Control-class blocking untested:** Elements with class `control` should block shortcuts (line 239 of `index.ts`), but the test only checks `HTMLInputElement`, `HTMLTextAreaElement`, and `HTMLSelectElement`.

## Test coverage

- **File:** `src/test/keyboard.test.ts`
- **Status:** 38 tests pass.
- **Execution time:** ~34 seconds (heavy integration setup).

Added 2026-05-28 (PR [#404](https://github.com/wainwmr/spem-player/pull/404),
ticket [#240](https://github.com/wainwmr/spem-player/issues/240)): new
`Auto-repeat (held-key) handling` describe block — 8 tests (5 in the initial
commit, 3 in the Vera cycle 1 fix commit), ~150 lines. Pins held-Space /
held-Enter (no-toggle), held-ArrowDown (no-choir-change),
held-ArrowLeft/Right (bar-seek allowed), held-Ctrl+ArrowRight (bar-seek
allowed, structural-ordering invariant for the modifier interaction),
held-Digit2 (no-choir-change), held-KeyD (no-dark-toggle). Direct
regression coverage for the auto-repeat / key-repeat-storm classes the
report previously flagged as untested.

### Vera-deferred test-coverage suggestions (from [#10](https://github.com/wainwmr/spem-player/issues/10) cycle 2, PR [#395](https://github.com/wainwmr/spem-player/pull/395))

- **10-29 (important)** — Tests assert `defaultPrevented` but never assert that the paired action *also* fired. A refactor that removed the inner Space/Arrow handlers but kept the `SCROLL_KEYS` swallow would silently break play/pause/seek while every test continued to pass. Pair each "`defaultPrevented`" assertion with a "side-effect occurred" assertion for the handled cases.
- **10-30 (important)** — No coverage for Cmd+Space (Spotlight scenario must pass through and must not toggle play/pause) or for plain F (feedback modal must open) / Cmd+F negative (modal must stay closed).
- **pr-test-analyzer S1–S6 (suggestion cluster)** — Dispatch-target consistency in negative tests; the `control`-class guard branch is unexercised; Escape-on-input untested; IME `keyCode === 229` branch untested; "handled key not in `SCROLL_KEYS`" (`KeyD`/`KeyM`/etc.) negative-table coverage; non-`Element` early-return paths.

Because this is an integration test, coverage is spread thinly across many files:

- `index.ts`: 54.2% statements, 45.5% branch
- `MusicControls.ts`: 75.13% statements, 43.75% branch
- `MusicScore.ts`: 65.2% statements, 46.15% branch
- `MusicCanvas.ts`: 81.87% statements, 69.14% branch

**Must test (unit level):**

- `Enter` key toggles play/pause (already covered by e2e `playback-toggle.spec.ts`).
- `Escape` closes help and feedback panels.
- `ArrowUp` / `ArrowDown` changes choir (ticket #240).
- `ArrowLeft` / `ArrowRight` changes bar.
- `Digit1`–`Digit8` sets choir directly.
- `KeyS` / `A` / `T` / `R` / `B` sets part.
- `KeyX` sets part to "all".
- `KeyV` toggles recording.
- `KeyM` toggles score period.
- `KeyD` toggles dark mode.
- `KeyF` shows feedback.
- `Shift+Slash` shows help.
- `Alt+ArrowLeft` / `Alt+ArrowRight` fine-seeks by hemidemisemiquaver.
- `Ctrl/Cmd+ArrowLeft` / `Ctrl/Cmd+ArrowRight` seeks by bar with pause.
- `control` class elements block shortcuts.
- `isComposing` / `keyCode === 229` guard.

**Should test:**

- `e.target` null/undefined guard at the top of `keyboardTapped`.
- `e.target instanceof Element` guard.

**Skip:**

- Basic DOM construction already covered by other tests.

## Call frequency

- Executed once per `npm run test` or `npm run coverage` invocation.
- `keyboardTapped` is invoked on every `keydown` event on the document (continuous during user interaction).

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Refactor items

### 1. Most keyboard shortcuts are untested at unit level

**Location:** `index.ts`, lines 222–339.

The `keyboardTapped` function handles approximately 20 distinct keyboard shortcuts. The test file exercises only Space, Digit2, and KeyD (in limited contexts). E2E tests cover Space, Enter, ArrowRight, and digit choir selection, but many shortcuts have no automated coverage at any level.

**Recommended fix:** expand `keyboard.test.ts` to cover the Must test list above, or add dedicated e2e tests for shortcuts that require full browser interaction.

### 2. `control` class blocking is not tested

**Location:** `index.ts`, line 239.

`keyboardTapped` blocks shortcuts when the event target has class `control` or is an input-like element. The test verifies input/textarea/select but never checks a `control`-class element.

**Recommended fix:** add a test with a focused element that has class `control` and verify that Space does not trigger play/pause.

### 3. Text composition guard is not tested

**Location:** `index.ts`, lines 242–245.

The function returns early when `e.isComposing` is true or `e.keyCode === 229`. This prevents interference with IME input for Chinese/Japanese/Korean characters. No test simulates this state.

**Recommended fix:** add a test that dispatches a `keydown` event with `isComposing: true` and verifies no state change occurs.

### 4. Slow test execution

**Location:** `beforeAll`, lines 5–57.

The test takes approximately 20 seconds to run 8 tests. The `beforeAll` imports the entire application, parses SVGs, and initialises custom elements. This is an order of magnitude slower than typical unit tests.

**Recommended fix:** consider splitting keyboard shortcut tests into pure unit tests that mock `keyboardTapped`'s dependencies (`controls`, `canvas`, `setChoir`, `setPart`, etc.) rather than booting the full app.

### 5. Magic number cleanup delay

**Location:** `afterAll`, line 62.

`await new Promise((resolve) => setTimeout(resolve, 1000));` waits one second before restoring mocks. There is no documented reason why 1000ms is sufficient or necessary.

**Recommended fix:** replace with an explicit cleanup signal (for example, waiting for a specific event or state) or document why the delay is needed.

## Investigation items

### I1. Does e2e coverage make unit-level keyboard tests redundant?

**Location:** `e2e/playback-toggle.spec.ts`, `e2e/smoke.spec.ts`, `e2e/bar-navigation.spec.ts`.

E2E tests cover Space, Enter, ArrowRight, and digit choir selection. The remaining shortcuts are untested at any level. The question is whether the remaining shortcuts should be added to e2e tests (slower but more realistic) or to unit tests (faster but requires mocking).

**Evidence needed:** review which shortcuts are user-facing enough to warrant e2e coverage versus which can be tested with mocked dependencies.

**Resolved 2026-05-27:** False positive. The unit tests are not redundant
with e2e — they cover a different class of scenarios. Of the 8 unit
tests, only 1 overlaps with e2e (Space toggles play/pause, happy path).
The other 7 are input-focus suppression tests — explicit regression
guards for tickets [#175](https://github.com/wainwmr/spem-player/issues/175)
and [#182](https://github.com/wainwmr/spem-player/issues/182) (shortcuts
firing while users typed into form fields). Asserting focus-aware
suppression in e2e would be markedly more expensive (boot browser, focus
input, type, press shortcut, assert no effect) than the existing jsdom
approach, and provides little additional confidence.

The two layers cover different concerns: e2e validates the happy-path
key→action wiring under real browser event flow; unit tests validate the
focus-blur predicate that gates shortcut dispatch. Both belong. The
"split into pure unit tests that mock dependencies" recommendation in
Refactor item 4 of this report is a separate concern (about test speed,
not test layer choice). Tracked as Item [#133](https://github.com/wainwright1000/spem-tools/issues/133).

## Already tracked

- [#10](https://github.com/wainwmr/spem-player/issues/10) — (closed — completed) Hitting space or arrows on iPad wiggles the page.
- [#240](https://github.com/wainwmr/spem-player/issues/240) — (closed — completed) ArrowUp and ArrowDown scroll page while changing choir.
- Item [#133](https://github.com/wainwright1000/spem-tools/issues/133) — (closed — completed) Does e2e keyboard coverage make unit-level keyboard tests redundant?
