# Refactor Report — index.ts

- **Generated:** 2026-05-14 12:36 UTC
- **Updated:** 2026-05-19 21:05 UTC
- **Commit:** c0b846e
- **Target file hash:** 4363c00e93278ee43bf7402c983e043c19412d97b152dcbae8cca8dbf21c637c

## Summary

- Refactor items: 11
- Investigation items: 1
- Bugs filed: 0
- Audited: 2026-05-19

## File-level summary

`index.ts` (627 lines) is the application entry point and central state hub. It
defines the global `current: State` object, wires events between five custom
elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`,
and a splitter), handles keyboard input, and manages URL parameter parsing on load.

**Architecture:**

- Top-level DOM queries at module load time (lines 25-49) cast elements to their
custom element types with `as`.
- `current: State` is a mutable global holding recording, viewmode, period, choir,
part, bar, and status.
- State changes flow through `setChoir()`, `setPart()`, `setBar()`, `setRecording()`,
and `toggleScore()` / `toggleDark()`, which update component attributes.
Components react via `attributeChangedCallback` and fire custom events back to
`index.ts`.
- `init()` attaches all event listeners on `window.load`.
- `keyboardTapped()` handles WASD, digits 1-8, arrow keys, Enter, Space, and
modifier combinations. ArrowRight and ArrowLeft with `Alt` move by 0.0625 of a bar.

**Recent changes:** Feedback modal added (#175). `feedback.svg` injected into
`#feedback-icon`. `KeyF` shortcut opens feedback modal. `updateDarkIcon()` toggles
moon/sun SVG display attributes.

## Code character

Moderate error proneness for an entry point. The dominant risk categories are:

- **State sync fragility:** `setBar()` does not guard against unchanged values,
causing unnecessary attribute updates across all components.
- **DOM lifecycle gaps:** `init()` attaches listeners without guarding against
duplicate calls. DOM queries use type casts that suppress null errors.
- **Input validation gaps:** `parseURL()` does not validate numeric parameters,
allowing `NaN` to propagate to global state.
- **Keyboard event complexity:** `keyboardTapped()` handles many key codes with
overlapping concerns.
- **ALC hardcoding:** `setChoir()` uses `config.choirs[0].length - 1` instead of
`config.choirs[current.recording].length - 1`.

Emotional indicators: 10 markers in the file (all mapped to board tickets).
No console.logs in the current version. No commented-out code.

## Markers and attack vectors

- **Mapped markers:**
  - Line 72 BUG "can scroll up and down a tiny bit in score" — #91.
  - Line 73 BUG "[Violation] Forced reflow while executing JavaScript took 36ms" — #92.
  - Line 79 BUG "loop() never finishes after playing to the end of spem" — #98.
  - Lines 70-78 TODOs — #88, #89, #90, #93, #94, #95, #96, #97.
- **Unmapped markers:** None.
- **NaN propagation from parseURL:** `Number(parm[1])` for `bar` and `choir`
produces `NaN` for non-numeric strings. Attack vector: navigate to `?bar=abc`.
- **Dark URL parameter ignored:** `parm[0] == "dark"` always sets `dark = true`,
ignoring the parameter value. Attack vector: navigate to `?dark=0`.
- **Ineffective score recording attribute:** `setChoir()` sets
`score.setAttribute("recording", String(current.recording))`, but
`MusicScore.observedAttributes` does not include `"recording"`.
- **keyboardTapped return value:** When `e` is undefined, the function returns
itself instead of `undefined`. Attack vector: call `keyboardTapped(undefined)`.

## Test coverage

- **File:** `src/test/main.test.ts` (integration tests only).
- **Status:** 2 tests pass.
- **Coverage:** `index.ts` does not appear in the Vitest coverage report for
`main.test.ts`. The test file imports custom element classes directly, not
`index.ts`, so the entry point is effectively untested.
- **Untested paths:** URL parsing, splitter drag logic, dark mode toggle,
recording toggle, help modal, feedback form, keyboard handlers, state setters.

**Must test:**

- `parseURL()` with invalid or missing parameters.
- `parseURL()` with `?dark=0`.
- `setRecording()` updates score recording attribute (once MusicScore observes it).
- `setChoir()` with recording-dependent choir counts.

**Should test:**

- `keyboardTapped()` with target elements that have `.control` class.
- `init()` called twice to verify listener duplication.
- Feedback form submission success and error paths.

**Skip:**

- Splitter drag logic — requires real mouse events and layout.
- Dark mode toggle — visual regression, not logic error.

## Call frequency

- `init()` — once on `window.load`.
- `parseURL()` — once during `init()`.
- `setChoir()` / `setPart()` / `setBar()` / `setRecording()` — on every user
interaction and URL parameter change.
- `keyboardTapped()` — on every `keydown` event.
- `handleControlChange()` — on every `music-controls-changed` or
`music-score-click` event.
- `handleCanvasClick()` — on every `music-canvas-click`, `touchstart`, or
`touchmove` event.
- `handleAudioPlaying()` / `handleAudioPaused()` — on every play/pause state change.
- `toggleDark()` / `toggleScore()` / `toggleRecording()` — on user click.

## Refactor items

### 1. keyboardTapped returns itself instead of undefined

**Location:** Line 224.

```typescript
if (e === undefined || e.target === null) {
  return keyboardTapped;
}
```

This returns the function object instead of `undefined`. Callers do not use the
return value, so it is benign, but it violates the implicit void contract.

**Recommended fix:** change to `return;`.

### 2. setChoir and setRecording are async with no await

**Location:** Lines 103 and 465.

Both functions are declared `async` but contain no `await` expressions. This
creates unnecessary Promise wrapping.

**Recommended fix:** remove the `async` keyword from both functions.

