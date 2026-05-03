# Refactor Report: MusicCanvas.ts

- **Generated:** 2026-05-03
- **Commit:** 97a6aa2
- **Target file hash:** a1e8f27d59621f56fa7871b805fd331e511f2661

## File

`src/ts/MusicCanvas.ts` (450 lines)

## Coverage

- Statements: 86.8% (79/91)
- Branches: 70% (21/30)
- Functions: 75% (12/16)
- Lines: 89.7% (78/87)

## Bugs Found

1 bug confirmed and ticketed.

### #181 — `seek()` crashes at bar boundaries

**Location:** `seek()`, lines 159–173.

`seek()` accesses `this.dict[intbar]` without checking for `undefined`. Since `dict` is only populated from bar 1 onwards, `dict[0]` is always undefined, causing an immediate crash when seeking from bar 0. The loop can also walk `intbar` past `barCount`, accessing undefined entries beyond the data. Additionally, even with guards, the function returns out-of-bounds values (`-1` and `barCount + 1`).

**User impact:** Keyboard shortcut Ctrl+ArrowRight/Left crashes the app at bar 0.

## Refactor Opportunities

### 1. `play()` can start duplicate rAF loops

**Location:** `play()`, lines 175–187.

Same pattern as #179 in `MusicControls.ts`: `setPlaying(true)` calls `play()` unconditionally, starting a new `requestAnimationFrame` loop even when one is already running. In `MusicCanvas` the impact is limited to redundant `draw()` calls (idempotent, since the canvas is cleared each time), so this is a performance concern rather than a functional bug.

### 2. `disconnectedCallback()` only removes one of five listeners

**Location:** `disconnectedCallback()`, lines 39–42.

`connectedCallback()` adds listeners for `click`, `mousemove`, `touchstart`, `touchmove`, `touchend`, and `wheel`. Only the `wheel` listener is removed on disconnect. The canvas listeners use `.bind(this)` so their references are lost and cannot be removed. Store bound references as private fields.

### 3. `#getMousePos()` bar calculation ignores padding

**Location:** `#getMousePos()`, line 387.

```typescript

bar: Math.floor((clampedX * 140) / rect.width),

```

`clampedX` includes `canvasPadding` but the formula does not subtract it before scaling. On narrow viewports (e.g., mobile), clicking at the left padded edge returns bar 1–3 instead of bar 0. The touch equivalent (`#getTouchPos()`) correctly subtracts padding.

### 4. Hardcoded `140` instead of `barCount + 1`

**Locations:** Lines 134, 295, 387, 427.

The canvas divides its width by 140 bars in several places. If the score length ever changes, these will silently drift from the actual data. Use `barCount + 1` (or a named constant) instead.

### 5. `draw()` throttle uses imprecise timing

**Location:** `draw()`, lines 199–205.

```typescript

if (secondsPassed < 0.01) return;

```

This drops frames based on wall-clock time since the last draw, not vsync. On high-refresh-rate displays it can unnecessarily skip frames; on slow devices it can still over-draw. Consider using `requestAnimationFrame` timestamp instead of `Date.now()`.

### 6. `seek()` should use `ranges` instead of `dict`

**Location:** `seek()`, lines 159–173.

`seek()` looks for section changes (singing vs resting) by checking `dict[intbar]`, which only contains notes starting at exactly integer bar positions. Notes starting at fractional positions are missed, and the function can return incorrect boundaries. The `ranges` array already stores precise `{ from, to }` singing sections per choir/part and is the correct data source for this operation.

### 7. `dict` and `ranges` are module-level mutable globals

**Location:** `lily.ts` (imported at lines 9–12).

`processLilypond()` mutates global `dict` and `ranges`. Already ticketed as #178. `MusicCanvas` copies the references at lines 104–105 instead of receiving them as return values.
