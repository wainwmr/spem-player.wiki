# Refactor Report: index.ts

- **Generated:** 2026-05-04
- **Commit:** 9b6bc37
- **Target file hash:** a5a0e008c930ceacc6856dfb3475d55b25d69131

## File-level summary

`index.ts` (429 lines) is the application entry point and central state hub. It defines the global `current: State` object, wires events between five custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`, and a splitter), handles keyboard input, and manages URL parameter parsing on load.

**Architecture:**

- Top-level DOM queries at module load time (lines 21-34) cast elements to their custom element types with `as`.
- `current: State` is a mutable global holding recording, viewmode, period, choir, part, bar, and status.
- State changes flow through `setChoir()`, `setPart()`, `setBar()`, `setRecording()`, and `toggleScore()` / `toggleDark()`, which update component attributes. Components react via `attributeChangedCallback` and fire custom events back to `index.ts`.
- `init()` attaches all event listeners on `window.load`.
- `keyboardTapped()` handles WASD, digits 1-8, arrow keys, Enter, Space, and modifier combinations.

**Recent changes:** dark mode logic was significantly refactored. The `setColorScheme()` function and `prefers-color-scheme` media query listener were removed. The app now defaults to dark mode and toggles only the `light-theme` class.

## Code character

Moderate error proneness for an entry point. The dominant risk categories are:

- **State sync fragility:** `setBar()` does not guard against unchanged values, causing unnecessary attribute updates across all components.
- **DOM lifecycle gaps:** `init()` attaches listeners without guarding against duplicate calls. DOM queries use type casts that suppress null errors.
- **Keyboard event complexity:** `keyboardTapped()` handles many key codes with overlapping concerns (arrow keys for both bar navigation and choir selection).

Emotional indicators: 11 markers in the file (all mapped to board tickets). No console.logs in the current version. No commented-out code.

## Markers and attack vectors

- **Mapped markers:**
  - Line 54 BUG "can scroll up and down a tiny bit in score" — [#91](https://github.com/wainwmr/spem-player/issues/91).
  - Line 55 BUG "[Violation] Forced reflow while executing JavaScript took 36ms" — [#92](https://github.com/wainwmr/spem-player/issues/92).
  - Line 61 BUG "loop() never finishes after playing to the end of spem" — [#98](https://github.com/wainwmr/spem-player/issues/98).
  - Lines 52-60 TODOs — [#88](https://github.com/wainwmr/spem-player/issues/88), [#89](https://github.com/wainwmr/spem-player/issues/89), [#90](https://github.com/wainwmr/spem-player/issues/90), [#93](https://github.com/wainwmr/spem-player/issues/93), [#94](https://github.com/wainwmr/spem-player/issues/94), [#95](https://github.com/wainwmr/spem-player/issues/95), [#96](https://github.com/wainwmr/spem-player/issues/96), [#97](https://github.com/wainwmr/spem-player/issues/97).
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Ineffective score recording attribute:** `setChoir()` sets `score.setAttribute("recording", String(current.recording))`, but `MusicScore.observedAttributes` does not include `"recording"`. The attribute is written to the DOM but never processed by the component. Attack vector: toggle recording to CotE without changing choir, then inspect `music-score.recording`; it remains 0.
- **setBar boundary gap:** `setBar()` wraps to 0 only when `b > 141`. Values 140 and 141 pass through as valid. Attack vector: press ArrowRight from bar 139 and observe the bar indicator shows 140 instead of wrapping to 0.
- **keyboardTapped return value:** When `e` is undefined, the function returns itself instead of `undefined`. Attack vector: call `keyboardTapped(undefined)` and observe a function object returned.
- **parseURL NaN propagation:** URL parameters for `bar`, `choir`, and `part` are passed through `Number()` without validation. Non-numeric strings produce `NaN`, which propagates to `current` state and component attributes. Attack vector: navigate to `?bar=abc` and observe the bar input displays "NaN".

## Test coverage

- **File:** `src/test/main.test.ts` (integration tests only).
- **Status:** 2 tests pass.
- **Coverage:** No direct coverage for `index.ts`. The file is exercised only through integration tests of dependent modules.
- **Untested paths:** All keyboard handlers, URL parsing, splitter drag logic, dark mode toggle, recording toggle, and help modal.

**Must test:**

- `setBar()` boundary wrapping at 139/140/141.
- `parseURL()` with invalid or missing parameters.

**Should test:**

- `keyboardTapped()` with target elements that have `.control` class.
- `init()` called twice to verify listener duplication.

**Skip:**

- Splitter drag logic — requires real mouse events and layout.
- Dark mode toggle — visual regression, not logic error.

## Call frequency

- `init()` — once on `window.load`.
- `parseURL()` — once during `init()`.
- `setChoir()` / `setPart()` / `setBar()` / `setRecording()` — on every user interaction and URL parameter change.
- `keyboardTapped()` — on every `keydown` event.
- `handleControlChange()` — on every `music-controls-changed` or `music-score-click` event.
- `handleCanvasClick()` — on every `music-canvas-click`, `touchstart`, or `touchmove` event.
- `handleAudioPlaying()` / `handleAudioPaused()` — on every play/pause state change.
- `toggleDark()` / `toggleScore()` / `toggleRecording()` — on user click.

## Refactor items

### 1. keyboardTapped returns itself instead of undefined

**Location:** Line 213.

```typescript
if (e === undefined || e.target === null) {
  return keyboardTapped;
}
```

This returns the function object instead of `undefined`. Callers do not use the return value, so it is benign, but it violates the implicit void contract.

**Recommended fix:** change to `return;`.

### 2. setChoir and setRecording are async with no await

**Location:** Lines 85 and 357.

Both functions are declared `async` but contain no `await` expressions. This creates unnecessary Promise wrapping.

**Recommended fix:** remove the `async` keyword from both functions.

### 3. setBar updates components even when unchanged

**Location:** Lines 122-141.

`setBar()` does not check whether the new bar equals `current.bar` before setting attributes. In contrast, `setChoir()` and `setPart()` both early-return when the value is unchanged. Unnecessary attribute writes trigger `attributeChangedCallback` cascades in all three components.

**Recommended fix:** add an early-return guard after the clamping logic:

```typescript
if (current.bar === b) {
  return;
}
```

### 4. DOM queries cast without null checks

**Location:** Lines 22-25.

```typescript
const score = document.querySelector("music-score") as MusicScore;
```

If any custom element is missing from the DOM, the cast suppresses the TypeScript error but the variable is `null` at runtime.

**Recommended fix:** add null checks after each query and throw a descriptive error if an expected element is missing.

### 5. init() can accumulate duplicate event listeners

**Location:** Lines 401-429.

`init()` attaches 10+ event listeners. It is called once on `window.load`, but there is no guard preventing it from being called again.

**Recommended fix:** add a module-level boolean flag (`let initialised = false;`) and return early from `init()` if already true.

### 6. score recording attribute is not observed

**Location:** Lines 98-99.

`score.setAttribute("recording", String(current.recording))` is set inside `setChoir()`, but `MusicScore.observedAttributes` does not include `"recording"`. The attribute is written to the DOM but never read by the component, which always uses its default `recording: number = 0`.

**Recommended fix:** either add `"recording"` to `MusicScore.observedAttributes` (and ensure CotE SVG filenames exist), or remove the attribute set from `index.ts` if the score is intended to always use ALC filenames.

## Investigation items

### A. touchmove bound to handleCanvasClick

**Location:** Line 418.

`canvas.addEventListener("music-canvas-touchmove", handleCanvasClick)` fires on every touch move event. During a drag gesture this triggers rapid state updates.

**What would confirm this:** use Chrome DevTools to simulate a touch drag on the canvas and count `music-canvas-touchmove` events. If more than one fires per intended selection, throttle or debounce the handler.

### B. HDSQTIME hack in arrow key handlers

**Location:** Lines 297 and 302.

```typescript
setBar(Math.floor(current.bar + HDSQTIME) + 1); // ArrowRight
setBar(Math.floor(current.bar + HDSQTIME) - 1); // ArrowLeft
```

`HDSQTIME` is `0.05` and is described as a hack. The logic assumes `current.bar + 0.05` will always round to the correct integer, which may fail near integer boundaries.

**What would confirm this:** test ArrowLeft/ArrowRight navigation at tempo-change boundaries where `getBarFromTime` returns interpolated fractional values. If the bar ever jumps by 2 or stays the same, the floor-plus-offset logic is incorrect.

## Already tracked

- **[#91](https://github.com/wainwmr/spem-player/issues/91)** — can scroll up and down a tiny bit in score.
- **[#92](https://github.com/wainwmr/spem-player/issues/92)** — Forced reflow while executing JavaScript took 36ms.
- **[#98](https://github.com/wainwmr/spem-player/issues/98)** — loop() never finishes after playing to the end of spem.
- **[#176](https://github.com/wainwmr/spem-player/issues/176)** — `getBarFromTime` / `getTimeFromBar` return 0 at final boundary.
- **[#177](https://github.com/wainwmr/spem-player/issues/177)** — setBar accepts invalid bars 140 and 141.
