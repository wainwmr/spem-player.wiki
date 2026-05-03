# Refactor Report: index.ts

- **Generated:** 2026-05-02
- **Commit:** b01ef22
- **Target file hash:** 5a9ede6aa582ae6d04fec79d9fe4c392da21707e

## File Summary

`index.ts` (458 lines) is the application entry point and central state hub. It defines the global `current: State` object, wires events between five custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`, and a splitter), handles keyboard input, and manages URL parameter parsing on load.

**Architecture:**

- Top-level DOM queries at module load time (lines 21-34) cast elements to their custom element types with `as`.
- `current: State` is a mutable global holding recording, viewmode, period, choir, part, bar, and status.
- State changes flow through `setChoir()`, `setPart()`, `setBar()`, `setRecording()`, and `toggleScore()` / `toggleDark()`, which update component attributes. Components react via `attributeChangedCallback` and fire custom events back to `index.ts`.
- `init()` attaches all event listeners on `window.load`.
- `keyboardTapped()` handles WASD, digits 1-8, arrow keys, Enter, Space, and modifier combinations.

**Coverage:**

No direct test file exists for `index.ts`. It is exercised only through integration tests of other modules and manual browser testing. All state-transition and keyboard paths are uncovered.

## Refactor Items

### 1. keyboardTapped returns itself instead of undefined

Line 212: when `e === undefined || e.target === null`, the function returns `keyboardTapped` (the function object) instead of `undefined` or a bare `return`.

```typescript

if (e === undefined || e.target === null) {
  return keyboardTapped;
}

```

This is a latent type error. Callers do not use the return value, so it is benign in current code, but it violates the function's implicit void contract and could mislead future maintenance.

**Recommended fix:** change to `return;`.

### 2. setChoir and setRecording are async with no await

`setChoir` (line 85) and `setRecording` (line 363) are declared `async` but contain no `await` expressions. This creates unnecessary Promise wrapping and may mislead callers into thinking these functions perform async work.

**Recommended fix:** Remove the `async` keyword from both functions. If async behaviour is added later (e.g. lazy loading), reintroduce it then.

### 3. setBar updates components even when unchanged

`setBar` (lines 122-141) does not check whether the new bar equals `current.bar` before setting attributes. In contrast, `setChoir` (line 86) and `setPart` (line 105) both early-return when the value is unchanged. Unnecessary attribute writes trigger `attributeChangedCallback` cascades in all three components.

**Recommended fix:** Add an early-return guard:

```typescript

if (current.bar === b) {
  return;
}

```

This should be done after the clamping logic, not before.

### 4. DOM queries cast without null checks

Lines 22-25 cast `querySelector` results with `as`:

```typescript

const score = document.querySelector("music-score") as MusicScore;
const splitter = document.querySelector(".splitter") as HTMLDivElement;
const canvas = document.querySelector("music-canvas") as MusicCanvas;
const controls = document.querySelector("music-controls") as MusicControls;

```

If any custom element is missing from the DOM (e.g. due to a build error or template change), the cast suppresses the TypeScript error but the variable is `null` at runtime. The first access will throw a TypeError.

`container` (line 21) is not cast and is guarded with optional chaining at line 73, but the other four are not.

**Recommended fix:** Add null checks after each query and throw a descriptive error if an expected element is missing. This turns a late null-deref crash into an early, diagnosable failure.

### 5. init() can accumulate duplicate event listeners

`init()` (lines 408-441) attaches 10+ event listeners. It is called once on `window.load`, but there is no guard preventing it from being called again. A second call would duplicate every listener, causing handlers to fire twice.

**Recommended fix:** Add a module-level boolean flag (`let initialised = false;`) and return early from `init()` if already true.

## Investigation Items

### A. Dark mode toggle asymmetry with setColorScheme

`toggleDark()` (lines 338-347) toggles `light-theme` when `prefersDarkScheme` is true, or `dark-theme` when false. `setColorScheme()` (lines 444-458) adds or removes `dark-theme` based on the media query but never touches `light-theme`.

This asymmetry means the two functions can leave `document.body` in inconsistent states. For example, if the user toggles dark mode and then the system preference changes, `setColorScheme()` may not correctly revert the manual toggle because it does not clear the `light-theme` class.

**What would confirm this:** Force a `prefers-color-scheme` change event after manually toggling dark mode and inspect the class list. If both `dark-theme` and `light-theme` are present, or neither is, the toggle logic is broken.

### B. touchmove bound to handleCanvasClick

Line 427: `canvas.addEventListener("music-canvas-touchmove", handleCanvasClick as (e: Event) => void);`

`handleCanvasClick` calls `setChoir`, `setPart`, and `setBar` on every touch move event. During a drag gesture this fires repeatedly, causing rapid state updates and potential performance issues.

**What would confirm this:** Use Chrome DevTools to simulate a touch drag on the canvas and count `music-canvas-touchmove` events. If more than one fires per intended selection, throttle or debounce the handler.

### C. HDSQTIME hack in arrow key handlers

Lines 297 and 302:

```typescript

setBar(Math.floor(current.bar + HDSQTIME) + 1); // ArrowRight
setBar(Math.floor(current.bar + HDSQTIME) - 1); // ArrowLeft

```

`HDSQTIME` is `0.05` and is described in `common.ts` as "HACK: needs to be time of a 64th note". It is added before flooring to handle fractional bar positions (the intro bar has fewer beats than a full bar). The logic is opaque: it assumes `current.bar + 0.05` will always round to the correct integer, which may fail if `current.bar` is already near an integer boundary from `getBarFromTime` interpolation.

**What would confirm this:** Test ArrowLeft/ArrowRight navigation at every boundary in the piece, especially tempo-change boundaries where `getBarFromTime` returns interpolated fractional values. If the bar ever jumps by 2 or stays the same, the floor-plus-offset logic is incorrect.

## Not Included

- Mechanical issues (`var` vs `let`/`const`, dead code, formatting) — Mark is handling via ESLint.
- Bug #176 (`getBarFromTime`/`getTimeFromBar` boundary fallback) — tracked as a board ticket.
- Bug #177 (`setBar` accepts invalid bars 140 and 141) — tracked as a board ticket.