### 3. setBar updates components even when unchanged

**Location:** Lines 139-157.

`setBar()` does not check whether the new bar equals `current.bar` before setting
attributes. In contrast, `setChoir()` and `setPart()` both early-return when the
value is unchanged. Unnecessary attribute writes trigger
`attributeChangedCallback` cascades in all three components.

**Recommended fix:** add an early-return guard after the clamping logic:

```typescript
if (current.bar === b) {
  return;
}
```

### 4. DOM queries cast without null checks

**Location:** Lines 25-49.

```typescript
const score = document.querySelector("music-score") as MusicScore;
```

If any custom element is missing from the DOM, the cast suppresses the
TypeScript error but the variable is `null` at runtime.

**Recommended fix:** add null checks after each query and throw a descriptive
error if an expected element is missing.

### 5. init() can accumulate duplicate event listeners

**Location:** Lines 508-620.

`init()` attaches 15+ event listeners. It is called once on `window.load`, but
there is no guard preventing it from being called again.

**Recommended fix:** add a module-level boolean flag (`let initialised = false;`)
and return early from `init()` if already true.

### 6. parseURL uses var instead of let/const

**Location:** Lines 163-169.

`parseURL` declares local variables with `var`. The rest of the file uses `let`
and `const`.

**Recommended fix:** replace `var` with `let` or `const`.

### 7. setRecording does not update score attribute

**Location:** Lines 465-477.

`setRecording()` updates `controls` but not `score`. If `MusicScore` is fixed to
observe `"recording"`, `setRecording()` must also update the score attribute.
`setChoir()` currently sets the score recording attribute as a side effect,
which is the wrong place for it.

**Recommended fix:** add `score.setAttribute("recording", String(current.recording));`
inside `setRecording()` and remove it from `setChoir()`.

### 8. setChoir hardcodes ALC array length

**Location:** Line 107.

```typescript
current.choir = Math.min(Math.max(0, c), config.choirs[0].length - 1);
```

This uses `config.choirs[0]` (ALC) regardless of the current recording. If a
future recording has a different choir count, the clamp would be wrong.

**Recommended fix:** use `config.choirs[current.recording].length - 1`.

### 9. keyboardTapped still uses deprecated e.keyCode

**Location:** Line 243.

```typescript
if (e.isComposing || e.keyCode === 229) {
```

The `keyCode` property is deprecated. The `Architecture-Controls` page claims
this was removed in #276, but the code still contains it.

**Recommended fix:** rely on `e.isComposing` alone, or use `e.code === "Process"`
as a fallback.

### 10. Feedback form fetch has no timeout or abort controller

**Location:** Lines 606-616.

The `fetch()` call for feedback submission has no timeout. On a slow or
unavailable network, the promise may hang indefinitely.

**Recommended fix:** add an `AbortController` with a timeout (for example,
5 seconds) and handle the `AbortError` in the catch block.

### 11. updateDarkIcon queries DOM on every toggle

**Location:** Lines 433-441.

`updateDarkIcon()` calls `document.getElementById("moon-icon")` and
`document.getElementById("sun-icon")` every time the theme changes. These
elements are static after initialisation.

**Recommended fix:** cache the element references after first query, or query
once during `init()`.

## Investigation items

### A. touchmove bound to handleCanvasClick

**Investigation document:** `scripts/investigations/index.ts-touchmove-bound-to-handlecanvasclick.md` (status: unprocessed)

**Location:** Line 544.

`canvas.addEventListener("music-canvas-touchmove", handleCanvasClick)` fires on
every touch move event. During a drag gesture this triggers rapid state updates.

**What would confirm this:** use Chrome DevTools to simulate a touch drag on the
canvas and count `music-canvas-touchmove` events. If more than one fires per
intended selection, throttle or debounce the handler.

## Already tracked

- [#91](https://github.com/wainwmr/spem-player/issues/91) — (closed — completed) can scroll up and down a tiny bit in score.
- [#92](https://github.com/wainwmr/spem-player/issues/92) — (Todo) Forced reflow while executing JavaScript took 36ms.
- [#98](https://github.com/wainwmr/spem-player/issues/98) — (closed — completed) loop() never finishes after playing to the end of spem. Fix in PR [#272](https://github.com/wainwmr/spem-player/issues/272).
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (Todo) `getBarFromTime` / `getTimeFromBar` return 0 at final boundary.
- [#177](https://github.com/wainwmr/spem-player/issues/177) — (closed — completed) Fixed in PR [#206](https://github.com/wainwmr/spem-player/issues/206).
- [#235](https://github.com/wainwmr/spem-player/issues/235) — (Todo) parseURL sets NaN state when URL bar or choir parameters are non-numeric.
- [#236](https://github.com/wainwmr/spem-player/issues/236) — (Todo) `?dark=0` URL parameter has no effect; page always loads in dark mode.
- [#237](https://github.com/wainwmr/spem-player/issues/237) — (Todo) Score displays ALC choir labels when CotE recording is selected.
- [#240](https://github.com/wainwmr/spem-player/issues/240) — (Todo) ArrowUp and ArrowDown scroll page while changing choir.
- [#241](https://github.com/wainwmr/spem-player/issues/241) — (Todo) parseURL uses ALC intro beats for initial bar when CotE recording requested.
- [#93](https://github.com/wainwmr/spem-player/issues/93) — (closed — completed) TODO at line 74 removed in PR #284 (pending merge). Marker count dropped from 11 to 10 after merge.
- [#268](https://github.com/wainwmr/spem-player/issues/268) — build: deduplicate SVG paths with `<defs>` and `<use>` to reduce file size (Review).
- Item [#51](https://github.com/wainwright1000/spem-tools/issues/51) — (Todo) touchmove bound to handleCanvasClick
