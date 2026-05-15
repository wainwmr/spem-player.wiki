# Architecture — Audio and Playback Controls

- **Generated:** 2026-05-11 HH:MM UTC
- **Commit:** d62328d

This page documents the `music-controls` custom element, the HTML5 Audio playback system, and the bar-to-time synchronisation mechanism. It is the canonical reference for any ticket touching `MusicControls.ts`, audio playback, input widgets, or the bar/time mapping.

## Overview

`MusicControls.ts` implements the `music-controls` custom element: audio playback control, play/pause/loading icons, and input widgets for choir, part, and bar selection. It manages an HTML5 `Audio` element and synchronises playback position with the global bar state via `getBarFromTime` and `getTimeFromBar`.

The controls are a custom element extending `MusicElement`. They are instantiated once per page load (`<music-controls>` in `index.html`).

## HTML5 Audio Lifecycle

### Audio element

A single `HTMLAudioElement` is created in the constructor and stored as `this.audio`. All playback uses this element.

### File selection

`getMP3filename()` maps the current choir, part, and recording to an MP3 path:

```text
/audio/ALC/Choir I A - Soprano.mp3
/audio/CotE/Choir 1 - Soprano.mp3
```

The recording source is selected via `config.recording` (0 = ALC, 1 = CotE). The choir name is looked up from `config.choirs[recording][choir]`.

Part "all" loads a pre-mixed default track (`default.mp3`). Individual parts load per-part tracks.

### Loading and playing

`play()` performs the following:

1. If the audio file needs to change (different choir, part, or recording), set `this.audio.src` to the new filename and call `this.audio.load()`.
2. Set `this.audio.currentTime` to the time corresponding to the current bar via `getTimeFromBar()`.
3. Call `await this.audio.play()`.
4. Start a `requestAnimationFrame` loop that polls `audio.currentTime` and updates the global bar position via `getBarFromTime()`.

