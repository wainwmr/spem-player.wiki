- **Generated:** 2026-05-12 10:26 UTC
- **Updated:** 2026-05-12 10:26 UTC
- **Commit:** c63800d
- **Target file hash:** 51649a29ce368a08d0ce8d2210c458485622c72a

## File-level summary

`src/ts/MusicCanvasWatcher.ts` (54 lines) implements the `music-canvas-watcher` custom element: a footer status line that displays the hovered choir, part, and bar when the user interacts with the canvas. It listens for `music-canvas-hover` events and updates three internal `<span>` elements, showing the watcher with a 1.5-second auto-hide delay.

**Architecture:**

- Extends `MusicElement`, inheriting attribute-change propagation and custom event dispatch.
- Creates three output spans in `connectedCallback()`.
- Attaches hover listeners to all `music-canvas` elements in the document.
- Uses `setTimeout` for the auto-hide delay (fixed from `setInterval` in PR #212).

## Code character

Low error proneness for a display component. The dominant risks are:

- **Unreachable defensive code:** `handleCanvasHover()` contains a branch for `pos.part === "all"` that is never hit in production. Hover events always carry numeric parts; touch events use different event names that the watcher does not listen for.
- **DOM lifecycle gaps:** `connectedCallback()` appends spans unconditionally and adds event listeners without a matching `disconnectedCallback()` to remove them or clear pending timeouts.

No markers, no console output, no commented-out code, no dead code beyond the unreachable branch.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Stale part output (unreachable):** When `pos.part` is `"all"`, the code skips updating `partoutput`. However, `music-canvas-hover` events are fired only from `#canvasHovered` in `MusicCanvas.ts` (lines 596-599), which calls `#getMousePos`. That method computes `part` as `Math.floor((y % 1) * config.parts.length)` (line 580), always returning a number 0-4. The `"all"` value is returned only by `#getTouchPos` (line 619), used for touch events that fire `music-canvas-touchstart` and `music-canvas-touchmove`. The watcher does not listen for touch events. This branch has existed since the watcher's creation in commit `a794162` and was never reachable in production. Attack vector: manually dispatch a `music-canvas-hover` event with `part = "all"` after a specific part event; the part name persists because the branch is skipped.
- **Missing `disconnectedCallback`:** Event listeners added in `connectedCallback()` are never removed. Pending timeouts are never cleared. If the element is disconnected and reconnected, duplicate listeners and spans accumulate. Attack vector: connect, hover, disconnect, reconnect; observe duplicate spans and multiple event handlers firing.
- **Bound listeners cannot be removed:** `this.handleCanvasHover.bind(this)` creates a new function reference that is never stored. Attack vector: disconnect and reconnect the element; the old bound handler still fires alongside any new one.
- **Global canvas query:** `document.querySelectorAll("music-canvas")` attaches listeners to every canvas in the document. Attack vector: add a second `<music-canvas>` to the DOM and observe duplicate hover events.

## Test coverage

- **File:** `src/test/canvaswatcher.test.ts`
- **Status:** 7 tests pass.
- **Coverage:** Statements 96.66%, Branches 88.88%, Functions 100%, Lines 100%.
- **Uncovered lines:** 39 (null guard).

**Must test:**

- Hover sequence: specific part followed by `part = "all"` to verify part output is cleared.

**Should test:**

- Reconnection to verify no duplicate spans or listeners.
- Null guard on line 39 (defensive check for missing output elements).

**Skip:**

- Timer precision — not a logic concern.

## Call frequency

- `connectedCallback()` — once per element instantiation (duplicates spans and listeners on reconnection).
- `handleCanvasHover()` — on every `music-canvas-hover` event (typically many per second during mouse movement over the canvas).

## Refactor items

### 1. Unreachable branch for `part === "all"`

**Location:** Lines 43-45.

```typescript
if (pos.part != "all") {
  this.partoutput.textContent = config.parts[pos.part];
}
```

Deep investigation (2026-05-04 and 2026-05-12) confirmed that `pos.part` is never `"all"` in production:

1. `MusicCanvas.ts` `#getMousePos` (line 580) computes `part` as `Math.floor((y % 1) * config.parts.length)`, always returning 0-4.
2. `MusicCanvas.ts` `#getTouchPos` (line 619) returns `"all"`, but touch events fire `music-canvas-touchstart` and `music-canvas-touchmove`, not `music-canvas-hover`. The watcher does not listen for touch events.
3. This branch has existed since the watcher's creation in commit `a794162` and was never reachable.

The test `handleCanvasHover hides part output for 'all' parts` in `src/test/canvaswatcher.test.ts` (lines 49-63) tests unreachable code on a fresh watcher. It does not test the stale-text transition (specific part followed by `"all"`), which a probe confirmed fails.

**Recommended fix:** Add an explicit `else` clause to clear `partoutput` when `pos.part === "all"`. This makes the code defensive against custom events or future canvas logic changes. Alternatively, remove the unreachable branch and the associated dead test if touch-event support for the watcher is not planned.

**Tracked:** [#190](https://github.com/wainwmr/spem-player/issues/190) — (Todo) "Dead code in MusicCanvasWatcher.ts handleCanvasHover". The ticket body describes a user-facing stale-text bug, but the described reproduction path is unreachable. The fix (adding `else { this.partoutput.textContent = ""; }`) is trivial defensive coding.

### 2. `setInterval` used where `setTimeout` is semantically correct

**Location:** Lines 48-52.

The tooltip hide delay should fire once, not repeatedly.

**Recommended fix:** Replace with `setTimeout` and change `intId` type to `ReturnType<typeof setTimeout>`.

**Status:** Fixed in PR #212.

### 3. `super.connectedCallback()` called twice

**Location:** Lines 12 and 24 in the original code.

The second call was redundant.

**Recommended fix:** Remove the second call.

**Status:** Fixed in PR #212.

### 4. Bound event listeners cannot be removed

**Location:** Lines 27-33.

Listeners are added with `this.handleCanvasHover.bind(this)`, creating a new function reference that is never stored.

**Recommended fix:** Store the bound reference in a field (for example, `#boundHoverHandler`) so it can be removed in a future `disconnectedCallback()`.

### 5. DOM elements recreated on every connection without guard

**Location:** Lines 12-26.

If the element is disconnected and reconnected, it appends a second set of spans.

**Recommended fix:** Guard with an early-return or check for existing children.

### 6. Missing `disconnectedCallback`

**Location:** Not present — should override `MusicElement.disconnectedCallback()`.

No cleanup is performed when the element is removed from the DOM. Event listeners on `music-canvas` elements remain active, and pending timeouts still fire.

**Recommended fix:** Override `disconnectedCallback()` to:

1. Remove all `music-canvas-hover` listeners from `music-canvas` elements.
2. Clear any pending timeout via `clearTimeout(this.intId)`.
3. Optionally clear the output spans.

## Investigation items

None identified.

## Already tracked

- [#190](https://github.com/wainwmr/spem-player/issues/190) — (Todo) "Dead code in MusicCanvasWatcher.ts handleCanvasHover". The ticket body describes a stale-text bug, but the reproduction path is unreachable in production because `#getMousePos` always returns a numeric part. The fix is trivial defensive coding.
- [#195](https://github.com/wainwmr/spem-player/issues/195) — (closed — completed) (Ready for Main) "Canvas watcher timer leaks on every hover". `setInterval` was used for a one-shot hide delay, causing timer accumulation. Fixed in PR #212.
