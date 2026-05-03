# Refactor Report: MusicControls.ts

- **Generated:** 2026-05-02
- **Commit:** b01ef22
- **Target file hash:** bfe026b352e3ee180aba48d42953296a819fed92

## File Summary

`src/ts/MusicControls.ts` (282 lines) implements the `music-controls` custom element: audio playback control, play/pause/loading icons, and input widgets for choir, part, and bar selection. It manages an HTML5 `Audio` element and synchronises playback position with the global bar state via `getBarFromTime` and `getTimeFromBar`.

**Architecture:**

- Extends `MusicElement`, inheriting attribute-change propagation and custom event dispatch.
- Creates DOM elements (selects, input, SVG icons) in `connectedCallback()`.
- Playback loop uses `requestAnimationFrame` to poll `audio.currentTime` and fire `music-controls-changed` events.
- Audio file selection logic maps choir/part/recording to MP3 filenames.

**Key data structures:**

- `audio: Audio` — HTML5 Audio element.
- `barinput`, `choirselect`, `partselect` — DOM input widgets.
- `svgPlay`, `svgPause`, `svgLoading` — icon elements toggled via `style.display`.

**Coverage:**

- Test file: `src/test/controls.test.ts` (10 tests, all pass, ~145ms).
- No coverage report available for this file in isolation.

## Refactor Items

### 1. connectedCallback() creates duplicate DOM on reconnection

`connectedCallback()` (line 29) appends DOM elements without checking whether they already exist. If the element is disconnected and reconnected, all controls and listeners duplicate.

**Recommended fix:** add a guard `if (this.hasChildNodes()) return;` or track initialization state with a private boolean.

### 2. connectedCallback() uses bind() for event listeners

Lines 106-119 add listeners with `.bind(this)`, which creates new function references. These cannot be removed later because the bound reference is not stored.

**Recommended fix:** use arrow function class fields (already used elsewhere in the codebase, e.g. `#preventVerticalScroll` in `MusicScore.ts`) so the same reference can be removed in `disconnectedCallback()`.

### 3. play() toggles icons with manual style.display strings

Lines 177-181, 193-197, and 226-229 repeat the same three-line pattern:

```typescript

this.svgPlay.style.display = "none";
this.svgPause.style.display = "block";
this.svgLoading.style.display = "none";

```

This is error-prone and already contributes to bug #180 (spinner stuck on rejection).

**Recommended fix:** extract a private method `#setIcon(state: "play" | "pause" | "loading")`.

### 4. isSameAudio() uses loose equality

Lines 141-147 use `!=` instead of `!==`. While harmless for string comparisons, it is inconsistent with the rest of the codebase.

**Recommended fix:** change to strict equality `!==` and `===`.

## Investigation Items

### A. setBar() accepts NaN without validation

`setBar()` at line 259 converts the input with `Number(b)` but does not validate the result. If a non-numeric string is passed, `intbar` becomes `NaN`, `intbar === this.bar` is false, and the audio `currentTime` is set to `getTimeFromBar(NaN, ...)`, which returns 0 (due to bug #176). This silently resets playback to the start.

**What would confirm this:** set the `bar` attribute to a non-numeric string and observe whether playback jumps to bar 0.

### B. Audio load failure handling

If `audio.src` is set to a non-existent file (network error, missing recording), the error is only visible in the browser console. There is no `error` event listener on the Audio element to reset the loading spinner or show feedback.

**What would confirm this:** block the `/audio/` path in DevTools Network panel, click play, and observe whether the spinner stays indefinitely.

## Not Included

- Mechanical issues (var vs let, console.log density) — Mark is handling via ESLint.
- Board ticket #10 (iPad page wiggle) — tracked on the board.
- Bug #179 (duplicate rAF loops) — tracked on the board.
- Bug #180 (audio.play rejection) — tracked on the board.
