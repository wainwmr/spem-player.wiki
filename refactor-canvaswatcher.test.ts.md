# Refactor Report — canvaswatcher.test.ts / MusicCanvasWatcher.ts

- **Generated:** 2026-05-24 13:58 UTC
- **Updated:** 2026-05-24 13:58 UTC
- **Commit:** 47780d7
- **Scope:** src/test/canvaswatcher.test.ts, src/ts/MusicCanvasWatcher.ts
- **Target file hash:** 88f2e4bc913c8d4f6e4e93f06f9c8cbfe391a3a8e5c9e87d2f641288db79f4ae

## Summary

- Refactor items: 6
- Investigation items: 2
- Bugs filed: 0
- Audited: 2026-05-24

## File-level summary

`MusicCanvasWatcher.ts` (54 lines) is a custom element that displays hover state (choir, part, bar) in a footer status line. It listens for `music-canvas-hover` events dispatched by `music-canvas` elements and updates three internal `<span>` elements. It auto-hides after 1500 ms via `setTimeout`.

`canvaswatcher.test.ts` (127 lines) is the Vitest unit test file for `MusicCanvasWatcher`. It tests connection, hover display, hide-after-timeout, and timeout-clearing behaviour. It runs in jsdom.

Consumption path: `index.ts` imports and defines the element. The test file imports it directly for unit testing.

## Code character

Small, focused module. The source file is straightforward but has two recurring patterns seen elsewhere in the codebase:

1. `.bind(this)` event listeners with no removal mechanism (no `disconnectedCallback`).
2. `const self = this` with inline `function` instead of arrow functions.

Emotional indicators: clean structure, minimal logic, but missing lifecycle completeness.

## Markers and attack vectors

No explicit TODO, FIXME, HACK, or XXX markers in either file.

Attack vectors identified:

1. Listener accumulation on reconnect (no `disconnectedCallback`).
2. Stale part text when transitioning from specific part to `"all"` hover.
3. Invalid position values (out-of-bounds `pos.part`, negative `pos.bar`, `NaN`) passed from `MusicCanvas.ts` could display garbage.
4. Slow tests due to real `setTimeout` waits (1500 ms per test).

## Test coverage

The file now runs in ~1.5s rather than ~7s following PR #375 (ticket [#375](https://github.com/wainwmr/spem-player/issues/375)), which removed an unnecessary `MusicCanvas.define()` call. Test files dispatching synthetic `CustomEvent`s do not need the canvas custom element upgraded — the test names existed for the listeners to bind to and the synthetic dispatch never reaches a rendered canvas.

Coverage not instrumented for this file in isolation. From static analysis:

- `connectedCallback` span creation: tested.
- `handleCanvasHover` with valid position: tested.
- `handleCanvasHover` with `part = "all"` on fresh DOM: tested.
- Timeout clear on re-hover: tested.
- No timeout clear on first hover: tested.
- Hide after timeout: tested (fake timers).
- Hide non-repetition: tested (fake timers).

Untested branches (Should):

- `handleCanvasHover` with `part = "all"` after a specific part was previously set (would catch #190).
- `disconnectedCallback` listener removal (no such method exists).
- Multiple `music-canvas` elements in the DOM.
- Reconnect after disconnect.
- Null guard paths (`if (!this.choiroutput || !this.partoutput || !this.baroutput) return`).

## Call frequency

`handleCanvasHover` is an event listener that fires on every `music-canvas-hover` event dispatched by `music-canvas` mousemove handlers. It is a hot path during user interaction — every hover over the canvas updates the DOM three times (choir, part, bar) plus schedules a `setTimeout`. The element is imported by `index.ts` and defined once at application startup.

## Static analysis findings

None identified beyond the items listed in Refactor and Investigation.

## Refactor items

1. `MusicCanvasWatcher.ts:31` — `.bind(this)` listener without removal; no `disconnectedCallback`. Same systematic gap as `MusicControls.ts` (no `disconnectedCallback`) and `MusicCanvas.ts` (incomplete `disconnectedCallback`). See ticket #203 for the canvas variant.

2. `MusicCanvasWatcher.ts:49` — `const self = this` can be replaced with an arrow function: `setTimeout(() => this.classList.add("hide"), 1500)`.

3. `MusicCanvasWatcher.ts:43` — loose equality `!=` instead of `!==` when checking `pos.part !== "all"`.

4. `canvaswatcher.test.ts` — missing test for part-to-all transition after a specific part has been hovered. The existing test only checks `"all"` on a fresh DOM, so it does not catch #190.

5. `canvaswatcher.test.ts` — missing tests for disconnect/reconnect listener accumulation and for multiple `music-canvas` elements.

6. ~~`canvaswatcher.test.ts` — three tests wait for real 1500 ms `setTimeout` because they do not call `vi.useFakeTimers()`. This makes the suite slow (13 s for 7 tests).~~ **Incorrect.** The two timeout tests have always used `vi.useFakeTimers()` correctly. The suite slowdown was caused by `MusicCanvas.define()` in `beforeAll`, not by real setTimeout waits.

## Investigation items

1. Does `MusicCanvas.ts` ever fire `music-canvas-hover` with out-of-bounds `pos.part` or negative `pos.bar`? If so, `MusicCanvasWatcher.ts` displays `"Bar NaN"` or `"undefined"`. — Item #142.
   **Resolved 2026-05-28:** Refactor — `#getMousePos` lacks clamps on `part` and `bar`. `part` can become `NaN` (division by zero) or negative (negative denominator); `bar` can exceed 139 or become `Infinity`/`NaN` if `rect.width` approaches zero. Normal canvas dimensions prevent these values. Add defensive clamping to match the existing `choir` guard.

2. Why do fake-timer tests (`adds hide class after timeout expires`, `does not repeatedly hide after timeout fires once`) still take 1-2 s despite `vi.useFakeTimers()`? Expected near-instant execution. — Item #143.
   **Resolved 2026-05-28:** False positive — the fake-timer tests have always executed near-instantly (~68-87ms at 64d514b, ~2-4ms today). The claim that tests waited for real 1500ms setTimeouts is factually incorrect. The ~7s suite slowdown was caused by `MusicCanvas.define()` in `beforeAll`, fixed in PR #375.

## Already tracked

- [#190](https://github.com/wainwmr/spem-player/issues/190) — (closed — not_planned) Dead code in MusicCanvasWatcher.ts handleCanvasHover (stale part text on "all" hover) — unreachable branch in production; `music-canvas-hover` never carries `part = "all"`.
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) disconnectedCallback leaves canvas listeners and breaks reconnect — covers `MusicCanvas.ts` only, not `MusicCanvasWatcher.ts`.
