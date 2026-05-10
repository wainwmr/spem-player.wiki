- **Generated:** 2026-05-10 09:18 UTC
- **Commit:** 2e55307be43d97e459a308f36b9c404cd839261c
- **Target file hash:** 8d6095409060e827c9690dc514a561ca787effdbc463cc32cb2dac57078b370d

## File-level summary

`src/ts/MusicControls.ts` (277 lines) implements the `music-controls` custom element: audio playback control, play/pause/loading icons, and input widgets for choir, part, and bar selection. It manages an HTML5 `Audio` element and synchronises playback position with the global bar state via `getBarFromTime` and `getTimeFromBar`.

### Architecture

- Extends `MusicElement`, inheriting attribute-change propagation and custom event dispatch.
- Creates DOM elements (selects, input, SVG icons) in `connectedCallback()`.
- Playback loop uses `requestAnimationFrame` to poll `audio.currentTime` and fire `music-controls-changed` events.
- Audio file selection logic maps choir/part/recording to MP3 filenames.

### Key data structures

- `audio: Audio` — HTML5 Audio element.
- `barinput`, `choirselect`, `partselect` — DOM input widgets.
- `svgPlay`, `svgPause`, `svgLoading` — icon elements toggled via `style.display`.

## Code character

Moderate error proneness. The dominant risk categories are:

