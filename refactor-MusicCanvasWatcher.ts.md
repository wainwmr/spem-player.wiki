- **Generated:** 2026-06-12 16:52 UTC
- **Updated:** 2026-06-17 06:27
- **Commit:** `c569fb3`
- **Target file hash:** 7a308b73e0bc8bccaff06e22047b3241badab76eb58ee008dd2d698717bc2e34
- **Scope:** packages/pwa/src/ts/MusicCanvasWatcher.ts

## Summary

- Defects: 0
- Tech Debt: 11
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-16
- bh3 lens/reviewer pass: 2026-06-17 (CLAUDE) — 5 new Tech Debt (1 surfaced ticketable-TD, cross-cutting); 0 bugs; content unchanged since prior audit (hash identical)

## File-level summary

`packages/pwa/src/ts/MusicCanvasWatcher.ts` (54 lines) implements the `music-canvas-watcher` custom element: a footer status line that displays the hovered choir, part, and bar when the user interacts with the canvas. It listens for `music-canvas-hover` events and updates three internal `<span>` elements, showing the watcher with a 1.5-second auto-hide delay.

### Architecture

- Extends `MusicElement`, inheriting attribute-change propagation and custom event dispatch.
- Creates three output spans in `connectedCallback()`.
- Attaches hover listeners to all `music-canvas` elements in the document.
- Uses `setTimeout` for the auto-hide delay (fixed from `setInterval` in PR #212).

## Code character

Low error proneness for a display component. The dominant risks are DOM lifecycle gaps: `connectedCallback()` appends spans unconditionally, adds event listeners without a matching `disconnectedCallback()`, and uses unstored `.bind(this)` references. No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Missing `disconnectedCallback`:** Event listeners added in `connectedCallback()` are never removed. Pending timeouts are never cleared. If the element is disconnected and reconnected, duplicate listeners and spans accumulate. Attack vector: connect, hover, disconnect, reconnect; observe duplicate spans and multiple event handlers firing.
- **Bound listeners cannot be removed:** `this.handleCanvasHover.bind(this)` creates a new function reference that is never stored. Attack vector: disconnect and reconnect the element; the old bound handler still fires alongside any new one.
- **DOM elements recreated on every connection:** `connectedCallback()` appends spans unconditionally. Attack vector: reconnect the element and observe duplicate output spans.
- **Global canvas query:** `document.querySelectorAll("music-canvas")` attaches listeners to every canvas in the document. Attack vector: add a second `<music-canvas>` to the DOM and observe duplicate hover events.
- **Stale part output (unreachable):** When `pos.part` is `"all"`, the code skips updating `partoutput`. However, `music-canvas-hover` events are fired only from `#canvasHovered` in `MusicCanvas.ts`, which calls `#getMousePos`. That method computes `part` as a number 0-4. The `"all"` value is returned only by `#getTouchPos`, used for touch events that fire `music-canvas-touchstart` and `music-canvas-touchmove`. The watcher does not listen for touch events. This branch is unreachable in production.

## Test coverage

- **File:** `packages/pwa/src/test/canvaswatcher.test.ts`
- **Status:** 7 tests pass; ~2.2s runtime.
- **Coverage:** Statements 96.66%, Branches 88.88%, Functions 100%, Lines 100%.
- **Uncovered lines:** 39 (null guard branch).

### Must test

- Null guard on line 39 (defensive check for missing output elements).

### Should test

- Reconnection to verify no duplicate spans or listeners.
- Bounds-check behaviour when `pos.part` is outside 0-4.

### Skip

- Timer precision — not a logic concern.
- The `part === "all"` branch — unreachable in production (see False positives).

## Call frequency

- `connectedCallback()` — once per element instantiation (duplicates spans and listeners on reconnection).
- `handleCanvasHover()` — on every `music-canvas-hover` event (typically many per second during mouse movement over the canvas).

## Static analysis findings

1. `pos.part != "all"` uses loose equality (`!=`) instead of strict (`!==`).
2. `config.parts[pos.part]` lacks bounds checking; an invalid index produces `"undefined"` as textContent.
3. `const self = this` with old-style `function` callback could be replaced by an arrow function.
4. `document.querySelectorAll("music-canvas")` attaches listeners to every canvas in the document.

## Defects

None identified.

## Tech Debt

### 1. Bound event listeners cannot be removed

**Location:** Lines 27-33.

Listeners are added with `this.handleCanvasHover.bind(this)`, creating a new function reference that is never stored.

**Recommended fix:** Store the bound reference in a field (for example, `#boundHoverHandler`) so it can be removed in a future `disconnectedCallback()`.

### 2. DOM elements recreated on every connection without guard

**Location:** Lines 12-26.

If the element is disconnected and reconnected, it appends a second set of spans.

**Recommended fix:** Guard with an early-return or check for existing children.

### 3. Missing `disconnectedCallback`

**Location:** Not present — should override `MusicElement.disconnectedCallback()`.

No cleanup is performed when the element is removed from the DOM. Event listeners on `music-canvas` elements remain active, and pending timeouts still fire.

**Recommended fix:** Override `disconnectedCallback()` to:

1. Remove all `music-canvas-hover` listeners from `music-canvas` elements.
2. Clear any pending timeout via `clearTimeout(this.intId)`.
3. Optionally clear the output spans.

### 4. Loose equality (`!=`) instead of strict (`!==`)

**Location:** Line 43.

```typescript
if (pos.part != "all") {
```

**Recommended fix:** Use `!==` for type-safe comparison.

### 5. Global canvas query attaches to every `music-canvas`

**Location:** Line 27.

```typescript
const canvi = document.querySelectorAll("music-canvas");
```

The watcher listens for hover events on every `<music-canvas>` in the document. The application currently instantiates one canvas, but a second canvas would cause duplicate hover events on a single watcher.

**Recommended fix:** Either pass the target canvas explicitly, listen only on the canvas associated with this watcher, or use event delegation from a known parent.

### 6. Old-style `const self = this` closure

**Location:** Lines 49-51.

```typescript
const self = this;
this.intId = setTimeout(function () {
  self.classList.add("hide");
}, 1500);
```

**Recommended fix:** Use an arrow function to avoid the `self` alias:

```typescript
this.intId = setTimeout(() => {
  this.classList.add("hide");
}, 1500);
```

**RR-only.** The arrow-function replacement removes one alias and one function expression (a real but trivial one-liner). Under the worth-the-cost rule the micro-reduction does not justify a standalone ticket, so it rides along with adjacent work rather than qualifying as a ticketable #484 Simplify.

### 2026-06-17 bh3 lens/reviewer pass (CLAUDE)

Five items from the improvement-lens sweep (step 8) and the toolkit reviewers (step 9:
code-simplifier, comment-analyzer, type-design-analyzer). The file content is unchanged since
the prior audit (hash identical), so the six items above re-confirm unchanged; these five are new
angles the prior defect/lifecycle pass did not raise. One is a **surfaced ticketable-TD** candidate
(cross-cutting; its home is the event system, not this file — not filed); the rest are RR ride-alongs.

### 7. Type the custom-event payload across the event system (Q7 — surfaced ticketable-TD, cross-cutting) — **Fixed in [#646](https://github.com/wainwmr/spem-player/issues/646)** (merged PR #673)

From the type-design reviewer. `handleCanvasHover(e: CustomEvent)` (line 38) reads `e.detail.position`
(line 40) off an un-generic `CustomEvent`, so `e.detail` is `any` and `pos` is effectively `any`. This
is not local: `MusicElement.fireEvent` (`MusicElement.ts:92-107`) emits the single un-generic
`CustomEvent` for **9 event types across 4 emitters**, so every consumer's `e.detail` is untyped and a
`Position` shape drift would break nothing at compile time. The fix belongs at the producer: a shared
`MusicEventDetail` (`{ position: Position }`) type in `common.ts`, `fireEvent` dispatching
`CustomEvent<MusicEventDetail>`, and a
`declare global { interface HTMLElementEventMap { "music-canvas-hover": CustomEvent<MusicEventDetail>; ... } }`
augmentation so the `as (e: Event) => void` cast (line 31) can be dropped for end-to-end safety. Q7
(compiler-enforced contract; names a real future bug — silent `Position` drift). **Surfaced for the
coherent-unit gate; not filed here** — the right home is a MusicElement/event-system ticket, not a
watcher-local patch. (The watcher is where it surfaced.)

### 8. Comment the unreachable `part != "all"` branch (Q7 — RR)

From the comment reviewer. Line 43's `if (pos.part != "all")` reads to a cold maintainer as a possible
missing-`else` / stale-`partoutput` bug (the reviewer hit exactly this). It is **not** a bug: the branch
is unreachable in production (the watcher listens only for `music-canvas-hover`, which
`MusicCanvas.#canvasHovered` fires with a numeric `part`; `"all"` comes only from touch events the
watcher does not listen for — re-verified 2026-06-17; see False Positive 1 / #190). The RR records the
unreachability but the **code** does not; a one-line in-code note naming the sentinel and the
unreachability would prevent the misread. RR-only.

### 9. Extract the three span-creation blocks (Q6 — RR ride-along)

From the simplifier. Lines 15-25 repeat `createElement("span")` + `setAttribute("id", …)` + `append`
three times; a `#makeSpan(id)` helper removes the 3-fold repetition (~2 net lines). Thin margin, and it
touches the same lines as the reconnect-guard item (Tech Debt 2), so fold it into that fix rather than a
standalone change. RR-only.

### 10. Name the `1500` auto-hide delay (Q6/Q7 — RR, small)

From the comment reviewer. Line 50's bare `1500` literal has no unit or rationale; extract to a named
constant (e.g. `HOVER_HIDE_DELAY_MS`). RR-only.

### 11. Group the `intId` field with the other field declarations (trivial RR)

From the simplifier and type-design reviewers. `intId` is declared mid-class (line 36) rather than with
the three output-span fields (lines 8-10). Cosmetic relocation, no count benefit. RR-only.

## Investigations

None identified.

## False Positives

### 1. Unreachable branch for `part === "all"`

**Location:** Lines 43-45.

```typescript
if (pos.part != "all") {
  this.partoutput.textContent = config.parts[pos.part];
}
```

`pos.part` is never `"all"` in production. `MusicCanvas.ts` `#getMousePos` always returns numeric parts 0-4; `"all"` is returned only by `#getTouchPos`, which fires touch events (`music-canvas-touchstart` / `music-canvas-touchmove`) that the watcher does not listen for. The branch has existed since the watcher's creation and was never reachable.

[#190](https://github.com/wainwmr/spem-player/issues/190) was filed for the stale-text symptom but closed as `not_planned` once the unreachable path was confirmed. No code change warranted unless the watcher is extended to handle touch events.

### 2. `config.parts` access without bounds check

**Location:** Line 44.

```typescript
this.partoutput.textContent = config.parts[pos.part];
```

If `pos.part` were outside the array bounds, `textContent` would be set to `"undefined"`. In production the value is produced by `MusicCanvas.ts` `#getMousePos`, which computes `part` as `Math.floor((y % 1) * config.parts.length)` and therefore always returns 0-4. The array lookup is defended by the event producer, so the defect is not reachable in normal use.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously resolved

- `setInterval` used where `setTimeout` is semantically correct — fixed in PR #212.
- `super.connectedCallback()` called twice — fixed in PR #212.

### Previously tracked

- [#190](https://github.com/wainwmr/spem-player/issues/190) — (closed — not_planned) "Dead code in MusicCanvasWatcher.ts handleCanvasHover".
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) "disconnectedCallback leaves canvas listeners and breaks reconnect" (MusicCanvas, not this file; the watcher's equivalent lifecycle gap is still open, see Tech Debt 1-3).
