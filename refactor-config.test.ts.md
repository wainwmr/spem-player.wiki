- **Generated:** 2026-06-12 09:32 UTC
- **Updated:** 2026-06-12 09:32 UTC
- **Commit:** 75a9071
- **Scope:** packages/pwa/src/test/config.test.ts
- **Target file hash:** d90c9399c977614bbe6f43a8013c5163898c699a37d54545669d01f872e64f36

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 1
- False Positives: 0
- Dispositions: open 6, fixed 0, accepted 0, resolved 1
- Bugs filed: 0
- Audited: 2026-06-12

## File-level summary

`packages/pwa/src/test/config.test.ts` (36 lines) is the unit test suite for `packages/pwa/src/ts/config.ts`. It verifies that the static configuration object exports the expected data structures: voice parts, score types, path prefixes, recording metadata, choir display names, intro bar beat counts, bar-to-time mapping arrays, and a semver-shaped version string.

The file is consumed by `npm run test` (Vitest). It imports `config` as the default export from `../ts/config` and makes structural assertions against the object literal.

## Code character

Minimal and declarative. Three tests, all synchronous, no DOM interaction, no async logic. The dominant risk is under-coverage: the tests validate shapes but not cross-array invariants that are critical to downstream consumers.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Cross-array desynchronisation:** `recording_label` and `intro_beats` must have the same length as `recording`. The test does not assert this.
- **Choir array asymmetry:** `choirs[0].length` is tested but `choirs[1].length` is not. A mismatch between ALC and CotE choir counts would go undetected. (Tracked by [#504](https://github.com/wainwmr/spem-player/issues/504).)
- **Choir hue asymmetry:** `choirHues` must have the same length as `choirs[0]`. The test does not assert this.
- **Monotonicity gap:** `barno` and `bartime` must be strictly increasing for binary search in `getBarFromTime` and `getTimeFromBar`. The test checks array lengths but not ordering.
- **Boundary gap:** The test does not verify that `barno[i][0]` is 0, `bartime[i][0]` is 0, or that the final `barno` value is 139.

## Test coverage

- **File:** `packages/pwa/src/test/config.test.ts`
- **Status:** 3 tests pass.
- **Coverage of config.ts:** Not shown in the text-reporter table. The module is an object-literal-only export with no countable executable statements, so `@vitest/coverage-v8 4.1.8` records empty statement/function/branch maps for it; the text reporter omits zero-entity files (hence "absent", not `0%`), while the JSON reporter lists it with empty maps. Expected v8 behaviour, not a coverage gap — see Investigation item I1 (resolved).

**Must test:**

- Array length parity for `recording_label` and `intro_beats` against `recording`.
- `choirHues` length parity against `choirs[0].length`.
- Monotonicity of `barno` and `bartime` per recording.
- Boundary values: `barno[i][0] === 0`, `bartime[i][0] === 0`, final `barno` value equals the canonical bar count.

**Should test:**

- `intro_beats` values are positive and reasonable (for example, not 0 or negative).
- `config.version` equals the version in `package.json` rather than only matching a semver regex.

**Skip:**

- Static data values (for example, exact tempo numbers) — these are validated implicitly by integration tests and the build pipeline.

## Call frequency

- Executed once per `npm run test` or `npm run coverage` invocation.
- `config.ts` is imported at module load by `common.ts`, `lily.ts`, `MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `MusicElement.ts`, and `packages/pwa/index.ts`.

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Defects

None identified.

## Tech Debt

### 1. Missing `recording` / `recording_label` parity test `open`

**Location:** Lines 15–19.

The test checks `recording` and `recording_label` independently but never asserts they have the same length. If a developer adds a recording without a label, the test passes but the UI may display `undefined`.

**Recommended fix:** add `expect(config.recording_label.length).toBe(config.recording.length)`.

### 2. Missing `intro_beats` / `recording` parity test `open`

**Location:** Lines 15 and 22.

`intro_beats` must have the same length as `recording`. The test asserts `intro_beats` equals `[2, 4]` but does not verify the length matches the recording count.

**Recommended fix:** add `expect(config.intro_beats.length).toBe(config.recording.length)`.

### 3. Missing `choirHues` length parity test `open`

**Location:** Lines 20–21.

`config.choirHues` is documented as having one entry per `choirs[*]` entry (i.e. eight). The test checks `choirs[0].length` but never checks `choirHues.length`. A desync would break colour assignment in `colors()` without failing the unit suite.

**Recommended fix:** add `expect(config.choirHues.length).toBe(config.choirs[0].length)`.

### 4. No monotonicity check on `barno` and `bartime` `open`

**Location:** Lines 25–31.

`getBarFromTime()` and `getTimeFromBar()` assume `barno` and `bartime` are strictly increasing. Corrupted values would break seeking but tests would pass because only lengths are checked.

**Recommended fix:** add a loop that verifies `barno[i][j] < barno[i][j+1]` and `bartime[i][j] < bartime[i][j+1]` for every recording and valid index.

### 5. No boundary value check on bar arrays `open`

**Location:** Lines 25–31.

The test does not verify that `barno[i][0]` is 0, `bartime[i][0]` is 0, or that the final `barno` value is 139. These boundary assumptions are baked into `common.ts` and other consumers.

**Recommended fix:** add assertions for start and end boundary values per recording.

### 6. Version test only checks regex `open`

**Location:** Lines 33–35.

The test asserts `config.version` matches `/^\d+\.\d+\.\d+/` but does not compare it to `package.json.version`. A stale or injected value would pass.

**Recommended fix:** import `package.json` and assert `config.version === pkg.version`.

## Investigations

### I1. v8 coverage reports 0% for `config.ts` despite active tests `resolved`

**Location:** `packages/pwa/src/ts/config.ts` (module load).

Vitest with v8 coverage reports 0% for `config.ts` even though `config.test.ts` imports and reads from it. A previous refactor report claimed this was resolved on 2026-05-27 and that the tool reported `100% (0/0)`, but the symptom now reproduces under the same Vitest 4 + coverage-v8 versions. The conditions that cause 0% versus `100% (0/0)` are unclear.

Tracked as Item [#476](https://github.com/wainwright1000/spem-tools/issues/476).

**Resolved 2026-06-16 (Item #476):** Classifier verdict: **False Positive**. Question 1 (is the finding real?): No. The 0/0 coverage is a real observation, but the finding as stated (a coverage gap, or a coverage-v8 regression) is not a true statement about the system, so it never reaches Question 2. Disposition: refactor report only, no ticket.

Mechanism: `config.ts` is an object-literal-only module (one `import`, one `export default { literal }`, no functions, branches, or executable statements). Under `@vitest/coverage-v8 4.1.8` the `coverage-final.json` entry for the file has empty `statementMap`, `fnMap`, and `branchMap` (0 entities, `s: {}`), confirmed directly. With nothing to count, the text reporter omits the file (so it is absent from the table, which earlier renderings rounded to `0%`), while the JSON reporter still lists it with empty maps; the historical `100% (0/0)` was an older reporter rendering the same 0/0 fact. An object-literal module has no executable lines to cover, so empty maps are expected, not a defect; `config.ts`'s correctness is verified by `config.test.ts`'s `toEqual` data assertions, the appropriate check.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- [#504](https://github.com/wainwmr/spem-player/issues/504) — (closed — not_planned) config.choirs: add length-parity assertion.
- Item [#123](https://github.com/wainwright1000/spem-tools/issues/123) — (closed — completed) v8 coverage reports 0% on plain object literal exports; superseded by Item [#476](https://github.com/wainwright1000/spem-tools/issues/476).
