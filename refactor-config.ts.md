- **Generated:** 2026-06-12 17:48 UTC
- **Updated:** 2026-06-12 17:48 UTC
- **Commit:** 50f6e77
- **Scope:** packages/pwa/src/ts/config.ts
- **Target file hash:** bf7e1b1d9bacc80b06eb719ad74f37ee4031dfbd33371fe173687c42d6afe607

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 1
- False Positives: 0
- Dispositions: open 7, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-06-12

## File-level summary

`packages/pwa/src/ts/config.ts` is a static configuration module exporting a single default object. It defines parts, score types, audio/SVG prefixes, recording metadata, choir display names, intro bar beat counts, bar-to-time mapping arrays for both recordings (ALC and CotE), and the canonical `choirHues: number[]` array — 8 HSL hue values (0–360) for the choir colour system.

The file also imports `package.json` to expose the package version at runtime (`version: pkg.version`).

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
- **Array length desynchronisation:** `barno[v]` and `bartime[v]` must have equal length for every recording `v`. Attack vector: edit one array without updating the other and observe `getBarFromTime` boundary errors. `common.ts` validates this at module load, but `config.ts` itself does not.
- **Cross-array desynchronisation:** `recording_label[v]` and `intro_beats[v]` must exist for every recording `v`. Attack vector: add a recording to `recording` without updating `recording_label` or `intro_beats` and observe undefined behaviour in UI labels or beat calculations.
- **Monotonicity violation:** `barno[v]` and `bartime[v]` must be strictly increasing for every recording `v`. Attack vector: introduce a non-monotonic value and observe incorrect interpolation in `getBarFromTime()` or `getTimeFromBar()`.
- **Implicit choir count:** `config.choirs[0].length` is used as the canonical choir count throughout the app. There is no explicit `choirCount` property, and the relationship between ALC names (`choirs[0]`) and CotE names (`choirs[1]`) is not documented in code.
- **Missing type safety:** The export has no explicit type annotation. TypeScript infers the type, which means renaming or removing a property will not be caught at the module boundary.

## Test coverage

