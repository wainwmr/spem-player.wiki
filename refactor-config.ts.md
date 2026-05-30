- **Generated:** 2026-05-18 20:23 UTC
- **Updated:** 2026-05-25
- **Commit:** 3007812
- **Scope:** src/ts/config.ts
- **Target file hash:** (regenerate after merge)

## File-level summary

`src/ts/config.ts` is a static configuration module exporting a single default object. It defines parts, score types, audio/SVG prefixes, recording metadata, choir display names, intro bar beat counts, bar-to-time mapping arrays for both recordings (ALC and CotE), and (since PR [#357](https://github.com/wainwmr/spem-player/pull/357)) the canonical `choirHues: number[]` array — 8 HSL hue values (0–360) for the choir colour system, previously duplicated in `common.ts`'s `defaultColors.choir` and in the `--color-c1`...`--color-c8` SCSS custom properties.

**Architecture:**

- Plain object export with no type annotation. TypeScript infers the shape from the literal.
- `barno` and `bartime` are parallel arrays per recording. They must stay in sync for `getBarFromTime()` and `getTimeFromBar()` in `common.ts` to work correctly.
- `choirs[0]` (ALC names) and `choirs[1]` (CotE names) have the same length and map to the same eight choirs.
- `recording`, `recording_label`, and `intro_beats` are parallel arrays per recording.

## Code character

Very low error proneness. The file contains no logic, only data. The dominant risk is data drift: manual edits to `barno` or `bartime` can desynchronise the arrays, and the `choirs` structure is implicit.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Array length desynchronisation:** `barno[v]` and `bartime[v]` must have equal length for every recording `v`. Attack vector: edit one array without updating the other and observe `getBarFromTime` boundary errors.
- **Cross-array desynchronisation:** `recording_label[v]` and `intro_beats[v]` must exist for every recording `v`. Attack vector: add a recording to `recording` without updating `recording_label` or `intro_beats` and observe undefined behaviour in UI labels or beat calculations.
- **Monotonicity violation:** `barno[v]` and `bartime[v]` must be strictly increasing for every recording `v`. Attack vector: introduce a non-monotonic value and observe incorrect interpolation in `getBarFromTime` or `getTimeFromBar`.
- **Implicit choir count:** `config.choirs[0].length` is used as the canonical choir count throughout the app. Attack vector: remove a choir name from `choirs[0]` but not `choirs[1]` and observe inconsistent behaviour between ALC and CotE.
- **Missing type safety:** The export has no explicit type. Attack vector: rename a property and observe that TypeScript does not flag downstream consumers until runtime.

## Test coverage

- **File:** `src/test/config.test.ts`
- **Status:** 2 tests pass.
- **Coverage:** `100% (0/0)` under Vitest 4 + `@vitest/coverage-v8 ^4.1.7` — the module contains no countable executable statements (only a static `export default { ... }` object literal), so the tool correctly reports 100% of zero. Earlier Vitest / coverage-v8 versions displayed `0%` instead; the upgrade made the display self-explanatory.

**Must test:**

- Array length parity for `barno` and `bartime` per recording (already covered by existing test).
- Array length parity for `recording_label` and `intro_beats` against `recording`.
- Monotonicity of `barno` and `bartime` per recording.
- Choir name count parity between ALC and CotE.

**Should test:**

- `intro_beats` values are positive and reasonable (for example, not 0 or negative).

**Skip:**

- Static data values (for example, exact tempo numbers) — these are validated by the integration test suite implicitly.

## Call frequency

- Imported at module load time by `common.ts`, `lily.ts`, `MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `MusicElement.ts`, and `index.ts`.
- `barno` and `bartime` are read on every `getBarFromTime()` / `getTimeFromBar()` call during playback (typically 60 Hz).
- `choirs`, `parts`, `recording`, `recording_label`, and `intro_beats` are read during component initialisation and user interactions.

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Refactor items

### 1. No runtime validation of array parity

**Location:** Lines 17–27.

The `barno` and `bartime` arrays are manually maintained. A mismatch between the two arrays for any recording causes silent boundary errors in `getBarFromTime()` and `getTimeFromBar()`.

**Recommended fix:** add a runtime guard (or a build-time assertion) that verifies `barno[v].length === bartime[v].length` for every recording.

### 2. `choirs` array structure is implicit

**Location:** Lines 12–15.

`config.choirs[0].length` is used as the canonical choir count throughout the app. There is no explicit `choirCount` property, and the relationship between ALC names (`choirs[0]`) and CotE names (`choirs[1]`) is not documented in code.

**Recommended fix:** add an explicit `choirCount` property, or validate at module load time that `choirs[0].length === choirs[1].length`.

### 3. No explicit type annotation

**Location:** Line 4.

The export is an anonymous object. TypeScript infers the type, which means renaming or removing a property will not be caught at the module boundary.

**Recommended fix:** define and export an explicit interface or type alias for the configuration object.

### 4. No validation of `recording_label` or `intro_beats` against `recording`

**Location:** Lines 10–11 and line 16.

`recording_label` and `intro_beats` must have the same length as `recording`. A mismatch causes undefined behaviour in UI labels (`recording_label`) or incorrect beat calculations (`intro_beats`).

**Recommended fix:** add a runtime guard that verifies `recording_label.length === recording.length` and `intro_beats.length === recording.length` at module load time.

### 5. No validation that `barno` and `bartime` are monotonically increasing

**Location:** Lines 17–27.

`getBarFromTime()` and `getTimeFromBar()` in `common.ts` assume `barno` and `bartime` are strictly increasing. Non-monotonic values would produce negative or inverted tempo calculations, yielding incorrect bar or time values.

**Recommended fix:** add a runtime guard that verifies `barno[v][i] < barno[v][i+1]` and `bartime[v][i] < bartime[v][i+1]` for every recording and every valid index.

### 6. `intro_beats` values are undocumented magic numbers

**Location:** Line 16.

`intro_beats: [2, 4]` has no inline documentation explaining what the values represent, how they relate to the first interval in `bartime`, or why ALC and CotE differ.

**Recommended fix:** add a comment explaining that these are the number of beats in the intro bar (bar 0) for each recording, and that they differ because the recordings start at different points in the score.

## Investigation items

### I1. HDSQTIME hardcodes ALC tempo for all recordings

**Location:** `src/ts/common.ts`, lines 79–82 (consumes `config.ts`).

`HDSQTIME` is calculated from `config.bartime[0]` and `config.barno[0]` only (ALC). It is used in `toNum()` for rounding across the entire application. If CotE has a different overall tempo, `HDSQTIME` may be incorrect for CotE calculations.

**Evidence needed:** verify whether CotE's total time (540s for 139 bars) and ALC's total time (512s for 139 bars) produce the same hemidemisemiquaver duration. If not, `toNum()` rounding may accumulate errors during CotE playback.

**Related Workbench item:** #47 (Does `HDSQTIME` correctly handle all rounding scenarios?).

**Resolved 2026-05-27:** Refactor. The values are different (ALC: 0.0576;
CotE hypothetical: 0.0607, ~5% apart) but the user-observable behaviour
is identical given the coarseness of fractional bar inputs. HDSQTIME is
only used inside `toNum()`'s snap-up edge (per the #47 investigation);
the snap-up band differs between the two epsilons by `[0.9393, 0.9424)`,
a 0.003-wide window. Alt-arrow fine-step granularity is 0.0625, so the
user cannot produce a fractional value that lands inside that 0.003
window. For floating-point safety (e.g. `getBarFromTime` returning
`4.99999996`), both epsilons are large enough. The fix
(recording-specific epsilon) is already captured in
`wiki/refactor-common.ts.md` Refactor item 4. Tracked as Item
[#130](https://github.com/wainwright1000/spem-tools/issues/130).

### I2. CotE sparse tempo mapping may reduce interpolation precision

**Location:** `src/ts/config.ts`, lines 19–20 and 26–27.

CotE has only 4 tempo entries (`[0, 1, 138, 139]`) versus ALC's 14. `getBarFromTime()` and `getTimeFromBar()` do linear interpolation between consecutive points. With fewer points, interpolation intervals are larger, which may reduce precision for seeking to intermediate bars.

**Evidence needed:** compare `getTimeFromBar(65, 0)` (ALC, exact match at 234.3s) with `getTimeFromBar(65, 1)` (CotE, interpolated between 3.9s and 534.2s). The test expects 251.631s for CotE bar 65. Verify whether this level of precision is acceptable for user-visible audio sync.

**Resolved 2026-05-27:** False positive. CotE's 4 anchor points are a
deliberate model of a constant-tempo recording — the inline comment on both
`barno[1]` and `bartime[1]` in `config.ts` (lines 26/33) explicitly asserts
"CotE has regular tempo throughout". Under that assumption, linear
interpolation between bar 1 and bar 138 is **exact**; adding more anchor
points would not change any result. ALC's 14 anchor points reflect real
rubato in that performance (tempo changes at bars 65, 75, 78, 86, 94, 107,
120, 121, 122, 137); CotE has no such changes by design. No CotE
audio-sync drift bug has been filed. The test expectation `251.631s` for
`getTimeFromBar(65, 1)` is mathematically what constant-tempo interpolation
between `(1, 3.9)` and `(138, 534.2)` yields at bar 65. Tracked as Item
[#119](https://github.com/wainwright1000/spem-tools/issues/119).

## Already tracked

- [#101](https://github.com/wainwmr/spem-player/issues/101) — (closed — completed) Centralise choir hues in config.ts. Fixed in PR [#357](https://github.com/wainwmr/spem-player/pull/357); introduced `choirHues: number[]` as the single source of truth. Vera gate ran and surfaced a shared-reference aliasing bug that was also fixed in the same PR (Vera 101-01, 101-14).
- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- Item [#130](https://github.com/wainwright1000/spem-tools/issues/130) — (closed — completed) HDSQTIME hardcodes ALC tempo calculation for all recordings
- Item [#119](https://github.com/wainwright1000/spem-tools/issues/119) — (closed — completed) CotE sparse tempo mapping may reduce interpolation precision
