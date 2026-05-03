# Refactor Report: MusicElement.ts

- **Generated:** 2026-05-03
- **Commit:** 97a6aa2
- **Target file hash:** 20b05734ebeed8587b5d769b6a711a15b7e3abd2

## File

`src/ts/MusicElement.ts` (124 lines)

## Coverage

- Statements: 95.2% (20/21)
- Branches: 54.5% (6/11)
- Functions: 100% (9/9)
- Lines: 95.2% (20/21)

## Findings

### 1. Hardcoded class name in `attributeChangedCallback` default case

**Location:** Line 61.

```typescript

console.log("MusicControls: bad attribute: " + newValue);

```

This string is hardcoded as `"MusicControls"` even though the class is `MusicElement` and is inherited by `MusicCanvas`, `MusicScore`, `MusicCanvasWatcher`, and `MusicControls`. It should use `this.constructor.name`.

### 2. Overly broad `catch {}` in `define()`

**Location:** Lines 120–122.

```typescript

try {
  window.customElements.define(tag, this);
} catch {
  console.log(`Unable to (re)define ${tag}`);
}

```

The catch block swallows all errors, not just `NotSupportedError` for duplicate registration. A genuine failure (e.g., invalid tag name) is silently ignored. Consider checking `window.customElements.get(tag)` before defining, or at least logging the actual error.

### 3. All state changes fire identical event type

**Location:** Lines 67–92.

Every setter (`setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`) fires `"music-controls-changed"`. Listeners that only care about bar changes must inspect `event.detail.position` to distinguish the source. Consider including the changed property name in the event detail, or using distinct event types per property.

## Bugs Found

0 bugs. All items above are code-quality refactor opportunities with no current user-visible impact.
