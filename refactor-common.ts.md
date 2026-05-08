- **Generated:** 2026-05-03
- **Commit:** 2e55307be43d97e459a308f36b9c404cd839261c
- **Target file hash:** cd472385639c211cfc951e04d46f3cdc61a4260f0a5802d751de762de0d876a0

## File-level summary

`src/ts/common.ts` (117 lines) is a utility module providing shared types, constants, and helper functions used across the application. It defines the central `State` interface, `Position`, `Colors`, and `Config` types, plus three runtime functions: `colors()` (reads CSS custom properties for theming), `toNum()` (string-to-number parsing with clamping), and `getBarFromTime()` / `getTimeFromBar()` (bidirectional audio-to-bar mapping).

The module has no internal state beyond a cached `loadedColors` object. It depends on `./config` for tempo arrays and on the DOM for CSS custom properties. All functions are pure except `colors(reload)`, which mutates the module-level `loadedColors` cache.

## Code character

Low error proneness for a utility file. The dominant risk categories are:

- **Boundary arithmetic:** `getBarFromTime` and `getTimeFromBar` interpolate between tempo-change boundaries using linear interpolation. Off-by-one or exact-boundary conditions are the main risk.
- **Type coercion:** `toNum` uses `Number(s)` and a truthy check on `max`, which can silently misbehave at edge values.
- **DOM dependency:** `colors()` assumes `document.body` exists and CSS custom properties are populated. In test environments without full DOM setup, this path falls back to defaults.

Emotional indicators: one TODO (line 61) and one HACK (line 76). No console.logs, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped: Line 61 TODO** — "Need to use config to load the hues for each choir" — mapped to [#101](https://github.com/wainwmr/spem-player/issues/101).
- **Mapped: Line 76 HACK** — "needs to be time of a 64th note" — mapped to [#102](https://github.com/wainwmr/spem-player/issues/102).
- **Unmapped:** None.
- **Placeholder:** `defaultColors.choir` contains `[360]` (line 47) but the app expects 8 hues. Attack vector: force `colors()` to return defaults and read `choir[c]` for `c > 0`.
- **Defensive inconsistency:** `toNum()` clamps with `if (max)` (truthy check), which skips clamping when `max = 0`. Attack vector: call `toNum("5", true, 0)` and verify it returns `0`, not `5`.

## Test coverage

- **File:** `src/test/common.test.ts`
- **Status:** 7 tests pass.
- **Coverage:** Statements 96.15%, Branches 95.83%, Functions 100%, Lines 95.45%.
- **Uncovered:** Line 55 (CSS fallback path when `getComputedStyle` returns empty custom properties).

**Must test:** Boundary fallback in `getBarFromTime` and `getTimeFromBar` at exact boundary values. Already ticketed as [#176](https://github.com/wainwmr/spem-player/issues/176).

**Should test:** `toNum` with `max = 0` to verify clamping behaviour.

**Skip:** CSS fallback path in `colors()` — jsdom limitation, low user impact.

## Call frequency

- `colors()` — Called by `MusicCanvas.ts` on every animation frame to read choir hues, and by `MusicScore.ts` on theme changes.
- `toNum()` — Called by `MusicControls.ts` for parsing choir, part, and bar input strings, and by `index.ts` for URL parameter parsing.
- `getBarFromTime()` — Called by `MusicControls.ts` during playback to sync visual bar position with audio time.
- `getTimeFromBar()` — Called by `MusicControls.ts` when the user seeks to a specific bar.
- `HDSQTIME` — Referenced directly by `index.ts` in arrow-key navigation logic.
- Type exports (`State`, `Position`, `Colors`, `Config`) — Imported by almost every module in `src/ts/`.

## Refactor items

### 1. `toNum()` uses truthy check on `max`

**Location:** Line 84.

```typescript
if (max) nums = Math.min(Math.max(0, nums), max);
```

If `max = 0`, the condition is falsy and no clamping occurs, even though the intended range is `[0, 0]`. Use `max !== undefined` instead.

### 2. `HDSQTIME` rounding hack is undocumented

**Location:** Line 86.

Adding `0.05` before `Math.floor` is an unusual rounding mechanism. Document why this is needed (musical timing rounding for 64th-note precision) or replace with standard `Math.round()` if equivalent.

### 3. `colors()` default colours incomplete

**Location:** Lines 43–48.

The default `choir` array has only one hue (`[360]`), but the app expects 8. If CSS custom properties are missing (e.g. in tests or early page load), `colors().choir[c]` returns `undefined` for `c > 0`.

### 4. `colors()` reads a fixed number of hues

**Location:** Lines 62–72.

The function manually reads 8 CSS custom properties (`--color-c1` through `--color-c8`). This is brittle if the number of choirs changes. Use a loop based on `config.choirs`.

## Investigation items

### A. Does `HDSQTIME` correctly handle all rounding scenarios?

`HDSQTIME = 0.05` is added before flooring. Test `toNum` with fractional inputs across the range `[-0.1, 0.1]` to verify the rounding behaviour matches the intended musical semantics. If `Math.round(nums)` produces the same results, the hack can be removed.

### B. What happens when `config.choirs` changes?

`colors()` hardcodes 8 hue reads. If the number of choirs in the configuration ever changes (e.g. a different edition of the piece), the function will silently miss hues or read non-existent properties. Confirm whether `config.choirs` is ever expected to vary.

## Already tracked

- **[#176](https://github.com/wainwmr/spem-player/issues/176)** — `getBarFromTime` and `getTimeFromBar` return `0` at final boundary, breaking audio sync at end of piece.
- **[#101](https://github.com/wainwmr/spem-player/issues/101)** — TODO: use config to load choir hues dynamically.
- **[#102](https://github.com/wainwmr/spem-player/issues/102)** — HACK: `HDSQTIME` needs to be time of a 64th note.
