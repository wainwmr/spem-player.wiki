# refactor-canvas.test.ts.md

- **Generated:** 2026-06-13 11:35 UTC
- **Updated:** 2026-06-20
- **Commit:** 92fc621
- **Scope:** packages/pwa/src/test/canvas.test.ts
- **Target file hash:** 2007428eb1554b09986084fff50416f3c00898e02235199b9d4fd17a390cb27d

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 11
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-19
- BT-v2 reclassified: 2026-06-17
- Ticketed tech debt (2026-06-19): items 10/11/12 bundled into [#676](https://github.com/wainwmr/spem-player/issues/676) (#484 Maintainable, Tests); item 7 into [#677](https://github.com/wainwmr/spem-player/issues/677) (#484 Performance).

## File-level summary

`packages/pwa/src/test/canvas.test.ts` contains Vitest unit tests for `packages/pwa/src/ts/MusicCanvas.ts`, the Canvas 2D overview custom element. It tests DOM lifecycle, `draw()` rendering, playback state, `seek()` navigation, mouse/touch event handling, and false-relation shimmer initialisation. The test file is 1,293 lines with 40 tests. Consumed via `npm test`, `npm run test:unit`, `npm run coverage`, and CI.

## Code character

Verbose but readable. Heavy use of `getBoundingClientRect` mocking duplicated across many tests. Mixes `const`, `let`, and `var` inconsistently. Test names are descriptive. Several tests assert broad bounds rather than precise behaviour. A small typo survives in one test name.

## Markers and attack vectors

No HACK/TODO/FIXME/XXX markers in the test file. The three mapped `MusicCanvas.ts` HACK markers recorded in the previous audit (dict/ranges data types, processLilypond return) have been resolved.

Attack vectors:

- Shared global `canvas` instance mutated across tests with no per-test reset.
- Residual `setTimeout` waits in disconnect/reconnect tests (removed in [#677](https://github.com/wainwmr/spem-player/issues/677)).
- Broad range assertions in `seek()` and padding tests that do not pin exact behaviour.
- Missing coverage for `setChoir`/`setPart`, `#preventVerticalScroll`, and the `play()` loop stop branch.

## Test coverage

Coverage from isolated run (`npx vitest run --coverage packages/pwa/src/test/canvas.test.ts`):

- `MusicCanvas.ts`: 96.61% statements, 82.35% branch, 92.5% functions, 97.62% lines.
- Uncovered: `setChoir`/`setPart` (lines 148-155), `#preventVerticalScroll` (lines 136-140), and the `play()` loop stop branch (line 314).

Branch coverage gaps (Must/Should/Skip):

- Must: `setChoir`/`setPart` direct render paths.
- Must: `#preventVerticalScroll` wheel-event guard.
- Should: `play()` animation loop stop branch (`playLoopId = 0` when `playing` becomes false).
- Skip: `getBoundingClientRect` null/undefined defensives (jsdom always returns a value).

## Call frequency

Test file is invoked by `npm test`, `npm run coverage`, and the CI pipeline. The `beforeAll` hook creates one shared `music-canvas` element; the former 500 ms `setTimeout` wait was removed in [#517](https://github.com/wainwmr/spem-player/issues/517). The disconnect/reconnect tests' residual 500 ms and 100 ms `setTimeout` waits were removed in [#677](https://github.com/wainwmr/spem-player/issues/677) (merged via PR #687), each cycle now yielding with a single `await Promise.resolve()`.

## Static analysis findings

None. File parses cleanly.

`grep_windows_antipatterns.py` reported W07 (case-sensitive Map membership) for `new Map()` assignments at lines 35-36. This is an overbroad signature: the Maps are in-memory data stores, not filesystem-name lookups. Recorded as a false positive.

## Defects

None identified.

## Tech Debt

1. canvas.test.ts:6 `var canvas` — uses `var` instead of `let`/`const` at module scope. (Style; RR-only — trivial.)
2. canvas.test.ts:20 `Check that the canvasent contains a canvas` — typo in test name (`canvasent`). (Clarity; RR-only — trivial.)
3. canvas.test.ts:31-38 `draw() early returns when dict/ranges are empty` — test name is misleading. The comment correctly notes it exercises the `!this.canvas` guard (element not in DOM), not the `ranges.size === 0` guard. Rename the test or add a dedicated test that exercises the empty-ranges branch with a canvas present. (Clarity; RR-only — small.)
4. canvas.test.ts:35-37 `dict.splice(0)` / `push(...savedDict)` pattern removed; the current code assigns fresh Maps to `freshCanvas.notesByQuant` / `freshCanvas.ranges`. The global `canvas` instance is still mutated directly in `seek()` tests (delete/restore `notesByQuant` entries). This relies on Vitest module isolation and can leak state between tests. *Verified 2026-06-17:* `beforeEach`/`afterEach` now snapshot and restore `ranges`, which mitigates but does not remove the shared-instance risk. (Test hygiene; RR-only — the snapshot already guards the worst case.)
5. canvas.test.ts:217-235 `seek()` forward/backward tests — weak assertions (`>= 0`, `<= barCount`) do not verify the seek actually finds a section change. Assert the exact expected bar where the data is known. (Test precision; RR-only — small.)
6. canvas.test.ts:473-609 `getMousePos` / `getTouchPos` padding tests — broad range assertions for `part`, `choir`, and `bar`. Pin exact expected values for the fixture dimensions. (Test precision; RR-only — small.)
7. canvas.test.ts:1101-1195 residual timer waits in disconnect/reconnect tests. **Resolved / Fixed in [#677](https://github.com/wainwmr/spem-player/issues/677) (merged via PR #687, 2026-06-20):** the six waits (three 500 ms first-connect, three 100 ms reconnect) were removed, each disconnect/reconnect cycle now yielding with a single `await Promise.resolve()`. (Suite speed; #484 Performance.)
8. Extract duplicated `getBoundingClientRect` mock into a test helper. It is repeated across click, mousemove, touch, and padding tests. (DRY; RR-only — small.)
9. Inconsistent assertion style (`toBeNull()` vs `not.toBe(null)`) at lines 21-22. Standardise on `toBeNull()`. (Style; RR-only — trivial.)
10. Missing test: `setChoir` and `setPart` trigger `draw()` (MusicCanvas.ts lines 148-155). (Coverage gap; **ticketed (bundled) [#676](https://github.com/wainwmr/spem-player/issues/676)** — #484 Maintainable, Tests. Confirmed uncovered by live coverage 2026-06-19: lines 148-155.)
11. Missing test: `#preventVerticalScroll` calls `preventDefault()` on wheel events with non-zero `deltaY` (MusicCanvas.ts lines 136-140). (Coverage gap; **ticketed (bundled) [#676](https://github.com/wainwmr/spem-player/issues/676)** — #484 Maintainable, Tests. Confirmed uncovered by live coverage 2026-06-19: lines 136-140.)
12. Missing test: the `play()` loop sets `playLoopId = 0` when `playing` becomes false during the rAF callback (MusicCanvas.ts line 344; was line 314 in the prior audit — drifted after #631). (Coverage gap; **ticketed (bundled) [#676](https://github.com/wainwmr/spem-player/issues/676)** — #484 Maintainable, Tests. Confirmed uncovered by live coverage 2026-06-19: line 344.)

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#598](https://github.com/wainwmr/spem-player/issues/598) — (In Progress) `MusicCanvas.seek()` skips section boundaries at fractional bar positions
- [#570](https://github.com/wainwmr/spem-player/issues/570) — (closed — not_planned) Canvas tap triggers duplicate state updates from touchstart + touchend
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) `disconnectedCallback` leaves canvas listeners and breaks reconnect
- [#204](https://github.com/wainwmr/spem-player/issues/204) — (closed — completed) Canvas click and touch return wrong bar on narrow viewports
- [#245](https://github.com/wainwmr/spem-player/issues/245) — (closed — completed) Duplicate animation loops waste CPU and shimmer fails to restart on reconnect
- [#326](https://github.com/wainwmr/spem-player/issues/326) — (closed — completed) touchmove commits canvas state during drag
- [#388](https://github.com/wainwmr/spem-player/issues/388) — (closed — completed) getTouchPos reads empty targetTouches and throws
- [#400](https://github.com/wainwmr/spem-player/issues/400) — (closed) touchstart/touchmove fixture coordination
- [#517](https://github.com/wainwmr/spem-player/issues/517) — (closed — completed) remove dead setTimeout and console.log from canvas.test.ts
- [#554](https://github.com/wainwmr/spem-player/issues/554) — (closed — completed) remove wall-clock draw throttle that dropped frames on 120Hz displays
- Item [#416](https://github.com/wainwright1000/spem-tools/issues/416) — (closed — completed) zero-added-LOC refactor sweep
