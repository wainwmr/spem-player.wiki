- **Generated:** 2026-05-14 12:36 UTC
- **Updated:** 2026-05-16 14:43 local
- **Commit:** 5ac2f9b
- **Target file hash:** 97d83d8b43ed03903a73de9760541885

## File-level summary

`index.ts` (462 lines) is the application entry point and central state hub. It defines the global `current: State` object, wires events between five custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`, and a splitter), handles keyboard input, and manages URL parameter parsing on load.

**Architecture:**

- Top-level DOM queries at module load time (lines 24-40) cast elements to their custom element types with `as`.
- `current: State` is a mutable global holding recording, viewmode, period, choir, part, bar, and status.
- State changes flow through `setChoir()`, `setPart()`, `setBar()`, `setRecording()`, and `toggleScore()` / `toggleDark()`, which update component attributes. Components react via `attributeChangedCallback` and fire custom events back to `index.ts`.
- `init()` attaches all event listeners on `window.load`.
- `keyboardTapped()` handles WASD, digits 1-8, arrow keys, Enter, Space, and modifier combinations. ArrowRight and ArrowLeft with `Alt` move by 0.0625 of a bar.

**Recent changes:** Arrow key navigation now supports fractional bar increments when `Alt` is held. The old `HDSQTIME` hack was replaced with explicit 0.0625 increments. Added `Alt+B` shortcut to focus the bar input field for fast bar jumping ([#95](https://github.com/wainwmr/spem-player/issues/95)). The `.control` guard now allows Alt combinations through so that `Alt+B` works even when focus is on a control widget. Focus return after Enter filters out `document.body` and `document.documentElement` because `focus()` on those elements is a no-op in Chromium. Removed deprecated `e.keyCode === 229` IME composition fallback; `isComposing` is sufficient in all modern browsers ([#276](https://github.com/wainwmr/spem-player/issues/276)).

## Code character

Moderate error proneness for an entry point. The dominant risk categories are:

- **State sync fragility:** `setBar()` does not guard against unchanged values, causing unnecessary attribute updates across all components.
- **DOM lifecycle gaps:** `init()` attaches listeners without guarding against duplicate calls. DOM queries use type casts that suppress null errors.
- **Input validation gaps:** `parseURL()` does not validate numeric parameters, allowing `NaN` to propagate to global state.
- **Keyboard event complexity:** `keyboardTapped()` handles many key codes with overlapping concerns (arrow keys for both bar navigation and choir selection).
- **Focus return fragility:** `setReturnFocus(document.activeElement)` stores the element that had focus before `Alt+B`. If that element is `document.body` or `<html>`, focus return falls back to `blur()`. Switches (`#darkswitch`, `#scoreswitch`, `#recordingswitch`) and the canvas/score were not focusable until `tabindex="-1"` was added; without it, clicking them left `activeElement` on `body` and focus return could not target them.

Emotional indicators: 11 markers in the file (all mapped to board tickets). No console.logs in the current version. No commented-out code.

## Markers and attack vectors

