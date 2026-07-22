# Refactor Report: packages/pwa/src/test/setbar.test.ts

- **Generated:** 2026-06-23 17:03 UTC
- **Updated:** 2026-06-23 17:03 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/test/setbar.test.ts
- **Target file hash:** e6d79e4a4535085e5fe2ecf80d44f4fffc8c63e13cb0ae6b0bbae39067b2df9e
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 10
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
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

1. `setbar.test.ts:70,88,106` — `await new Promise((resolve) => setTimeout(resolve, 0))` is unnecessary after a synchronous event dispatch. Remove or replace with `vi.waitFor` if async side effects are expected. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — removes misleading asynchrony). (Line refs refreshed 2026-06-23 after #683.)

2. `setbar.test.ts:55` — arbitrary 100ms delay in `afterAll`. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

3. `setbar.test.ts:50` — `beforeAll(..., 30000)` timeout is excessive for three simple tests. Reduce to the default or a smaller value. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

4. Missing test: `setBar(139)` should stay at 139 (valid upper boundary). BT-v2: real, not broken, RR-only Tech Debt (Maintainable — pins boundary behaviour).

5. Missing test: `setBar(0)` should stay at 0 (valid lower boundary). BT-v2: real, not broken, RR-only Tech Debt (Maintainable — pins boundary behaviour).

6. Missing test: direct `setBar()` call on `MusicControls` or `MusicElement` (not via event dispatch). BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

7. Test file imports the full application via `packages/pwa/index.ts`. Consider whether these tests could be lighter-weight unit tests of `packages/pwa/index.ts setBar()` in isolation. BT-v2: real, not broken, RR-only Tech Debt (Performance / Maintainable — slow integration test; not ticketable without a concrete refactor plan). **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched performance, area weight build-tooling; Ticket: Tech Debt, filed as [#897](https://github.com/wainwmr/spem-player/issues/897).

8. **Assert the overflow `controls.pause()` side-effect (and its asymmetry).** The 140/141 tests assert only the `b=0` half of the overflow branch; `controls.pause()` (`index.ts:162`) is executed but never observed — deleting it leaves all three tests green (playback would run past the end of the work; cf. the loop-never-finishes note at `index.ts:99`). Add `vi.spyOn(controls,"pause")` and assert it fires on 140 and does NOT fire on -1 (pinning the deliberate forward-pauses / backward-no-pause asymmetry). BT-v2: real, not broken, RR-only Tech Debt (Maintainable — pins a load-bearing side-effect). (pr-test-analyzer, 2026-06-23.)

9. **Add fractional and far-overflow cases.** `setBar` uses `toNum(b, false)` (integer=false), so fine-seek fractional bars (±0.0625, `index.ts:365/371`) survive — yet every test feeds whole integers. A "simplification" to `toNum(b, true)` would silently break fine-seek, uncaught. Add a fractional in-range case (e.g. `70.0625` stays) and a far-overflow (`5000`→0). BT-v2: real, not broken, RR-only Tech Debt (Maintainable). (pr-test-analyzer, 2026-06-23.)

10. **Harden isolation: per-test reset + extract `setBar` for fast unit tests.** Shared mutable state across the three `it` blocks with no `beforeEach`; the heavy full-app `beforeAll` import (~4.7s; SCSS, pwa-update, icons) gives a broad blast radius — an unrelated collaborator regression fails all three bar tests with a misleading signal. Higher-leverage fix: export `setBar` via `exportedForTesting` (see `refactor-index.ts.md` Tech Debt item 2) and unit-test the wrap arithmetic fast, keeping this as one thin e2e smoke. BT-v2: real, not broken, RR-only Tech Debt (Performance / Maintainable). (pr-test-analyzer, 2026-06-23.)

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

- Item [#61](https://github.com/wainwright1000/spem-tools/issues/61) — (closed — completed) `setBar()` accepts out-of-range bar values — component-level bounds checking gap.
- [#235](https://github.com/wainwmr/spem-player/issues/235) — (closed — completed) `parseURL` sets NaN state when URL bar or choir parameters are non-numeric — related to invalid input handling.
