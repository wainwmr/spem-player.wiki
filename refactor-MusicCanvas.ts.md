- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-18 00:47:30 local
- **Commit:** 2f7683e
- **Target file hash:** dc4c194cd281f716d021f2d2a6857f9293ffb2d8105213bbc14f5f0362b66604

## File-level summary

`src/ts/MusicCanvas.ts` (446 lines). Custom element extending `MusicElement` that renders a Canvas 2D overview of all 8 choirs by 5 parts across 140 bars.

Cross-cutting architecture for Canvas rendering, coordinate systems, colour model, and input handling has moved to [Architecture-Canvas](Architecture-Canvas). Per-file specifics remain below.

## Code character

Error-prone areas: Canvas coordinate math (padding, scaling, hardcoded dimensions), DOM lifecycle (listener management, reconnect), and async initialisation (`processLilypond()` globals). The file has a high density of HACK markers (5 mapped, 0 unmapped), commented-out dead code (old canvas sizing, setTimeout frame loops, FPS display), and hardcoded magic numbers (`140`, `4000`, `1000`). The `seek()` boundary fix and `#isLightMode()` simplification in the latest commit show recent defensive work, but the DOM lifecycle and coordinate transformation remain brittle.

## Markers and attack vectors

All markers in this file are mapped to tickets:

