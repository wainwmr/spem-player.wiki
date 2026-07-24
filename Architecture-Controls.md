# Architecture — Audio and Playback Controls

- **Area(s):** Audio, Controls
- **Related files:** `MusicControls.ts`, `MusicElement.ts`, `packages/pwa/index.ts`
- **Verified against:** origin/main@7ab6e4637d5b83ff84ad064cb7f7be041a5f730d (2026-07-24)

This page documents the `music-controls` custom element, the HTML5 Audio playback system, and the bar-to-time synchronisation mechanism. It is the canonical reference for any ticket touching `MusicControls.ts`, audio playback, input widgets, or the bar/time mapping.

## Overview

`MusicControls.ts` implements the `music-controls` custom element: audio playback control, play/pause/loading icons, and input widgets for choir, part, and bar selection. It manages an HTML5 `Audio` element and synchronises playback position with the global bar state via `getBarFromTime` and `getTimeFromBar`.

The controls are a custom element extending `MusicElement`. They are instantiated once per page load (`<music-controls>` in `packages/pwa/index.html`).

## HTML5 Audio Lifecycle

### Audio element

A single `HTMLAudioElement` is created in the constructor and stored as `this.audio`. All playback uses this element.

### File selection

`getMP3filename()` maps the current choir, part, and recording to an MP3 path:

```text
/audio/ALC/Choir 1-Soprano.mp3
/audio/CotE/Choir 1-Soprano.mp3
```

The recording source is selected via `config.recording` (0 = ALC, 1 = CotE). The choir name is looked up from `config.choirs[recording][choir]`.

Part "all" loads a pre-mixed default track (`default.mp3`). Individual parts load per-part tracks.

### Loading and playing

`play()` performs the following:

1. If the audio file needs to change (different choir, part, or recording), set `this.audio.src` to the new filename and call `this.audio.load()`.
2. Set `this.audio.currentTime` to the time corresponding to the current bar via `getTimeFromBar()`.
3. Call `await this.audio.play()` inside a `try/catch`. If playback is rejected (e.g. autoplay blocked or network failure), the icon is reset to play and `playing` is set to `false` so the loading spinner does not stick.
4. Start a `requestAnimationFrame` loop that polls `audio.currentTime` and updates the global bar position via `getBarFromTime()`.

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

