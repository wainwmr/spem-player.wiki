# Architecture — Canvas Overview

- **Area(s):** Canvas
- **Related files:** `MusicCanvas.ts`, `MusicCanvasWatcher.ts`, `MusicElement.ts`, `packages/pwa/index.ts`
- **Verified against:** origin/main@c569fb3cb3d1873e7760d2a912b41d367ed8d16c (2026-06-16)

This page documents the `music-canvas` custom element and the Canvas 2D overview it renders. It is the canonical reference for any ticket touching `MusicCanvas.ts`, canvas rendering, colour theming, or the visual overview of all 40 parts.

## Overview

`MusicCanvas.ts` renders a single Canvas 2D overview showing all 8 choirs by 5 voice parts across 140 bars. The canvas displays singing ranges as coloured rectangles and animates pulses during playback. It handles mouse, touch, and wheel input for navigation.

The canvas is a custom element extending `MusicElement`. It is instantiated once per page load (`<music-canvas>` in `packages/pwa/index.html`).

For state management, event flow, keyboard input, and URL parameter handling, see [Architecture-Controls](Architecture-Controls).

## Data Sources

The canvas consumes data produced by `lily.ts`:

- **`notesByQuant`** — a `Map<number, NoteEntry[]>` keyed by bar number (quantised to hemidemisemiquaver resolution). `notesByQuant.get(intbar)` returns all notes and rests at that position, tagged with choir and part indices.
- **`ranges`** — a `Map<string, Range[]>` keyed by `"choir-part"` strings. `ranges.get("${c}-${p}")` returns the singing sections for that choir and part, each with `{ from, to }` bar boundaries.

Both are populated by `processLilypond()`, which parses the LilyPond source. `MusicCanvas` copies references to these globals during `#init()`. See `Architecture-Scores` for how `processLilypond()` works.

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

**Narrow viewport bug:** on viewports below ~400px, the padding calculation can produce incorrect bar indices. See [#204](https://github.com/wainwmr/spem-player/issues/204).

### Wheel events

Wheel events scroll the score horizontally. The canvas listens for `wheel` events and dispatches `music-canvas-scroll` to `packages/pwa/index.ts`, which updates the bar position.

### seek()

`seek(pos, direction)` finds the next section boundary (singing to resting or resting to singing) for the given choir. It is called on `Ctrl+ArrowLeft` and `Ctrl+ArrowRight` keyboard navigation.

**Data source issue:** `seek()` currently checks `notesByQuant.get(intbar)`, which only contains notes at exact integer bar positions. Notes starting at fractional positions are missed. The `ranges` Map is the correct data source for this operation.

## DOM Lifecycle

`connectedCallback()` initialises the canvas, attaches listeners, and calls `#init()` to run `processLilypond()`. `disconnectedCallback()` should remove all listeners, but currently only removes the `wheel` listener. The `click`, `mousemove`, and `touchstart` listeners leak because `.bind(this)` creates unremovable references. See [#203](https://github.com/wainwmr/spem-player/issues/203).

The same `.bind(this)` leak exists in `MusicCanvasWatcher.ts` (no `disconnectedCallback` at all) and `MusicControls.ts` (no `disconnectedCallback` at all).

## Performance Notes

- `draw()` renders on every `requestAnimationFrame` tick during playback. The wall-clock throttle (`secondsPassed < 0.01`) was removed by [#554](https://github.com/wainwmr/spem-player/issues/554) because it dropped frames on high-refresh displays.
- `setBar` skips its direct draw while playing — the play loop already renders every frame, and the controls loop drives `setBar` at the same rate. `setChoir`/`setPart` stay unconditional, rate-limited by `packages/pwa/index.ts`'s current-state guard. `connectedCallback` restarts the play loop when playing with no loop (the reconnect path).
- `processLilypond()` runs inside `#init()`. Multiple canvas instances would trigger it multiple times, but because each call builds fresh Maps, stale data is overwritten rather than accumulated. See [#178](https://github.com/wainwmr/spem-player/issues/178).

## Implications for Features

### Highlighting a specific part on the canvas (#96)

The canvas already dims unselected parts. Highlighting a specific part would be a matter of adjusting opacity rules or adding a border. The canvas coordinate system makes this straightforward because parts are laid out in fixed rows.

### Touch accuracy on mobile (#204)

The coordinate transformation does not properly account for canvas padding on narrow viewports. Any fix must verify the math at multiple viewport widths.
