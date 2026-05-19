- **Generated:** 2026-05-14 13:36 local time
- **Updated:** 2026-05-16 14:43 local time
- **Commit:** 5ac2f9b
- **Target file hash:** 3a67066ad724708139065bc0853dc860

## File-level summary

`src/ts/MusicControls.ts` (338 lines) implements the `music-controls` custom element: audio playback control, play/pause/loading icons, and input widgets for choir, part, and bar selection. It manages an HTML5 `Audio` element and synchronises playback position with the global bar state via `getBarFromTime` and `getTimeFromBar`. It also manages focus return for the `Alt+B` bar-jump shortcut via `returnFocusTarget`.

Cross-cutting architecture for audio playback, bar-to-time mapping, and the rAF synchronisation loop has moved to [Architecture-Controls](Architecture-Controls). Per-file specifics remain below.

## Code character

Moderate error proneness. The dominant risk categories are:

- **Async state management:** `play()` schedules a `requestAnimationFrame` loop. A `#isLooping` guard now prevents duplicate loops when `play()` is called while already playing (fixed in #179).
- **DOM lifecycle gaps:** `connectedCallback()` appends DOM without checking for existing children, and event listeners are bound with `.bind(this)` which creates unremovable references.
- **Input validation gaps:** `setBar()` converts input values with `Number()` but does not validate the result, allowing `NaN` to propagate to the audio element and the UI. `#handleControlsChanged()` now validates and clamps bar input (fixed in #184).
- **Focus management:** The rAF loop updates `barinput.value` every frame during playback. Setting `.value` programmatically deselects any selected text in the input. `Alt+B` therefore calls `controls.pause()` before focusing the bar input to prevent selection loss. Focus return after Enter happens in the bar input's `keydown` handler, not in `#handleControlsChanged()`, to avoid race conditions with the `change` event cascade.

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
- **rAF loop deselects bar input text:** During playback, `loop()` sets `barinput.value = String(intbar)` every frame. If the user has text selected in the bar input (for example, after `Alt+B`), this call clears the selection. The fix is to pause before focusing, but any future feature that keeps the bar input focused during playback will hit this issue.
- **Focus return in keydown vs change:** Focus return was originally implemented in `#handleControlsChanged()`, but that method is called both by the `change` event and by the Enter `keydown` handler. If the user clicks away from the bar input (triggering `change`), focus return would steal focus back. The fix moves focus return to the Enter `keydown` handler only, with a guard `document.activeElement === this.barinput`.

## Test coverage

- **File:** `src/test/controls.test.ts`
- **Status:** 21 tests pass (~253ms).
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
- `#handleControlsChanged()` — on every `change` event from the dropdowns or bar input, and on Enter keydown in the bar input.
- `loop()` — once per animation frame during playback (typically 60 Hz).
- `setReturnFocus()` — called by `index.ts` before focusing the bar input on `Alt+B`.
- Enter `keydown` focus return — called after `#handleControlsChanged()` when Enter is pressed in the bar input.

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

### 6. returnFocusTarget is a public field

**Location:** Line 28 (added in #95).

`returnFocusTarget: Element | null = null` is a public instance field. The only legitimate external caller is `index.ts` via `setReturnFocus()`. The field itself should not be directly readable or settable from outside the class.

**Recommended fix:** rename to `#returnFocusTarget` and update the reference inside the Enter `keydown` handler accordingly. `setReturnFocus()` stays public.

### 7. #handleControlsChanged is declared async with no await

**Location:** Line 168.

`#handleControlsChanged()` is declared `async` but contains no `await` expressions. It executes synchronously and returns a Promise that resolves immediately. The Enter `keydown` handler calls it without `await`, which is currently correct but relies on this synchronous behaviour. If an `await` is added inside `#handleControlsChanged()` in future, the focus-return logic that follows the call would execute before the bar update completes, causing a subtle ordering bug.

**Recommended fix:** remove the `async` keyword. This makes the synchronous contract explicit and safe.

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
- Workbench #60 — Audio load failure handling
- Workbench #61 — setBar() accepts out-of-range bar values