- HACK "bad name and data type" — mapped to [#105](https://github.com/wainwmr/spem-player/issues/105)
- HACK "bad data type" — mapped to [#106](https://github.com/wainwmr/spem-player/issues/106)
- HACK "can't these just be returned from processLilypond()?" — mapped to [#107](https://github.com/wainwmr/spem-player/issues/107)
- HACK "throttle" — mapped to [#108](https://github.com/wainwmr/spem-player/issues/108)
- BUG "what happens if you click in the canvas padding?" — mapped to [#109](https://github.com/wainwmr/spem-player/issues/109) (closed)
- TODO "combine canvasClicked and Hovered?" — mapped to [#110](https://github.com/wainwmr/spem-player/issues/110)

Unmapped markers: none.

Placeholder attack vectors:

- Hardcoded `140` for bar count (lines 134, 295, 383, 423). Test: change `barCount` and verify canvas still divides correctly.
- Hardcoded canvas dimensions `4000x1000` (lines 127-128). Test: resize viewport and verify no coordinate drift.

## Test coverage

- File: `src/test/canvas.test.ts` (17 tests, all passing)
- Statements: 88.7% (191/220)
- Branches: 73.1% (49/70)
- Functions: 75% (21/28)
- Lines: 90.9% (—)
- Uncovered lines: 72 (`#init` early return), 176-185 (`play` and inner `loop`), 194 (empty dict/ranges guard in `draw`)

Untested functions/paths: `play()`, `disconnectedCallback()`, `#calculateCanvasSize()`, `#showLoadingOnCanvas()`, `#easeOutCubic()`, `#isLightMode()`, `#moveToPosition()`, and the full set of `setChoir`/`setPart`/`setBar`/`setPlaying` wrappers.

Coverage gaps categorised:

- **Must test:** `play()` rAF deduplication (silent resource leak), `disconnectedCallback()` listener removal (silent leak).
- **Should test:** `#getMousePos()` and `#getTouchPos()` coordinate transformation on narrow viewports.
- **Skip:** `#showLoadingOnCanvas()` (transient UI), `#easeOutCubic()` (pure math, visually verified).

## Bugs found

### [#203](https://github.com/wainwmr/spem-player/issues/203) — `disconnectedCallback()` leaves canvas listeners and breaks reconnect

`disconnectedCallback()` removes only the `wheel` listener. Five canvas listeners (`click`, `mousemove`, `touchstart`) remain attached because `.bind(this)` loses their references. On reconnect, `#init()` early-returns and the `wheel` listener is never re-added.

### [#204](https://github.com/wainwmr/spem-player/issues/204) — Canvas click and touch return wrong bar on narrow viewports

`#getMousePos()` and `#getTouchPos()` use incorrect coordinate transformation formulas that do not properly account for canvas padding relative to CSS viewport width. On a 200px viewport, clicking the left edge returns bar 3 instead of 0.

### [#244](https://github.com/wainwmr/spem-player/issues/244) — `seek()` throws TypeError when advancing through bars with no notes

`seek()` at line 242 accesses `this.dict[intbar]` without a null guard (`?? []`). Line 233 has the correct guard, but line 242 does not. Triggered when Ctrl+ArrowRight or Ctrl+ArrowLeft hits a bar where the selected choir has no notes.

### [#245](https://github.com/wainwmr/spem-player/issues/245) — Duplicate animation loops waste CPU and shimmer fails to restart on reconnect

Two related rAF lifecycle issues. `play()` at line 248 starts a new `requestAnimationFrame` loop without checking if one is already running, causing `draw()` to run multiple times per frame. Separately, `disconnectedCallback()` cancels the shimmer loop but `#init()` returns early on reconnect, so the shimmer never restarts. Shares root cause with #203 (`#init()` early-return).

### [#202](https://github.com/wainwmr/spem-player/issues/202) — `play()` spawns duplicate animation loops

Closed as duplicate of [#98](https://github.com/wainwmr/spem-player/issues/98). Same root cause (no stored rAF handle). Probe test and reproduction steps posted on #98.

## Call frequency

- Instantiated once per page load (`<music-canvas>` in `index.html`).
- `draw()` is called on every `requestAnimationFrame` during playback, plus on every state change (choir, part, bar, playing) via the `set*` wrappers.
- `getMousePos()` / `getTouchPos()` are called on every mouse move or touch event.
- `seek()` is called on keyboard navigation (Ctrl+Arrow).
- `processLilypond()` is called inside `#init()`, which runs once per connect; multiple canvas instances would trigger it multiple times, causing duplicate entries (see [#178](https://github.com/wainwmr/spem-player/issues/178)).

## Refactor items

### 1. Hardcoded `140` instead of `barCount + 1`

**Locations:** Lines 134, 295, 383, 423.

The canvas divides its width by 140 bars in several places. If the score length ever changes, these will silently drift from the actual data. Use `barCount + 1` (or a named constant) instead.

### 2. `draw()` throttle uses imprecise timing

**Location:** `draw()`, lines 199-204.

```typescript
if (secondsPassed < 0.01) return;
```

This drops frames based on wall-clock time since the last draw, not vsync. On high-refresh-rate displays it can unnecessarily skip frames; on slow devices it can still over-draw. Consider using the `requestAnimationFrame` timestamp instead of `Date.now()`.

### 3. `seek()` should use `ranges` instead of `dict`

**Location:** `seek()`, lines 159-173.

`seek()` looks for section changes (singing vs resting) by checking `dict[intbar]`, which only contains notes starting at exactly integer bar positions. Notes starting at fractional positions are missed, and the function can return incorrect boundaries. The `ranges` array already stores precise `{ from, to }` singing sections per choir/part and is the correct data source for this operation.

### 4. `dict` and `ranges` are module-level mutable globals

**Location:** `lily.ts` (imported at lines 9-12).

`processLilypond()` mutates global `dict` and `ranges`. Already ticketed as [#178](https://github.com/wainwmr/spem-player/issues/178). `MusicCanvas` copies the references at lines 103-104 instead of receiving them as return values.

### 5. `isOnDevBranch` and `#drawDev()` are dead code in production

**Location:** Lines 36-38 and 449-459.

`isOnDevBranch` checks `document.body.dataset.branch`, which is only set in development builds. In production, `#drawDev()` returns immediately on every frame. The FPS counter code adds ~10 lines of dead weight and a DOM query per instance. Either remove it for production builds or guard the entire method with a compile-time constant.

## Investigation items

### Async reconnect race during `#init()`

If `disconnectedCallback()` fires while `await this.#init()` is still pending (for example, rapid DOM insertion and removal), the element may end up in a partially initialised state. The promise resolves after the element is disconnected, leaving listeners and animation loops attached to a detached canvas.

**Confirmation needed:** Write a probe that connects, immediately disconnects, then reconnects the element while `processLilypond()` is still running. Check whether `this.canvas` is in the DOM and whether listeners are duplicated.

## Already tracked

Bugs already on the board for this file:

- [#98](https://github.com/wainwmr/spem-player/issues/98) — (Review) `loop()` never finishes after playing to the end of spem. **Fix in PR #272.**
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (Todo) bad name and data type (Specified)
- [#106](https://github.com/wainwmr/spem-player/issues/106) — (Todo) bad data type (Specified)
- [#107](https://github.com/wainwmr/spem-player/issues/107) — (Todo) cannot return `dict`/`ranges` from `processLilypond()` (Specified)
- [#108](https://github.com/wainwmr/spem-player/issues/108) — (Ready for Main) throttle in `draw()` (Specified)
- [#109](https://github.com/wainwmr/spem-player/issues/109) — (closed — completed) clicking in canvas padding (Closed)
- [#110](https://github.com/wainwmr/spem-player/issues/110) — (Ready for Main) combine `canvasClicked` and `Hovered` (Specified)
- [#162](https://github.com/wainwmr/spem-player/issues/162) — (closed — completed) Audio-to-canvas sync drift (Ready for Main)
- [#178](https://github.com/wainwmr/spem-player/issues/178) — (Todo) `processLilypond()` accumulates duplicate entries (Specified)
- [#181](https://github.com/wainwmr/spem-player/issues/181) — (closed — completed) `seek()` crashes at bar boundaries (Closed)
- [#195](https://github.com/wainwmr/spem-player/issues/195) — (Ready for Main) Canvas watcher timer leaks (Specified) — `MusicCanvasWatcher.ts`, not `MusicCanvas.ts`
- [#202](https://github.com/wainwmr/spem-player/issues/202) — (closed — completed) `play()` spawns duplicate animation loops (Closed as duplicate of #98)
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (Todo) `disconnectedCallback()` leaves canvas listeners and breaks reconnect (Specified)
- [#204](https://github.com/wainwmr/spem-player/issues/204) — (Todo) Canvas click and touch return wrong bar on narrow viewports (Specified)
- [#244](https://github.com/wainwmr/spem-player/issues/244) — (Todo) `seek()` throws TypeError when advancing through bars with no notes (Specified)
- [#245](https://github.com/wainwmr/spem-player/issues/245) — (Todo) Duplicate animation loops waste CPU and shimmer fails to restart on reconnect (Specified)
- **[#298](https://github.com/wainwmr/spem-player/issues/298)** — Centre
  playhead on current note. Adjusted `#drawBarHighlight()` to centre the stroke
  on the current bar using `(this.bar + 0.5) * this.barWidth`. *(In Progress)*
- Workbench #128 — Async reconnect race during #init() may leave listeners on a detached canvas
