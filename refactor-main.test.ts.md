# refactor-main.test.ts.md

> **RESOLVED 2026-06-19: file deleted in #668.** `packages/pwa/src/test/main.test.ts` was removed as redundant (coverage absorbed by six sibling test files). All findings below are moot, resolved by the file's wholesale deletion. The bug-hunt target and its stats key were pruned the same day. Retained as a historical record.

- **Generated:** 2026-05-18 02:05 UTC
- **Updated:** 2026-06-17
- **Commit:** 6b9a5f9
- **Scope:** packages/pwa/src/test/main.test.ts
- **Target file hash:** fac0a13898e02ea77ba2fde2cc604ff3f3b1ea294714c62bd9f41ec0f3844392
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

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

`packages/pwa/src/test/main.test.ts` is an integration-level Vitest test file that claims to exercise `packages/pwa/index.ts` (the application bootstrap module). In practice it only instantiates three custom elements (`music-score`, `music-controls`, `music-canvas`) and runs shallow DOM queries. It does not import `packages/pwa/index.ts`, test event wiring, or verify state propagation.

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
- Keyboard event handling in `packages/pwa/index.ts`
- URL parameter parsing (`parseURL`)
- State helper functions (`setChoir`, `setPart`, `setBar`)

Should test:

- Feedback form interaction
- Dark mode toggle
- Score period toggle

Skip:

- Build-time logic (version injection, PWA manifest)

## Call frequency

Run once per `npm test` invocation. Fast in isolation (~4.4s) but contributes to full-suite load. Imported by Vitest via the standard test discovery pattern (`packages/pwa/src/test/*.test.ts`). The test file itself imports `MusicCanvas`, `MusicScore`, and `MusicControls` from `../ts/`.

## Static analysis findings

1. Misleading describe block — claims to test `index.js` but never imports `packages/pwa/index.ts`.
2. Test 2 entirely commented out — "Selecting a bar in the score updates the bar in controls" has zero assertions.
3. `console.log(score?.innerHTML)` on line 38 (noisy test output).
4. Uses `var` instead of `const`/`let` (lines 18–20).
5. Commented-out canvas references throughout (lines 20, 26, 29, 40).
6. Commented-out mock setup in `beforeAll` (line 11) yet `afterAll` clears mocks.
7. Missing `afterEach` cleanup — DOM state could leak between tests.

## Defects

None identified.

## Tech Debt

1. Rewrite describe block to reflect actual test scope, or import `packages/pwa/index.ts` and test event wiring. (Test clarity; RR-only — the substantial rewrite would be a separate, deliberate ticket if scoped.)
2. Complete or delete test 2 — a test with no assertions gives false confidence. (Test clarity; RR-only — small.)
3. Remove `console.log` from test output. (Noise; RR-only — trivial.)
4. Replace `var` with `const` or `let`. (Style; RR-only — trivial.)
5. Remove dead commented-out code (canvas, mock, assertions). (Clarity; RR-only — small.)
6. Add `afterEach(() => document.body.innerHTML = "")` to prevent DOM leakage. (Test hygiene; RR-only — small.)
7. Remove `main.test.ts` — it is redundant against `score.test.ts`, `controls.test.ts`, `darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`. File still present as of `22085b1`. Verified 2026-06-17: all six peer files exist in `packages/pwa/src/test/`. (Simplification; **ticketable Tech Debt** under Q6 — removing one redundant test file is a countable reduction in suite size and maintenance surface.) **Fixed in [#645](https://github.com/wainwmr/spem-player/issues/645)** (merged PR #668): `main.test.ts` removed; items 1-6 are moot (the file no longer exists). This report has no live subject — retire/archive. Workbench investigation Item #140 closed citing #645.

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#314](https://github.com/wainwmr/spem-player/issues/314) — (closed — completed) Review test infrastructure: coverage gaps, Python/JS boundary, and shared helpers (Todo)
- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated waitForEvent test helper to `packages/pwa/src/test/helpers.ts` (Todo)
- Item [#90](https://github.com/wainwright1000/spem-tools/issues/90) — (closed — completed) Investigate `score.test.ts` timeout under full Vitest suite load (Spem, Todo)
