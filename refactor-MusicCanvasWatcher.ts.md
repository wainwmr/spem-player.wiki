# Refactor Report: MusicCanvasWatcher.ts

- **Generated:** 2026-05-03
- **Commit:** 97a6aa2
- **Target file hash:** e5014bbf4801936fa1cbbf4854c867ff742632c1

## File

`src/ts/MusicCanvasWatcher.ts` (54 lines)

## Coverage

- Statements: 88.9% (8/9)
- Branches: 50% (1/2)
- Functions: 100% (3/3)
- Lines: 88.9% (8/9)

## Findings

### 1. `setInterval` used where `setTimeout` is semantically correct

**Location:** `handleCanvasHover()`, line 50.

The tooltip hide delay should fire once, not repeatedly. Although `clearInterval(this.intId)` prevents accumulation, `setInterval` is the wrong API. If the clear fails (e.g., `intId` is unexpectedly null), multiple intervals would run. Use `setTimeout` instead.

```typescript

// Current:
this.intId = setInterval(function () {
  self.classList.add("hide");
}, 1500);

// Should be:
this.intId = setTimeout(function () {
  self.classList.add("hide");
}, 1500);

```

Type `NodeJS.Timeout` on `intId` (line 36) is also incorrect for browser environments; should be `ReturnType<typeof setTimeout>`.

### 2. `super.connectedCallback()` called twice

**Location:** `connectedCallback()`, lines 10 and 24.

The second call is redundant. `MusicElement.connectedCallback()` only logs, so the visible effect is a duplicate console message. Remove the second call.

### 3. Bound event listeners cannot be removed

**Location:** `connectedCallback()`, lines 28–33.

Listeners are added with `this.handleCanvasHover.bind(this)`, creating a new function reference that is never stored. If `disconnectedCallback()` were implemented, it could not remove these listeners. Store the bound reference in a field (e.g., `#boundHoverHandler`) so it can be removed later.

### 4. DOM elements recreated on every connection without guard

**Location:** `connectedCallback()`, lines 12–22.

If the element is disconnected and reconnected (e.g., moved in the DOM), it appends a second set of spans. Guard with an early-return or check for existing children.

## Bugs Found

0 bugs. All items above are code-quality refactor opportunities with no current user-visible impact.
