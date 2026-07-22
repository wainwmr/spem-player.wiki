- **Generated:** 2026-06-24 01:26 UTC
- **Updated:** 2026-07-13
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/ts/MusicControls.ts
- **Target file hash:** 451067e1ccc08f54b207a551c42a198f1c2dce3326f69673637478cdbcb234bc
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 19
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-17
- bh3 lens pass: 2026-06-19 (CLAUDE) — #634 button change verified clean (0 defects); 1 ticketable-TD filed (#682), 2 new RR-only
- Post-merge #764 docs: 2026-07-13 (ZIMI) — load-window race fixed in [#764](https://github.com/wainwmr/spem-player/issues/764); 1 new RR-only (spinner cannot abort a load); old TD3 (self closure) resolved by #764

## File-level summary

`packages/pwa/src/ts/MusicControls.ts` is a custom element (`music-controls`) that manages audio playback, choir/part/bar selection, and play/pause UI. It wraps an HTML5 Audio element, renders dropdowns and a number input, and fires custom events when state changes. It runs a `requestAnimationFrame` loop during playback to sync the bar position with audio time.

**Fixed in [#398](https://github.com/wainwmr/spem-player/issues/398)** (PR
[#512](https://github.com/wainwmr/spem-player/pull/512)): the choir dropdown
previously showed stale ALC labels when the CotE recording was selected — the
options were built once from `config.choirs[0]`. The build is now extracted to
`#buildChoirDropdown()`, which rebuilds from `config.choirs[this.recording]` at
init and on every recording change, restoring the selection via `.value`. The
rebuild relies on the equal-length-choir invariant (every recording's choir
list is the same length); a length-parity assertion is tracked in
[#504](https://github.com/wainwmr/spem-player/issues/504). The same PR pinned
the play/pause button with `flex: none` so controls-row reflow (e.g. a dropdown
width change on rebuild) no longer renders the `border-radius: 50%` circle as
an oval. Coverage: a 1→0 switch-back unit test in `controls.test.ts` and an e2e
guard (button stays circular across the recording toggle) in
`playback-toggle.spec.ts`.

**Fixed in [#764](https://github.com/wainwmr/spem-player/issues/764)** (PR [#805](https://github.com/wainwmr/spem-player/pull/805), merge commit `7b640dc`): control changes during the audio-load window (the gap between a `play()` call and `audio.play()` resolving) were silently ignored — `isPlaying()` was false until the audio became audible, so the reload guards in `setChoir`/`setRecording`/`setPart` did not fire. `play()` now tracks an in-flight loading flag (`#loading`) and a generation counter (`#playGeneration`); each `play()` call tags itself, and a call superseded by a newer `play()` (or a `pause()`, which also bumps the generation) no-ops on resolve instead of flipping the UI back to the stale state. A named predicate `#intendsToPlay()` (`playing || #loading`) replaces the inlined checks at the three reload guards, so a mid-load control change now reloads. The `self` closure in the rAF loop became an arrow function (resolving Tech Debt item 3 below).

Consumption path: instantiated by `packages/pwa/index.ts`, rendered in the DOM footer.

## Code character

- Well-structured custom element with clear separation of concerns
- Has `#isLooping` guard against duplicate rAF loops
- Missing `disconnectedCallback` entirely
- Uses `.bind(this)` for event listeners, creating unremovable references
- `self` closure in `play()` where an arrow function would suffice

## Markers and attack vectors

No BUG/HACK/TODO/FIXME/XXX markers in the file.

Attack vectors:

- Missing `disconnectedCallback` means listeners accumulate on reconnect
- `barinput` clamps to `barCount - 1` which may exclude the final valid bar
- `.bind(this)` listeners cannot be removed without storing references

## Test coverage

When run in isolation:

- `MusicControls.ts`: 95.38% statements, 78.04% branch, 100% funcs, 99.45% lines
- Uncovered lines: 273

Must test:

- `disconnectedCallback` behavior (currently untested — method does not exist)
- `setChoir` autoplay path (line 304, uncovered)

Should test:

- Bar input boundary at `barCount` vs `barCount - 1`
- `isSameAudio()` with wildcard patterns

Skip:

- Audio loading paths that depend on network

## Call frequency

`connectedCallback()` runs once per element attachment, building the DOM and attaching listeners. `play()` starts the rAF loop when the user clicks play or presses Enter/Space. `pause()` stops it. `setChoir()` may trigger autoplay (line 304, uncovered).

Import sites:

- `packages/pwa/index.ts`: queries `music-controls`, attaches event listeners, calls `setChoir`/`setPart`/`setBar`/`setRecording`
- `controls.test.ts`: imports `MusicControls` directly for unit testing

## Static analysis findings

1. **Missing `disconnectedCallback`**. `connectedCallback` adds `change` listeners to `choirselect`, `partselect`, `barinput`, and a `click` listener to `playpausebutton`. None of these are ever removed. If the element is disconnected and reconnected, the old listeners remain and new ones are added. Confirmed by probe `probes/probe-disconnected-reconnect.cjs`.
2. `.bind(this)` listeners at lines 111, 115, 119, and 143 create new function references that cannot be removed without storing them. This is the same pattern found in `MusicCanvas.ts`.
3. `self` variable at line 266 in `play()` is unnecessary — the inner `loop` function can be an arrow function.
4. `var expectedBar`, `var expectedChoir`, `var expectedPart` at lines 5-7 in `controls.test.ts` should be `let`.
5. No-op assertion at line 151 in `controls.test.ts`: `expect((event as CustomEvent).detail).not.toBeNull;` — missing `()`. **Fixed in [#541](https://github.com/wainwmr/spem-player/issues/541)** (same defect as refactor-controls.test.ts.md item 1).
6. `recordingselect` property is declared at line 18 but never used; it is dead code.
7. `#buildChoirDropdown()` uses `for...in` over the `config.choirs[this.recording]` array at line 155, iterating string indices instead of values. Use `for...of` or `forEach`.

## Defects

None identified. **2026-06-19:** the #634 play/pause `<div>`->`<button>` change
(commit 77f1d2b) was verified — the native button is the only toggle path, because
`packages/pwa/index.ts` (line 255) returns early for `class="control"` before its
page-level Space/Enter shortcut, so there is no double-activation. The change also
closed a real gap: the old `<div tabindex="0">` was not keyboard-activatable
(index.ts returned early for it too, and a `<div>` has no native activation).

## Tech Debt

**BT-v2 reclassification 2026-06-17.** Re-judged against current source.
`MusicControls.ts` is a user-facing UI component; none of these is broken.
**Moved out:** old item 5 (no-op assertion in `controls.test.ts`) is **Resolved**
(#541 — the assertion now ends `...).not.toBeNull();` with the call), and old item 6
(`connectedCallback` reads the `barCount` global before `MusicCanvas` init) is a
**False Positive** (see below). The six below stay RR-only Tech Debt — defensive
refactors, dead code and `var`-cleanup, each trivial under the worth-the-cost rule
(#484). The disconnect/listener cluster (items 1-2) is the natural coherent unit;
my verdict is RR-only ride-along (latent — nothing reparents `<music-controls>`).

1. **Add `disconnectedCallback`** to remove all listeners added in `connectedCallback`. RR-only — still absent (verified 2026-06-17); latent, and the `#isLooping` guard already prevents the duplicate-loop class.

2. **Store bound listener references** (private fields or arrow-function properties) so they can be removed. RR-only — pairs with item 1.

3. ~~**Replace the `self` closure in `play()` with an arrow function** (line 266). RR-only — Q6 simplify.~~ **Resolved by [#764](https://github.com/wainwmr/spem-player/issues/764)** (2026-07-13): the rAF loop is now an arrow function.

4. **Replace `var` with `let`/`const` in `controls.test.ts`.** RR-only — the originally-named `expectedBar`/`Choir`/`Part` vars are gone, but ~9 `var` usages remain; Q6.

5. **Remove the unused `recordingselect` property** (line 18) — dead code. RR-only — Q6 simplify. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight app; Ticket: Tech Debt, filed as [#889](https://github.com/wainwmr/spem-player/issues/889).

6. **Replace `for...in` array iteration in `#buildChoirDropdown()`** (line 155) with `for...of`/`forEach`. `for...in` iterates string indices and any enumerable props. RR-only — works today (the array carries no extra enumerable props); Q7 robustness.

### 2026-06-19 bh3 lens pass (CLAUDE)

Improvement-lens sweep — the file had no prior lens pass (older passes were defect-only).

1. **Static `aria-label="Play or pause"` does not reflect the toggle state** (line 47). A screen-reader user hears the same name whether the next action is play or pause. RR-only — acceptable for a toggle (it names both actions); a state-reflecting label is a small a11y polish, no current wrong-result. Q7.

2. **Production `var` usage** in `connectedCallback` / `#buildChoirDropdown` / `getMP3filename` (lines 73, 94, 161, 212) — prior item 4 covered only `controls.test.ts`. RR-only — Q6, trivial, matches the project's mixed-`var` legacy; rides along.

### 2026-06-23 #682 Vera-gate suggestions

RR-only suggestions raised during the #682 Vera gate. They describe pre-existing `main` reality, not #682's scope.

1. **No test asserts the spinner shows (`display:block`) during the load window.** The audio mock resolves synchronously, so the loading state is not exercised. RR-only — Q7 robustness.

2. **`#showIcon` silently no-ops on a null SVG**, leaving a blank button with no signal. Near-unreachable: the icons are build-time `?raw` imports. RR-only — Q7 robustness.

3. **The `isSameAudio` comment near line 205 is ungrammatical.** RR-only — Q6 tidy.

### 2026-06-24 hunt (TELE) — type-honesty + observability

Per-file MEDIUM-risk hunt (type-design + silent-failure reviewers; the only source
change since the 06-19 hunt is #682's `#showIcon` extraction, verified sound). 0
defects. Six new RR-only items; the recurring theme is type-honesty asymmetry.

1. **Type-honesty asymmetry: `bar`/`choir`/`voicePart` are bare primitives while
   `recording` is branded.** `recording` is `RecordingIndex` (0|1) with a smart
   constructor (`toRecordingIndex`) and an import-time length assertion — exemplary.
   But `setBar` (line 323, `this.bar = Number(b)`, no clamp) widens `bar` past
   `[0, barCount]` while `#handleControlsChanged` clamps; and `getMP3filename`
   bound-checks `choir` (`>=0 && <choirs[0].length`, line 219-220) but NOT
   `voicePart` (`config.parts[this.voicePart]` after only a `!= "all"` narrow). The
   file already contains the cure (`RecordingIndex`) and hasn't applied it to its
   other index fields. RR-only — latent (every production caller pre-clamps in
   `index.ts`/`MusicElement`; the unclamped paths are the closed-#61 guard-defended
   class). Q7. type-design reviewer. The strongest new item.

2. **`this.bar` conflates a continuous playback position and a discrete bar index.**
   The rAF loop writes `getBarFromTime()` (an interpolated float, line 268); readers
   re-floor defensively (`Math.floor`, lines 270, 326). The `number` type lost the
   information, so a future reader forgetting to floor gets a subtle bug. RR-only —
   no wrong result today. Q7. type-design reviewer.

3. **Redundant playback-state representation.** Four un-tied representations of "are
   we playing": the `#showIcon("play"|"pause"|"loading")` argument, `this.playing`
   (boolean), `this.audio.paused`, and `#isLooping`. `common.ts:70` defines
   `Status = "playing"|"paused"|"loading"` but it is unused here. The four can drift
   out of sync. RR-only — a single `Status`-driven state machine is larger than this
   leaf component justifies. Q7. type-design reviewer. (`#showIcon` itself, the #682
   union, is a genuine improvement that closes the icon-state subset.)

4. **`play()` empty catch conflates failure causes** (lines 250-256). `catch { ... }`
   binds nothing and resets identically whether `audio.play()` rejected from an
   autoplay-policy block (`NotAllowedError` — the dominant real cause, correctly
   handled) or a real load failure (404 MP3, decode error). The cause is destroyed
   before any branch can inspect it; no `logError`/error-id, so a production 404
   leaves the button silently flipping back to play with no trace. RR-only —
   observability gap, not a normal-use break (the app ships its own MP3s, so 404 is
   an ops fault); this is the deliberate #180 fix, the weakness is the conflation.
   Q7. silent-failure reviewer. Fix: `catch (e)` and branch (silent retry for
   `NotAllowedError`, `logError` + a "couldn't load audio" signal otherwise — the
   `index.ts:642` `showFeedbackResult` pattern exists).

5. **rAF `loop()` lacks a `try/finally` to clear `#isLooping`** (lines 267-281). If
   anything inside `loop()` ever throws, the throw escapes the rAF callback, the
   chain dies, and `#isLooping` is left `true`, so a later `play()` hits
   `if (#isLooping) return` (line 262) and never restarts — a swallow-and-wedge.
   RR-only — LATENT: all current throw sources are defused (`getBarFromTime` clamps
   non-finite; the changed-event consumers don't throw on finite clamped values).
   Q7. silent-failure reviewer. Fix: a `try/finally` clearing `#isLooping` on exit.

6. **Repeated `DOMParser` parse-SVG + guarded append** (lines 56-73). Three
   near-identical `new DOMParser().parseFromString(xSVG,"image/svg+xml")
   .querySelector("svg")` blocks then three `if (this.svgX) ...append(...)` guards.
   Rule-of-three duplication; a small `parseSvg(raw)` helper + a loop over the three
   icons removes ~12 lines and one place to get the parse wrong. RR-only. Q6.

**Loop-never-finishes (cross-file, disposed not re-filed):** the silent-failure
reviewer flagged the `index.ts:99` `// BUG: loop() never finishes` marker — the
`index.ts:161` `if (b >= 140) controls.pause()` end-of-piece auto-pause never fires
because `getBarFromTime` now clamps at 139. Verified: this is **closed Item #183**
(fixed by #402's audio-`ended` handling, `MusicControls.ts:155`, which stops the
loop); the stale inline marker is already tracked for deletion in
`refactor-index.ts.md` item 13. The rAF loop is confirmed to terminate correctly.
Cross-reference only.

**Architecture-Controls page staleness (flagged for a sub-update-architecture pass —
the page is a mirror of `tests-local/architecture-controls.md`):** line 43
("Error handling gap: ... There is no try/catch") is STALE — the live code has a
try/catch (250-256) via #180; line 90 ("both functions return 0 at boundary values")
is STALE — `getBarFromTime`/`getTimeFromBar` now clamp (#104/#176).

### 2026-07-08 url.ts hunt (CLAUDE) — cross-file

1. **`setPart` writes the raw value to the select instead of the normalised one.**
   `MusicControls.ts:311-313`: `super.setPart(p)` normalises into `this.voicePart`
   (`MusicElement.setPart` calls `toNum(p, true, config.parts.length - 1)`, which
   clamps and floors), but the next line writes `this.partselect.value = String(p)`
   from the **raw** `p`, not `String(this.voicePart)`. A non-integer part therefore
   desynchronises the UI: `?part=2.5` renders Tenor on the canvas and score (floored
   to 2) while the dropdown blanks, because `"2.5"` matches no `<option>`. Reachable
   only by a hand-edited URL — every UI path yields integers (the `<select>`'s own
   options; `Math.floor` in `MusicCanvas.ts:737`) — so real but not broken (Q2), and
   the app has no URL writer. Fix: `String(this.voicePart)`. One line. Maintainability
   — Q7: removes the desync, and the wider `PartType` weakness that admits the value
   is `refactor-common.ts.md` item 22 (held RR-only there on cost/benefit). RR-only,
   rides along with adjacent work. Surfaced by the `url.ts` hunt, 2026-07-08
   (type-design-analyzer), while tracing `ParsedURL.part` to its consumers.

### 2026-07-13 #764 Vera-gate findings (post-merge, ZIMI)

Surfaced by the #764 Vera gate (cycle 1); pre-existing and out of #764's scope.

1. **The spinner cannot abort a load (764-08).** `pause()` can now cancel an in-flight `play()` (the generation bump), but the button handler `playpause()` (line 204) branches on `if (!this.playing)`, and during a load `playing` is still false, so a click on the spinner calls `play()` again rather than `pause()`. The spinner button therefore cannot abort a load. Pre-existing (the branch predates #764; #764 only made an abort possible elsewhere). RR-only — Q7: the predicate exists (`#intendsToPlay()`); the handler does not use it.

**Cross-reference (no entry owed):** the 764-07 error-swallowing-catch finding is superseded by board Ticket [#773](https://github.com/wainwmr/spem-player/issues/773) (open): the catch not firing `music-controls-paused` leaves score/canvas stale, broken in normal use. #773's own post-merge item resolves the related refactor-report Tech Debt entry (2026-06-24 hunt item 4, the empty-catch conflation), so no RR-TD entry is owed from #764.

## Investigations

**BT-v2 reclassification 2026-06-17.** All three investigations are now **resolved**
(none pending): the bar-clamp investigation by [#315](https://github.com/wainwmr/spem-player/issues/315),
the `setBar()` out-of-range investigation by Item [#61](https://github.com/wainwright1000/spem-tools/issues/61)
(closed-completed — guard-defended, see its status), and the keyboard-`<div>`
investigation by Item [#446](https://github.com/wainwright1000/spem-tools/issues/446)
(closed-completed — verified across browsers). The bug-hunt digest still lists #61
and #446 as open; that is stale. Entries retained as the analysis record.

1. ~~Bar input clamps to `barCount - 1` (line 163) but the valid bar range may include `barCount`. Is this the root cause of Item [#121](https://github.com/wainwright1000/spem-tools/issues/121)? `barCount` is derived from `processLilypond()` as `Math.floor(barCount) - 1` (Item [#138](https://github.com/wainwright1000/spem-tools/issues/138)), so the interaction between these two `-1` subtractions is unclear.~~ Resolved: both `-1` subtractions are confirmed bugs. `lily.ts` gives `barCount = 138` instead of 139; `MusicControls.ts` clamps to `barCount - 1 = 137`. Fix tracked in [#315](https://github.com/wainwmr/spem-player/issues/315). `open`

2. `setBar()` accepts out-of-range bar values `open`

**Status:** resolved — code smell, not bug. Tracked as Item [#61](https://github.com/wainwright1000/spem-tools/issues/61).

`MusicControls.setBar()` does not clamp `intbar` to the valid range before assigning it to `this.bar` and calling `getTimeFromBar()`. **Symptom corrected 2026-06-24:** post-#104/#176, `getTimeFromBar()` now CLAMPS an out-of-range bar to the last anchor time rather than returning 0, so a value of 140/141 SEEKS TO THE END of the piece (it no longer silently resets to the start). A non-numeric `setBar("foo")` reaches `getTimeFromBar(NaN)`, which clamps to `bartime[0]`; `barinput.value = String(Math.floor(NaN))` is `"NaN"`, which an `<input type=number>` rejects and stores as `""` (the field clears). Both paths are guard-defended upstream (index.ts `setBar` pre-clamps), so this remains the closed-#61 latent class — only the symptom description was stale.

However, all user-facing entry points clamp before reaching the component: `packages/pwa/index.ts setBar()` wraps 140+ to 0 (fixed in Ticket #177); `#handleControlsChanged()` clamps input to `[0, barCount-1]` (fixed in Ticket #184); and the bar input keydown handler rejects non-digit keys. The out-of-range path is only reachable via direct programmatic calls bypassing `packages/pwa/index.ts`.

**Related:** Item #125 (same class of problem: programmatic `setBar()` paths lack validation that user-facing paths already have).

1. Keyboard activation of play/pause `<div>` across browsers (third investigation)

**Status:** resolved — Item [#446](https://github.com/wainwright1000/spem-tools/issues/446) closed-completed (BT-v2 2026-06-17). The play/pause button is a `<div>` with `tabindex="0"`; Enter/Space is handled by `packages/pwa/index.ts` (class `control` guard). The cross-browser verification (Chromium, Firefox, WebKit) was completed under #446.

Item [#446](https://github.com/wainwright1000/spem-tools/issues/446) — MusicControls: verify keyboard activation of play/pause div across browsers.

## False Positives

1. **`connectedCallback` reads the `barCount` global before `MusicCanvas` init** (was Tech Debt 6). **False Positive (resolved 2026-05-30; re-confirmed BT-v2 2026-06-17).** The race does not occur: `MusicCanvas.#init()` is `async` but has no internal `await`, so `processLilypond()` (which sets `barCount`) runs synchronously before `music-canvas.connectedCallback()` yields, and the browser upgrades `music-canvas` before `music-controls` in document order. The module-global coupling is a structural smell, not a current defect.

2. **Concurrent `play()` calls desync the UI from playback** (#1206 candidate 4). **False Positive (verified 2026-07-05).** The `if (this.#isLooping) return; this.#isLooping = true;` check-and-set and the whole loop-arming tail run synchronously with no `await` between them, so the transition is atomic under single-threaded JS: no two `play()` calls both arm a root rAF loop, and `#isLooping` never coexists false with a live loop. Overlapping calls at most re-fire `music-controls-playing` and re-set the icon idempotently. (Same `#isLooping` guard noted under Tech Debt items 1 and 5.) Surfaced by the Item #245 retro runs; recorded so a future hunt does not re-raise it.

3. **`setPlaying(true)` failure leaves stale event state** (#1206 candidate 3). **False Positive (verified 2026-07-05).** `play()`'s `catch` (lines 250-256) resets to self-consistent property state (`playing=false`, play icon shown); `#isLooping`/`#loopId` are untouched and a running loop self-heals on its next frame via the `isPlaying()` check; `music-controls-playing` is never fired on the catch path. In production `setPlaying` is reached only via `attributeChangedCallback`, which never fires for the controls element (the `playing` attribute is set on `score`/`canvas`, not `controls`). The related *observability* weakness (the empty catch conflates failure causes) is a distinct RR-only item — Tech Debt item 4 of the 2026-06-24 hunt — not this. Surfaced by the Item #245 retro runs; recorded so a future hunt does not re-raise it.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Resolved at the 2026-06-17 BT-v2 sweep

- **Tech Debt: no-op assertion in `controls.test.ts`** (old TD5) — fixed in [#541](https://github.com/wainwmr/spem-player/issues/541); the assertion now ends `...).not.toBeNull();` with the call.
- **Investigations 2 and 3** — Item [#61](https://github.com/wainwright1000/spem-tools/issues/61) (setBar out-of-range, guard-defended) and Item [#446](https://github.com/wainwright1000/spem-tools/issues/446) (keyboard `<div>` activation) both closed-completed.

### Resolved by #682 merge (2026-06-23)

- [#682](https://github.com/wainwmr/spem-player/issues/682) — (closed — completed) Extract the repeated play/pause icon-display toggle into a helper. Resolved — Fixed in #682, commit `30d5c49`; the four guarded icon-toggle blocks (five with the `play()` catch path) are now one `#showIcon()` helper plus calls.

### Resolved by #764 merge (2026-07-13)

- [#764](https://github.com/wainwmr/spem-player/issues/764) — (closed — completed) control changes during the audio-load window silently ignored. Fixed in PR [#805](https://github.com/wainwmr/spem-player/pull/805), merge commit `7b640dc`: the `#loading` flag, `#playGeneration` counter, and `#intendsToPlay()` predicate (see File-level summary).
- Tech Debt item 3 (`self` closure in `play()`) — resolved by the same PR's arrow-function rAF loop.

### Previously tracked

- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) getBarFromTime and getTimeFromBar return 0 at final boundary, breaking audio sync at end of piece (Todo)
- [#298](https://github.com/wainwmr/spem-player/issues/298) — (closed — completed) Centre playhead on current note (In Progress)
- Item [#60](https://github.com/wainwright1000/spem-tools/issues/60) — (closed — completed) Audio load failure handling — **False positive.** Fixed in ticket [#180](https://github.com/wainwmr/spem-player/issues/180) (commit `e348d81`). `try/catch` around `audio.play()` resets the spinner on rejection.
- Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) — (closed — completed) Bar input clamps to 137 but bar 139 is valid (closed — superseded by [#315](https://github.com/wainwmr/spem-player/issues/315))
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) — (closed — completed) barCount uses Math.floor(barCount) - 1 in processLilypond — the -1 subtraction is undocumented
- [#315](https://github.com/wainwmr/spem-player/issues/315) — (closed — completed) bar input clamps to 137 but valid maximum is 139 (Todo)
- Item [#132](https://github.com/wainwright1000/spem-tools/issues/132) — (closed — completed) Font loading is render-blocking (Spem, Todo)
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) disconnectedCallback leaves canvas listeners and breaks reconnect (Todo) — same root cause in MusicCanvas.ts
- [#245](https://github.com/wainwmr/spem-player/issues/245) — (closed — completed) Duplicate animation loops waste CPU (Todo) — MusicControls.ts has #isLooping guard; MusicCanvas.ts does not
- Item [#230](https://github.com/wainwright1000/spem-tools/issues/230) — (closed — completed) Post-#107: surface parse errors to user + complete barCount migration. Two findings filed as board tickets [#414](https://github.com/wainwmr/spem-player/issues/414) and [#415](https://github.com/wainwmr/spem-player/issues/415); one refactor item retained.
