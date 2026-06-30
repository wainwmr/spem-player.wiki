# Architecture — Canvas Overview

- **Area(s):** Canvas
- **Related files:** `MusicCanvas.ts`, `MusicCanvasWatcher.ts`, `MusicElement.ts`, `packages/pwa/index.ts`
- **Verified against:** origin/main@aa6457b09b5b9bbeafd3cd7e4312c65788075e32 (2026-06-30)

This page documents the `music-canvas` custom element and the Canvas 2D overview it renders. It is the canonical reference for any ticket touching `MusicCanvas.ts`, canvas rendering, colour theming, or the visual overview of all 40 parts.

## Overview

`MusicCanvas.ts` renders a single Canvas 2D overview showing all 8 choirs by 5 voice parts across 140 bars. The canvas displays singing ranges as coloured rectangles and animates pulses during playback. It handles mouse, touch, and wheel input for navigation.

The canvas is a custom element extending `MusicElement`. It is instantiated once per page load (`<music-canvas>` in `packages/pwa/index.html`).

For state management, event flow, keyboard input, and URL parameter handling, see [Architecture-Controls](Architecture-Controls).

## Data Sources

The canvas consumes data produced by `lily.ts`:

- **`lilyData: LilypondData | null`** — a single nullable field populated by one `processLilypond()` call in `#init()`. It replaces the previous four separate instance fields (`notesByQuant`, `ranges`, `barCount`, `frLocations`). All canvas code that reads parsed data destructures from `this.lilyData` and guards on `lilyData == null` at entry points (`draw`, shimmer, `seek`).
- **`lilyData.notesByQuant`** — `NotesByQuant = ReadonlyMap<number, readonly NoteEntry[]>`, keyed by bar number (quantised to hemidemisemiquaver resolution). `notesByQuant.get(intbar)` returns all notes and rests at that position, tagged with choir and part indices.
- **`lilyData.ranges`** — `SingingRanges = ReadonlyMap<string, readonly Range[]>`, keyed by `"choir-part"` strings. `ranges.get("${c}-${p}")` returns the singing sections for that choir and part, each with `{ from, to }` bar boundaries.
- **`lilyData.barCount`** — total bar count, used for scaling and position mapping.
- **`lilyData.frLocations`** — false-relation hotspots, used by the shimmer animation.

`processLilypond()` parses the LilyPond source. `MusicCanvas` stores the returned `LilypondData` reference in `this.lilyData` during `#init()`. See `Architecture-Lily` for the `LilypondData` shape and `Architecture-Scores` for the parsing pipeline.

## Rendering

### Coordinate system

The canvas internal resolution is 4000 by 1000 pixels (hardcoded in `MusicCanvas.ts`). This is independent of the CSS display size; the canvas is scaled to fit its container.

Horizontal axis: bars 0 to 139 (140 total, including the intro bar). Each bar occupies an equal width slice.

Vertical axis: 40 rows, one per voice part, grouped by choir. Top to bottom:

```text
Choir I:  Soprano, Alto, Tenor, Baritone, Bass
Choir II: Soprano, Alto, Tenor, Baritone, Bass
...
Choir VIII: Soprano, Alto, Tenor, Baritone, Bass
```

### Singing ranges

For each choir/part, `draw()` retrieves `ranges.get("${c}-${p}")` and draws a filled rectangle for every singing section. The rectangle spans from `range.from` to `range.to` horizontally and covers the part's vertical row.

### Colour model

Choir colours are HSL values loaded from CSS custom properties:

```css
--color-c1: 360;
--color-c2: 320;
--color-c3: 30;
--color-c4: 50;
--color-c5: 110;
--color-c6: 150;
--color-c7: 190;
--color-c8: 220;
```

The `colors()` function in `common.ts` reads these at runtime. The canvas uses `hsl(hue, 100%, 50%)` for each choir's rectangles.

Selected part highlighting: the currently selected choir/part combination is drawn at full opacity; all others are dimmed.

### Pulse animation

