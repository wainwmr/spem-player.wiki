- **Generated:** 2026-05-10 09:18 UTC
- **Commit:** 424a7e8d1b30127cb11b6a8f74fe76f3bab44625
- **Target file hash:** 11a288e2478f7f0d131376148f1e840b4fa74586

## File-level summary

`src/ts/config.ts` (28 lines) is a static configuration module exporting a single default object. It defines parts, score types, audio/SVG prefixes, recording metadata, choir display names, intro bar beat counts, and bar-to-time mapping arrays for both recordings (ALC and CotE).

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
- **Coverage:** 0% reported because the module contains no executable statements (only a static object literal).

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

## Investigation items

None identified.

## Already tracked

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (Todo) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
