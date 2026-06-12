# refactor-canvas.test.ts.md

- **Generated:** 2026-05-18 17:08 UTC
- **Updated:** 2026-06-12
- **Commit:** 37ed5c3
- **Scope:** src/test/canvas.test.ts
- **Target file hash:** b15fba0289aa66cd59d70f1d670e7df3e0e4890cb5260088b9d9565e81993928

## Summary

- Refactor items: 9
- Investigation items: 0
- Bugs filed: 0
- Audited: 2026-06-09

## File-level summary

`src/test/canvas.test.ts` contains Vitest unit tests for `src/ts/MusicCanvas.ts`, the Canvas 2D overview custom element. It tests DOM lifecycle, `draw()` rendering, playback state, `seek()` navigation, mouse/touch event handling, and false-relation shimmer initialisation. The test file is 669 lines with 24 tests. Consumed via `npm test`, `npm run coverage`, and CI.

## Code character

Verbose but readable. Heavy use of `getBoundingClientRect` mocking duplicated across 6 tests. Mixes `const`, `let`, and `var` inconsistently. Test names are descriptive. Several tests only assert broad bounds rather than precise behaviour.

## Markers and attack vectors

No markers in the test file. The source file `MusicCanvas.ts` contains three mapped markers:

- `MusicCanvas.ts:32` — `dict: Dictionary[][] = []; // HACK: bad name and data type`
- `MusicCanvas.ts:33` — `ranges: Range[][][] = []; // HACK: bad data type`
- `MusicCanvas.ts:171` — `// HACK: can't these just be returned from processLilypond()?`

Attack vectors:

- Global state mutation (`dict`, `ranges`) in test teardown/setup.
- Missing coverage for `disconnectedCallback`, `play()`, `#shouldDraw`, and `#init` early return.
- No narrow-viewport click/touch tests despite known bug #204.

## Test coverage

