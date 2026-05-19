- **Generated:** 2026-05-18 03:25 UTC
- **Updated:** 2026-05-18 03:25 UTC
- **Commit:** c0b846e
- **Scope:** src/ts/MusicCanvas.ts
- **Target file hash:** a0d13b54e3cc03f83ecf34d5e4fad689fae043a7664380481e28ad888f131366

## File-level summary

`src/ts/MusicCanvas.ts` is a custom element (`music-canvas`) that renders a Canvas 2D overview of all 8 choirs by 5 voice parts across 140 bars. It displays singing ranges as coloured rectangles, animates pulses during playback, and handles mouse, touch, and wheel input. It consumes `dict`, `ranges`, `barCount`, and `frLocations` produced by `lily.ts`.

Consumption path: instantiated by `index.ts`, rendered in the DOM between `music-score` and `music-controls`.

## Code character

- Complex Canvas 2D rendering with animation loops
- Mutable global state imported from `lily.ts`
- Event listeners registered with `.bind(this)`, making them unremovable
- `disconnectedCallback` incomplete — only removes wheel listener
- `play()` starts a new `requestAnimationFrame` loop without duplicate protection

## Markers and attack vectors

- **HACK** (line 32): `dict: Dictionary[][] = []; // HACK: bad name and data type`
- **HACK** (line 33): `ranges: Range[][][] = []; // HACK: bad data type`
- **HACK** (line 171): `// HACK: can't these just be returned from processLilypond()?`

Attack vectors:

- Listener leak on reconnect (`#init()` early return + `.bind(this)` listeners)
- Duplicate animation loops when `play()` is called multiple times
- `seek()` may throw if `dict` has gaps (ticket #244)

## Test coverage

When run in isolation:

- `MusicCanvas.ts`: 92.37% statements, 73.91% branch, 82.92% funcs, 94.4% lines
- Uncovered lines: 123-124, 136, 141, 246-255

Must test:

- `disconnectedCallback` removes all listeners (currently untested)
- `play()` duplicate loop guard (currently untested)
- `seek()` with empty `dict` entries (ticket #244)

Should test:

- `#init()` reconnect behaviour (lines 140-141)
- Touch event handling on narrow viewports (ticket #204)

Skip:

- `draw()` pixel-perfect output (too brittle)

## Call frequency

`connectedCallback()` triggers `#init()` once per element attachment. `draw()` is called on every attribute change (choir, part, bar) and during playback animation. `seek()` is called on keyboard navigation (ArrowLeft/ArrowRight with Ctrl/Cmd). `processLilypond()` is called inside `#init()`.

Import sites:

- `index.ts`: queries `music-canvas`, attaches event listeners, calls `setChoir`/`setPart`/`setBar`
- `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`: import `processLilypond` to populate globals

## Static analysis findings

1. `disconnectedCallback()` (line 97-101) only removes the `wheel` listener. The `click`, `mousemove`, `touchstart`, `touchmove`, and `touchend` listeners added in `#init()` with `.bind(this)` are never removed. This is ticket #203.
2. `play()` (line 245-257) starts a new `requestAnimationFrame` loop every time it is called, with no guard against duplicates. `MusicControls.ts` has `#isLooping` for this purpose; `MusicCanvas.ts` does not. This is ticket #245.
3. Multiple `draw()` tests in `canvas.test.ts` lack assertions — they only verify no exception is thrown (lines 37, 44, 53, 61, 107).
4. `var canvas` at line 14 in `canvas.test.ts` should be `let`.
5. `console.log(canvas?.innerHTML)` at line 29 in `canvas.test.ts` produces noisy output.
6. `self` variable in `play()` (line 246) is unnecessary — an arrow function would avoid the closure.
7. Inconsistent `window.requestAnimationFrame` prefix: `play()` uses `window.requestAnimationFrame` but `disconnectedCallback` uses `cancelAnimationFrame(this.shimmerLoopId)` without the `window` prefix.

## Refactor items

1. Add duplicate-loop guard to `play()` (mirror `MusicControls.ts` `#isLooping` pattern)
2. Store bound listener references so `disconnectedCallback` can remove them (or use arrow function properties like `#preventVerticalScroll`)
3. Remove `console.log` from `canvas.test.ts`
4. Replace `var canvas` with `let canvas` in `canvas.test.ts`
5. Replace `self` closure in `play()` with an arrow function

## Investigation items

1. Is the `#init()` early return (`if (this.canvas != null) return;`) the root cause of Workbench #128 async reconnect race? If the element is reconnected after disconnection, the old canvas and stale listeners may still be present.
2. Why does `MusicControls.ts` have `#isLooping` guard but `MusicCanvas.ts` `play()` does not? Is this an oversight or intentional?

## Already tracked

- Ticket #203: disconnectedCallback leaves canvas listeners and breaks reconnect (Todo)
- Ticket #204: Canvas click and touch return wrong bar on narrow viewports (Todo)
- Ticket #244: seek() throws TypeError when advancing through bars with no notes (Todo)
- Ticket #245: Duplicate animation loops waste CPU and shimmer fails to restart on reconnect (Todo)
- Ticket #190: Dead code in MusicCanvasWatcher.ts handleCanvasHover (Todo)
- Workbench #51: touchmove bound to handleCanvasClick (Spem, Todo)
- Workbench #128: Async reconnect race during #init() may leave listeners on a detached canvas (Spem, Todo)
- Workbench #129: scoreClicked() silently excludes clicks in the intro-bar region (Spem, Todo)
