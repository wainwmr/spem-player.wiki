- **Generated:** 2026-05-23 23:22 UTC
- **Updated:** 2026-06-11 21:15 UTC
- **Commit:** f72f115
- **Scope:** index.ts
- **Target file hash:** 2214f9e0a72d26b32738b4a526d75d132831b2ae

## Summary

- Refactor items: 9
- Investigation items: 1
- Bugs filed: 4
- Audited: 2026-06-11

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
- ~~`parseURL` line 171: `parm[i].split("=")` truncates values containing embedded `"="`~~ *(Fixed in [#412](https://github.com/wainwmr/spem-player/pull/412); query parsing extracted to `src/ts/url.ts` as `parseURLSearch`, splitting on `indexOf("=")`.)*
- `handleControlChange` line 213-215: no validation of `pos.choir`, `pos.part`, `pos.bar` before calling setters
- `setRecording` line 465-473: does not propagate recording change to `music-score` or `music-canvas`
- `parseURL` line 180: `dark = true` ignores the parameter value entirely. Confirmed by probe `probe-index-dark-param.cjs`.
- `REPEAT_EXEMPT_KEYS` (line 251) omits `ArrowUp`/`ArrowDown`, preventing choir cycling when held. Confirmed by probe `probe-index-keyboard-repeat.cjs`. Filed as [#417](https://github.com/wainwmr/spem-player/issues/417).
- `handleCanvasClick` bound to both `music-canvas-touchstart` and `music-canvas-touchend` (lines 580-586). A single tap fires the handler twice because `MusicCanvas` dispatches both events. Confirmed by probe `probe-touch-double-fire.cjs`. Filed as [#570](https://github.com/wainwmr/spem-player/issues/570).
- ~~`isModifierSeek` (line 258) only checked `Cmd`/`Ctrl`, not `Alt`~~ *(Fixed in PR #482 / commit 818000f.)* The guard now includes `e.altKey` for `ArrowLeft`/`ArrowRight`, making `Alt+Arrow` an explicit app-owned combo that calls `preventDefault`. The misleading comment that claimed "no modifier is held" for plain keys was also corrected.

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

7. IME composition guard uses deprecated `keyCode === 229` fallback

   **Location:** Line 249.

   `keyboardTapped` checks `e.isComposing || e.keyCode === 229` to block shortcuts during IME text composition. `keyCode` is deprecated and may be removed from browsers. When `isComposing` is false/undefined and `keyCode` is undefined (future browser), IME input is not blocked and shortcuts fire during composition.

   **Recommended fix:** rely on `e.isComposing` as the sole guard. The `keyCode === 229` fallback is a legacy compatibility shim that should be removed once `isComposing` has sufficient browser support.

8. `control` class blocking is exact-match case-sensitive

   **Location:** Lines 240–246.

   `classes.includes("control")` only matches the exact lowercase token `"control"`. If an element has class `"Control"` (uppercase C), the guard does not block shortcuts. HTML class names are case-insensitive in HTML5, so `"Control"` and `"control"` should be treated equivalently.

   **Recommended fix:** normalise the class token check to lowercase, or use `e.target.classList.contains("control")` which is already case-normalised by the DOM.

9. Alt-modifier asymmetry in `keyboardTapped`

   **Location:** Lines 266-363.

   `isPlainScrollKey` checks `!e.metaKey && !e.ctrlKey && SCROLL_KEYS.has(e.code)` —
   it does not exclude `e.altKey`. After #482, `Alt+ArrowLeft/Right` is correctly
   handled via `isModifierSeek` (fine seek with `preventDefault`). But `Alt+Space`
   and `Alt+ArrowUp/Down` also satisfy `isPlainScrollKey`, so they call
   `preventDefault()` and act on the key: Alt+Space toggles play/pause,
   Alt+ArrowUp/Down changes choir. This is inconsistent — Alt is the fine-seek
   modifier for Left/Right only; it should not affect Space or Up/Down.

   The modifier logic is also encoded in three places (`isModifierSeek`, the
   `metaKey || ctrlKey` guard, and inline `e.altKey` ternaries), making it easy
   for a change to one site to desync the others.

   **Recommended fix:** consolidate modifier handling into a `seekModeFor(e)` helper
   returning `"section" | "fine" | "bar" | null` for arrow keys, and explicitly
   ignore Alt on Space/Up/Down (do not `preventDefault`, do not act). Pairs with
   Vera-deferred 10-15 (`SEEK_KEYS` constant) and Workbench
   [#274](https://github.com/wainwright1000/spem-tools/issues/274) (branded-type
   refactor).

### Vera-deferred items (from [#10](https://github.com/wainwmr/spem-player/issues/10) cycles 1 + 2, PR [#395](https://github.com/wainwmr/spem-player/pull/395))

Deferred during the Vera gate on the keyboard event-swallowing narrowing. Pairs with whoever next touches the keyboard handler in `index.ts`.

- **10-05 (important)** — No `e.repeat` guard on Ctrl/Cmd+ArrowLeft/Right seek. Holding the arrow key fires rapid `controls.pause()` + `setBar(...)` calls at the OS repeat rate. May be intentional scrubbing behaviour; revisit.
- **10-15 / 10-31 (suggestion)** — `SCROLL_KEYS` is typed as `Set<string>`; could be tightened with `ReadonlySet` + `as const` literal-union for a compile-time link to the switch labels. `isModifierSeek` triplicates the seek-key pair across three sites; a shared `SEEK_KEYS` constant would dedupe. Pairs with the deferred `HandledKeyCode` / `SeekKey` branded-type refactor (Workbench [#274](https://github.com/wainwright1000/spem-tools/issues/274)).
- **10-16 (suggestion)** — Pre-existing dead branch `if (e === undefined || e.target === null)` at top of `keyboardTapped`. The parameter type rules out `undefined`; only the target null check is useful.
- **10-18 (suggestion)** — Listener leak risk on test re-imports. `index.ts` adds the keydown listener at `load` but never removes; `vi.resetModules()` + re-import could stack duplicates.
- **10-20 (important)** — Enter on focused interactive elements (`<button>`, `<a>`) triggers the global play/pause toggle as a side effect, because the `if (e.code == "Enter")` block in `keyboardTapped` runs before any button-specific guard. **Fix shape:** extend `isInputLike` to include `HTMLButtonElement` and `HTMLAnchorElement`, or gate the Enter block on `document.activeElement === document.body`. Pre-existing behaviour predating [#10](https://github.com/wainwmr/spem-player/issues/10) — the cycle-1 fix only stopped it being masked by `preventDefault`.
- **10-24 (cycle 2)** — Squash commit message names PageUp/PageDown/Home/End but `SCROLL_KEYS` only contains Space + 4 arrows. Recorded durably in the synthesis comment on the ticket; no code change.
- **10-28 (important, cycle 2)** — Non-`Element` `e.target` early return (`if (!(e.target instanceof Element)) return;`) runs before the new `preventDefault` block. If `e.target` is `document` (plausible in iOS Safari with focus on `<body>`), the handler returns before swallowing the scroll key. Pre-existing on `main`; not introduced by this diff. If field repros surface, file a ticket.
- **10-32 (suggestion, cycle 2)** — "Cmd+Arrow jump-word" wording in both `keyboard.test.ts:206-208` (post-fix) and `index.ts:271-275` is inaccurate for body-focus: on `<body>`, Cmd+Arrow maps to history Back/Forward in macOS Safari/Chrome, not jump-word (jump-word is text-field only). Two-line fix when next touching these comments.

## 8. Investigation items

1. **setRecording propagation gap**

   **Status:** Still present in `index.ts` at commit c2b5e59. `setRecording()` (lines 503-509) updates `controls` and `recordinglabel` but does not call `score.setAttribute("recording", …)` or `canvas.setAttribute("recording", …)`. Root cause of [#237](https://github.com/wainwmr/spem-player/issues/237). Item [#182](https://github.com/wainwright1000/spem-tools/issues/182) (closed — completed) addressed the label-side symptom; the wiring gap remains. Tracked in static-analysis section 6.

2. **loop() never finishes comment**

   **Resolved 2026-05-28:** Bug (regression). Filed as board ticket [#402](https://github.com/wainwmr/spem-player/issues/402). Item [#183](https://github.com/wainwright1000/spem-tools/issues/183) (closed — completed).

3. **URL parameter split on "="**

   **Resolved 2026-05-30:** Bug. Filed as board ticket [#410](https://github.com/wainwmr/spem-player/issues/410). Item [#213](https://github.com/wainwright1000/spem-tools/issues/213) (closed — completed).

4. **Alt+Arrow missing preventDefault**

   **Resolved 2026-06-04:** Bug. Fixed in PR [#482](https://github.com/wainwmr/spem-player/pull/482) (commit 818000f). On Windows browsers (Chrome, Edge, Firefox), `Alt+Left` triggers Back navigation and `Alt+Right` triggers Forward. The app's `Alt+Arrow` handler (1/64th note seek, lines 345-351) now calls `preventDefault` explicitly via the hardened `isModifierSeek` guard. Filed as board ticket [#420](https://github.com/wainwmr/spem-player/issues/420).

## 9. Already tracked

Board tickets:

- [#522](https://github.com/wainwmr/spem-player/issues/522) (Todo) — Part shortcuts fail on non-Latin keyboard layouts
- [#92](https://github.com/wainwmr/spem-player/issues/92) (Todo) — Forced reflow violation
- [#235](https://github.com/wainwmr/spem-player/issues/235) (Todo) — parseURL NaN state
- [#236](https://github.com/wainwmr/spem-player/issues/236) (Todo) — ?dark=0 has no effect
- [#240](https://github.com/wainwmr/spem-player/issues/240) (Todo) — ArrowUp/ArrowDown scroll page
- [#241](https://github.com/wainwmr/spem-player/issues/241) (Todo) — parseURL uses ALC intro beats for CotE
- [#10](https://github.com/wainwmr/spem-player/issues/10) (Todo) — Space/arrows on iPad wiggle page
- [#317](https://github.com/wainwmr/spem-player/issues/317) (In Progress) — Touch drag on canvas triggers rapid state updates — fixed in 799f9ed
- [#402](https://github.com/wainwmr/spem-player/issues/402) (Todo) — Regression: audio ended fix from #98 accidentally reverted by PR #175
- [#417](https://github.com/wainwmr/spem-player/issues/417) (Todo) — Holding ArrowUp or ArrowDown only changes choir once
- [#570](https://github.com/wainwmr/spem-player/issues/570) (Todo) — Canvas tap triggers duplicate state updates from touchstart + touchend

Workbench items:

- Item [#156](https://github.com/wainwright1000/spem-tools/issues/156) — (closed — completed) config.choirs[0] hardcoding
- Item [#182](https://github.com/wainwright1000/spem-tools/issues/182) — (closed — completed) setRecording does not propagate to score or canvas
- Item [#183](https://github.com/wainwright1000/spem-tools/issues/183) — (closed — completed) loop() never finishes after playing to end
- Item [#213](https://github.com/wainwright1000/spem-tools/issues/213) — (closed — completed) index.ts: URL parameter split on '=' truncates values containing '='. Fixed in `andrew/workbench-quick-wins`.
- Item [#360](https://github.com/wainwright1000/spem-tools/issues/360) — (closed — completed) Alt-modifier handling asymmetry in `keyboardTapped`.
