- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-16 17:01 local time
- **Commit:** 015f411
- **Target file hash:** abd2b33b2e547b2c14732d03efd5164af4887dbc0d452b3d0e297990363aa970

## File-level summary

`src/ts/common.ts` (124 lines) is a utility module providing shared types, constants, and helper functions used across the application. It defines the central `State` interface, `Position`, `Colors`, and `Config` types, plus three runtime functions: `colors()` (reads CSS custom properties for theming), `toNum()` (string-to-number parsing with clamping), and `getBarFromTime()` / `getTimeFromBar()` (bidirectional audio-to-bar mapping).

The module has no internal state beyond a cached `loadedColors` object. It depends on `./config` for tempo arrays and on the DOM for CSS custom properties. All functions are pure except `colors(reload)`, which mutates the module-level `loadedColors` cache.

## Code character

Low error proneness for a utility file. The dominant risk categories are:

- **Boundary arithmetic:** `getBarFromTime` and `getTimeFromBar` interpolate between tempo-change boundaries using linear interpolation. Off-by-one or exact-boundary conditions are the main risk.
- **Type coercion:** `toNum` uses `Number(s)` and a truthy check on `max`, which can silently misbehave at edge values.
- **DOM dependency:** `colors()` assumes `document.body` exists and CSS custom properties are populated. In test environments without full DOM setup, this path falls back to defaults.

