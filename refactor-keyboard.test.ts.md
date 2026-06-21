# Refactor Report — `packages/pwa/src/test/keyboard.test.ts`

- **Generated:** 2026-06-13 19:25 UTC
- **Updated:** 2026-06-17
- **Commit:** 5b25a8c
- **Scope:** packages/pwa/src/test/keyboard.test.ts
- **Target file hash:** 77db9c72f8ef1c4cc861b57a232a15c890d0557b732b364abb86dc0c4562da17

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/keyboard.test.ts` (552 lines) is an integration test that loads the full application (`packages/pwa/index.ts`, `MusicCanvas`, `MusicScore`, `MusicControls`, `MusicCanvasWatcher`) and tests keyboard shortcut handling. It verifies that Space toggles play/pause when the document body is focused, that Space and certain digit/letter keys are suppressed when input-like elements are focused, scroll-key swallowing for iPad, modifier seek shortcuts, non-Latin keyboard layouts, and auto-repeat guards.

## Code character

Integration-style test with a heavy `beforeAll` that constructs the full DOM and imports all modules. The 48 tests focus on keyboard shortcut handling including scroll-key swallowing, modifier guards, auto-repeat suppression, and Cyrillic-key part selection. Dominant risk is coverage: the vast majority of keyboard shortcuts are untested at the unit level.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Keyboard shortcut coverage gap:** `keyboardTapped` in `packages/pwa/index.ts` handles ~20 shortcuts; only a handful are tested (Space, Enter, ArrowLeft/Right, Alt+Arrow, Ctrl/Cmd+Arrow, Digit2, KeyD, and the implicit absence of action on input-like elements).
- **Control-class blocking untested:** Elements with class `control` should block shortcuts (line 255 of `packages/pwa/index.ts`), but the test only checks `HTMLInputElement`, `HTMLTextAreaElement`, and `HTMLSelectElement`.

## Test coverage

- **File:** `packages/pwa/src/test/keyboard.test.ts`
- **Status:** 48 tests pass.
- **Execution time:** ~7.1–7.6 seconds (heavy integration setup).

Coverage produced by running this test file in isolation (`pnpm exec vitest run --coverage packages/pwa/src/test/keyboard.test.ts`):

```text
File                      Stmts   Branch  Funcs   Lines
All files                 71.42%  56.38%  61.65%  73.72%
packages/pwa/index.ts                  56.52%  51.95%  33.33%  59.64%
MusicCanvas.ts            78.59%  70.58%  70.00%  78.93%
MusicCanvasWatcher.ts     56.66%   0.00%  50.00%  60.71%
MusicControls.ts          78.46%  48.78%  70.58%  81.31%
MusicElement.ts           97.22%  88.23%  84.61%  97.14%
MusicScore.ts             78.41%  57.54%  71.42%  80.59%
common.ts                 56.25%  59.52%  80.00%  59.45%
config.ts                  0.00%   0.00%  0.00%   0.00%
lily.ts                   82.94%  68.91%  88.00%  84.51%
music-classes.ts          52.30%  47.22%  41.66%  57.62%
pwa-update.ts              7.40%   0.00%  0.00%   7.69%
url.ts                    58.82%  33.33% 100.00%  65.51%
```

`config.ts` shows 0% because v8 coverage does not instrument plain object-literal exports; this is a known instrumentation limitation, not a test gap.

**Must test (unit level):**

- `KeyV` toggles recording.
- `KeyM` toggles score period.
- `KeyF` shows feedback.
- `Shift+Slash` shows help.
- `Digit1`–`Digit8` set choir directly (only Digit2 is partially exercised in a negative context).
- `KeyS` / `A` / `T` / `R` / `B` sets part (only KeyD in a negative context, plus Cyrillic key positive cases).
- `KeyX` sets part to "all".
- `Escape` closes help and feedback panels.
- `control` class elements block shortcuts.
- `e.target` null/undefined and non-`Element` guards.

**Should test:**

- `isComposing` / `keyCode === 229` guard beyond the single `isComposing: true` case.
- Cmd+Space (Spotlight pass-through) and Cmd+F negative.

**Skip:**

- Basic DOM construction already covered by other tests.

## Call frequency

- Executed once per `npm run test`, `npm run test:unit`, or `npm run coverage` invocation.
- `keyboardTapped` is invoked on every `keydown` event on the document (continuous during user interaction).

## Static analysis findings

No Windows-hostile anti-patterns detected by `scripts/grep_windows_antipatterns.py`.
No lint errors, no TypeScript errors.

## Defects

None identified.

## Tech Debt

### 1. Most keyboard shortcuts are untested at unit level

**Location:** `packages/pwa/index.ts`, lines 222–339.

The `keyboardTapped` function handles approximately 20 distinct keyboard shortcuts. The test file exercises only Space, Enter, ArrowLeft/Right with modifiers, Digit2, and KeyD (in limited contexts). E2E tests cover Space, Enter, ArrowRight, and digit choir selection, but many shortcuts have no automated coverage at any level.

**Recommended fix:** expand `keyboard.test.ts` to cover the Must test list above, or add dedicated e2e tests for shortcuts that require full browser interaction.

**BT-v2 classification:** Tech Debt, ticketable under Q7 (Maintenance): pins currently-unverified shortcut behaviour on a user-facing hot path. **Filed:** [#654](https://github.com/wainwmr/spem-player/issues/654).

### 2. `control` class blocking is not tested

**Location:** `packages/pwa/index.ts`, line 255.

`keyboardTapped` blocks shortcuts when the event target has class `control` or is an input-like element. The test verifies input/textarea/select but never checks a `control`-class element.

**Recommended fix:** add a test with a focused element that has class `control` and verify that Space does not trigger play/pause.

**BT-v2 classification:** Tech Debt, RR-only. Qualifies under Q7 but is small; fold into the same coherent unit as item 1 if ticketed.

### 3. Text composition guard is not tested

**Location:** `packages/pwa/index.ts`, lines 259–261.

The function returns early when `e.isComposing` is true or `e.keyCode === 229`. This prevents interference with IME input for Chinese/Japanese/Korean characters. The test only covers `isComposing: true` on Space and does not exercise `keyCode === 229` or other shortcuts.

**Recommended fix:** add tests that dispatch `keydown` events with `isComposing: true` for shortcuts other than Space, and a `keyCode: 229` case, verifying no state change occurs.

**BT-v2 classification:** Tech Debt, RR-only. Qualifies under Q7 but is small; fold into the same coherent unit as item 1 if ticketed.

### 4. Slow test execution and global state-leak risk

**Location:** `beforeAll`, lines 5–57.

The test takes approximately 7.1–7.6 seconds to run 48 tests. The `beforeAll` imports the entire application, parses SVGs, and initialises custom elements. This is an order of magnitude slower than typical unit tests.

Because the whole suite shares one `beforeAll`, mutable state changes in one test (choir, part, playing, dark mode) can leak to later tests. Tests currently set explicit starting state, but the single shared setup remains a fragility point.

**Recommended fix:** consider splitting keyboard shortcut tests into pure unit tests that mock `keyboardTapped`'s dependencies (`controls`, `canvas`, `setChoir`, `setPart`, etc.) rather than booting the full app, or reset global state between tests.

**Triage 2026-06-21 (under-filed-#484 sweep): not filed standalone.** Real but not broken (tests pass; the state-leak is latent, guarded by explicit per-test state), and ~7s for 48 tests is a modest, bounded cost, so it does not clear "worth a standalone ticket now". It shares a file and fix-shape with open ticket [#654](https://github.com/wainwmr/spem-player/issues/654) (add keyboard-shortcut coverage): fold this restructure in when #654 is worked rather than opening a parallel test-refactor ticket.

**BT-v2 classification:** Tech Debt, ticketable under Q5 (Performance): the 7s+ run time is a discernible CI cost, and under Q7 (Maintenance): shared mutable state makes future tests easy to break.

### 5. Magic number cleanup delay

**Location:** `afterAll`, line 62.

`await new Promise((resolve) => setTimeout(resolve, 1000));` waits one second before restoring mocks. There is no documented reason why 1000ms is sufficient or necessary.

**Recommended fix:** replace with an explicit cleanup signal (for example, waiting for a specific event or state) or document why the delay is needed.

**BT-v2 classification:** Tech Debt, RR-only. A small cleanup with no clear simplification or maintenance win beyond the one file.

### 6. Dead `matchMedia` mock copied across four test files

**Location:** `beforeAll`, line 8; also present in `packages/pwa/src/test/darkmode.test.ts`, `packages/pwa/src/test/feedback.test.ts`, and `packages/pwa/src/test/setbar.test.ts`.

`window.matchMedia` is mocked in the shared setup block but is not referenced by `packages/pwa/index.ts`, `MusicControls.ts`, or any other production source under test. The mock is dead code propagated by copy-paste. A probe confirmed zero production references.

**Recommended fix:** remove the `matchMedia` mock from the four test files, or extract the shared setup into a helper and keep only the mocks the production code actually needs.

**BT-v2 classification:** Tech Debt, RR-only. Cross-file dead code, but the fix is deletion; no active harm.

### 7. Misleading top-level describe block

**Location:** `packages/pwa/src/test/keyboard.test.ts`, line 4.

The top-level `describe("Space bar play/pause", ...)` encloses 48 tests covering Space, Enter, scroll-key swallowing, modifier seek shortcuts, non-Latin part shortcuts, and auto-repeat handling. The name no longer reflects the file's scope.

**Recommended fix:** rename the top-level describe to something accurate (e.g. `describe("keyboard shortcuts", ...)`) or split the file into focused suites.

**BT-v2 classification:** Tech Debt, RR-only. A one-line rename; not worth a standalone ticket.

## Investigations

None active. Previous investigation I1 ("Does e2e coverage make unit-level keyboard tests redundant?") was resolved as a false positive; see the 2026-05-27 note in the prior report. The conclusion stands: e2e and unit tests cover different concerns.

## False Positives

None.

## Known / Yeah-We-Know

None.

## Resolved

### Previously tracked

- [#10](https://github.com/wainwmr/spem-player/issues/10) — (closed — completed) Hitting space or arrows on iPad wiggles the page.
- [#240](https://github.com/wainwmr/spem-player/issues/240) — (closed — completed) ArrowUp and ArrowDown scroll page while changing choir.
- Item [#133](https://github.com/wainwright1000/spem-tools/issues/133) — (closed — completed) Does e2e keyboard coverage make unit-level keyboard tests redundant?
