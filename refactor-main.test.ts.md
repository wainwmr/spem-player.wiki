- **Generated:** 2026-05-18 02:05 UTC
- **Updated:** 2026-05-21 19:09 UTC
- **Commit:** 6b9a5f9
- **Scope:** src/test/main.test.ts
- **Target file hash:** fac0a13898e02ea77ba2fde2cc604ff3f3b1ea294714c62bd9f41ec0f3844392

## Summary

- Refactor items: 7
- Investigation items: 1
- Bugs filed: 0
- Audited: 2026-05-21

## File-level summary

`src/test/main.test.ts` is an integration-level Vitest test file that claims to exercise `index.ts` (the application bootstrap module). In practice it only instantiates three custom elements (`music-score`, `music-controls`, `music-canvas`) and runs shallow DOM queries. It does not import `index.ts`, test event wiring, or verify state propagation.

Consumption path: executed by Vitest as part of `npm test`.

## Code character

- Small file (53 lines, 1668 bytes)
- Heavily commented-out code (canvas references, mock setup, test assertions)
- Uses `var` where `const`/`let` would be expected
- Contains a `console.log` inside a test
- Second test block has zero active assertions

## Markers and attack vectors

No BUG/HACK/TODO/FIXME/XXX markers in the file.

Attack vectors:

- Test does not verify what it claims to verify
- Dead code (commented-out canvas and mock setup) could be reactivated incorrectly
- Missing DOM cleanup between tests

## Test coverage

When run in isolation:

- `MusicCanvas.ts`: 11.89% statements
- `MusicControls.ts`: 42.7% statements
- `MusicScore.ts`: 17.72% statements
- `MusicElement.ts`: 22.22% statements
- `common.ts`: 23.07% statements
- `config.ts`: 0% (object literal export not instrumented by v8)
- `lily.ts`: 6.25% statements
- `music-classes.ts`: 0% statements

Must test:

- Event wiring between score, controls, and canvas (currently untested)
- Keyboard event handling in `index.ts`
- URL parameter parsing (`parseURL`)
- State helper functions (`setChoir`, `setPart`, `setBar`)

Should test:

- Feedback form interaction
- Dark mode toggle
- Score period toggle

Skip:

- Build-time logic (version injection, PWA manifest)

## Call frequency

Run once per `npm test` invocation. Fast in isolation (~4.4s) but contributes to full-suite load. Imported by Vitest via the standard test discovery pattern (`src/test/*.test.ts`). The test file itself imports `MusicCanvas`, `MusicScore`, and `MusicControls` from `../ts/`.

## Static analysis findings

1. Misleading describe block — claims to test `index.js` but never imports `index.ts`
2. Test 2 entirely commented out — "Selecting a bar in the score updates the bar in controls" has zero assertions
3. `console.log(score?.innerHTML)` on line 38 (noisy test output)
4. Uses `var` instead of `const`/`let` (lines 18–20)
5. Commented-out canvas references throughout (lines 20, 26, 29, 40)
6. Commented-out mock setup in `beforeAll` (line 11) yet `afterAll` clears mocks
7. Missing `afterEach` cleanup — DOM state could leak between tests

## Refactor items

1. Rewrite describe block to reflect actual test scope, or import `index.ts` and test event wiring
2. Complete or delete test 2 — a test with no assertions gives false confidence
3. Remove `console.log` from test output
4. Replace `var` with `const` or `let`
5. Remove dead commented-out code (canvas, mock, assertions)
6. Add `afterEach(() => document.body.innerHTML = "")` to prevent DOM leakage
7. Consider merging this file into `spem.test.ts` or `setbar.test.ts` if the intent is integration testing

## Investigation items

1. Is `main.test.ts` obsolete? `darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts` all import `index.ts` and exercise its behaviour. This file claims to test `index.ts` but does not. Determine whether to rewrite it as a true integration test or remove it in favour of the other files.
   **Resolved 2026-05-28:** Refactor — `main.test.ts` is redundant. Its DOM-presence assertions are covered by `score.test.ts` and `controls.test.ts`; `index.ts` integration behaviour is covered by `darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`. Remove the file.

## Already tracked

- [#314](https://github.com/wainwmr/spem-player/issues/314) — (closed — completed) Review test infrastructure: coverage gaps, Python/JS boundary, and shared helpers (Todo)
- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated waitForEvent test helper to `src/test/helpers.ts` (Todo)
- Item [#90](https://github.com/wainwright1000/spem-tools/issues/90) — (closed — completed) Investigate `score.test.ts` timeout under full Vitest suite load (Spem, Todo)
