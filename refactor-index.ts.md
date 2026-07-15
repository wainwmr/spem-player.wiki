# Refactor Report — packages/pwa/index.ts

- **Generated:** 2026-07-04 18:27 UTC
- **Updated:** 2026-07-14 (post-merge #798, 96cdf0a: Defect 1 fixed and Tech Debt item 14 folded; see Resolved / Fixed)
- **Commit:** 96cdf0a
- **Scope:** packages/pwa/index.ts
- **Target file hash:** 5aed12cace2c5f0c2f8a0fe76bb6d8875ffc4805242f4023b9fc93eb1f7a3a23
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 1 (user-facing: 1, internal: 0)
- Tech Debt: 16
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 1
- Bugs filed: 1
- Tech debt filed: 1
- Audited: 2026-07-07
- BT-v2 reclassified: 2026-06-17

## 1. File-level summary

`packages/pwa/index.ts` is the application entry point, state manager, and event wiring layer. It bootstraps the five custom elements (`music-canvas`, `music-canvas-watcher`, `music-controls`, `music-score`), reads URL parameters via `packages/pwa/src/ts/url.ts`, attaches global event listeners (keyboard, resize, splitter drag, feedback form), and mediates state changes between components via `setChoir()`, `setPart()`, `setBar()`, and `setRecording()`.

Consumption path: imported by Vite as the entry module. Executed once per page load. Not imported by other source files.

## 2. Code character

- Mixed `var` and `let`/`const` (line 74 uses `var` for `current`)
- Inline TODO/BUG comments (lines 84-92) serve as an informal backlog
- Event listener wiring in `init()` is dense and linear
- State mutations are direct (`current.choir = c`) rather than via a reducer or store
- `exportedForTesting` only covers feedback functions; core state management remains untestable as a unit

## 3. Markers and attack vectors

Mapped markers (already on board):

- Line 87: "[Violation] Forced reflow while executing JavaScript took 36ms" → [#92](https://github.com/wainwmr/spem-player/issues/92)
- Line 88: "build: minimse SVGs using <use> and <defs> elements" → [#268](https://github.com/wainwmr/spem-player/issues/268)
- Line 90: "highlight part on score?" → [#96](https://github.com/wainwmr/spem-player/issues/96)
- Line 91: "Add lyrics to footer" → [#97](https://github.com/wainwmr/spem-player/issues/97)

Unmapped markers:

- Line 84: "TODO: Change dark mode to moon/sun icons"
- Line 85: "TODO: Better font/graphic for Spem Player title"
- Line 86: "BUG: can scroll up and down a tiny bit in score"
- Line 89: "TODO: CMD-B to type in bar number"
- Line 92: "BUG: loop() never finishes after playing to the end of spem"

Attack vectors from unmapped markers and code review:

- `music-canvas-touchstart` and `music-canvas-touchend` both bind to `handleCanvasClick`, so a tap routes through it twice. The second commit is fully absorbed by downstream idempotency guards (no user-facing effect), so this is a redundant binding rather than a defect — see Tech Debt item 9. (Was Ticket [#570](https://github.com/wainwmr/spem-player/issues/570), closed not planned under the tightened bug definition.)
- `setBar(NaN)` propagates NaN through state because clamping checks return false for NaN (Ticket [#235](https://github.com/wainwmr/spem-player/issues/235)).
- `setChoir(NaN)` propagates NaN because `Math.min(Math.max(0, NaN), 7)` returns NaN (Ticket [#235](https://github.com/wainwmr/spem-player/issues/235)).
- `handleControlChange` passes unvalidated `pos.choir/part/bar` to the setters, allowing malformed custom events to corrupt state.
- `setRecording` does not propagate the recording change to `music-score` or `music-canvas`, leaving score labels and canvas data stale (Ticket [#237](https://github.com/wainwmr/spem-player/issues/237)).

## 4. Test coverage

`main.test.ts` covers only DOM presence assertions (2 tests). Vitest with v8 coverage reports `packages/pwa/index.ts` at 81.6% statements, 74.3% branches, 73.8% functions, 84.28% lines (project overall: 87.11% statements / 74.73% branches). Core functions (`setChoir`, `setPart`, `setBar`, `parseURL`, `keyboardTapped`) are not exported and have no direct unit tests.

Uncovered regions include `handleCanvasClick` (lines 649-654) and the feedback message Enter-key handler (lines 712-716).

- Must: export core state functions for unit testing.
- Should: add tests for `parseURL` with valid and invalid parameters.
- Skip: e2e coverage of keyboard shortcuts (already covered by `keyboard.test.ts`).

## 5. Call frequency

- `init()` runs once per page load
- `keyboardTapped` runs on every `keydown` event (high frequency during use)
- `handleControlChange` runs on every state change from any component
- `handleCanvasClick` runs on every canvas click/touch event
- `setBar` runs on every bar change (including during playback via the rAF loop)

## 6. Static analysis findings

- `setBar` line 152-160: `toNum(b, false)` can return NaN; both `b >= 140` and `b < 0` are false for NaN, so `current.bar` becomes NaN. Tracked in Ticket [#235](https://github.com/wainwmr/spem-player/issues/235).
- `setChoir` line 116-120: `Math.min(Math.max(0, NaN), 7)` returns NaN, so `current.choir` becomes NaN. Tracked in Ticket [#235](https://github.com/wainwmr/spem-player/issues/235).
- `handleControlChange` line 196-200: no validation of `pos.choir`, `pos.part`, `pos.bar` before calling setters.
- `setRecording` line 508-514: does not propagate recording change to `music-score` or `music-canvas`. Root cause of Ticket [#237](https://github.com/wainwmr/spem-player/issues/237).
- `handleCanvasClick` line 525-531: bound to both touchstart and touchend. The duplicate commit is idempotently absorbed (`setChoir`/`setPart` early-return at `index.ts:117`/`136`; the base `attributeChangedCallback` `oldValue == newValue` guard at `MusicElement.ts:36`; `MusicControls.setBar`'s `intbar === this.bar` guard at `MusicControls.ts:325`), and both events carry the identical position (`touchend` does not recompute), so there is no user-facing effect. Redundant binding, not a defect — Tech Debt item 9. (Ticket [#570](https://github.com/wainwmr/spem-player/issues/570) closed not planned.)
- `parseURL` line 172-190: relies on `parsed.dark` boolean from `packages/pwa/src/ts/url.ts`; the dark-mode defaulting logic lives in `packages/pwa/index.ts`, not the parser.
- `keyboardTapped` line 250: `classes.includes("control")` only matches lowercase; HTML5 class names are case-insensitive.
- `keyboardTapped` line 259: IME composition guard uses deprecated `e.keyCode === 229`.
- `keyboardTapped` lines 272-273: `isPlainScrollKey` does not exclude `e.altKey`, so `Alt+Space`, `Alt+ArrowUp`, and `Alt+ArrowDown` are swallowed as plain scroll keys.
- `init` lines 547-661: registers global and element listeners but never removes them; test re-imports risk duplicate listeners.
- Anti-pattern screen W07 flagged `SCROLL_KEYS` and `REPEAT_EXEMPT_KEYS` as case-sensitive Set membership; this is a false positive because `KeyboardEvent.code` values are case-sensitive per DOM spec.

## Defects

1. **user-facing** [#798](https://github.com/wainwmr/spem-player/issues/798) — Failed feedback send wipes the typed message. **Fixed in [#824](https://github.com/wainwmr/spem-player/pull/824)** (merged `96cdf0a`, 2026-07-14). The submit handler (`index.ts:732-839`) now uses two sibling handlers: success calls `showFeedbackResult` (`:499`) and failure calls `showFeedbackError` (`:516`). `showFeedbackResult` still arms a 1500 ms close timer (`:507`) that calls `showFeedback(false)` -> `resetFeedbackForm()` -> `feedbackForm.reset()` (`:481`), but failure no longer routes through it. The catch logs the error (`console.error`) and carries the HTTP status (`throw new Error(`feedback POST failed: HTTP ${res.status}`)` at `:795`). The modal now stays open with the typed message and rating intact. Cold-verified (defect-verifier: defect; defect-weigher: fix/bug, DATA-LOSS floor). The diagnostics half (discarded error object, message-less `throw new Error()`) was Tech Debt item 14 below and is folded into the same fix.
2. **user-facing** [#799](https://github.com/wainwmr/spem-player/issues/799) — `init()` gated on `window load` leaves a painted-but-dead UI while any third-party host stalls. `index.ts:554` wires every listener and `parseURL()` (`:563`) to the load event, which waits on gtag, the Cloudflare beacon, both BMC embeds, and fonts; clicks, keys, and touch are silently dropped on a ready-looking page and deep-link params are unapplied until the slowest host settles (only the splitter, wired at module scope `:104-121`, works). Weigher nuance for specify: defer scripts gate DOMContentLoaded too, so only module-scope init escapes all four hosts (`setVH` reads `window.innerHeight` only). The parser-blocking half of the same ticket lives in `refactor-index.html.md` D1. Cold-verified (defect-verifier: defect, refuting the native-GET sub-claim; defect-weigher: fix/bug, no floor). Found 2026-07-13 (index.html hunt).

## 7. Tech Debt

**2026-07-04 spem-performance repass (reviewers-only backfill, #1060 adoption).**
File unchanged since the June hunt (target hash matched). One ticketable Q5
finding (item 16, splitter-drag layout thrash, Ticket
[#759](https://github.com/wainwmr/spem-player/issues/759)); one fold-in (item 12
amended: the keydown `classList` spread). Cleared with no finding: the rAF frame
path (early-outs at index.ts:124/143, the equal-bar return at
MusicControls.ts:320, the #554 draw skip, #692 cached widths, #649 idle
throttle), `getBars()` once per load, and the entry module's bundle boundaries
(eager imports all needed for first paint). W10 anti-pattern grep re-run: clean.

**2026-06-23 re-hunt (post-#673, 654 lines, 5 reviewers).** The file changed since
the prior audit via [#673](https://github.com/wainwmr/spem-player/pull/673) (typed
`fireEvent`'s `CustomEvent` detail; runtime-identical — producers emit numeric
`Position`s, so the typing is honest). This hunt found **one real-and-broken
finding**, filed as Bug [#709](https://github.com/wainwmr/spem-player/issues/709)
(the splitter cursor; now Resolved). The ten prior items remain
not-broken RR-TD; four new RR-TD items were added (11-14). Line numbers below are
from the prior 668-line audit and are off by ~14 except where re-verified on a
touched item.

**BT-v2 reclassification 2026-06-17.** Re-judged against current source (668 lines).
`packages/pwa/index.ts` is the user-facing orchestrator, so a real-and-broken
finding would be a **Bug** — but none of the nine is broken. All nine were verified
**still present** on `main` (no resolutions): `var current` (line 74); the NaN /
validation gaps (items 3) are reached only by hand-edited URL params, not normal use
(tracked separately as board ticket [#235](https://github.com/wainwmr/spem-player/issues/235));
the unguarded `helpIcon` (item 4, lines 51/59/67) cannot fail because `#help-icon`
is always in the shipped `index.html`; the Alt-swallow (item 7, `isPlainScrollKey`
omits `!e.altKey` at line 273) is a minor key-edge (Item #360 closed-completed
covered the Alt *seek* asymmetry, not this); and the double canvas-tap binding (item
9, lines 581-586) is idempotently absorbed ([#570](https://github.com/wainwmr/spem-player/issues/570)
closed not_planned). All stay **RR-only Tech Debt** under the worth-the-cost rule
(#484). **Surfaced for the coherent-unit gate:** items 5-7 form a "keyboard-handler
hardening" unit and items 1, 2, 8 a "test-seam / `var` / listener-teardown" unit; my
verdict on both is RR-only ride-along (latent or test-only, no current user impact).

1. Replace `var` with `let`/`const` in `current` declaration (line 74) and other local variables. RR-only — Q6.
2. Export core state functions (`setChoir`, `setPart`, `setBar`, `parseURL`, `keyboardTapped`) via `exportedForTesting` for unit testing.
3. Add input validation to `handleControlChange` (guard against NaN and out-of-range values before calling setters).
4. Guard `helpIcon` the same way as `feedbackIcon` (lines 51, 59, 67). If `#help-icon` is missing, the app crashes on load.
5. Normalise the `control` class check to be case-insensitive (e.g. use `e.target.classList.contains("control")`).
6. Remove the deprecated `e.keyCode === 229` IME fallback and rely on `e.isComposing`.
7. Consolidate modifier handling so `Alt` only modifies arrow-left/right seek; `Alt+Space`, `Alt+ArrowUp`, and `Alt+ArrowDown` should not be swallowed.
8. Remove or teardown global listeners registered in `init()` so test re-imports do not stack duplicate handlers.
9. Remove the redundant canvas tap binding: `handleCanvasClick` is bound to both `music-canvas-touchstart` and `music-canvas-touchend` (`index.ts:580-586`), so a tap routes through it twice. The second pass is fully absorbed by downstream idempotency guards, so there is no user-facing defect; keep the touchstart commit (immediate press feedback) and drop the touchend route. Simplify: removes one binding and the "fires twice" confusion. Pin with a test asserting one commit per tap. Was Ticket [#570](https://github.com/wainwmr/spem-player/issues/570), closed not planned (not a bug under the tightened definition).

10. **Centralise/strengthen the bar-bound invariant (latent, design).** The 0..139 wrap lives only in `setBar` (lines 161-165) as magic literals `140`/`139`, decoupled from the data-driven `barCount` (`lily.ts`) — the same latent magic-`140` class already tracked for the canvas in `refactor-MusicCanvas.ts.md` item 4 (correct today only because the piece is always 140 bars). `setBar` also has no `Number.isFinite` guard of its own — it relies on every caller pre-sanitising (the live NaN ingress is [#235](https://github.com/wainwmr/spem-player/issues/235)); and `handleControlChange` coerces `Number(pos.bar)` while `handleCanvasClick` (line ~537) trusts the same `Position` type un-coerced, a latent inconsistency if a canvas `Position` ever carries a string. Type-design lens: `bar` is a bare `number` everywhere, so the 0..139 invariant is enforced by convention across `index.ts`/`MusicElement`/`MusicControls` rather than a `Bar` type; the component `setBar` admits unclamped values (the decided centralisation, Item #61 closed). MVP fix: an import-time assert tying `140` to `barCount` (matching the `common.ts:176-193` fail-fast idiom) plus a `Number.isFinite` guard at the `setBar` sink; fuller fix is a `Bar` smart constructor. RR-only — latent, Q7; borderline Ticketable-TD (overlaps decided #61; a full type touches ~6 files). Surfaced by the `setbar.test.ts` bug-hunt (silent-failure + type-design reviewers), 2026-06-23. **Update (Vera gate #794, 2026-07-12):** independently re-found by three reviewers of the #794 panel, and a cold `defect-verifier` re-derived `barCount` as 139 by running `processLilypond()` and ruled `real: true, broken: false, verdict: refactor` -- confirming the RR-only disposition here rather than upgrading it. The drift is now also *guarded*: `packages/pwa/e2e/bar-navigation.spec.ts` (`expectLastBarMatchesApp`) pins `#bar-field[max]`, which `MusicControls.ts:117` writes from `barCount`, to the spec's `LAST_BAR = 139`. A score change that moved `barCount` now fails e2e loudly instead of drifting silently from `setBar`'s literals. **Update (#673 re-hunt, 2026-06-23):** #673 typed both handlers `CustomEvent<MusicEventDetail>` (`pos: Position`; `choir`/`bar: number`, `part: PartType`), which makes the `Number(...)` coercions in `handleControlChange` (current `index.ts:203-208`) **provably redundant** — `handleCanvasClick` (`532-538`) already reads the same typed fields raw, and `setChoir`/`setBar` coerce internally. The clean fix for the coerce/un-coerce split is to drop the `Number()` calls so both handlers are identical (type-design + silent-failure confirmed the producers emit numbers, so this is type-honesty, not a runtime fix). `var current` (item 1) is also confirmed never-reassigned, so `const` is the precise fix. RR-only.

11. **Hoist the per-keystroke `partCodes` array and collapse its five cases.** The part-key block (current `index.ts:332-340`) allocates `["KeyS","KeyA","KeyT","KeyR","KeyB"]` on every part keypress, and the same ordered list is also the five `case` labels immediately above it. Hoist to a module constant beside `SCROLL_KEYS`/`REPEAT_EXEMPT_KEYS` (with an order comment: index -> `config.parts`, `KeyR` -> Baritone) and replace the five cases with one `if (PART_CODES.includes(e.code))`. Simplify — Q6: removes a per-keystroke allocation and ~5 lines; low risk (order is load-bearing). RR-only. code-simplifier, 2026-06-23. **Amended 2026-07-04 (spem-performance repass):** the same per-keystroke-allocation class recurs at lines 257/262 — `[...e.target.classList]` spreads to an array on every keydown where `classList.contains("control")` is allocation-free (and item 5's case-sensitivity fix wants `contains` anyway); fold into this fix.

12. **Remove the dead/stale inline comment markers; document the `setBar` wrap.** The `// TODO:`/`// BUG:` block (current `index.ts:91-99`) is stale backlog parked in source: line 91 "Change dark mode to moon/sun icons" is **done** (`darkswitch.svg` ships `#moon-icon`/`#sun-icon`, `updateDarkIcon()` toggles them, `darkmode.test.ts` pins it) — delete it; line 99 "loop() never finishes" is closed Item [#183](https://github.com/wainwright1000/spem-tools/issues/183) (comment names neither `loop()`) — confirm and delete; the remaining wishlist (title font, scroll-jitter, SVG build, CMD-B, highlight-part, lyrics) belongs on the board, not inline. Separately, the `setBar` comment (current `index.ts:158`) documents the 0-139 range but not the wrap-and-pause-at-140 / wrap-to-139 behaviour (the non-obvious part). Maintainability — Q7: replacing misleading comments with clear ones. RR-only. comment-analyzer, 2026-06-23.

13. **Pin the covered-but-unasserted `index.ts` behaviour with tests (test-hardening cluster).** `pr-test-analyzer` confirmed this file's known failure mode: code that executes during a test but is never asserted. The highest-value gaps: (a) `handleCanvasClick` (current `index.ts:649-654`) is entirely untested — no test dispatches `music-canvas-click`/`touchstart`/`touchend` through `index.ts` (this would have caught a mis-shaped `e.detail.position` from #673 — the exact class #673 touched); (b) the recording toggle (`toggleRecording`/`setRecording`/`KeyV`/`recordingswitch`) is untested — `recordinglabel.textContent` flip unasserted; (c) `handleControlChange` choir/part fan-out is covered-but-vacuous (`setbar.test.ts` dispatches `choir:0,part:"all"`, which early-return, asserting only `bar`); (d) `parseURL` only ever runs with an empty URL (the `early`/`light` deep-link branches are dead in tests); (e) `ArrowUp`/`ArrowDown` wrap + `setChoir` upper-clamp untested. Blocked on item 2 (export the core state functions). Maintainability — Q7: pinning currently-unverified behaviour. **Borderline #676-successor Tests ticket** — held RR-only per the #630 test-code steer; flagged for Andrew. pr-test-analyzer, 2026-06-23.

14. **Splitter-drag layout thrash: per-mousemove forced reflow of the score container.** Ticket [#759](https://github.com/wainwmr/spem-player/issues/759). `index.ts:109-116`: every drag `mousemove` calls `container?.getBoundingClientRect()` (a synchronous layout read) immediately after the previous event's `score.style.height` write invalidated layout, forcing a full reflow of the container holding the score SVG — at mouse-event rate (125-1000/s), several layouts per painted frame, for the whole drag. The read is content-redundant (the container rect does not change during the drag; only a child resizes), and each write also fires MusicScore's ResizeObserver re-measure (`MusicScore.ts:84-90`). The drag-time recurrence of the #92 forced-reflow class. Fix: capture the rect once on `mousedown` and reuse it; independently rAF-gate the height write. Performance — Q5 (named waste, perceptible as drag stutter on the interaction itself). Ticketable-TD. spem-performance repass, 2026-07-04.

15. **Use the active recording's choir count when clamping in `setChoir`.** `index.ts:127` clamps with `config.choirs[0].length - 1`, hard-coding the ALC recording. Both recordings currently have 8 choirs, so the bound is correct by data coincidence; a future recording with a different count would clamp against the wrong length. Design — Q7: remove a latent cross-recording inconsistency by using `config.choirs[current.recording]`. RR-only. type-design-analyzer, 2026-07-07.

16. **`parseURL()` applies a toggle where a target state is meant.** `index.ts:185-187`: `if (parsed.early) toggleScore();`. `toggleScore(forceEarly = false)` (`index.ts:503-504`) branches on `current.period === "modern" || forceEarly`, so a no-arg call genuinely toggles, and `toggleScore(false)` is **not** a no-op; only `toggleScore(true)` is idempotent. The code is correct today solely because `parseURL()` runs exactly once, at startup, when `current.period` is still `"modern"`. The specific future risk: adding a `popstate` (back/forward) handler or an in-app deep link would silently invert `?score=early`, flipping the score back to modern. Fix: `toggleScore(true)`, making `parseURL()` re-entrant. Maintainability — Q7 (a specific future change made safer). One line; RR-only, rides along with adjacent work. Surfaced by the `url.ts` hunt, 2026-07-08 (type-design-analyzer), while tracing `ParsedURL.early` to its consumer. Distinct from item 13(d), which notes only that `parseURL`'s deep-link branches are untested.

## 8. Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

- **Feedback payload reports `"loading"` during mid-play buffering** ([#835](https://github.com/wainwmr/spem-player/issues/835)). `deriveFeedbackStatus()` (`packages/pwa/index.ts:547-552`) tests `networkState === NETWORK_LOADING` before `paused`, so while a whole-work mp3 is still buffering after play begins the payload status reads `"loading"` rather than `"playing"`. Real and on the common path, but a known, accepted cost: the audio element alone cannot tell mid-play buffering from the pre-play load window, and the precedence is deliberately pinned by the author own test (`packages/pwa/src/test/feedback.test.ts:1038`, whose comment names this as the cost). A clean fix needs a second signal (a play-intent flag or `currentTime`), judged not worth it for diagnostic metadata. The related encapsulation ticket [#774](https://github.com/wainwmr/spem-player/issues/774) (expose `MusicControls.status()`) is closed. Surfaced by the 2026-07-15 cold-verify sweep.

## Resolved

### Fixed

- **Merge the identical `Enter` and `Space` keyboard branches** (was Tech Debt item 11). **Folded into [#711](https://github.com/wainwmr/spem-player/issues/711)** (merged `7adab98` via PR [#812](https://github.com/wainwmr/spem-player/pull/812), 2026-07-13). `keyboardTapped`'s two byte-identical `if` blocks for `Enter` and `Space` collapsed into one branch, `if (e.code === "Enter" || e.code === "NumpadEnter" || e.code === "Space")` (`packages/pwa/index.ts:328`): the change adds the NumpadEnter play/pause toggle the ticket fixed and removes the duplicate branch at the same time.
- **Log and disambiguate the feedback submit failure path** (was Tech Debt item 14). **Fixed in [#824](https://github.com/wainwmr/spem-player/pull/824)** (merged `96cdf0a`, 2026-07-14). The submit handler now uses two sibling handlers: success calls `showFeedbackResult` and failure calls `showFeedbackError`; the failure path logs the error (`console.error`) and carries the HTTP status (`throw new Error(`feedback POST failed: HTTP ${res.status}`)` at `index.ts:795`). The success path's 1500 ms auto-close no longer runs on failure, so the modal stays open with the typed message and rating intact.
- **Feedback payload always reported playback status as "paused"** (the stale-status defect). **Fixed in [#772](https://github.com/wainwmr/spem-player/issues/772)** (merged 11257f0 via PR #807, 2026-07-13). `State.status` was a stored mirror of playback state, written at startup and never updated, so every feedback payload carried `"paused"`. The field is removed from `State` (`packages/pwa/src/ts/common.ts:73-80`) and the status is now derived at read time in `updateFeedbackContext()` via `deriveFeedbackStatus()` (`packages/pwa/index.ts:460-465`), reading the audio element directly: `networkState === NETWORK_LOADING` gives `"loading"` (checked first, because `play()` flips `audio.paused` to false before its promise resolves), otherwise `audio.paused` distinguishes paused from playing. The stale-status class is now unrepresentable; supersedes the closed [#765](https://github.com/wainwmr/spem-player/issues/765). Residual, tracked in [#774](https://github.com/wainwmr/spem-player/issues/774) (tech debt, Controls): mid-play buffering also reads `"loading"` (the audio element alone cannot tell it from the pre-play load window), and `index.ts` reads `controls.audio` internals, an encapsulation leak; the fix exposes `MusicControls.status()` and reduces `deriveFeedbackStatus()` to call it.
- **Splitter drag shows no resize cursor** (was Defect 1). **Fixed in [#709](https://github.com/wainwmr/spem-player/issues/709)** (merged 8467e3b via PR #743, 2026-07-13). The filed one-word fix (`col.resize` -> `row-resize`) proved **insufficient** on its own: `document.body.style.cursor` is not inherited by the score/canvas, which set their own `cursor: crosshair`. The shipped fix toggles a `resizing-split` class on `<body>` during the drag, with `body.resizing-split, body.resizing-split * { cursor: row-resize !important; }` in `style.scss` forcing the cursor onto every element under the pointer, plus an `endDrag()` guard (`e.buttons === 0` on `mousemove`) so a release outside the window still clears the pin. Coverage: a jsdom unit test (`packages/pwa/src/test/splitter.test.ts`, class toggle + missed-release clear) and a Playwright e2e (`packages/pwa/e2e/splitter-cursor.spec.ts`, computed-cursor cascade); the e2e is the load-bearing guard, since jsdom cannot model the cascade. Accepted residual (not a fix): the pin clears on the next in-window mouse move after an out-of-window release, not instantly; judged not worth a `blur`/`mouseleave` handler for a cosmetic pin (Vera cycle-2 silent-failure-hunter agreed).

### Previously tracked

Board tickets:

- [#522](https://github.com/wainwmr/spem-player/issues/522) (Todo) — Part shortcuts fail on non-Latin keyboard layouts
- [#92](https://github.com/wainwmr/spem-player/issues/92) (Todo) — Forced reflow violation
- [#235](https://github.com/wainwmr/spem-player/issues/235) (Todo) — parseURL NaN state
- [#236](https://github.com/wainwmr/spem-player/issues/236) (Todo) — ?dark=0 has no effect
- [#240](https://github.com/wainwmr/spem-player/issues/240) (Todo) — ArrowUp/ArrowDown scroll page
- [#241](https://github.com/wainwmr/spem-player/issues/241) (Todo) — parseURL uses ALC intro beats for CotE
- [#10](https://github.com/wainwmr/spem-player/issues/10) (Todo) — Space/arrows on iPad wiggle page
- [#317](https://github.com/wainwmr/spem-player/issues/317) (In Progress) — Touch drag on canvas triggers rapid state updates
- [#402](https://github.com/wainwmr/spem-player/issues/402) (Todo) — Regression: audio ended fix from #98 accidentally reverted by PR #175
- [#417](https://github.com/wainwmr/spem-player/issues/417) (Todo) — Holding ArrowUp or ArrowDown only changes choir once
- [#570](https://github.com/wainwmr/spem-player/issues/570) (Todo) — Canvas tap triggers duplicate state updates from touchstart + touchend
- [#595](https://github.com/wainwmr/spem-player/issues/595) (Todo) — Board quality bar: tighten the bug definition and welcome some tech debt

Workbench items:

- Item [#182](https://github.com/wainwright1000/spem-tools/issues/182) — (closed — completed) setRecording does not propagate to score or canvas; the wiring gap in `packages/pwa/index.ts` remains and is tracked as Ticket [#237](https://github.com/wainwmr/spem-player/issues/237).
- Item [#183](https://github.com/wainwright1000/spem-tools/issues/183) — (closed — completed) loop() never finishes after playing to end
- Item [#213](https://github.com/wainwright1000/spem-tools/issues/213) — (closed — completed) URL parameter split on '=' truncates values containing '='. Fixed in `packages/pwa/src/ts/url.ts`.
- Item [#360](https://github.com/wainwright1000/spem-tools/issues/360) — (closed — completed) Alt-modifier handling asymmetry in `keyboardTapped`.