Added 2026-05-28: `touchstart commits position (#326)` (pins the inverse contract for [#326](https://github.com/wainwmr/spem-player/issues/326)) and renamed `touchmove does not commit position (#326)` (was `does not mutate canvas internal state`). Both tests use coord (1200, 300) with seed sentinel comments explaining why `voicePart="all"` is the load-bearing falsifier.

Coverage from isolated run (`npx vitest run --coverage src/test/canvas.test.ts`):

- `MusicCanvas.ts`: 92.37% statements, 73.91% branch, 82.92% functions, 94.4% lines.
- Uncovered: `#init` early return (lines 140-141), `play()` animation loop (lines 246-255).

Branch coverage gaps (Must/Should/Skip):

- Must: `disconnectedCallback` listener cleanup and reconnect behaviour (ticket #203).
- Must: `#shouldDraw` 10ms throttle branch.
- Should: `play()` animation loop start/stop.
- Should: `#init` early return when canvas already exists.
- Should: Narrow viewport click/touch clamping (ticket #204).
- Skip: `getBoundingClientRect` null/undefined defensives (jsdom always returns a value).

## Call frequency

Test file is invoked by `npm test`, `npm run coverage`, and CI pipeline. The `beforeAll` hook calls `processLilypond` (a parser-heavy initialisation); the former 500ms `setTimeout` wait was removed in [#517](https://github.com/wainwmr/spem-player/issues/517), so the hook no longer blocks and the file is correspondingly faster. Event listener tests dispatch `click`, `mousemove`, `touchstart`, `touchmove`, and `touchend` events via jsdom.

## Static analysis findings

None. File parses cleanly.

## Refactor items

1. canvas.test.ts:14 `var canvas` — uses `var` instead of `let`.
2. canvas.test.ts:12 `await new Promise((r) => setTimeout(r, 500))` — arbitrary 500ms delay in `beforeAll`. Probe (2026-06-09) proved all 24 tests pass with 0ms delay; the wait is dead weight. **Fixed in [#517](https://github.com/wainwmr/spem-player/issues/517)** — the wait is removed. The replacement carries an invariant comment (Vera 517-01): the `innerHTML` upgrade is synchronous (`[CEReactions]`) and `#init` has no awaits, so no microtask wait is needed; a genuinely async `#init` would break this and require restoring a deterministic wait.
3. canvas.test.ts:40-47 `dict.splice(0)` / `push(...savedDict)` — mutates global `dict`/`ranges` directly; relies on Vitest module isolation. Use a sandboxed element or mock instead.
4. canvas.test.ts:122-128 `seek()` forward test — weak assertions (`>= 0`, `<= barCount`) do not verify the seek actually finds a section change. Assert the exact expected bar.
5. canvas.test.ts:28 vs :30 — inconsistent assertion style (`toBeNull()` vs `not.toBe(null)`).
6. Extract duplicated `getBoundingClientRect` mock (used 10 times) into a test helper.

7. canvas.test.ts:21 `console.log(canvas?.innerHTML)` — leftover debug output in test. **Fixed in [#517](https://github.com/wainwmr/spem-player/issues/517)** — removed.

8. canvas.test.ts:31-37 `draw() early returns when dict/ranges are empty` — test name is misleading. The comment correctly notes it exercises the `!this.canvas` guard (element not in DOM), not the `ranges.length === 0` guard. Rename the test or add a dedicated test that exercises the `ranges.length === 0` branch with a canvas present.

9. canvas.test.ts:986, 1006 (and 995, 1049) — residual timer waits in the disconnect/reconnect tests (Vera gate finding 517-03, cycle 1). The first-connect 500ms waits at 986 and 1006 are dead by the same synchronous-`#init` argument as item 2 (`appendChild` is a `[CEReactions]` operation; `#init` has no awaits). The 100ms post-reconnect waits at 995 and 1049 are **not** dead in kind: on reconnect `#init` takes its early-return branch, so `#startShimmerLoop` runs in `connectedCallback`'s post-await microtask continuation and the `shimmerLoopId` assertions need at least one yield — reducible to `await Promise.resolve()`, not removable. Net saving ~1.1s per run; a naive remove-all-timers sweep would break the reconnect tests. Zero-added-LOC candidate — see Item [#416](https://github.com/wainwright1000/spem-tools/issues/416).

## Investigation items

1. `getTouchPos` returns `part: "all"` while `getMousePos` returns numeric part. A singer selecting a specific part and then touching the canvas would have their selection reset to "all". This may be intentional (touch is coarser) or a bug.

   **Resolved 2026-05-29:** Bug — `#getTouchPos` hardcodes `part: "all"` preventing individual part selection on mobile. Already tracked as board ticket [#327](https://github.com/wainwmr/spem-player/issues/327); fix exists on branch `andrew/327-touch-part-selection`. Tracked as Item [#193](https://github.com/wainwright1000/spem-tools/issues/193).

2. **Cross-PR fixture coordination between #388, #400, #327.**
   PR #388 changed `#getTouchPos` to read `changedTouches[0]`, but PR #400's tests and the #327 branch only set `targetTouches` in synthetic TouchEvent fixtures. After #388 merged, those tests would crash reading `changedTouches[0]` on an empty list.
   **Resolved 2026-05-30:** False positive. The coordination was handled during merge:
   - Commit `4410de1` on main added `changedTouches` fixtures to #400's tests before #400 merged.
   - PR #388 merged with the `changedTouches[0]` production change.
   - The #327 branch will naturally pick up the fixture pattern during rebase; missing fixtures will surface as test failures. No invisible defect lurks. Item [#289](https://github.com/wainwright1000/spem-tools/issues/289).

## Already tracked

- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) `disconnectedCallback` leaves canvas listeners and breaks reconnect — missing test coverage.
- [#204](https://github.com/wainwmr/spem-player/issues/204) — (closed — completed) Canvas click and touch return wrong bar on narrow viewports — missing narrow-viewport test.
- [#245](https://github.com/wainwmr/spem-player/issues/245) — (closed — completed) Duplicate animation loops waste CPU and shimmer fails to restart on reconnect — missing `play()` and shimmer-restart tests.
- Item [#51](https://github.com/wainwright1000/spem-tools/issues/51) — (closed — completed) touchmove bound to handleCanvasClick — rapid state updates during drag.
- Item [#193](https://github.com/wainwright1000/spem-tools/issues/193) — (closed — completed) getTouchPos returns part: "all" while getMousePos returns numeric part — selection reset on touch.
- Item [#289](https://github.com/wainwright1000/spem-tools/issues/289) — (closed — completed) Cross-PR fixture coordination between #388, #400, #327 — resolved during #400 merge and #388 cycle 2
