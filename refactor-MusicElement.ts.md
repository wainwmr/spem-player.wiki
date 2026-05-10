- **Generated:** 2026-05-10 09:18 UTC
- **Commit:** 2e55307be43d97e459a308f36b9c404cd839261c
- **Target file hash:** 9218a9ca0ed70f1c955afa80368b78f9fb8f91bb210b6b6f65bc1b29eef3a2f1

## File-level summary

`src/ts/MusicElement.ts` (108 lines) is the abstract base class for all music-related custom elements. It holds shared state (`recording`, `choir`, `voicePart`, `bar`, `playing`), handles attribute changes via `attributeChangedCallback`, and dispatches custom events with position detail.

**Architecture:**

- Extends `HTMLElement` directly (not `HTMLDivElement` or another built-in).
- `attributeChangedCallback` delegates to typed setters (`setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`).
- Every setter fires the same event type (`music-controls-changed`) after updating state.
- `define()` is a static wrapper around `window.customElements.define()` that silently catches all errors.

## Code character

Low error proneness for a base class. The dominant risks are:

- **Inconsistent validation:** `setChoir`, `setPart`, and `setRecording` clamp inputs to valid ranges, but `setBar` and `setPlaying` do not.
- **Silent failure:** `define()` swallows all exceptions, and `attributeChangedCallback` silently ignores unknown attributes.
- **Event uniformity:** all state changes emit the same event type, forcing listeners to inspect `event.detail` to distinguish the source.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **setBar accepts out-of-range values:** `setBar()` calls `toNum(b, false)` with no maximum. Attack vector: set the `bar` attribute to `999` and observe `this.bar` becomes `999` without clamping.
- **setPlaying treats number 1 as true:** `playing == true` uses loose equality, so `setPlaying(1)` sets `this.playing = true`. Attack vector: call `setPlaying(1)` and inspect `this.playing`.
- **define() swallows all errors:** The catch block suppresses every exception, including invalid tag names or genuine custom element registration failures. Attack vector: call `MusicElement.define("")` (invalid tag) and observe no error is thrown.
- **attributeChangedCallback silently ignores unknown attributes:** The `default` case does nothing. Attack vector: set an unrecognised attribute like `data-foo` and observe no feedback.
- **async callbacks with no await:** `connectedCallback` and `attributeChangedCallback` are declared `async` but contain no `await`. Attack vector: inspect the return value of `attributeChangedCallback` and observe a Promise wrapper.

## Test coverage

- **File:** `src/test/musicelement.test.ts`
- **Status:** 4 tests pass.
- **Coverage:** Statements 33.33%, Branches 23.52%, Functions 46.15%, Lines 31.42% (low because tests target only specific methods).
- **Uncovered:** setters (`setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`), `isPlaying()`, and most of `fireEvent()`.

**Must test:**

- `setBar()` with out-of-range values.
- `setPlaying()` with numeric and string inputs.
- `define()` with invalid tag names.

**Should test:**

- `attributeChangedCallback` with unknown attribute names.
- `fireEvent()` with and without explicit position argument.

**Skip:**

- Empty lifecycle callbacks (`connectedCallback`, `disconnectedCallback`, `adoptedCallback`) — trivial pass-throughs.

## Call frequency

- `attributeChangedCallback()` — on every observed attribute change for every custom element instance.
- `setChoir()` / `setPart()` / `setBar()` / `setPlaying()` / `setRecording()` — called by `attributeChangedCallback` and directly by subclasses.
- `fireEvent()` — on every state change (typically dozens of times per user interaction).
- `define()` — once per element class during module initialisation.

## Refactor items

### 1. setBar() does not clamp to valid bar range

**Location:** Line 63.

```typescript
setBar(b: string | number) {
  this.bar = toNum(b, false);
  this.fireEvent("music-controls-changed");
}
```

Unlike `setChoir()`, `setPart()`, and `setRecording()`, `setBar()` does not validate or clamp the input. This allows invalid bar values to propagate to subclasses and event listeners.

**Recommended fix:** add a max clamp: `this.bar = toNum(b, false, barCount);` (or derive the max from config).

### 2. setPlaying() uses loose equality

**Location:** Line 70.

```typescript
this.playing =
  (typeof playing == "string" && playing == "true") || playing == true;
```

`playing == true` evaluates to true for `1`, `"1"`, and any truthy object, not just the boolean `true`.

**Recommended fix:** use strict equality `===` for both comparisons.

### 3. define() swallows all registration errors

**Location:** Lines 100–107.

The catch block suppresses every exception. A genuine failure (e.g., invalid tag name) is silently ignored.

**Recommended fix:** check `window.customElements.get(tag)` before defining, or re-throw non-duplicate errors.

### 4. All setters fire the same event type

**Location:** Lines 50–77.

Every setter emits `"music-controls-changed"`. Listeners that only care about bar changes must inspect `event.detail.position` to determine what changed.

**Recommended fix:** include the changed property name in the event detail, or use distinct event types per property.

### 5. async callbacks with no await

**Location:** Lines 16 and 22.

`connectedCallback()` and `attributeChangedCallback()` are declared `async` but contain no `await` expressions.

**Recommended fix:** remove the `async` keyword from both methods.

## Investigation items

None identified.

## Already tracked

- **[#177](https://github.com/wainwmr/spem-player/issues/177)** — setBar accepts invalid bars 140 and 141.