- **Mapped markers:**
  - Line 60 BUG "can scroll up and down a tiny bit in score" — [#91](https://github.com/wainwmr/spem-player/issues/91).
  - Line 61 BUG "[Violation] Forced reflow while executing JavaScript took 36ms" — [#92](https://github.com/wainwmr/spem-player/issues/92).
  - Line 67 BUG "loop() never finishes after playing to the end of spem" — [#98](https://github.com/wainwmr/spem-player/issues/98).
  - Lines 58-66 TODOs — [#88](https://github.com/wainwmr/spem-player/issues/88), [#89](https://github.com/wainwmr/spem-player/issues/89), [#90](https://github.com/wainwmr/spem-player/issues/90), [#93](https://github.com/wainwmr/spem-player/issues/93), [#94](https://github.com/wainwmr/spem-player/issues/94), [#95](https://github.com/wainwmr/spem-player/issues/95), [#96](https://github.com/wainwmr/spem-player/issues/96), [#97](https://github.com/wainwmr/spem-player/issues/97).
- **Unmapped markers:** None.
- **Placeholder:** None.
- **NaN propagation from parseURL:** `Number(parm[1])` for `bar` and `choir` produces `NaN` for non-numeric strings. `NaN` propagates to `current.bar` and `current.choir`, breaking components. Attack vector: navigate to `?bar=abc`.
- **Dark URL parameter ignored:** `parm[0] == "dark"` always sets `dark = true`, ignoring the parameter value. Attack vector: navigate to `?dark=0` and observe dark mode.
- **Ineffective score recording attribute:** `setChoir()` sets `score.setAttribute("recording", String(current.recording))`, but `MusicScore.observedAttributes` does not include `"recording"`. The attribute is written to the DOM but never processed by the component. Attack vector: toggle recording to CotE without changing choir, then inspect `music-score.recording`; it remains 0.
- **keyboardTapped return value:** When `e` is undefined, the function returns itself instead of `undefined`. Attack vector: call `keyboardTapped(undefined)` and observe a function object returned.
- **Alt+B blocked on play button:** The play button (`#playpausebutton`) has class `control`, so the guard blocked `Alt+B` when focus was on it. The guard condition was changed to `classes.includes("control") && !e.altKey` so Alt combinations bypass it. This also means `Alt+B` works from any control input (choir select, part select, bar input).
- **Focus return to non-focusable elements:** Before `tabindex="-1"` was added to `<music-canvas>` and `<music-score>`, clicking on them did not change `document.activeElement`. `setReturnFocus()` stored `document.body`, which was filtered to `null`, so Enter only blurred the bar input instead of returning focus to the canvas/score.

## Test coverage

- **File:** `src/test/main.test.ts` (integration tests only).
- **Status:** 2 tests pass.
- **Coverage:** 56.81% statements, 38.65% branches, 53.84% functions, 58.85% lines.
- **Untested paths:** URL parsing, splitter drag logic, dark mode toggle, recording toggle, and help modal. Keyboard handlers are now partially covered by `src/test/keyboard.test.ts` (10 tests) and `e2e/keyboard-bar-jump.spec.ts` (11 scenarios across Chromium, Firefox, and WebKit).

**Must test:**

- `parseURL()` with invalid or missing parameters.
- `parseURL()` with `?dark=0`.
- `setRecording()` updates score recording attribute (once MusicScore observes it).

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

**Location:** Line 212.

```typescript
if (e === undefined || e.target === null) {
  return keyboardTapped;
}
```

This returns the function object instead of `undefined`. Callers do not use the return value, so it is benign, but it violates the implicit void contract.

**Recommended fix:** change to `return;`.

### 2. setChoir and setRecording are async with no await

**Location:** Lines 91 and 369.

Both functions are declared `async` but contain no `await` expressions. This creates unnecessary Promise wrapping.

**Recommended fix:** remove the `async` keyword from both functions.

### 3. setBar updates components even when unchanged

**Location:** Lines 127-145.

`setBar()` does not check whether the new bar equals `current.bar` before setting attributes. In contrast, `setChoir()` and `setPart()` both early-return when the value is unchanged. Unnecessary attribute writes trigger `attributeChangedCallback` cascades in all three components.

**Recommended fix:** add an early-return guard after the clamping logic:

```typescript
if (current.bar === b) {
  return;
}
```

### 4. DOM queries cast without null checks

**Location:** Lines 24-40.

```typescript
const score = document.querySelector("music-score") as MusicScore;
```

If any custom element is missing from the DOM, the cast suppresses the TypeScript error but the variable is `null` at runtime.

**Recommended fix:** add null checks after each query and throw a descriptive error if an expected element is missing.

### 5. init() can accumulate duplicate event listeners

**Location:** Lines 412-463.

`init()` attaches 10+ event listeners. It is called once on `window.load`, but there is no guard preventing it from being called again.

**Recommended fix:** add a module-level boolean flag (`let initialised = false;`) and return early from `init()` if already true.

### 6. parseURL uses var instead of let/const

**Location:** Lines 151-157.

`parseURL` declares local variables with `var`. The rest of the file uses `let` and `const`.

**Recommended fix:** replace `var` with `let` or `const`.

### 7. setRecording does not update score attribute

**Location:** Lines 369-377.

`setRecording()` updates `controls` but not `score`. If `MusicScore` is fixed to observe `"recording"`, `setRecording()` must also update the score attribute.

**Recommended fix:** add `score.setAttribute("recording", String(current.recording));` inside `setRecording()` and remove it from `setChoir()`.

## Investigation items

### A. touchmove bound to handleCanvasClick

**Investigation document:** `scripts/investigations/index.ts-touchmove-bound-to-handlecanvasclick.md` (status: unprocessed)

**Location:** Line 448.

`canvas.addEventListener("music-canvas-touchmove", handleCanvasClick)` fires on every touch move event. During a drag gesture this triggers rapid state updates.

**What would confirm this:** use Chrome DevTools to simulate a touch drag on the canvas and count `music-canvas-touchmove` events. If more than one fires per intended selection, throttle or debounce the handler.

## Already tracked

- **[#91](https://github.com/wainwmr/spem-player/issues/91)** — can scroll up and down a tiny bit in score.
- **[#92](https://github.com/wainwmr/spem-player/issues/92)** — Forced reflow while executing JavaScript took 36ms.
- **[#98](https://github.com/wainwmr/spem-player/issues/98)** — loop() never finishes after playing to the end of spem. **Fix in PR #272.**
- **[#176](https://github.com/wainwmr/spem-player/issues/176)** — `getBarFromTime` / `getTimeFromBar` return 0 at final boundary.
- **[#177](https://github.com/wainwmr/spem-player/issues/177)** — Fixed in PR #206.
- **[#235](https://github.com/wainwmr/spem-player/issues/235)** — parseURL sets NaN state when URL bar or choir parameters are non-numeric.
- **[#236](https://github.com/wainwmr/spem-player/issues/236)** — `?dark=0` URL parameter has no effect; page always loads in dark mode.
- **[#237](https://github.com/wainwmr/spem-player/issues/237)** — Score displays ALC choir labels when CotE recording is selected.
- **[#240](https://github.com/wainwmr/spem-player/issues/240)** — ArrowUp and ArrowDown scroll page while changing choir.
- **[#241](https://github.com/wainwmr/spem-player/issues/241)** — parseURL uses ALC intro beats for initial bar when CotE recording requested.
- **[#93](https://github.com/wainwmr/spem-player/issues/93)** / **[#268](https://github.com/wainwmr/spem-player/issues/268)** — TODO at line 62 "minimse SVGs using \<use\> and \<defs\>" removed in PR #284 (pending merge). Marker count will drop from 11 to 10 after merge.
- Workbench #51 — touchmove bound to handleCanvasClick
