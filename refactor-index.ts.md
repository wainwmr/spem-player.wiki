- **Generated:** 2026-05-23 23:22 UTC
- **Updated:** 2026-05-25 15:38 UTC
- **Commit:** 3007812
- **Scope:** index.ts
- **Target file hash:** 74e92d9b8fbd28fd99c51f554b8b9ce6cb9bd32328a45704de23e4d57440d715

## Summary

- Refactor items: 6
- Investigation items: 3
- Bugs filed: 1
- Audited: 2026-05-25

## 1. File-level summary

`index.ts` is the application entry point, state manager, and event wiring layer. It bootstraps the five custom elements (`music-canvas`, `music-canvas-watcher`, `music-controls`, `music-score`), reads URL parameters, attaches global event listeners (keyboard, resize, splitter drag), and mediates state changes between components via `setChoir()`, `setPart()`, `setBar()`, and `setRecording()`.

Consumption path: imported by Vite as the entry module. Executed once per page load. Not imported by other source files.

## 2. Code character

- Mixed `var` and `let`/`const` (lines 60-68, 163-169 use `var`)
- Inline TODO/BUG comments (lines 70-79) serve as an informal backlog
- Event listener wiring in `init()` is dense and linear
- State mutations are direct (`current.choir = c`) rather than via a reducer or store
- `exportedForTesting` only covers feedback functions; core state management is untestable

## 3. Markers and attack vectors

Mapped markers (already on board):

