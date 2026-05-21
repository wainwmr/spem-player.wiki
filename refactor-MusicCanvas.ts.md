- **Generated:** 2026-05-18 03:25 UTC
- **Updated:** 2026-05-21 19:25 UTC
- **Commit:** 5966c8f
- **Scope:** src/ts/MusicCanvas.ts
- **Target file hash:** 0b899e80dea6de3bbac49a0826b7717f89da581c

## Summary

- Refactor items: 8
- Investigation items: 4
- Bugs filed: 0
- Audited: 2026-05-21

## File-level summary

`src/ts/MusicCanvas.ts` is a custom element (`music-canvas`) that renders a
Canvas 2D overview of all 8 choirs by 5 voice parts across 140 bars. It displays
singing ranges as coloured rectangles, animates pulses during playback, and
handles mouse, touch, and wheel input. It consumes `dict`, `ranges`, `barCount`,
and `frLocations` produced by `lily.ts`.

Consumption path: instantiated by `index.ts`, rendered in the DOM between
`music-score` and `music-controls`.

## Code character

- Complex Canvas 2D rendering with animation loops
- Mutable global state imported from `lily.ts`
- Event listeners registered with `.bind(this)`, making them unremovable
- `disconnectedCallback` incomplete — only removes wheel listener
- `play()` starts a new `requestAnimationFrame` loop without duplicate protection
- `#moveToPosition()` bypasses setters, skipping validation and event dispatch

## Markers and attack vectors

- **HACK** (line 32): `dict: Dictionary[][] = []; // HACK: bad name and data type`
- **HACK** (line 33): `ranges: Range[][][] = []; // HACK: bad data type`
- **HACK** (line 171): `// HACK: can't these just be returned from processLilypond()?`

Attack vectors:

