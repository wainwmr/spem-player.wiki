# refactor-setbar.test.ts.md

- **Generated:** 2026-05-18 17:15 UTC
- **Updated:** 2026-05-21 19:06 UTC
- **Commit:** ee846a5
- **Scope:** src/test/setbar.test.ts
- **Target file hash:** 30518d3cd148ebb72dcb845ae061b4f8db12e28b4900318dfd0ed40659429a66

## Summary

- Refactor items: 7
- Investigation items: 1
- Bugs filed: 0
- Audited: 2026-05-21

## File-level summary

`src/test/setbar.test.ts` contains integration-level Vitest tests for bar boundary wrapping in the Spem Player application. It tests that dispatching a `music-controls-changed` event with out-of-range bar values (140, 141, -1) results in wrapped values (0, 0, 139) on `music-controls`, `music-score`, and `music-canvas` elements. The file is 121 lines with 3 tests. Consumed via `npm test`, `npm run coverage`, and CI.

## Code character

Compact and focused on a single concern. Heavy `beforeAll` setup imports the full application (`index.ts`) and mocks browser APIs (`matchMedia`, `requestAnimationFrame`, `HTMLMediaElement`). Test names are descriptive. Assertions are clear but limited in scope.

## Markers and attack vectors

No markers in the test file. The source files contain no mapped markers in `setBar`-related code.

Attack vectors:

- Full-application import in `beforeAll` makes this a slow, heavy integration test.
- `music-controls-changed` event handler in `index.ts` and `setBar` methods in `MusicElement`/`MusicControls` have different boundary-checking responsibilities.

## Test coverage

Coverage from isolated run (`npx vitest run --coverage src/test/setbar.test.ts`):

- `index.ts`: 37.14% statements, 14.36% branch, 23.8% functions (full app imported, most code not exercised).
- `MusicControls.ts`: 54.59% statements, 16.25% branch, 40% functions.
- `MusicElement.ts`: 86.11% statements, 58.82% branch, 76.92% functions.

Branch coverage gaps (Must/Should/Skip):

- Must: `MusicElement.setBar()` does not bounds-check; `MusicControls.setBar()` does not bounds-check. Wrapping only happens in `index.ts`.
- Should: Valid boundary tests for `bar = 0` and `bar = 139` (no wrapping expected).
- Should: NaN or non-numeric input handling (ticket #235).
- Should: Direct `setBar()` method call on components (not via event dispatch).
- Skip: `parseURL` and keyboard event branches in `index.ts` (out of scope for this test file).

## Call frequency

Test file is invoked by `npm test`, `npm run coverage`, and CI pipeline. The `beforeAll` hook imports the full application (`index.ts`) and triggers `window.load`, making this one of the slower test files (~4.2s isolated, ~5.5s with coverage). Each test dispatches a `music-controls-changed` CustomEvent and listens for attribute changes on three custom elements.

## Static analysis findings

None. File parses cleanly.

## Refactor items

1. setbar.test.ts:59 `await new Promise((resolve) => setTimeout(resolve, 0))` — unnecessary microtask wait after event dispatch. The event is synchronous; remove or replace with `vi.waitFor` if async side effects are expected.
2. setbar.test.ts:64 `await new Promise((resolve) => setTimeout(resolve, 100))` — arbitrary 100ms delay in `afterAll`.
3. setbar.test.ts:7 `beforeAll(..., 30000)` — 30-second timeout is excessive for 3 simple tests. Reduce to a sensible default.
4. Missing test: `setBar(139)` should stay at 139 (valid upper boundary).
5. Missing test: `setBar(0)` should stay at 0 (valid lower boundary).
6. Missing test: direct `setBar()` call on `MusicControls` or `MusicElement` (not via event dispatch).
7. Test file imports the full application via `index.ts`. Consider whether these tests could be lighter-weight unit tests of `index.ts setBar()` in isolation.

## Investigation items

1. `MusicControls.setBar()` and `MusicElement.setBar()` do not bounds-check bar values. Wrapping only happens in `index.ts`. This may be intentional (centralised state management) or a defensive gap. If a caller invokes `controls.setBar(140)` directly, the component state is briefly invalid until `index.ts` intercepts the event and corrects it. Tracked as Item #61.

## Already tracked

- Item [#61](https://github.com/wainwright1000/spem-tools/issues/61) — (closed — completed) setBar() accepts out-of-range bar values — component-level bounds checking gap.
- [#235](https://github.com/wainwmr/spem-player/issues/235) — (closed — completed) parseURL sets NaN state when URL bar or choir parameters are non-numeric — related to invalid input handling.