During playback, a vertical line advances across the canvas at the current bar position. Since PR [#342](https://github.com/wainwmr/spem-player/pull/342) (ticket [#298](https://github.com/wainwmr/spem-player/issues/298)), the line sits at the centre of the bar (`(bar + 0.5) * barWidth`) rather than the leading edge, matching the new score-side playhead behaviour. The pulse fades using `requestAnimationFrame` and an ease-out cubic function.

## Input Handling

### Mouse and touch

`#getMousePos()` and `#getTouchPos()` convert viewport coordinates to canvas coordinates, accounting for padding and CSS scaling. They return a `{ choir, part, bar }` position object.

**Coordinate transformation formula:** the canvas element's `clientWidth` and `clientHeight` are used to scale from CSS pixels to canvas internal coordinates. Padding is subtracted before scaling.

**Narrow viewport handling (was [#204](https://github.com/wainwmr/spem-player/issues/204), fixed in PR #526):** `#getMousePos`/`#getTouchPos` scale the canvas padding into CSS pixels (`cssPadding = canvasPadding * rect.width / canvas.width`) before mapping, so bar indices stay correct at narrow viewport widths.

**Short viewport handling (the Y-twin of #204, [#650](https://github.com/wainwmr/spem-player/issues/650), merged dd3c6c7):** `#getMousePos` and `#getTouchPos` now share a single `#projectToPosition` helper that scales padding into CSS pixels on **both** axes (`cssPaddingX` and `cssPaddingY`), so the choir/part row mapping stays consistent at short viewport heights, not just narrow widths. A degenerate zero-area canvas (collapsed `getBoundingClientRect`) returns the origin rather than `NaN`.

### Wheel events

Wheel events scroll the score horizontally. The canvas listens for `wheel` events and dispatches `music-canvas-scroll` to `packages/pwa/index.ts`, which updates the bar position.

### seek()

`seek(pos, direction)` finds the next section boundary (singing to resting or resting to singing) for the given choir. It is called on `Ctrl+ArrowLeft` and `Ctrl+ArrowRight` keyboard navigation.

**Section-boundary source (fixed in [#631](https://github.com/wainwmr/spem-player/issues/631), commit e9d552f):** `seek()` walks the half-open edges of the `ranges` Map (the boundary-bearing source): it collects and sorts every part-range edge for the choir, then keeps only the edges where the collective "any part singing" state flips (sampling at edge midpoints). This catches section boundaries that start on fractional bars, which the earlier integer `notesByQuant` scan missed ([#598](https://github.com/wainwmr/spem-player/issues/598)).

## DOM Lifecycle

`connectedCallback()` initialises the canvas, attaches listeners, and calls `#init()` to run `processLilypond()`. `disconnectedCallback()` removes all listeners and cancels both animation loops (fixed in PR #485): the handlers are stored as bound fields (`#boundCanvasClicked` and the like) so `removeEventListener` can match them, and `connectedCallback` restarts the play/shimmer loops on a reconnect during playback ([#554](https://github.com/wainwmr/spem-player/issues/554)).

The same `.bind(this)` listener leak that `MusicCanvas` used to have still exists in `MusicCanvasWatcher.ts` (inline `.bind(this)`, no `disconnectedCallback`) and `MusicControls.ts` (inline `.bind(this)`, no `disconnectedCallback`).

## Performance Notes

- `draw()` renders on every `requestAnimationFrame` tick during playback. The wall-clock throttle (`secondsPassed < 0.01`) was removed by [#554](https://github.com/wainwmr/spem-player/issues/554) because it dropped frames on high-refresh displays.
- `setBar` skips its direct draw while playing — the play loop already renders every frame, and the controls loop drives `setBar` at the same rate. `setChoir`/`setPart` stay unconditional, rate-limited by `packages/pwa/index.ts`'s current-state guard. `connectedCallback` restarts the play loop when playing with no loop (the reconnect path).
- While paused, the shimmer loop redraws at most once per `SHIMMER_IDLE_INTERVAL_MS` (100 ms, about 10fps) and is skipped entirely when there are no false-relation hotspots to breathe, since the rest of the scene is static while paused ([#649](https://github.com/wainwmr/spem-player/issues/649)). The throttle keys off the `requestAnimationFrame` timestamp, not `Date.now()`.
- `processLilypond()` runs inside `#init()`. Multiple canvas instances would trigger it multiple times, but because each call builds fresh Maps, stale data is overwritten rather than accumulated. See [#178](https://github.com/wainwmr/spem-player/issues/178).

## Implications for Features

### Highlighting a specific part on the canvas (#96)

The canvas already dims unselected parts. Highlighting a specific part would be a matter of adjusting opacity rules or adding a border. The canvas coordinate system makes this straightforward because parts are laid out in fixed rows.

### Touch accuracy on mobile (fixed, [#204](https://github.com/wainwmr/spem-player/issues/204))

The coordinate transformation scales canvas padding into CSS pixels in `#getMousePos`/`#getTouchPos` (PR #526), so bar mapping is correct across viewport widths. Touch deliberately resolves to a whole choir (`part: "all"`) rather than an individual part (see [#327](https://github.com/wainwmr/spem-player/issues/327)).