Emotional indicators: one TODO (line 64) and one HACK (line 80). No console.logs, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped: Line 64 TODO** — "Need to use config to load the hues for each choir" — mapped to [#101](https://github.com/wainwmr/spem-player/issues/101).
- **Mapped: Line 80 HACK** — "needs to be time of a 64th note" — mapped to [#102](https://github.com/wainwmr/spem-player/issues/102).
- **Unmapped:** None.
- **Placeholder:** `defaultColors.choir` contains `[360]` (line 50) but the app expects 8 hues. Attack vector: force `colors()` to return defaults and read `choir[c]` for `c > 0`.
- **Defensive inconsistency:** `toNum()` clamps with `if (max)` (truthy check), which skips clamping when `max = 0`. Attack vector: call `toNum("5", true, 0)` and verify it returns `0`, not `5`.

## Test coverage

- **File:** `src/test/common.test.ts`
- **Status:** 8 tests pass.
- **Coverage:** Statements 96.15%, Branches 95.83%, Functions 100%, Lines 95.45%.
- **Uncovered:** Line 58 (CSS fallback path when `getComputedStyle` returns empty custom properties).

**Must test:** Boundary fallback in `getBarFromTime` and `getTimeFromBar` at exact boundary values. Already ticketed as [#176](https://github.com/wainwmr/spem-player/issues/176).

**Should test:** `toNum` with `max = 0` to verify clamping behaviour.

**Skip:** CSS fallback path in `colors()` — jsdom limitation, low user impact.

## Call frequency

- `colors()` — Called by `MusicCanvas.ts` on every animation frame to read choir hues, and by `MusicScore.ts` on theme changes.
- `toNum()` — Called by `MusicElement.ts` for parsing choir, part, bar, and recording input values, and by `MusicScore.ts` for scroll-bar clamping.
- `getBarFromTime()` — Called by `MusicControls.ts` during playback to sync visual bar position with audio time.
- `getTimeFromBar()` — Called by `MusicControls.ts` when the user seeks to a specific bar.
- `HDSQTIME` — Referenced directly by `index.ts` in arrow-key navigation logic.
- Type exports (`State`, `Position`, `Colors`, `Config`) — Imported by almost every module in `src/ts/`.

## Refactor items

### 1. `toNum()` uses truthy check on `max`

**Location:** Line 91.

```typescript
if (max) nums = Math.min(Math.max(0, nums), max);
```

If `max = 0`, the condition is falsy and no clamping occurs, even though the intended range is `[0, 0]`. Use `max !== undefined` instead.

### 2. `toNum()` does not validate negative `max`

**Location:** Line 91.

If `max` is negative, `Math.min(Math.max(0, nums), negative)` returns the negative value, which is nonsensical for a clamp upper bound. Add `max >= 0` validation or clamp `max` itself to `0`.

### 3. `toNum()` silently returns `NaN` for invalid strings

**Location:** Line 90.

`Number("invalid")` produces `NaN`, which propagates through `Math.floor` and returns `NaN`. Callers receive `NaN` with no feedback. Consider adding an explicit check and throwing a `RangeError` for non-numeric input.

### 4. `HDSQTIME` rounding hack is undocumented

**Location:** Line 92.

Adding `HDSQTIME` (approximately 0.0575) before `Math.floor` is an unusual rounding mechanism. Document why this is needed (musical timing rounding for 64th-note precision) or replace with standard `Math.round()` if equivalent.

### 5. `colors()` default colours contain trailing semicolons

**Location:** Lines 46–51.

`defaultColors.background` is `"hsl(210, 65%, 100%);"` with a trailing semicolon. CSS `getPropertyValue` returns values without semicolons, so the fallback format is inconsistent. Canvas `fillStyle` and SVG `style.fill` may tolerate the semicolon, but it is technically invalid as a colour value. Remove the semicolons to match the loaded-colour format.

### 6. `colors()` default colours incomplete

**Location:** Lines 46–51.

The default `choir` array has only one hue (`[360]`), but the app expects 8. If CSS custom properties are missing (e.g. in tests or early page load), `colors().choir[c]` returns `undefined` for `c > 0`.

### 7. `colors()` reads a fixed number of hues

**Location:** Lines 65–74.

The function manually reads 8 CSS custom properties (`--color-c1` through `--color-c8`). This is brittle if the number of choirs changes. Use a loop based on `config.choirs`.

### 8. `getBarFromTime` / `getTimeFromBar` access out-of-bounds array index

**Location:** Lines 97 and 112.

Both functions loop `index < config.bartime[v].length` and access `config.bartime[v][index + 1]` and `config.barno[v][index + 1]`. At the final index this reads `undefined`. The comparison with `undefined` happens to be safe in JavaScript (`t < undefined` is `false`), but relying on this is brittle. Add an explicit bounds check or loop to `length - 2`. Already tracked as [#176](https://github.com/wainwmr/spem-player/issues/176).

## Investigation items

### A. Does `HDSQTIME` correctly handle all rounding scenarios?

**Investigation document:** `scripts/investigations/common.ts-does-hdsqtime-correctly-handle-all-rounding-scenarios.md` (status: unprocessed)

`HDSQTIME` (approximately 0.0575) is added before flooring. Test `toNum` with fractional inputs across the range `[-0.1, 0.1]` to verify the rounding behaviour matches the intended musical semantics. If `Math.round(nums)` produces the same results, the hack can be removed.

### B. What happens when `config.choirs` changes?

**Investigation document:** `scripts/investigations/common.ts-what-happens-when-configchoirs-changes.md` (status: unprocessed)

`colors()` hardcodes 8 hue reads. If the number of choirs in the configuration ever changes (e.g. a different edition of the piece), the function will silently miss hues or read non-existent properties. Confirm whether `config.choirs` is ever expected to vary.

### C. Are `bartime` and `barno` arrays guaranteed to be the same length?

**Investigation document:** `scripts/investigations/common.ts-are-bartime-and-barno-arrays-guaranteed-to-be-the-same-lengt.md` (status: unprocessed)

`getBarFromTime` and `getTimeFromBar` assume `bartime[v]` and `barno[v]` have matching lengths. The current configuration satisfies this, but there is no runtime guard. If the config drifts, one array will be traversed past the other's bounds.

## Already tracked

- **[#176](https://github.com/wainwmr/spem-player/issues/176)** — `getBarFromTime` and `getTimeFromBar` return `0` at final boundary, breaking audio sync at end of piece.
- **[#104](https://github.com/wainwmr/spem-player/issues/104)** — `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- **[#101](https://github.com/wainwmr/spem-player/issues/101)** — TODO: use config to load choir hues dynamically.
- **[#102](https://github.com/wainwmr/spem-player/issues/102)** — HACK: `HDSQTIME` needs to be time of a 64th note.
- Workbench #47 — Does HDSQTIME correctly handle all rounding scenarios?
- Workbench #49 — What happens when config.choirs changes?
- Workbench #50 — Are bartime and barno arrays guaranteed to be the same length?
