- **Generated:** 2026-06-24 00:16 UTC
- **Updated:** 2026-07-07 19:34 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/ts/MusicElement.ts
- **Target file hash:** 00f867646649280bea88edda9bf62ba91ed65135ce8602826ef71c1c4fcd2930
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 11
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-17
- BT-v4 (2026-07-07): item 4 (define swallow) escalated to Ticket [#779](https://github.com/wainwmr/spem-player/issues/779) on stale-class-shadowing evidence from the helpers.ts hunt; all other items unchanged.
- BT-v3 (2026-06-24): re-hunted post-#673 (event-detail typing). #673 typing verified SOUND (no defect; CustomEvent&lt;MusicEventDetail&gt; is a real dispatch constraint, RecordingIndex construct-don't-cast). Item 8 (var-&gt;const) resolved by #673. Items 1-7 re-confirmed RR (item 1 setBar guard verified true+complete via index.ts both-bounds clamp). +4 new RR-TD (items 9-12) from the type-design + silent-failure reviewers.

## File-level summary

`packages/pwa/src/ts/MusicElement.ts` (119 lines) is the abstract base class for all
music-related custom elements. Since #673 (2026-06-19), `fireEvent` dispatches a
typed `CustomEvent<MusicEventDetail>`, the `recording` field is typed
`RecordingIndex`, and `setRecording` constructs via `toRecordingIndex`. It holds shared state (`recording`, `choir`,
`voicePart`, `bar`, `playing`), handles attribute changes via
`attributeChangedCallback`, and dispatches custom events with position detail.

**Architecture:**

- Extends `HTMLElement` directly (not `HTMLDivElement` or another built-in).
- `attributeChangedCallback` delegates to typed setters (`setChoir`, `setPart`,
  `setBar`, `setPlaying`, `setRecording`).
- Every setter fires the same event type (`music-controls-changed`) after
  updating state.
- `define()` is a static wrapper around `window.customElements.define()` that
  silently catches all errors.
- `disconnectedCallback()` is empty. Subclasses must override it to clean up
  listeners, but coverage is inconsistent (BT-v2 2026-06-17 update):
  `MusicCanvas.ts` now removes all listeners symmetrically (#485/#483/#554);
  `MusicScore.ts` removes wheel and mousemove but not click; `MusicControls.ts`
  and `MusicCanvasWatcher.ts` have no `disconnectedCallback` at all.

**Consumption path:** Imported by `MusicScore.ts`, `MusicCanvas.ts`,
`MusicControls.ts`, and `MusicCanvasWatcher.ts`. Tested by
`packages/pwa/src/test/musicelement.test.ts`.

## Code character

Low error proneness for a base class, but several structural gaps propagate to
all subclasses.

- **Inconsistent validation:** `setChoir`, `setPart`, and `setRecording` clamp
  inputs to valid ranges, but `setBar` and `setPlaying` do not.
- **Silent failure:** `define()` swallows all exceptions, and
  `attributeChangedCallback` silently ignores unknown attributes.
- **Event uniformity:** all state changes emit the same event type, forcing
  listeners to inspect `event.detail` to distinguish the source.
- **Lifecycle gaps:** empty `connectedCallback`, `disconnectedCallback`, and
  `adoptedCallback` provide no base-line cleanup or setup.
- **Cross-cutting async pattern:** 4 of 5 custom elements declare
  `async connectedCallback()` with no `await`.

No markers, no console output, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **setBar accepts out-of-range values:** `setBar()` calls `toNum(b, false)`
  with no maximum. Confirmed by probe `probe-setbar-range.ts`: negative values
  and values > 139 propagate without clamping.
- **setChoir hardcodes ALC choir count:** `setChoir()` uses
  `config.choirs[0].length - 1`. Confirmed by probe
  `probe-choir-alc-hardcode.ts`: if CotE ever has a different choir count,
  the clamp would be wrong.
- **setPlaying treats number 1 as true:** `playing == true` uses loose equality,
  so `setPlaying(1)` sets `this.playing = true`.
- **define() swallows all errors:** The catch block suppresses every exception,
  including invalid tag names or genuine registration failures.
- **attributeChangedCallback silently ignores unknown attributes:** The
  `default` case does nothing.
- **async callbacks with no await:** `connectedCallback()` and
  `attributeChangedCallback()` are declared `async` but contain no `await`.
  MusicScore.ts, MusicCanvasWatcher.ts, and MusicControls.ts share the same
  pattern (only MusicCanvas.ts actually awaits inside `connectedCallback`).
- **Empty disconnectedCallback:** Subclasses inherit an empty disconnect, so
  listener cleanup is ad-hoc and inconsistent across the codebase.

## Test coverage

- **File:** `packages/pwa/src/test/musicelement.test.ts`
- **Status:** 4 tests pass.
- **Coverage (2026-06-16):** Statements 97.22%, Branches 83.33%, Functions
  100%, Lines 97.22%.
- **Uncovered:** setters (`setChoir`, `setPart`, `setBar`, `setPlaying`,
  `setRecording`), `isPlaying()`, and most of `fireEvent()`.

**Must test:**

- `setBar()` with out-of-range values.
- `setPlaying()` with numeric and string inputs.
- `define()` with invalid tag names.
- `disconnectedCallback()` inherited behaviour when subclasses do not override.

**Should test:**

- `attributeChangedCallback` with unknown attribute names.
- `fireEvent()` with and without explicit position argument.
- `setChoir()` with recording set to CotE (if choir counts ever diverge).

**Skip:**

- Empty `adoptedCallback()` — trivial pass-through.

## Call frequency

- `attributeChangedCallback()` — on every observed attribute change for every
  custom element instance.
- `setChoir()` / `setPart()` / `setBar()` / `setPlaying()` / `setRecording()` —
  called by `attributeChangedCallback` and directly by subclasses.
- `fireEvent()` — on every state change (typically dozens of times per user
  interaction).
- `define()` — once per element class during module initialisation.

## Static analysis findings

None identified beyond the items in Refactor and Investigation sections below.

## Defects

None identified.

## Tech Debt

**BT-v2 reclassification 2026-06-17.** Re-judged against current source (117 lines)
and the orchestration-layer guards. `MusicElement.ts` is the user-facing base
class, so a real-and-broken finding would be a **Bug** — but none of the eight is
broken: the unclamped `setBar` (item 1) and the loose-equality `setPlaying`
(item 3) are guard-defended at the orchestration layer (`index.ts` clamps the bar
attribute, wraps 140+ to 0, and the `playing` attribute is only ever the strings
`"true"`/`"false"`; Item [#61](https://github.com/wainwright1000/spem-tools/issues/61) closed); the
`config.choirs[0]` clamp (item 2) is latent (the piece is fixed at 8 choirs);
`define()` swallowing (item 4) was judged to only ever hide the benign
already-defined error *(Updated 2026-07-07: overturned — escalated to Ticket
[#779](https://github.com/wainwmr/spem-player/issues/779); see item 4)*;
the rest are design/cleanup. The others stay **RR-only Tech Debt** — none earns a
standalone ticket under the worth-the-cost rule (#484). **Surfaced for the
coherent-unit gate:** items 1-4 are a "setter validation/equality hardening" unit,
and item 7 plus the subclass disconnect gaps (MusicScore's missing click removal,
MusicControls' absent `disconnectedCallback`) are a cross-file "base-class lifecycle
cleanup" unit; my verdict on both is RR-only ride-along (latent, no user impact).

### 1. setBar() does not clamp to valid bar range

**Location:** Line 72.

```typescript
setBar(b: string | number) {
  this.bar = toNum(b, false);
  this.fireEvent("music-controls-changed");
}
```

Unlike `setChoir()`, `setPart()`, and `setRecording()`, `setBar()` does not
validate or clamp the input. This allows invalid bar values to propagate to
subclasses and event listeners.

**Recommended fix:** add a max clamp:
`this.bar = toNum(b, false, config.barCount - 1);` (or derive the max from
bartime/barno length).

### 2. setChoir() hardcodes ALC choir count

**Location:** Line 59.

```typescript
setChoir(c: string | number) {
  this.choir = toNum(c, true, config.choirs[0].length - 1);
  this.fireEvent("music-controls-changed");
}
```

The clamp uses `config.choirs[0]` regardless of the current recording. Both
ALC and CotE currently have 8 choirs, so this is latent.

**Reachability verification (2026-06-11):** Both recordings define exactly 8
choirs (`config.choirs[0].length === config.choirs[1].length === 8`). A user
switching recordings never encounters a different choir count. Tallis's *Spem
in alium* is structurally fixed at 8 choirs; the configuration is not expected
to vary. Downgraded from Bug candidate to Refactor; thread is dead unless a
future recording diverges.

**Recommended fix:** use `config.choirs[this.recording].length - 1`.

### 3. setPlaying() uses loose equality

**Location:** Line 78.

```typescript
this.playing =
  (typeof playing == "string" && playing == "true") || playing == true;
```

`playing == true` evaluates to true for `1`, `"1"`, and any truthy object, not
just the boolean `true`.

**Recommended fix:** use strict equality `===` for both comparisons.

### 4. define() swallows all registration errors [#779](https://github.com/wainwmr/spem-player/issues/779)

**Location:** Lines 109--116.

The catch block suppresses every exception. A genuine failure (e.g., invalid
tag name) is silently ignored.

**Recommended fix:** check `window.customElements.get(tag)` before defining, or
re-throw non-duplicate errors.

*(Updated 2026-07-07: escalated from RR-only to Ticket
[#779](https://github.com/wainwmr/spem-player/issues/779) by the helpers.ts
bug-hunt. New evidence overturning the "benign already-defined" judgement: the
custom-element registry survives `vi.resetModules()`, so a second
`setupIntegrationFixture()` call re-defines with a fresh class, the throw is
swallowed, and the DOM keeps upgrading with the OLD class while tests import
the NEW module — stale-class shadowing with zero signal, contradicting the
fixture's own contract comment. Convergent: silent-failure and correctness
reviewers, 2026-07-07. See refactor-helpers.ts.md.)*

### 5. All setters fire the same event type

**Location:** Lines 59--85.

Every setter emits `"music-controls-changed"`. Listeners that only care about
bar changes must inspect `event.detail.position` to determine what changed.

**Recommended fix:** include the changed property name in the event detail, or
use distinct event types per property.

### 6. async callbacks with no await

**Location:** Lines 25 and 31.

`connectedCallback()` and `attributeChangedCallback()` are declared `async` but
contain no `await` expressions. The same pattern exists in `MusicScore.ts`,
`MusicCanvasWatcher.ts`, and `MusicControls.ts` (only `MusicCanvas.ts` actually
awaits inside `connectedCallback`).

**Recommended fix:** remove the `async` keyword from `connectedCallback()` and
`attributeChangedCallback()` in this file; evaluate the same change in
subclasses.

### 7. Empty disconnectedCallback provides no base-line cleanup

**Location:** Line 27.

The base class declares an empty `disconnectedCallback()`. Subclasses that
forget to override it (or override incompletely) leak event listeners. The
inconsistent cleanup across subclasses is a direct consequence (BT-v2 2026-06-17,
updated against current subclass state):

- `MusicCanvas.ts` now removes **all** listeners and cancels both loops symmetrically (fixed in #485/#483/#554 — see `refactor-MusicCanvas.ts.md`).
- `MusicScore.ts` removes wheel and mousemove but not click (still RR-only).
- `MusicControls.ts` has no override at all (still RR-only).
- `MusicCanvasWatcher.ts` has no override at all.

**Recommended fix:** add a protected `listeners` array in the base class and
provide `addListener()` / `removeAllListeners()` helpers so subclasses register
through the base and cleanup is automatic.

### 9. Event dispatch and listener type-safety are hand-synced, not compile-linked

**Location:** `common.ts:18-30` (`MusicEventType`) vs `common.ts:54-67` (`HTMLElementEventMap` augmentation); used at `MusicElement.ts:94,102`.

PR #673 typed dispatch via `CustomEvent<MusicEventDetail>` (sound — a real dispatch-side constraint). But dispatch-side safety (`MusicEventType`) and listener-side safety (the `HTMLElementEventMap` augmentation) are two **separately maintained** lists with no compile-time link. Add a 13th event name to `MusicEventType` without the matching map key and dispatch stays typed while every `addEventListener` for that name silently degrades to the base overload (`e: Event`, detail untyped). Latent (the two lists agree today); the listener-side guarantee is only as good as manual upkeep.

**Recommended fix (zero-runtime):** add an exhaustiveness assert so the build fails if a name lacks a map key:

```typescript
type _AssertMapCoversEvents = MusicEventType extends keyof HTMLElementEventMap ? true : never;
```

BT-v3 (2026-06-24): RR-only. Q7 in **production** code (not area-weighted-down), names a specific future risk (silent listener-untyping on event-name drift), cheap fix — a defensible standalone ticket, but held RR-only per the worth-the-cost ride-along. Found by the type-design reviewer.

### 10. value-blind typed detail and public mutable fields

**Location:** `MusicElement.ts:17-21` (public fields), `66-101` (setters / `fireEvent` / `Position`).

The now-typed event detail is **shape-honest but value-blind**: `voicePart: PartType` (`"all" | number`), `bar: number`, and `choir: number` are public, mutable, and unconstrained at the type level, so (a) a non-`"all"` non-numeric part string flows through `toNum` to `NaN` (a valid `number`, hence a valid `PartType`); (b) `el.bar = NaN`, `el.voicePart = -1`, `el.recording = 7 as RecordingIndex` bypass every coercion the setters/`toRecordingIndex` enforce. Not reachable as a defect (the live ingress clamps; see item 1 and Investigation A/C), but the typed `Position` detail carries unchecked values.

**Recommended fix:** brand the index types (`PartIndex`, `ChoirIndex`) with constructors mirroring `toRecordingIndex`, and make the state fields `protected`/`#private` so the typed detail carries real value guarantees.

BT-v3 (2026-06-24): RR-only, Q7. Same family as the recurring immutable/readonly-domain-model observation. Held. Found by the type-design reviewer (consolidates its F1/F3/F4).

### 11. attributeChangedCallback parameters typed `string`, platform passes `string | null`

**Location:** `MusicElement.ts:33-38`.

The custom-elements spec passes `null` for `oldValue`/`newValue` on attribute add/remove, but the signature types both as `string`. Not broken now (the `==` guard handles `null`; the setters' `string | number` params accept it), but the type is dishonest — a future `newValue.trim()` would typecheck and throw.

**Recommended fix:** type both params `string | null` and handle `null` explicitly.

BT-v3 (2026-06-24): RR-only, Q7 minor (type-honesty). Found by the type-design reviewer.

### 12. fireEvent `cancelable: true` is inert

**Location:** `MusicElement.ts:102-108`.

Every `music-*` `CustomEvent` is created with `cancelable: true`, but `dispatchEvent`'s return is discarded and no listener anywhere calls `preventDefault()` on a fired music event (verified: the only `preventDefault()` calls in `src/ts` are on DOM Keyboard/Pointer/Touch/Submit events). The flag implies a cancellation contract nothing enforces.

**Recommended fix:** drop `cancelable: true`.

BT-v3 (2026-06-24): RR-only, cosmetic. Found by the silent-failure reviewer.

### 13. define() detached call silently no-ops at runtime

**Location:** `MusicElement.ts:114-118` (post-#779 shape).

The `this: typeof MusicElement` parameter makes a detached call
(`const d = X.define; d(tag)`) a compile error, but at runtime (a JS caller, an
`as any` escape, `.call(undefined, tag)`) `existing === this` collides on
`undefined === undefined` for an unregistered tag and silently no-ops; with a
registered tag it reaches `this.name` and throws a bare TypeError instead of
the crafted message. All in-repo callers are type-checked, and the
`@ts-expect-error` pin in musicelement.test.ts fails `check:types` if the
guard decays, so the runtime hole has no reachable path today.

**Recommended fix:** one line at the top of `define`:
`if (this === undefined) throw new TypeError("MusicElement.define called detached")`,
and flip the detached-call test from pinning the no-op to pinning the throw.

Vera gate on [#779](https://github.com/wainwmr/spem-player/issues/779)
(cycle 2, 2026-07-16), silent-failure + type-design lenses convergent.
Maintainable, RR-only; rides along with the next MusicElement.ts change.

### 14. Mismatch error message is least actionable in the stale-module case

**Location:** `MusicElement.ts:123-131` (post-#779 shape).

In the motivating scenario (same source re-imported after `vi.resetModules()`)
the thrown message shows identical class names asserting they are "different"
(`registered: MusicControls, attempted: MusicControls`). The source comment
decodes this, but the developer reads the message in a vitest failure, not the
source.

**Recommended fix:** when `existingName === this.name`, append a clause such as
"(identical names indicate a stale module instance; call
setupIntegrationFixture at most once per test file)".

Vera gate on [#779](https://github.com/wainwmr/spem-player/issues/779)
(cycle 2, 2026-07-16). Maintainable, RR-only ride-along.

### 15. The `existing as { name?: string }` cast is probably unnecessary

**Location:** `MusicElement.ts:126-127` (post-#779 shape).

`CustomElementConstructor` should already expose `Function.name: string`
through the apparent members of construct-signature types, so the plain
property read should type-check; the cast is sound (least-assertive, widens
rather than lies) but is one more assertion to keep true.

**Recommended fix:** delete the cast and run `check:types`; keep it only if the
compiler objects.

Vera gate on [#779](https://github.com/wainwmr/spem-player/issues/779)
(cycle 2, 2026-07-16), type-design lens. RR-only, cosmetic.

## Investigations

### A. config.choirs[0] hardcoding — latent divergence risk

Both ALC and CotE currently define 8 choirs, so `config.choirs[0].length` and
`config.choirs[1].length` are equal. If a future recording has a different
choir count, `setChoir()` and all code that iterates over
`config.choirs[0].length` (including `MusicCanvas.ts` and `MusicControls.ts`)
will behave incorrectly for that recording.

**Confirmed:** No caller uses recording-specific choir counts
(`config.choirs[this.recording].length`); all callers hardcode
`config.choirs[0].length`. A guard is warranted — callers should use
`config.choirs[this.recording]` for defensive consistency. Spem in alium is
structurally fixed at 8 choirs, so divergence is impossible for this piece;
the hardcoding is latent, not a currently reachable bug. A related user-visible
symptom (controls dropdown showing ALC names for CotE) was filed as board
ticket [#398](https://github.com/wainwmr/spem-player/issues/398).

**Resolution:** Resolved 2026-05-28 — Refactor.

### B. Async reconnect race during #init()

Tracked in ticket [#203](https://github.com/wainwmr/spem-player/issues/203) / Item [#128](https://github.com/wainwright1000/spem-tools/issues/128).

`MusicCanvas.ts` calls `await this.#init()` inside `connectedCallback()`. If
the element is disconnected while `#init()` is still running,
`processLilypond()` may complete on a detached element and listeners may be
attached to a canvas that is no longer in the DOM.

**What would confirm this:** simulate a disconnect during `#init()` and inspect
`this.canvas.isConnected` after the promise settles.

### C. toNum max===0 latent clamping bug

`toNum()` in `common.ts` uses `if (max)` to decide whether to clamp. When `max` is `0`, the condition is falsy and clamping is skipped. No current caller passes `max === 0` (`config.choirs[0].length - 1 = 7`, `config.parts.length - 1 = 4`, `this.bars.length = 139`), so the bug is latent.

**Reachability verification:** All callers pass positive max values. No user
action can produce `max = 0` in the current production configuration. Thread is
dead unless the configuration changes. See `refactor-common.ts.md` Refactor item
1 for the canonical entry.

**Resolution:** Resolved 2026-06-11 — Refactor (reachability failed).

### D. fireEvent rapid firing under rapid attribute changes

Every setter calls `fireEvent("music-controls-changed")`. Rapid consecutive
attribute changes (e.g., keyboard-held arrow keys, rapid choir switching) fire
dozens of events per second. `packages/pwa/index.ts` listens for these events and updates
other components on every frame.

**What would confirm this:** instrument `fireEvent()` with a counter during a
stress test and measure events per second.

**Resolution:** Resolved 2026-05-27 — Refactor. A single ArrowDown press triggers 3
`music-controls-changed` events (controls, score, canvas). At keyboard repeat
rate (~30 Hz) this produces ~90 events/second. `handleControlChange` in
`packages/pwa/index.ts` is invoked for each event, and `MusicScore.setChoir()` calls
`await #loadScore()` without cancellation. The overlapping async calls can
interleave and corrupt the score DOM state. Debouncing keyboard events in
`packages/pwa/index.ts` or adding cancellation to `MusicScore.#loadScore()` would prevent
the storm. The race condition symptom is tracked by Item [#62](https://github.com/wainwright1000/spem-tools/issues/62).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- (resolved 2026-06-24, BT-v3) **Tech Debt 8 — `var position` should be `const`.** Resolved by #673: `fireEvent` now declares `const position` (current line 95). Verified on `main` at commit 3981fb2.
- [#177](https://github.com/wainwmr/spem-player/issues/177) — (closed — completed) setBar
  accepts invalid bars 140 and 141. *(Todo, specified)*
- [#184](https://github.com/wainwmr/spem-player/issues/184) — (closed — completed) Bar input
  NaN handling. Public API should validate and clamp, not just the DOM event
  handler.
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed)
  disconnectedCallback leaves canvas listeners and breaks reconnect.
- Item [#61](https://github.com/wainwright1000/spem-tools/issues/61) — (closed — completed) setBar() accepts out-of-range bar values
- Item [#128](https://github.com/wainwright1000/spem-tools/issues/128) — (closed — completed) Async reconnect race during #init() may leave listeners on a
  detached canvas
- Item [#156](https://github.com/wainwright1000/spem-tools/issues/156) — (closed — completed) config.choirs[0] hardcoding — latent divergence risk if recording choir counts differ
- Item [#157](https://github.com/wainwright1000/spem-tools/issues/157) — (closed — completed) toNum() treats max===0 as no-max — latent clamping bug
- Item [#158](https://github.com/wainwright1000/spem-tools/issues/158) — (closed — completed) fireEvent() called on every attribute change — rapid-fire event storm under held keys
