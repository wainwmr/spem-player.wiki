- **Generated:** 2026-05-18 23:17 UTC
- **Updated:** 2026-05-18 23:17 UTC
- **Commit:** c0b846e
- **Scope:** src/test/config.test.ts
- **Target file hash:** 966c2ed243261ecbb5d261e1edbe5b7fb457df599a5667a8d0533b1bc7300071

## File-level summary

`src/test/config.test.ts` (32 lines) is the unit test suite for `src/ts/config.ts`. It verifies that the static configuration object exports the expected data structures: voice parts, score types, path prefixes, recording metadata, choir display names, intro bar beat counts, and bar-to-time mapping arrays.

The file is consumed by `npm run test` (Vitest). It imports `config` as the default export from `../ts/config` and makes structural assertions against the object literal.

## Code character

Minimal and declarative. Two tests, both synchronous, no DOM interaction, no async logic. The dominant risk is under-coverage: the tests validate shapes but not cross-array invariants that are critical to downstream consumers.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Cross-array desynchronisation:** `recording_label` and `intro_beats` must have the same length as `recording`. The test does not assert this.
- **Choir array asymmetry:** `choirs[0].length` is tested but `choirs[1].length` is not. A mismatch between ALC and CotE choir counts would go undetected.
- **Monotonicity gap:** `barno` and `bartime` must be strictly increasing for binary search in `getBarFromTime` and `getTimeFromBar`. The test checks array lengths but not ordering.
- **Boundary gap:** The test does not verify that `barno[i][0]` is 0, `bartime[i][0]` is 0, or that the final `barno` value is 139.

## Test coverage

- **File:** `src/test/config.test.ts`
- **Status:** 2 tests pass.
- **Coverage of config.ts:** `100% (0/0)` under Vitest 4 + `@vitest/coverage-v8 ^4.1.7` — the module contains no countable executable statements (only a static object literal), so the tool reports 100% of zero. Earlier versions displayed `0%`, which has been fixed by the vitest-group dependency upgrade.

**Must test:**

- Array length parity for `recording_label` and `intro_beats` against `recording`.
- Choir name count parity between ALC (`choirs[0]`) and CotE (`choirs[1]`).
- Monotonicity of `barno` and `bartime` per recording.
- Boundary values: `barno[i][0] === 0`, `bartime[i][0] === 0`, final `barno` value equals the canonical bar count.

**Should test:**

- `intro_beats` values are positive and reasonable (for example, not 0 or negative).

**Skip:**

- Static data values (for example, exact tempo numbers) — these are validated implicitly by integration tests and the build pipeline.

## Call frequency

- Executed once per `npm run test` or `npm run coverage` invocation.
- `config.ts` is imported at module load time by `common.ts`, `lily.ts`, `MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `MusicElement.ts`, and `index.ts`.

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Refactor items

### 1. Missing `recording` / `recording_label` parity test

**Location:** Lines 10–19.

The test checks `recording` and `recording_label` independently but never asserts they have the same length. If a developer adds a recording without a label, the test passes but the UI may display `undefined`.

**Recommended fix:** add `expect(config.recording_label.length).toBe(config.recording.length)`.

### 2. Missing `intro_beats` / `recording` parity test

**Location:** Lines 10–11 and line 16.

`intro_beats` must have the same length as `recording`. The test asserts `intro_beats` equals `[2, 4]` but does not verify the length matches the recording count.

**Recommended fix:** add `expect(config.intro_beats.length).toBe(config.recording.length)`.

### 3. `choirs[1]` length is not tested

**Location:** Lines 12–15.

The test asserts `config.choirs[0].length` is 8 but never checks `config.choirs[1].length`. Both arrays should contain exactly eight choir names.

**Recommended fix:** add `expect(config.choirs[1].length).toBe(config.choirs[0].length)`.

### 4. No monotonicity check on `barno` and `bartime`

**Location:** Lines 17–27.

`getBarFromTime()` and `getTimeFromBar()` assume `barno` and `bartime` are strictly increasing. Corrupted values would break seeking but tests would pass because only lengths are checked.

**Recommended fix:** add a loop that verifies `barno[i][j] < barno[i][j+1]` and `bartime[i][j] < bartime[i][j+1]` for every recording and valid index.

### 5. No boundary value check on bar arrays

**Location:** Lines 17–27.

The test does not verify that `barno[i][0]` is 0, `bartime[i][0]` is 0, or that the final `barno` value is 139. These boundary assumptions are baked into `common.ts` and other consumers.

**Recommended fix:** add assertions for start and end boundary values per recording.

## Investigation items

### I1. v8 coverage reports 0% for `config.ts` despite active tests

**Location:** `src/ts/config.ts` (module load).

Vitest with v8 coverage reports 0% for `config.ts` even though `config.test.ts` imports and reads from it. This is because the module contains only a static object literal, which the v8 instrumentation engine does not count as executable statements.

**Evidence needed:** determine whether this is expected v8 behaviour or a configuration issue (for example, `coverage.include` or `coverage.extension` settings). If expected, document it so developers do not mistake the 0% for missing test coverage.

**Resolved 2026-05-27:** False positive. The `0%` symptom no longer
reproduces — empirically verified by running `npx vitest run
src/test/config.test.ts --coverage --coverage.include='src/ts/config.ts'`
under Vitest 4 + `@vitest/coverage-v8 ^4.1.7`. The tool now reports
`100% (0/0)` (all four metrics), which is the correct answer for a file
with no countable executable code. The previous misleading "0%" display
was a Vitest 3 / earlier coverage-v8 quirk, silently fixed by the
vitest-group dependency bump (commit `681c5b9`). No documentation needed
because the `100% (0/0)` display is self-explanatory. Tracked as Item
[#123](https://github.com/wainwright1000/spem-tools/issues/123).

## Already tracked

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- Item [#123](https://github.com/wainwright1000/spem-tools/issues/123) — (closed — completed) v8 coverage reports 0% on plain object literal exports