- **File:** `packages/pwa/src/test/config.test.ts`
- **Status:** 3 tests pass.
- **Coverage:** `0%` under Vitest 4 + `@vitest/coverage-v8` for `config.ts`. The module contains only a static `export default { ... }` object literal, which v8 does not count as executable statements. This is being investigated in Item [#476](https://github.com/wainwright1000/spem-tools/issues/476).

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

- Imported at module load time by `common.ts`, `lily.ts`, `MusicCanvas.ts`, `MusicCanvasWatcher.ts`, `MusicElement.ts`, `url.ts`, `MusicControls.ts`, and `packages/pwa/index.ts`.
- `barno` and `bartime` are read on every `getBarFromTime()` / `getTimeFromBar()` call during playback (typically 60 Hz).
- `choirs`, `parts`, `recording`, `recording_label`, and `intro_beats` are read during component initialisation and user interactions.

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Defects

None identified.

## Tech Debt

### 1. No runtime validation of array parity in `config.ts` `open`

**Location:** Lines 27–37.

The `barno` and `bartime` arrays are manually maintained. A mismatch between the two arrays for any recording causes silent boundary errors in `getBarFromTime()` and `getTimeFromBar()`. `common.ts` currently validates the parity at module load, but the invariant belongs in the config module or in a dedicated build-time check.

**Recommended fix:** add a runtime guard (or a build-time assertion) in `config.ts` that verifies `barno[v].length === bartime[v].length` for every recording.

### 2. `choirs` array structure is implicit `open`

**Location:** Lines 15–18.

`config.choirs[0].length` is used as the canonical choir count throughout the app. There is no explicit `choirCount` property, and the relationship between ALC names (`choirs[0]`) and CotE names (`choirs[1]`) is not documented in code.

**Recommended fix:** add an explicit `choirCount` property, or validate at module load time that `choirs[0].length === choirs[1].length`.

**Tracked:** Ticket [#504](https://github.com/wainwmr/spem-player/issues/504) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)); the length-parity finding remains in this refactor report.

### 3. No explicit type annotation `open`

**Location:** Line 6.

The export is an anonymous object. TypeScript infers the type, which means renaming or removing a property will not be caught at the module boundary.

**Recommended fix:** define and export an explicit interface or type alias for the configuration object.

### 4. No validation of `recording_label` or `intro_beats` against `recording` `open`

**Location:** Lines 13–14 and line 26.

`recording_label` and `intro_beats` must have the same length as `recording`. A mismatch causes undefined behaviour in UI labels (`recording_label`) or incorrect beat calculations (`intro_beats`).

**Recommended fix:** add a runtime guard that verifies `recording_label.length === recording.length` and `intro_beats.length === recording.length` at module load time.

### 5. No validation that `barno` and `bartime` are monotonically increasing `open`

**Location:** Lines 27–37.

`getBarFromTime()` and `getTimeFromBar()` in `common.ts` assume `barno` and `bartime` are strictly increasing. Non-monotonic values would produce negative or inverted tempo calculations, yielding incorrect bar or time values.

**Recommended fix:** add a runtime guard that verifies `barno[v][i] < barno[v][i+1]` and `bartime[v][i] < bartime[v][i+1]` for every recording and every valid index.

### 6. `intro_beats` values are undocumented magic numbers `open`

**Location:** Line 26.

`intro_beats: [2, 4]` has no inline documentation explaining what the values represent, how they relate to the first interval in `bartime`, or why ALC and CotE differ.

**Recommended fix:** add a comment explaining that these are the number of beats in the intro bar (bar 0) for each recording, and that they differ because the recordings start at different points in the score.

## Investigations

### I1. v8 coverage reports 0% for `config.ts` despite active tests `open`

**Location:** `packages/pwa/src/ts/config.ts` / `packages/pwa/src/test/config.test.ts`.

Vitest with `@vitest/coverage-v8` reports 0% statement, branch, function, and line coverage for `config.ts`, even though `packages/pwa/src/test/config.test.ts` has three passing tests that directly assert on config values. The module contains only a static `export default { ... }` object literal; v8 does not count this as executable code.

**Evidence gathered:**

- `packages/pwa/src/test/config.test.ts` has 3 passing tests that read `config.parts`, `config.scores`, `config.audio_prefix`, `config.svg_prefix`, `config.recording`, `config.recording_label`, `config.choirs`, `config.intro_beats`, `config.barno`, `config.bartime`, and `config.version`.
- Running `pnpm exec vitest run packages/pwa/src/test/config.test.ts --coverage` reports `config.ts` at 0% across all coverage dimensions.
- The coverage report itself says "All files 100%" because `config.ts` contributes zero countable statements.

**Decision needed:** is this a tooling limitation to accept, a coverage configuration issue, or should the config be restructured so v8 counts it?

**Tracked:** Item [#476](https://github.com/wainwright1000/spem-tools/issues/476).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#101](https://github.com/wainwmr/spem-player/issues/101) — (closed — completed) Centralise choir hues in config.ts. Fixed in PR [#357](https://github.com/wainwmr/spem-player/pull/357); introduced `choirHues: number[]` as the single source of truth. Vera gate ran and surfaced a shared-reference aliasing bug that was also fixed in the same PR (Vera 101-01, 101-14).
- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- [#504](https://github.com/wainwmr/spem-player/issues/504) — (closed — not_planned) config.choirs: add length-parity assertion. Closed as tech debt under #483 / Epic #481; captured in refactor item 2 above.
- Item [#130](https://github.com/wainwright1000/spem-tools/issues/130) — (closed — completed) HDSQTIME hardcodes ALC tempo calculation for all recordings.
- Item [#119](https://github.com/wainwright1000/spem-tools/issues/119) — (closed — completed) CotE sparse tempo mapping may reduce interpolation precision.
- Item [#476](https://github.com/wainwright1000/spem-tools/issues/476) — (Todo) Investigate v8 coverage 0% for config.ts despite active tests.