**Keyboard interaction:** when the bar input is focused, digit keys (1–8) are intercepted as choir shortcuts by `packages/pwa/index.ts`. This causes typing "2" in the bar input to also switch to choir I-B. The fix is to ensure the input element has the `control` class so `packages/pwa/index.ts` ignores keypresses inside it. See [#182](https://github.com/wainwmr/spem-player/issues/182).

### Choir and part selects

Dropdown `<select>` elements for choir (0–7) and part ("all" or 0–4). Changing either while audio is playing triggers `play()` to reload the audio file, which is correct, but prior to the `#isLooping` guard this also started a duplicate rAF loop.

The choir dropdown is built by `#buildChoirDropdown()` (extracted in PR [#512](https://github.com/wainwmr/spem-player/pull/512) for ticket [#398](https://github.com/wainwmr/spem-player/issues/398)), which populates the options from `config.choirs[this.recording]` and restores the selection via `.value`. It runs at init and again on every recording change (`setRecording`), so the labels track the active recording — previously the options were built once from `config.choirs[0]` (ALC) and went stale when CotE was selected.

**Equal-length-choir invariant:** the rebuild relies on every recording's choir list having the same length, so the selected index is always a valid option after a rebuild. All recordings have 8 choirs today; a future recording with a different count would make the `.value` restore silently fail to select. A length-parity assertion is tracked in ticket [#504](https://github.com/wainwmr/spem-player/issues/504).

### Recording toggle

Toggles between ALC and CotE recordings. This changes the audio file, the choir naming convention, and the bar-to-time mapping. The `recording` attribute is propagated to `music-score`, but `MusicScore.observedAttributes` does not include `"recording"`, so the score does not react to recording changes. See refactor report for `MusicScore.ts`.

## State Synchronisation

### State Interface

Defined in `packages/pwa/src/ts/common.ts`:

```typescript
type State = {
  recording: RecordingIndex; // 0 = ALC, 1 = CotE (a narrowed union, not a bare number)
  viewmode: Brightness; // "dark" | "light"
  period: ScoreType;    // "early" | "modern"
  choir: number;        // 0 to 7
  part: PartType;       // "all" | 0 to 4
  bar: number;          // 0 to 139
};
```

Playback `status` is not stored on `State`. It is derived at read time from the audio element via `deriveFeedbackStatus()` in `packages/pwa/index.ts` (#807).

The canonical `current: State` object lives in `packages/pwa/index.ts` and is initialised to `{ recording: 0, viewmode: "dark", period: "modern", choir: 0, part: "all", bar: 0 }`.

### Event Flow

`MusicControls` is both a consumer and a producer of global state:

- **Consumer:** `setChoir()`, `setPart()`, `setBar()`, `setRecording()` are called by `packages/pwa/index.ts` in response to user input or URL parameters.
- **Producer:** the rAF loop calls `fireEvent("music-controls-changed")` on every frame, which `packages/pwa/index.ts` listens for to update `music-score` and `music-canvas`.

This creates a circular flow: user action → `packages/pwa/index.ts` → `MusicControls.set*()` → `play()` → rAF loop → `music-controls-changed` → `packages/pwa/index.ts` → updates other components.

The `set*()` functions include early-return guards (`if (current.choir == c) return;`) to prevent infinite loops.

### MusicElement Base Class

All five custom elements extend `MusicElement` (`packages/pwa/src/ts/MusicElement.ts`), which extends `HTMLElement`.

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

### Async lifecycle callbacks

`MusicElement` declares `connectedCallback()` and `attributeChangedCallback()` as `async` even though the base implementations contain no `await`. Four of the five custom elements (`MusicScore.ts`, `MusicCanvasWatcher.ts`, `MusicControls.ts`, and the base `MusicElement.ts` itself) share this pattern; only `MusicCanvas.ts` actually awaits inside `connectedCallback()`.

Because the browser does not await these callbacks, the returned promises are fire-and-forget. The `async` keyword is therefore misleading: it suggests asynchronous work will complete before the element is considered ready, but no such guarantee exists. Any subclass that needs to perform async setup must manage its own readiness state and cancellation, as `MusicCanvas.ts` does with `#init()`.

## Keyboard Input

`keyboardTapped()` in `packages/pwa/index.ts` handles all `keydown` events on `document`.

**Guard conditions:** events are ignored when `e.target` has class `control` (inputs, selects), or during IME composition (`e.isComposing` or `e.keyCode === 229`).

**Key mappings:**

- `Digit1` to `Digit8` — set choir 0 to 7
- `KeyS`, `KeyA`, `KeyT`, `KeyR`, `KeyB` — set part 0 to 4 (SATRB)
- `KeyX` — set part to `"all"`
- `KeyV` — toggle recording
- `KeyM` — toggle score period
- `KeyD` — toggle dark mode
- `Enter`, `NumpadEnter`, or `Space` — play/pause toggle
- `ArrowRight` / `ArrowLeft` — change bar by 1 (pause first); with `Alt` change by 1/16 bar
- `ArrowUp` / `ArrowDown` — change choir (wraps)
- `Ctrl+ArrowRight` / `Ctrl+ArrowLeft` — seek to next/previous singing boundary via `canvas.seek()`
- `Shift+Slash` — show help overlay
- `Escape` — hide help overlay

**Known issues:**

- `ArrowUp` and `ArrowDown` no longer scroll the page; they are in the swallowed `SCROLL_KEYS` set and `preventDefault()` is called before the choir is changed. See [#240](https://github.com/wainwmr/spem-player/issues/240).
- Digit keys are ignored when a control input/select/textarea is focused (guarded by the `control` class and `isInputLike` check). See [#182](https://github.com/wainwmr/spem-player/issues/182).
- The play/pause button is a native `<button>` (keyboard-activatable on Enter/NumpadEnter/Space; exposes the button role and accessible name) — the former focusable-`<div>` gap was resolved in [#634](https://github.com/wainwmr/spem-player/issues/634).

## URL Parameters

`parseURL()` reads `window.location.search` on load. Supported parameters:

- `choir=<n>` — initial choir (0 to 7)
- `part=<n>` — initial part (0 to 4); out of range falls back to `"all"`
- `bar=<n>` — initial bar; default is `1 - config.intro_beats[recording] / 4`
- `recording=alc|cote` — recording source
- `score=early` — switch to early notation period
- `dark` — presence enables dark mode; absence enables light mode

**History:** the parser bugs formerly listed here are closed — `?dark=0` ignored ([#236](https://github.com/wainwmr/spem-player/issues/236)), ALC intro beats used for CotE's initial bar ([#241](https://github.com/wainwmr/spem-player/issues/241)), `NaN` state from non-numeric `choir` or `bar` ([#235](https://github.com/wainwmr/spem-player/issues/235)). For the parser's current invariants see [Architecture-Config](Architecture-Config) § The URL seam.

## Global Toggles

### Dark mode

`toggleDark()` toggles the `light-theme` class on `document.body` and reloads colours from CSS custom properties via `colors(true)`. The canvas is redrawn. Moon/sun SVG icons are toggled via `display` attributes.

### Score period

`toggleScore()` switches between `modern` and `early` by setting the `score-type` attribute on `music-score` and updating the CSS `--font` property (`Alegreya` for modern, `Macondo Swash Caps` for early).

## Implications for Features

### Autoplay blocking (#180)

Browsers block autoplay until the user has interacted with the page. `play()` now catches `audio.play()` rejection and resets the icon and `playing` state, so the UI no longer hangs in a loading state.

### Bar input NaN handling (#184)

Programmatic callers can still pass invalid values to `setBar()`. The public API should validate and clamp, not just the DOM event handler.

### Duplicate rAF loops (#179)

The `#isLooping` guard prevents duplicate loops when `play()` is called while already playing. Any change to the play/pause logic must preserve this guard.

### Recording changes and score labels (#237)

When CotE is selected, the score still displays ALC choir labels ("I A", "I B", etc.) because the SVG filenames are hardcoded to the ALC naming convention. A recording-aware score would need to map ALC filenames to CotE display names.
