- **Generated:** 2026-05-04 (revised)
- **Commit:** 2e55307be43d97e459a308f36b9c404cd839261c
- **Target file hash:** baa36298b899bb8a0d02731e2ff6b10bafe13372e0c29daf3c703b974e416009

## File-level summary

`src/ts/MusicCanvasWatcher.ts` (52 lines) implements the `music-canvas-watcher` custom element: a footer status line that displays the hovered choir, part, and bar when the user interacts with the canvas. It listens for `music-canvas-hover` events and updates three internal `<span>` elements, showing the watcher with a 1.5-second auto-hide delay.

**Architecture:**

- Extends `MusicElement`, inheriting attribute-change propagation and custom event dispatch.
- Creates three output spans in `connectedCallback()`.
- Attaches hover listeners to all `music-canvas` elements in the document.
- Uses `setInterval` (rather than `setTimeout`) for the auto-hide delay.

## Code character

Low error proneness for a display component. The dominant risks are:

- **Unreachable defensive code:** `handleCanvasHover()` contains a branch for `pos.part === "all"` that is never hit in production. Hover events always carry numeric parts; touch events use different event names that the watcher does not listen for.
- **Timer misuse:** `setInterval` is used for a one-shot hide delay, creating an unnecessary recurring timer.
- **DOM lifecycle gaps:** `connectedCallback()` appends spans unconditionally and calls `super.connectedCallback()` twice.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Stale part output (unreachable):** When `pos.part` is `"all"`, the code skips updating `partoutput`. However, `music-canvas-hover` events are fired only from `#canvasHovered` in `MusicCanvas.ts` (line 399-402), which calls `#getMousePos`. That method computes `part` as `Math.floor((y % 1) * config.parts.length)` (line 382), always returning a number 0-4. The `"all"` value is returned only by `#getTouchPos` (line 422), used for touch events that fire `music-canvas-touchstart` and `music-canvas-touchmove`. The watcher does not listen for touch events. This branch has existed since the watcher's creation in commit `a794162` and was never reachable. Attack vector: manually dispatch a `music-canvas-hover` event with `part = "all"` after a specific part event; the part name persists because the branch is skipped.
- **setInterval instead of setTimeout:** The auto-hide timer fires every 1.5 seconds indefinitely rather than once. Attack vector: hover repeatedly and inspect active timers; an accumulating interval leak is present (mitigated by `clearInterval` on each hover).
- **super.connectedCallback() called twice:** Lines 10 and 24 both call the superclass method. Attack vector: add logging to `MusicElement.connectedCallback` and observe two invocations per connection.
- **Bound listeners cannot be removed:** `this.handleCanvasHover.bind(this)` creates a new function reference that is never stored. Attack vector: disconnect and reconnect the element; the old bound handler still fires alongside any new one.
- **Global canvas query:** `document.querySelectorAll("music-canvas")` attaches listeners to every canvas in the document. Attack vector: add a second `<music-canvas>` to the DOM and observe duplicate hover events.

## Test coverage

- **File:** `src/test/canvaswatcher.test.ts`
- **Status:** 3 tests pass.
- **Coverage:** Statements 96.66%, Branches 88.88%, Functions 100%, Lines 100%.
- **Uncovered lines:** 36 (null guard).

**Must test:**

- Hover sequence: specific part followed by `part = "all"` to verify part output is cleared.

**Should test:**

- Reconnection to verify no duplicate spans or listeners.

**Skip:**

- Timer precision — not a logic concern.

## Call frequency

- `connectedCallback()` — once per element instantiation (duplicates spans on reconnection).
- `handleCanvasHover()` — on every `music-canvas-hover` event (typically many per second during mouse movement over the canvas).

## Refactor items

### 1. Unreachable branch for `part === "all"`

**Location:** Lines 41–43.

```typescript
if (pos.part != "all") {
  this.partoutput.textContent = config.parts[pos.part];
}
```

Deep investigation (2026-05-04) found that `pos.part` is never `"all"` in production:

1. `MusicCanvas.ts` `#getMousePos` (line 382) computes `part` as `Math.floor((y % 1) * config.parts.length)`, always returning 0-4.
2. `MusicCanvas.ts` `#getTouchPos` (line 422) returns `"all"`, but touch events fire `music-canvas-touchstart` and `music-canvas-touchmove`, not `music-canvas-hover`. The watcher does not listen for touch events.
3. This branch has existed since the watcher's creation in commit `a794162` and was never reachable.

The test `handleCanvasHover hides part output for 'all' parts` in `src/test/canvaswatcher.test.ts` (lines 48-62) also tests dead code.

**Recommended fix:** remove the unreachable branch and the associated dead test. If touch-event support for the watcher is desired, that should be a separate feature request.

### 2. setInterval used where setTimeout is semantically correct

**Location:** Lines 47–50.

The tooltip hide delay should fire once, not repeatedly. Although `clearInterval(this.intId)` prevents accumulation, `setInterval` is the wrong API.

**Recommended fix:** replace with `setTimeout` and change `intId` type to `ReturnType<typeof setTimeout>`.

**Status:** Fixed in PR #212.

### 3. super.connectedCallback() called twice

**Location:** Lines 10 and 24.

The second call is redundant.

**Recommended fix:** remove the second call on line 24.

**Status:** Fixed in PR #212.

### 4. Bound event listeners cannot be removed

**Location:** Lines 27–31.

Listeners are added with `this.handleCanvasHover.bind(this)`, creating a new function reference that is never stored.

**Recommended fix:** store the bound reference in a field (e.g., `#boundHoverHandler`) so it can be removed in a future `disconnectedCallback()`.

### 5. DOM elements recreated on every connection without guard

**Location:** Lines 12–22.

If the element is disconnected and reconnected, it appends a second set of spans.

**Recommended fix:** guard with an early-return or check for existing children.

## Investigation items

None identified.

## Already tracked

- [#190](https://github.com/wainwmr/spem-player/issues/190) — (Todo) "Canvas watcher shows stale part name after hovering all". Investigated and found to describe unreachable behaviour. Closed as not planned.
- [#195](https://github.com/wainwmr/spem-player/issues/195) — (Ready for Main) "Canvas watcher timer leaks on every hover". `setInterval` used for one-shot hide delay, causing timer accumulation. Status: **Specified**, Difficulty: **XS**.