**Error handling gap:** `await this.audio.play()` can throw if autoplay is blocked or the network fails. There is no `try/catch`, so the loading spinner stays visible indefinitely. See [#180](https://github.com/wainwmr/spem-player/issues/180).

### Playback loop

The loop runs via `requestAnimationFrame` while `isPlaying()` is true:

```typescript
function loop() {
  self.bar = getBarFromTime(self.audio.currentTime, self.recording);
  self.fireEvent("music-controls-changed");
  if (self.isPlaying()) {
    window.requestAnimationFrame(loop);
  }
}
```

A `#isLooping` guard prevents duplicate loops if `play()` is called while already playing. See [#179](https://github.com/wainwmr/spem-player/issues/179).

## Bar-to-Time Mapping

### Data structures

`config.ts` defines two arrays per recording:

- **`barno`** — bar numbers at tempo change points.
- **`bartime`** — audio time in seconds corresponding to each `barno` entry.

For ALC (index 0):

```typescript
barno:  [0, 1, 65, 75, 78, 86, 94, 107, 120, 121, 122, 137, 138, 139]
bartime:[0, 2.2, 234.3, 273.8, 284.2, 312.5, 342.2, 387.9, 437.1, 441.2, 445.8, 500.7, 505, 512]
```

For CotE (index 1):

```typescript
barno:  [0, 1, 138, 139]
bartime:[0, 3.9, 534.2, 540]
```

### Conversion functions

`getBarFromTime(time, recording)` interpolates between `bartime` points to find the current bar. It uses linear interpolation within each tempo segment.

`getTimeFromBar(bar, recording)` does the inverse: given a bar number, it returns the corresponding audio time.

**Boundary issues:** both functions return 0 at boundary values in some cases, causing audio sync drift at the end of the piece. See [#104](https://github.com/wainwmr/spem-player/issues/104) and [#176](https://github.com/wainwmr/spem-player/issues/176).

**Intro bar:** bar 0 has fewer beats than subsequent bars. `config.intro_beats` defines the beat count for each recording (ALC: 2, CotE: 4). The conversion functions must account for this.

## Input Widgets

### Bar input

An `<input type="number">` displays the current bar. It accepts direct text entry. Validation was added in PR #210: non-numeric input is clamped to the valid range 0–139.

**Keyboard interaction:** when the bar input is focused, digit keys (1–8) are intercepted as choir shortcuts by `index.ts`. This causes typing "2" in the bar input to also switch to choir I-B. The fix is to ensure the input element has the `control` class so `index.ts` ignores keypresses inside it. See [#182](https://github.com/wainwmr/spem-player/issues/182).

### Choir and part selects

Dropdown `<select>` elements for choir (0–7) and part ("all" or 0–4). Changing either while audio is playing triggers `play()` to reload the audio file, which is correct, but prior to the `#isLooping` guard this also started a duplicate rAF loop.

### Recording toggle

Toggles between ALC and CotE recordings. This changes the audio file, the choir naming convention, and the bar-to-time mapping. The `recording` attribute is propagated to `music-score`, but `MusicScore.observedAttributes` does not include `"recording"`, so the score does not react to recording changes. See refactor report for `MusicScore.ts`.

## State Synchronisation

### State Interface

Defined in `src/ts/common.ts`:

```typescript
type State = {
  recording: number;    // 0 = ALC, 1 = CotE
  viewmode: Brightness; // "dark" | "light"
  period: ScoreType;    // "early" | "modern"
  choir: number;        // 0 to 7
  part: PartType;       // "all" | 0 to 4
  bar: number;          // 0 to 139
  status: Status;       // "playing" | "paused" | "loading"
};
```

The canonical `current: State` object lives in `index.ts` and is initialised to `{ recording: 0, viewmode: "dark", period: "modern", choir: 0, part: "all", bar: 0, status: "paused" }`.

### Event Flow

`MusicControls` is both a consumer and a producer of global state:

- **Consumer:** `setChoir()`, `setPart()`, `setBar()`, `setRecording()` are called by `index.ts` in response to user input or URL parameters.
- **Producer:** the rAF loop calls `fireEvent("music-controls-changed")` on every frame, which `index.ts` listens for to update `music-score` and `music-canvas`.

This creates a circular flow: user action → `index.ts` → `MusicControls.set*()` → `play()` → rAF loop → `music-controls-changed` → `index.ts` → updates other components.

The `set*()` functions include early-return guards (`if (current.choir == c) return;`) to prevent infinite loops.

### MusicElement Base Class

All five custom elements extend `MusicElement` (`src/ts/MusicElement.ts`), which extends `HTMLElement`.

**Observed attributes:** `recording`, `choir`, `part`, `bar`, `playing`.

**Setters:** `setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`. Each clamps or validates the value, updates internal state, and fires `music-controls-changed` via `fireEvent()`.

**Custom event shape:**

```typescript
{
  detail: { position: { choir, part, bar } },
  bubbles: true,
  cancelable: true,
  composed: false,
}
```

**Registration:** each subclass calls `static define(tag)`, which wraps `window.customElements.define()` in a `try/catch` that silently ignores re-definition errors.

## Keyboard Input

`keyboardTapped()` in `index.ts` handles all `keydown` events on `document`.

**Guard conditions:** events are ignored when `e.target` has class `control` (inputs, selects) **and** no modifier key is held, or during IME composition (`e.isComposing` or `e.keyCode === 229`). The guard was changed in #95 to allow `Alt` combinations through even when a control is focused, so that `Alt+B` works from any widget.

**Key mappings:**

- `Digit1` to `Digit8` — set choir 0 to 7
- `KeyS`, `KeyA`, `KeyT`, `KeyR`, `KeyB` — set part 0 to 4 (SATRB)
- `KeyX` — set part to `"all"`
- `KeyV` — toggle recording
- `KeyM` — toggle score period
- `KeyD` — toggle dark mode
- `Enter` or `Space` — play/pause toggle
- `ArrowRight` / `ArrowLeft` — change bar by 1 (pause first); with `Alt` change by 1/16 bar
- `ArrowUp` / `ArrowDown` — change choir (wraps)
- `Ctrl+ArrowRight` / `Ctrl+ArrowLeft` — seek to next/previous singing boundary via `canvas.seek()`
- `Alt+B` — pause playback, focus the bar input, and select its text for fast bar jumping
- `Shift+Slash` — show help overlay
- `Escape` — hide help overlay

**Known issues:**

- `ArrowUp` and `ArrowDown` scroll the page while changing choir. See [#240](https://github.com/wainwmr/spem-player/issues/240).
- Digit keys are intercepted even when the bar input is focused. See [#182](https://github.com/wainwmr/spem-player/issues/182).
- The `Alt` block must only handle keys it recognises and fall through for others. The original implementation returned for all `Alt` keys, which broke `Alt+ArrowRight/Left` micro-adjustments.

## Focus Management

### Focus return mechanism (`Alt+B` → bar input → Enter)

When the user presses `Alt+B`, `index.ts`:

1. Calls `controls.pause()` to stop the rAF loop (preventing `barinput.value` updates from deselecting text).
2. Calls `controls.setReturnFocus(document.activeElement)` to store the previously focused element.
3. Calls `barInput.focus()` and `barInput.select()`.

`setReturnFocus()` filters out `document.body` and `document.documentElement` because calling `.focus()` on those elements is a no-op in Chromium. If the previous focus was one of those, `returnFocusTarget` is set to `null`.

When the user presses `Enter` in the bar input, `MusicControls` calls `#handleControlsChanged()` and then:

- If `returnFocusTarget` is a valid `HTMLElement`, focuses it.
- If `returnFocusTarget` is `null`, blurs the bar input (returning focus to the browser's default).

This logic lives in the bar input's `keydown` handler, not in `#handleControlsChanged()`, so that clicking away from the input (which fires `change`) does not trigger unwanted focus return.

### Focusable elements

For `document.activeElement` to track where the user's attention is, interactive elements must be focusable:

- **Naturally focusable:** `<select>`, `<input>`, and any element with `tabindex="0"` (e.g. `#playpausebutton`).
- **Made focusable in #95:** `<music-canvas>` and `<music-score>` received `tabindex="-1"` so clicking on them updates `activeElement` without adding them to the Tab order.
- **Made focusable in #95:** `#darkswitch`, `#scoreswitch`, and `#recordingswitch` received `tabindex="-1"` for the same reason.

Without `tabindex`, clicking on the canvas or score leaves `activeElement` on `document.body`. `setReturnFocus()` then stores `null`, and Enter only blurs the bar input instead of returning focus to the canvas/score.

### rAF loop and text selection

The playback loop in `MusicControls` updates `barinput.value` every frame:

```typescript
if (self.barinput && Number(self.barinput.value) != intbar) {
  self.barinput.value = String(intbar);
}
```

Setting `.value` programmatically clears any text selection in the input. This means if `Alt+B` focuses the bar input while music is playing, the selected text disappears after one beat. Pausing before focus prevents this.

## URL Parameters

`parseURL()` reads `window.location.search` on load. Supported parameters:

- `choir=<n>` — initial choir (0 to 7)
- `part=<n>` — initial part (0 to 4); out of range falls back to `"all"`
- `bar=<n>` — initial bar; default is `1 - config.intro_beats[recording] / 4`
- `recording=alc|cote` — recording source
- `score=early` — switch to early notation period
- `dark` — presence enables dark mode; absence enables light mode

**Bugs:** `?dark=0` has no effect (#236). `parseURL` uses ALC intro beats even when CotE is requested (#241). Non-numeric `choir` or `bar` produces `NaN` state (#235).

## Global Toggles

### Dark mode

`toggleDark()` toggles the `light-theme` class on `document.body` and reloads colours from CSS custom properties via `colors(true)`. The canvas is redrawn. Moon/sun SVG icons are toggled via `display` attributes.

### Score period

`toggleScore()` switches between `modern` and `early` by setting the `score-type` attribute on `music-score` and updating the CSS `--font` property (`Alegreya` for modern, `Macondo Swash Caps` for early).

## Implications for Features

### Autoplay blocking (#180)

Browsers block autoplay until the user has interacted with the page. The current code does not handle `audio.play()` rejection, leaving the UI in a loading state. A fix must catch the rejection and reset the UI.

### Bar input NaN handling (#184)

Programmatic callers can still pass invalid values to `setBar()`. The public API should validate and clamp, not just the DOM event handler.

### Duplicate rAF loops (#179)

The `#isLooping` guard prevents duplicate loops when `play()` is called while already playing. Any change to the play/pause logic must preserve this guard.

### Recording changes and score labels (#237)

When CotE is selected, the score still displays ALC choir labels ("I A", "I B", etc.) because the SVG filenames are hardcoded to the ALC naming convention. A recording-aware score would need to map ALC filenames to CotE display names.
