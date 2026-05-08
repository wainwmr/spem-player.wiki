- **Generated:** 2026-05-04
- **Commit:** 2e55307be43d97e459a308f36b9c404cd839261c
- **Target file hash:** 65643005c3619df9ffd4b42f65ccbbc3dc9b687a4bf8afb7f867115771618eab

## File-level summary

`src/ts/config.ts` (25 lines) is a static configuration module exporting a single default object. It defines parts, score types, audio/SVG prefixes, recording metadata, choir display names, intro bar beat counts, and bar-to-time mapping arrays for both recordings (ALC and CotE).

**Architecture:**

- Plain object export with no type annotation. TypeScript infers the shape from the literal.
- `barno` and `bartime` are parallel arrays per recording. They must stay in sync for `getBarFromTime()` and `getTimeFromBar()` in `common.ts` to work correctly.
- `choirs[0]` (ALC names) and `choirs[1]` (CotE names) have the same length and map to the same eight choirs.

## Code character

Very low error proneness. The file contains no logic, only data. The dominant risk is data drift: manual edits to `barno` or `bartime` can desynchronise the arrays, and the `choirs` structure is implicit.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Array length desynchronisation:** `barno[v]` and `bartime[v]` must have equal length for every recording `v`. Attack vector: edit one array without updating the other and observe `getBarFromTime` boundary errors.
- **Implicit choir count:** `config.choirs[0].length` is used as the canonical choir count throughout the app. Attack vector: remove a choir name from `choirs[0]` but not `choirs[1]` and observe inconsistent behaviour between ALC and CotE.
- **Missing type safety:** The export has no explicit type. Attack vector: rename a property and observe that TypeScript does not flag downstream consumers until runtime.

## Test coverage

- **File:** `src/test/config.test.ts`
- **Status:** 2 tests pass.
- **Coverage:** 0% reported because the module contains no executable statements (only a static object literal).

**Must test:**

- Array length parity for `barno` and `bartime` per recording (already covered by existing test).
- Choir name count parity between ALC and CotE.

**Should test:**

- `intro_beats` values are positive and reasonable (e.g., not 0 or negative).

**Skip:**

- Static data values (e.g., exact tempo numbers) — these are validated by the integration test suite implicitly.

## Call frequency

- Imported at module load time by `common.ts`, `lily.ts`, `MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `MusicElement.ts`, and `index.ts`.
- `barno` and `bartime` are read on every `getBarFromTime()` / `getTimeFromBar()` call during playback (typically 60 Hz).
- `choirs`, `parts`, `recording`, and `intro_beats` are read during component initialisation and user interactions.

## Refactor items

### 1. No runtime validation of array parity

**Location:** Lines 14–24.

The `barno` and `bartime` arrays are manually maintained. A mismatch between the two arrays for any recording causes silent boundary errors in `getBarFromTime()` and `getTimeFromBar()`.

**Recommended fix:** add a runtime guard (or a build-time assertion) that verifies `barno[v].length === bartime[v].length` for every recording.

### 2. `choirs` array structure is implicit

**Location:** Lines 9–12.

`config.choirs[0].length` is used as the canonical choir count throughout the app. There is no explicit `choirCount` property, and the relationship between ALC names (`choirs[0]`) and CotE names (`choirs[1]`) is not documented in code.

**Recommended fix:** add an explicit `choirCount` property, or validate at module load time that `choirs[0].length === choirs[1].length`.

### 3. No explicit type annotation

**Location:** Line 1.

The export is an anonymous object. TypeScript infers the type, which means renaming or removing a property will not be caught at the module boundary.

**Recommended fix:** define and export an explicit interface or type alias for the configuration object.

## Investigation items

None identified.

## Already tracked

- **[#104](https://github.com/wainwmr/spem-player/issues/104)** — `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