- Line 73: "[Violation] Forced reflow while executing JavaScript took 36ms" → [#92](https://github.com/wainwmr/spem-player/issues/92)
- Line 74: "build: minimse SVGs using <use> and <defs> elements" → [#268](https://github.com/wainwmr/spem-player/issues/268)
- Line 77: "highlight part on score?" → [#96](https://github.com/wainwmr/spem-player/issues/96)
- Line 78: "Add lyrics to footer" → [#97](https://github.com/wainwmr/spem-player/issues/97)

Unmapped markers:

- Line 72: "BUG: can scroll up and down a tiny bit in score"
- Line 79: "BUG: loop() never finishes after playing to the end of spem"
- Line 70: "TODO: Change dark mode to moon/sun icons"
- Line 71: "TODO: Better font/graphic for Spem Player title"
- Line 75: "TODO: build: generate SVG from lilypond as part of build process"
- Line 76: "TODO: CMD-B to type in bar number"

Attack vectors from unmapped markers and code review:

- `music-canvas-touchstart` and `music-canvas-touchend` both bind to
  `handleCanvasClick`, causing duplicate state updates on every tap
- `keyboardTapped` returns the function reference on null target
- `setBar(NaN)` propagates NaN through state because clamping checks return false for NaN
- `parseURL` local `recording` shadows the URL-parsed value for intro beats
- `parseURL` splits parameters on `"="`, truncating values that contain embedded `"="`

## 4. Test coverage

`main.test.ts` covers only DOM presence assertions (2 tests, many commented-out stubs). Core functions (`setChoir`, `setPart`, `setBar`, `parseURL`, `keyboardTapped`) are not exported and have no unit tests.

Coverage run on `main.test.ts` reports 0% for `index.ts` (the file is not instrumented because it is not imported by the test suite).

- Must: export core state functions for unit testing
- Should: add tests for `parseURL` with valid and invalid parameters
- Skip: e2e coverage of keyboard shortcuts (already covered by `keyboard.test.ts`)

## 5. Call frequency

- `init()` runs once per page load
- `keyboardTapped` runs on every `keydown` event (high frequency during use)
- `handleControlChange` runs on every state change from any component
- `handleCanvasClick` runs on every canvas click/touch event
- `setBar` runs on every bar change (including during playback via the rAF loop)

## 6. Static analysis findings

- ~~`keyboardTapped` line 224: `return keyboardTapped;` should be `return;` (returns function reference instead of void). Confirmed by code read; no probe needed.~~ *(Fixed in [#404](https://github.com/wainwmr/spem-player/pull/404).)*
- `parseURL` line 166: uses local `recording` (default 0) instead of parsed `r` for intro beats. Confirmed by probe `probe-index-parseurl.cjs`.
- `parseURL` lines 174, 179: `Number(parm[1])` produces NaN for non-numeric input without validation
- `parseURL` line 171: `parm[i].split("=")` truncates values containing embedded `"="`
- `handleControlChange` line 213-215: no validation of `pos.choir`, `pos.part`, `pos.bar` before calling setters
- `setRecording` line 465-473: does not propagate recording change to `music-score` or `music-canvas`
- `parseURL` line 180: `dark = true` ignores the parameter value entirely. Confirmed by probe `probe-index-dark-param.cjs`.

## 7. Refactor items

1. Replace `var` with `let`/`const` in `parseURL` and `current` declaration
2. ~~Fix `keyboardTapped` return statement (line 224: `return keyboardTapped` → `return`)~~ *(Fixed in [#404](https://github.com/wainwmr/spem-player/pull/404). Auto-repeat suppression also added: new `REPEAT_EXEMPT_KEYS` Set sits alongside `SCROLL_KEYS` and uses the same default-deny + named-Set pattern; any future `HandledKeyCode` / `SeekKey` branded-type refactor — tracked as Workbench [#274](https://github.com/wainwright1000/spem-tools/issues/274) — will need to fold in one extra Set.)*
3. Add input validation to `handleControlChange` (guard against NaN and out-of-range values)
4. Expand `exportedForTesting` to include `setChoir`, `setPart`, `setBar`, `parseURL`, `keyboardTapped` for unit testing

5. Replace `parm[i].split("=")` with a split that limits to 2 parts
   (`parm[i].split(/=(.*)/)`) to preserve values containing `"="`

6. `helpIcon` lacks null guard

   **Location:** Lines 45, 53, 61.

   `feedbackIcon` is guarded with `if (feedbackIcon)` before setting `innerHTML`,
   but `helpIcon` is unguarded:

   ```typescript
   const helpIcon = document.getElementById("help-icon") as HTMLElement;
   helpIcon.innerHTML = helpSvg;
   helpIcon.setAttribute("tabindex", "-1");
   ```

   If the `#help-icon` element is removed from `index.html` or renamed, the
   application crashes on load with "Cannot set properties of null". This is
   inconsistent with the defensive pattern used for `feedbackIcon`.

   **Recommended fix:** guard `helpIcon` the same way as `feedbackIcon`:
   `if (helpIcon) { helpIcon.innerHTML = helpSvg; helpIcon.setAttribute("tabindex", "-1"); }`

## 8. Investigation items

1. **setRecording propagation gap**

   `setRecording()` updates `controls` but not `score` or `canvas`. This means toggling recording does not update score labels or canvas state. May be the root cause of [#237](https://github.com/wainwmr/spem-player/issues/237) (score displays ALC labels when CotE is selected). Verify whether `score.setAttribute("recording", ...)` and `canvas.setAttribute("recording", ...)` are missing or intentionally omitted.

   **Resolved 2026-05-28:** Bug. `setRecording()` omits `score.setAttribute("recording", ...)` and `canvas.setAttribute("recording", ...)`, inconsistent with `setChoir()`, `setPart()`, and `setBar()`. Additionally, `MusicScore.observedAttributes` does not include `"recording"`, so the score never reacts to recording changes even if propagated. This is the root cause of ticket [#237](https://github.com/wainwmr/spem-player/issues/237) (score displays ALC labels when CotE is selected after initial load). Item [#182](https://github.com/wainwright1000/spem-tools/issues/182).

2. **loop() never finishes comment**

   Line 79 comment: "BUG: loop() never finishes after playing to the end of spem". The loop is in `MusicControls.ts`, not `index.ts`. Verify whether the `#isLooping` guard or the rAF termination logic is at fault, and whether an existing ticket tracks this.

   **Resolved 2026-05-28:** Bug (regression). Commit `0ee9d82` originally fixed #98 by adding an `ended` event listener and rAF cancellation. PR #175 (commit `451ee0e`) accidentally removed all of these changes. On current `main`, neither `MusicControls.ts` nor `MusicCanvas.ts` has `ended` handling or rAF cancellation. Filed as board ticket [#402](https://github.com/wainwmr/spem-player/issues/402). Item [#183](https://github.com/wainwright1000/spem-tools/issues/183).

3. **URL parameter split on "="**

   `parseURL` splits each parameter on `"="` without limiting the number of parts.
   A value such as `?message=hello=world` is truncated to `"hello"`. This is an
   edge case for manually constructed URLs. Evaluate whether `URLSearchParams`
   should replace the hand-rolled parser.

   Item [#213](https://github.com/wainwright1000/spem-tools/issues/213)

## 9. Already tracked

Board tickets:

- [#92](https://github.com/wainwmr/spem-player/issues/92) (Todo) — Forced reflow violation
- [#235](https://github.com/wainwmr/spem-player/issues/235) (Todo) — parseURL NaN state
- [#236](https://github.com/wainwmr/spem-player/issues/236) (Todo) — ?dark=0 has no effect
- [#240](https://github.com/wainwmr/spem-player/issues/240) (Todo) — ArrowUp/ArrowDown scroll page
- [#241](https://github.com/wainwmr/spem-player/issues/241) (Todo) — parseURL uses ALC intro beats for CotE
- [#10](https://github.com/wainwmr/spem-player/issues/10) (Todo) — Space/arrows on iPad wiggle page
- [#317](https://github.com/wainwmr/spem-player/issues/317) (In Progress) — Touch drag on canvas triggers rapid state updates — fixed in 799f9ed
- [#402](https://github.com/wainwmr/spem-player/issues/402) (Todo) — Regression: audio ended fix from #98 accidentally reverted by PR #175

Workbench items:

- Item [#156](https://github.com/wainwright1000/spem-tools/issues/156) — (closed — completed) config.choirs[0] hardcoding
- Item [#182](https://github.com/wainwright1000/spem-tools/issues/182) — (closed — completed) setRecording does not propagate to score or canvas
- Item [#183](https://github.com/wainwright1000/spem-tools/issues/183) — (closed — completed) loop() never finishes after playing to end
- Item [#213](https://github.com/wainwright1000/spem-tools/issues/213) — (Todo) index.ts: URL parameter split on '=' truncates values containing '='