- **Async state management:** `play()` schedules a `requestAnimationFrame` loop. A `#isLooping` guard now prevents duplicate loops when `play()` is called while already playing (fixed in #179).
- **DOM lifecycle gaps:** `connectedCallback()` appends DOM without checking for existing children, and event listeners are bound with `.bind(this)` which creates unremovable references.
- **Input validation gaps:** `setBar()` converts input values with `Number()` but does not validate the result, allowing `NaN` to propagate to the audio element and the UI. `#handleControlsChanged()` now validates and clamps bar input (fixed in #184).

Emotional indicators: all console.logs have been removed in recent commits. No commented-out code, no dead code. One `constructor()` that only calls `super()`.

## Markers and attack vectors

- **Mapped markers:** None in this file.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Duplicate DOM on reconnection:** `connectedCallback()` appends controls unconditionally. Attack vector: disconnect and reconnect the element, then count `select` elements; duplicates are present.
- **Unremovable event listeners:** `this.#handleControlsChanged.bind(this)` creates a new function reference on every connection. Attack vector: connect, disconnect, connect again, then change a dropdown; the old bound handler still fires alongside the new one.
- **Duplicate rAF loops:** ~~`play()` defines a new `loop()` function and schedules it via `requestAnimationFrame` without checking whether a loop is already running.~~ **Fixed in PR #210.** `play()` now returns early if `#isLooping` is true. The guard is cleared in `pause()` and when the loop terminates.
- **NaN input propagation:** `#handleControlsChanged()` now sanitises and clamps input (fixed in #184). `setBar()` still accepts unvalidated input from programmatic callers. Attack vector: programmatically call `setBar("abc")` and observe the bar input display "NaN".
- **Loose equality in `isSameAudio()`:** Uses `!=` and `==` instead of strict operators. Attack vector: pass a numeric string that coerces to the same value and observe an unexpected cache hit.

## Test coverage

- **File:** `src/test/controls.test.ts`
- **Status:** 12 tests pass (~253ms).
- **Coverage:** Statements 93.25%, Branches 73.52%, Functions 92.85%, Lines 97.38%.
- **Uncovered lines:** 215 (`return` in `play()` catch block), 246–248 (`setRecording`).

### Must test

- `setBar()` with non-numeric input to verify NaN handling.
- `connectedCallback()` on reconnection to verify no duplicate DOM.

### Should test

- ~~`play()` called while already playing to verify no duplicate rAF loops.~~ **Added in PR #210.**
- ~~`audio.play()` rejection path to verify spinner reset.~~ **Added in PR #211.**

### Skip

- `isSameAudio()` with malformed URLs — requires manual URL manipulation.
- `getMP3filename()` with out-of-range part indices — UI dropdown constrains inputs.

## Call frequency

- `connectedCallback()` — once per element instantiation (but duplicates DOM on reconnection).
- `attributeChangedCallback()` — on every attribute change (choir, part, bar, playing, recording).
- `play()` — triggered by user click, `setPlaying(true)`, or `setChoir`/`setPart`/`setRecording` while playing.
- `pause()` — triggered by user click or `setPlaying(false)`.
- `setBar()` — triggered by user input, keyboard navigation, or score click.
- `setChoir()` / `setPart()` / `setRecording()` — triggered by user selection or URL params via `index.ts`.
- `#handleControlsChanged()` — on every `change` event from the dropdowns or bar input.
- `loop()` — once per animation frame during playback (typically 60 Hz).

## Refactor items

### 1. connectedCallback() creates duplicate DOM on reconnection

**Location:** Lines 29–120.

`connectedCallback()` appends DOM elements without checking whether they already exist. If the element is disconnected and reconnected, all controls and listeners duplicate.

**Recommended fix:** add a guard `if (this.hasChildNodes()) return;` or track initialization state with a private boolean.

### 2. connectedCallback() uses bind() for event listeners

**Location:** Lines 106–119.

Listeners are added with `.bind(this)`, which creates new function references. These cannot be removed later because the bound reference is not stored.

**Recommended fix:** use arrow function class fields so the same reference can be removed in `disconnectedCallback()`.

### 3. play() toggles icons with manual style.display strings

**Location:** Lines 175–179, 191–195, and 218–222.

The same three-line pattern is repeated in `play()`, `pause()`, and the audio load path:

```typescript
this.svgPlay.style.display = "none";
this.svgPause.style.display = "block";
this.svgLoading.style.display = "none";
```

This is error-prone and contributed to bug #180 (spinner stuck on rejection). A `try/catch` around `audio.play()` now manually resets icons on rejection (fixed in #211), but the repeated display pattern remains.

**Recommended fix:** extract a private method `#setIcon(state: "play" | "pause" | "loading")`.

### 4. isSameAudio() uses loose equality

**Location:** Lines 141–147.

Uses `!=` instead of `!==` and `==` instead of `===`. While harmless for string comparisons, it is inconsistent with the rest of the codebase.

**Recommended fix:** change to strict equality operators.

### 5. No disconnectedCallback to pause audio or remove listeners

**Location:** Missing method.

If the element is removed from the DOM while audio is playing, the Audio element continues playback and event listeners leak. The element is never removed in the current single-page app, so this is latent.

**Recommended fix:** add `disconnectedCallback()` that calls `this.audio.pause()`, removes all event listeners, and cancels any pending rAF loop.

## Investigation items

### A. Audio load failure handling
**Investigation document:** `scripts/investigations/MusicControls.ts-audio-load-failure-handling.md` (status: unprocessed)

If `audio.src` is set to a non-existent file (network error, missing recording), the error is only visible in the browser console. There is no `error` event listener on the Audio element to reset the loading spinner or show feedback.

**What would confirm this:** block the `/audio/` path in DevTools Network panel, click play, and observe whether the spinner stays indefinitely.

### B. setBar() accepts out-of-range bar values
**Investigation document:** `scripts/investigations/MusicControls.ts-setbar-accepts-out-of-range-bar-values.md` (status: unprocessed)

`setBar()` does not clamp `intbar` to the valid bar range (0 to `barCount`). A value of 140 or 141 passes through to `getTimeFromBar()`, which returns 0, silently resetting playback to the start. `#handleControlsChanged()` now clamps user input (fixed in #184), but programmatic calls via `setBar()` remain unvalidated.

**What would confirm this:** programmatically call `setBar(140)` and observe that `audio.currentTime` becomes 0 and `barinput.value` becomes "140".

## Already tracked

- **[#10](https://github.com/wainwmr/spem-player/issues/10)** — Hitting space or arrows on iPad wiggles the page.
- **[#179](https://github.com/wainwmr/spem-player/issues/179)** — Changing choir during playback doubles bar update rate. **Fixed in PR #210.**
- **[#180](https://github.com/wainwmr/spem-player/issues/180)** — Play button stuck on loading spinner when autoplay is blocked. **Fixed in PR #211.**
- **[#182](https://github.com/wainwmr/spem-player/issues/182)** — Typing in bar input changes choir. **Fixed in PR #208.**
- **[#184](https://github.com/wainwmr/spem-player/issues/184)** — Bar input accepts invalid characters and NaN. **Fixed in PR #208.**