- Listener leak on reconnect (`#init()` early return + `.bind(this)` listeners)
- Duplicate animation loops when `play()` is called multiple times
- `seek()` throws if `dict` has gaps (ticket #244) — fixed in 5966c8f
  `probe-seek-undefined.ts`
- `#moveToPosition()` bypasses setters, allowing unvalidated state changes
- Hardcoded `140` bars in `getMousePos()` and `getTouchPos()` instead of
  `barCount`

## Test coverage

When run in isolation:

- `MusicCanvas.ts`: 92.37% statements, 73.91% branch, 82.92% funcs, 94.4% lines
- Uncovered lines: 123-124, 136, 141, 246-255

Must test:

- `disconnectedCallback` removes all listeners (currently untested)
- `play()` duplicate loop guard (currently untested)
- `seek()` with empty `dict` entries (ticket #244)
- `#moveToPosition()` bypassing setters (currently untested)

Should test:

- `#init()` reconnect behaviour (lines 140-141)
- Touch event handling on narrow viewports (ticket #204)
- `getMousePos()` / `getTouchPos()` bar accuracy against `barCount`

Skip:

- `draw()` pixel-perfect output (too brittle)

## Call frequency

`connectedCallback()` triggers `#init()` once per element attachment. `draw()`
is called on every attribute change (choir, part, bar) and during playback
animation. `seek()` is called on keyboard navigation (ArrowLeft/ArrowRight with
Ctrl/Cmd). `processLilypond()` is called inside `#init()`.

Import sites:

- `index.ts`: queries `music-canvas`, attaches event listeners, calls
  `setChoir`/`setPart`/`setBar`
- `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`: import
  `processLilypond` to populate globals

## Static analysis findings

1. `disconnectedCallback()` (lines 97-101) only removes the `wheel` listener.
   The `click`, `mousemove`, `touchstart`, `touchmove`, and `touchend`
   listeners added in `#init()` with `.bind(this)` are never removed. This is
   ticket #203.

2. `play()` (lines 245-257) starts a new `requestAnimationFrame` loop every
   time it is called, with no guard against duplicates.
   `MusicControls.ts` has `#isLooping` for this purpose; `MusicCanvas.ts` does
   not. This is ticket #245.

3. `seek()` (lines 228-243) does not guard against `dict[intbar]` being
   `undefined`. When advancing through bars where a choir has no notes, the
   loop body calls `this.dict[intbar].filter(...)` on an undefined entry,
   throwing a TypeError. Confirmed by probe `probe-seek-undefined.ts`. This is
   ticket #244.

4. `#moveToPosition()` (lines 582-586) assigns state directly (`this.choir =
   pos.choir`, etc.) instead of calling the typed setters. This bypasses
   validation (`toNum` clamping) and skips the `music-controls-changed` event
   that setters fire. The canvas click and touch handlers call
   `#moveToPosition()` before firing their own events, creating a state-update
   path that is inconsistent with keyboard and control-based updates.

5. `#getMousePos()` (lines 562-580) and `#getTouchPos()` (lines 598-619)
   hardcode `140` for bar count calculations instead of using the `barCount`
   constant from `lily.ts`. If the piece ever has a different number of bars,
   mouse and touch coordinates will map to incorrect bar indices.

6. Multiple `draw()` tests in `canvas.test.ts` lack assertions — they only
   verify no exception is thrown (lines 37, 44, 53, 61, 107).

7. `var canvas` at line 14 in `canvas.test.ts` should be `let`.

8. `console.log(canvas?.innerHTML)` at line 29 in `canvas.test.ts` produces
   noisy output.

9. `self` variable in `play()` (line 246) is unnecessary — an arrow function
   would avoid the closure.

10. Inconsistent `window.requestAnimationFrame` prefix: `play()` uses
    `window.requestAnimationFrame` but `disconnectedCallback` uses
    `cancelAnimationFrame(this.shimmerLoopId)` without the `window` prefix.

## Refactor items

1. Add duplicate-loop guard to `play()` (mirror `MusicControls.ts` `#isLooping`
   pattern)

2. Store bound listener references so `disconnectedCallback` can remove them
   (or use arrow function properties like `#preventVerticalScroll`)

3. Remove `console.log` from `canvas.test.ts`

4. Replace `var canvas` with `let canvas` in `canvas.test.ts`

5. Replace `self` closure in `play()` with an arrow function

6. `#moveToPosition()` should call typed setters instead of direct assignment
   to ensure validation and consistent event dispatch

7. `#getMousePos()` and `#getTouchPos()` should use `barCount` instead of the
   hardcoded literal `140`

8. `config.choirs[0]` appears 7 times in this file; evaluate whether all should
   use `config.choirs[this.recording]` instead

## Investigation items

1. Is the `#init()` early return (`if (this.canvas != null) return;`) the root
   cause of Item #128 async reconnect race? If the element is reconnected
   after disconnection, the old canvas and stale listeners may still be
   present.

2. Why does `MusicControls.ts` have `#isLooping` guard but `MusicCanvas.ts`
   `play()` does not? Is this an oversight or intentional?

3. Does `#moveToPosition()` cause observable state desync? Direct assignment
   skips `toNum` clamping and event dispatch, but the values from
   `#getMousePos()` / `#getTouchPos()` are already clamped to the drawable
   area.

4. `seek()` uses `dict` (sparse, integer-bar only) instead of `ranges` for
   finding section boundaries. The `ranges` array is the correct data source
   for this operation, per Architecture-Canvas.

## Already tracked

- **[#203](https://github.com/wainwmr/spem-player/issues/203)** —
  disconnectedCallback leaves canvas listeners and breaks reconnect *(Todo)*
- **[#204](https://github.com/wainwmr/spem-player/issues/204)** — Canvas click
  and touch return wrong bar on narrow viewports *(Todo)*
- **[#244](https://github.com/wainwmr/spem-player/issues/244)** — seek() throws
  TypeError when advancing through bars with no notes *(Todo)*
- **[#245](https://github.com/wainwmr/spem-player/issues/245)** — Duplicate
  animation loops waste CPU and shimmer fails to restart on reconnect *(Todo)*
- **[#317](https://github.com/wainwmr/spem-player/issues/317)** — Touch drag on
  canvas triggers rapid state updates *(Todo)*
- Item [#154](https://github.com/wainwright1000/spem-tools/issues/154) — (Todo) MusicCanvas.ts play() lacks isLooping guard — duplicate rAF loops possible
- Item [#155](https://github.com/wainwright1000/spem-tools/issues/155) — (Todo) Does moveToPosition() in MusicCanvas.ts cause observable state desync?
- **[#190](https://github.com/wainwmr/spem-player/issues/190)** — Dead code in
  MusicCanvasWatcher.ts handleCanvasHover *(Todo)*
- Item [#51](https://github.com/wainwright1000/spem-tools/issues/51) — (closed — completed) touchmove bound to handleCanvasClick — fixed in PR #319
- Item [#128](https://github.com/wainwright1000/spem-tools/issues/128) — (Todo) Async reconnect race during #init() may leave listeners on a
  detached canvas
- Item [#142](https://github.com/wainwright1000/spem-tools/issues/142) — (Todo) Does MusicCanvas.ts fire invalid position values in
  music-canvas-hover events?
