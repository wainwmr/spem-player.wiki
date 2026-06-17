# Refactor Report: packages/pwa/src/test/setbar.test.ts

- **Generated:** 2026-06-11 16:53 UTC
- **Updated:** 2026-06-17
- **Commit:** f72f115
- **Scope:** packages/pwa/src/test/setbar.test.ts
- **Target file hash:** 815ff149b31fd89d1230690babdfa704d4af459ba51c6d938a87f33d9d16fa24

## Summary

- Defects: 0
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/setbar.test.ts` contains integration-level Vitest tests for bar boundary wrapping in the Spem Player application. It tests that dispatching a `music-controls-changed` event with out-of-range bar values (140, 141, -1) results in wrapped values (0, 0, 139) on `music-controls`, `music-score`, and `music-canvas` elements. The file is 121 lines with 3 tests. Consumed via `npm test`, `npm run coverage`, and CI.

## Code character

Compact and focused on a single concern. Heavy `beforeAll` setup imports the full application (`packages/pwa/index.ts`) and mocks browser APIs (`matchMedia`, `requestAnimationFrame`, `HTMLMediaElement`). Test names are descriptive. Assertions are clear but limited in scope.

## Markers and attack vectors

No markers in the test file. The source files contain no mapped markers in `setBar`-related code.

Attack vectors:

- Full-application import in `beforeAll` makes this a slow, heavy integration test (~16.4s isolated, ~47s with coverage).
- `music-controls-changed` event handler in `packages/pwa/index.ts` and `setBar` methods in `MusicElement`/`MusicControls` have different boundary-checking responsibilities.

## Test coverage

Coverage from isolated run (`npx vitest run --coverage packages/pwa/src/test/setbar.test.ts`):

- `packages/pwa/index.ts`: 36.12% statements, 11.17% branch, 23.8% functions (full app imported, most code not exercised).
- `MusicControls.ts`: 55.89% statements, 17.07% branch, 41.17% functions.
- `MusicElement.ts`: 86.11% statements, 58.82% branch, 76.92% functions.
- `MusicCanvas.ts`: 64.46% statements, 47.05% branch, 56.09% functions.
- `MusicScore.ts`: 64.38% statements, 44.33% branch, 64.28% functions.

Branch coverage gaps (Must/Should/Skip):

- Must: `MusicElement.setBar()` does not bounds-check; `MusicControls.setBar()` does not bounds-check. Wrapping only happens in `packages/pwa/index.ts`.
- Should: Valid boundary tests for `bar = 0` and `bar = 139` (no wrapping expected).
- Should: NaN or non-numeric input handling (ticket #235).
- Should: Direct `setBar()` method call on components (not via event dispatch).
- Skip: `parseURL` and keyboard event branches in `packages/pwa/index.ts` (out of scope for this test file).

## Call frequency

Test file is invoked by `npm test`, `npm run coverage`, and CI pipeline. The `beforeAll` hook imports the full application (`packages/pwa/index.ts`) and triggers `window.load`, making this one of the slower test files (~16.4s isolated, ~47s with coverage). Each test dispatches a `music-controls-changed` CustomEvent and listens for attribute changes on three custom elements.

## Static analysis findings

None. File parses cleanly.

## Defects

None identified.

## Tech Debt

1. `setbar.test.ts:79` — `await new Promise((resolve) => setTimeout(resolve, 0))` is unnecessary after a synchronous event dispatch. Remove or replace with `vi.waitFor` if async side effects are expected. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — removes misleading asynchrony).

2. `setbar.test.ts:64` — arbitrary 100ms delay in `afterAll`. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

3. `setbar.test.ts:59` — `beforeAll(..., 30000)` timeout is excessive for three simple tests. Reduce to the default or a smaller value. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

4. Missing test: `setBar(139)` should stay at 139 (valid upper boundary). BT-v2: real, not broken, RR-only Tech Debt (Maintainable — pins boundary behaviour).

5. Missing test: `setBar(0)` should stay at 0 (valid lower boundary). BT-v2: real, not broken, RR-only Tech Debt (Maintainable — pins boundary behaviour).

6. Missing test: direct `setBar()` call on `MusicControls` or `MusicElement` (not via event dispatch). BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

7. Test file imports the full application via `packages/pwa/index.ts`. Consider whether these tests could be lighter-weight unit tests of `packages/pwa/index.ts setBar()` in isolation. BT-v2: real, not broken, RR-only Tech Debt (Performance / Maintainable — slow integration test; not ticketable without a concrete refactor plan).

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

- Item [#61](https://github.com/wainwright1000/spem-tools/issues/61) — (closed — completed) `setBar()` accepts out-of-range bar values — component-level bounds checking gap.
- [#235](https://github.com/wainwmr/spem-player/issues/235) — (closed — completed) `parseURL` sets NaN state when URL bar or choir parameters are non-numeric — related to invalid input handling.
