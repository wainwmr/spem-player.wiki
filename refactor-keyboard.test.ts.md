# Refactor Report — `packages/pwa/src/test/keyboard.test.ts`

- **Generated:** 2026-06-23 10:11 UTC
- **Updated:** 2026-07-13 (post-merge #711, 7adab98: two NumpadEnter tests added; inventory refreshed)
- **Commit:** 7adab98
- **Scope:** packages/pwa/src/test/keyboard.test.ts
- **Target file hash:** ecbd05d9cfa34d719e098df730815378a37483894cdd6a20711123016757e5d5
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 8
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/keyboard.test.ts` (810 lines, 48 tests) is an integration test that loads the full application (`packages/pwa/index.ts`, `MusicCanvas`, `MusicScore`, `MusicControls`, `MusicCanvasWatcher`) and tests keyboard shortcut handling. It verifies that Space and NumpadEnter toggle play/pause when the document body is focused, that Space and certain digit/letter keys are suppressed when input-like elements are focused, scroll-key swallowing for iPad, modifier seek shortcuts, non-Latin keyboard layouts, and auto-repeat guards.

## Code character

Integration-style test with a heavy `beforeAll` that constructs the full DOM and imports all modules. The 48 tests focus on keyboard shortcut handling including scroll-key swallowing, modifier guards, auto-repeat suppression, and Cyrillic-key part selection. Dominant risk is coverage: the vast majority of keyboard shortcuts are untested at the unit level.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Keyboard shortcut coverage gap:** `keyboardTapped` in `packages/pwa/index.ts` handles ~20 shortcuts; only a handful are tested (Space, Enter, NumpadEnter, ArrowLeft/Right, Alt+Arrow, Ctrl/Cmd+Arrow, Digit2, KeyD, and the implicit absence of action on input-like elements).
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

**BT-v2 classification:** Tech Debt, ticketable under Q7 (Maintenance): pins currently-unverified shortcut behaviour on a user-facing hot path. **Filed:** [#654](https://github.com/wainwmr/spem-player/issues/654). **RESOLVED in [#654](https://github.com/wainwmr/spem-player/issues/654)** (merged 51ca83a): this is the ticket itself — `keyboard.test.ts` now covers the Must-test shortcut list.

### 2. `control` class blocking is not tested

**Status:** RESOLVED by [#654](https://github.com/wainwmr/spem-player/issues/654) (51ca83a) — now covered by the "control-class element blocks shortcuts" guard test.

**Location:** `packages/pwa/index.ts`, line 255.

`keyboardTapped` blocks shortcuts when the event target has class `control` or is an input-like element. The test verifies input/textarea/select but never checks a `control`-class element.

**Recommended fix:** add a test with a focused element that has class `control` and verify that Space does not trigger play/pause.

**BT-v2 classification:** Tech Debt, RR-only. Qualifies under Q7 but is small; fold into the same coherent unit as item 1 if ticketed.

### 3. Text composition guard is not tested

**Status:** RESOLVED by [#654](https://github.com/wainwmr/spem-player/issues/654) (51ca83a) — now covered by the `isComposing` and `keyCode === 229` guard tests.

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

**BT-v2 classification:** Tech Debt, RR-only. Cross-file dead code, but the fix is deletion; no active harm. **RESOLVED — removed by c8b6b0f ([#683](https://github.com/wainwmr/spem-player/issues/683), PR #689, 2026-06-22) from keyboard.test.ts and the other three files.**

### 7. Misleading top-level describe block

**Status:** RESOLVED by [#654](https://github.com/wainwmr/spem-player/issues/654) (51ca83a) — the top-level block was renamed `describe("Space bar play/pause")` -> `describe("keyboard shortcuts")`.

**Location:** `packages/pwa/src/test/keyboard.test.ts`, line 4.

The top-level `describe("Space bar play/pause", ...)` encloses 48 tests covering Space, Enter, scroll-key swallowing, modifier seek shortcuts, non-Latin part shortcuts, and auto-repeat handling. The name no longer reflects the file's scope.

**Recommended fix:** rename the top-level describe to something accurate (e.g. `describe("keyboard shortcuts", ...)`) or split the file into focused suites.

**BT-v2 classification:** Tech Debt, RR-only. A one-line rename; not worth a standalone ticket.

### 8. Three negative Space tests are vacuous (async-timing false confidence)

**Location:** `keyboard.test.ts:74-86, 88-100, 118-130` (input / select / textarea focused).

These set `controls.playing = false`, dispatch Space **synchronously**, then assert `isPlaying()` is still false — with no microtask flush. But `play()` is async (`MusicControls.ts:251` `await this.audio.play()`, sets `this.playing = true` only at :258) and `isPlaying()` returns `this.playing`. The assertion fires before the awaited (mocked-resolve) `play()` can land, so even if the `isInputLike` guard (`index.ts:258-262`) were **deleted**, these tests would stay green. They do not exercise the guard they are named for. The positive Space test (L57-72) flushes via `await setTimeout 0`, which is why it works.

**Recommended fix:** make the three tests `async` and add `await new Promise(r => setTimeout(r, 0))` before the assertion; verify by temporarily deleting the guard and confirming they then fail.

**BT-v2 classification:** Tech Debt, Q7 (Maintenance) — pins a currently-unverified guard (the named regression it would then catch is removal of the Space input-guard). RR-TD per #630 (test code), but the **highest-priority** RR item here (confirmed-vacuous, traced to source). Foldable into [#654](https://github.com/wainwmr/spem-player/issues/654)'s test work. Surfaced blind by silent-failure-hunter, 2026-06-23.

### 9. `#634` play/pause-button test is tautological

**Location:** `keyboard.test.ts:102-116`.

Dispatches Space on the focused `#playpausebutton` and asserts `isPlaying()` stays false. Its own comment concedes jsdom synthesises no native click. It passes for independent reasons (the `.control` guard returns early, jsdom no-clicks, and `play()` is async/unflushed), so it cannot fail on a guard regression or on the button losing its `.control` class — the very invariants it claims to pin.

**Recommended fix:** spy on `controls.play`/`controls.pause` and assert neither is called when Space is dispatched on the button (this *would* fail if the `.control` guard were removed); or drop the "pins the invariant" claim.

**BT-v2 classification:** Tech Debt, Q7. RR-TD. Surfaced by silent-failure-hunter and pr-test-analyzer, 2026-06-23.

### 10. Inert `.focus()` scaffolding implies focus-routing the code does not use

**Location:** `keyboard.test.ts:132-178` (#182/#175 tests).

These call `.focus()` then dispatch on the same element, with comments implying focus-based routing. Production's guard keys on `e.target` (`index.ts:257` classList; 259-261 instanceof), not `document.activeElement`, so `.focus()` is inert. Not a false pass today (setChoir/toggleDark are synchronous, so guard removal *is* caught), but the comments mislead and no test here would catch a refactor switching to `activeElement` routing. The `as HTMLInputElement`/`as HTMLSelectElement` casts at 134/144 also let `.focus()` no-op on a non-input, which would make the negative tests vacuous if the element type regressed.

**Recommended fix:** remove the inert `.focus()` or correct the comments; optionally `instanceof`-guard before `.focus()`.

**BT-v2 classification:** Tech Debt, Q7. RR-TD. Surfaced by silent-failure-hunter and type-design-analyzer, 2026-06-23.

### 11. Missing `cancelable: true` is a latent `defaultPrevented` foot-gun

**Location:** `keyboard.test.ts` play/pause group (L61-63, 80-82, …) and Cyrillic group (L348-349).

These build `KeyboardEvent`s without `cancelable: true` (unlike the iPad-wiggle group's `dispatchKeydown` helper). No false pass today (none asserts `defaultPrevented`), but any future `defaultPrevented` assertion added to these groups would be permanently vacuous — `defaultPrevented` cannot become true on a non-cancelable event.

**Recommended fix:** route all keydown construction through the cancelable-defaulting `dispatchKeydown` helper.

**BT-v2 classification:** Tech Debt, Q7. RR-TD. Surfaced by silent-failure-hunter, 2026-06-23.

### 12. Negative choir assertions use a hard-coded seed, not a captured baseline

**Location:** `keyboard.test.ts:140, 176`.

The negative Digit choir tests assert `getAttribute("choir")` `toBe("0")`, relying on `beforeAll` leaving `choir="0"` rather than capturing a baseline. The file already uses the better captured-baseline pattern (`wasLight`, L146/158/546).

**Recommended fix:** capture `const before = controls.getAttribute("choir")` then assert `toBe(before)`.

**BT-v2 classification:** Tech Debt, Q7. RR-TD (trivial). Surfaced by type-design-analyzer, 2026-06-23.

### 13. Cyrillic part-shortcut fixtures set an inert `key`

**Location:** `keyboard.test.ts:333-353` (#522 non-Latin layout).

The tests set both `code` and `key` (`ы`, `ф`, …), but production part-selection keys off `e.code` only (`index.ts:332-339`); the `key` values are inert. The fixture implies a `key`-vs-`code` contract the code does not have — the test would pass identically with `key: "x"`.

**Recommended fix:** drop the `key` field, or add a comment that part selection is code-based.

**BT-v2 classification:** Tech Debt, Q6 (Simplify) / clarity. RR-TD. Surfaced by type-design-analyzer, 2026-06-23. **Judged 2026-07-22 by the cold smell-weigher, confirming the verdict recorded above:** matched none of Q5-Q7, area weight build-tooling; RR: Tech Debt, rides along with adjacent real work.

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
