- **Generated:** 2026-06-12 09:32 UTC
- **Updated:** 2026-06-17
- **Commit:** 75a9071
- **Scope:** packages/pwa/src/test/config.test.ts
- **Target file hash:** d90c9399c977614bbe6f43a8013c5163898c699a37d54545669d01f872e64f36

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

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
- **Cross-array desynchronisation:** `recording_label` and `intro_beats` must have the same length as `recording`. The test does not assert this directly, but the invariant is guard-defended — `common.ts` forces `recording.length === 2` (throws) and the test value-pins both arrays to length 2. (BT-v2 2026-06-17: reclassified as False Positives 1-2.)
- **Choir array asymmetry:** `choirs[0].length` is tested but `choirs[1].length` is not. A mismatch between ALC and CotE choir counts would go undetected. (Tracked by [#504](https://github.com/wainwmr/spem-player/issues/504).)
- **Choir hue asymmetry:** `choirHues` must have the same length as `choirs[0]`. The test does not assert this.
- **Monotonicity gap:** `barno` and `bartime` must be strictly increasing for binary search in `getBarFromTime` and `getTimeFromBar`. The test checks array lengths but not ordering.
- **Boundary gap:** The test does not verify that `barno[i][0]` is 0, `bartime[i][0]` is 0, or that the final `barno` value is 139.

## Test coverage

- **File:** `packages/pwa/src/test/config.test.ts`
- **Status:** 3 tests pass.
- **Coverage of config.ts:** Not shown in the text-reporter table. The module is an object-literal-only export with no countable executable statements, so `@vitest/coverage-v8 4.1.8` records empty statement/function/branch maps for it; the text reporter omits zero-entity files (hence "absent", not `0%`), while the JSON reporter lists it with empty maps. Expected v8 behaviour, not a coverage gap — see False Positives item 3 (resolved, Item #476).

**Must test (residual after BT-v2 2026-06-17):**

- Array length parity for `recording_label` and `intro_beats` against `recording` — guard-defended, no test needed (False Positives 1-2).
- `choirHues` length parity against `choirs[0].length` — Tech Debt 1.
- Monotonicity of `barno` and `bartime` per recording — Tech Debt 2.
- Boundary values: `barno[i][0] === 0`, `bartime[i][0] === 0`, final `barno` value equals the canonical bar count — Tech Debt 3.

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

**BT-v2 reclassification 2026-06-17.** Re-judged against current source and the
runtime guards in `common.ts`. This is a test / contributor-facing file, so a
real-and-broken finding would be a **Tooling bug**, not a Bug; none is broken
(the tests pass and the config data is correct). **Two findings moved to False
Positives** — the `recording`/`recording_label` and `intro_beats`/`recording`
parity tests are **guard-defended**: `common.ts` throws at import if
`config.recording.length !== 2` (line 139), and `config.test.ts` value-pins
`recording_label` and `intro_beats` to their exact 2-element arrays, so a length
desync is impossible without editing both guards (consistent with
`refactor-config.ts.md` F3). The four below stay RR-only Tech Debt — each pins a
genuinely-unguarded invariant (Q7 test-hardening), but is a one-assertion change.
**Mark already declined the sibling parity assertion as a ticket** ([#504](https://github.com/wainwmr/spem-player/issues/504), closed not_planned),
so the whole cluster is RR-only ride-along, not ticketable; surfaced to the
coherent-unit gate for completeness only.

### 1. Missing `choirHues` length parity test

**Location:** Lines 20–21.

`config.choirHues` is documented as having one entry per `choirs[*]` entry (eight). The test checks `choirs[0].length` but never checks `choirHues.length`. A desync would break colour assignment in `colors()` without failing the unit suite. **BT-v2:** RR-only — genuinely unguarded (neither `config.test.ts`, `common.ts`, nor the TS type `number[]` pins the length); Q7, one assertion, no ticket.

**Recommended fix:** add `expect(config.choirHues.length).toBe(config.choirs[0].length)`.

### 2. No monotonicity check on `barno` and `bartime`

**Location:** Lines 25–31.

`getBarFromTime()` and `getTimeFromBar()` assume `barno` and `bartime` are strictly increasing. Corrupted values would break seeking but tests pass because only lengths are checked. **BT-v2:** RR-only — `common.ts` guards equal *length* (throws, line 151) but not ordering; the values are correct now, so a test pins them against future edits. Q7, no ticket.

**Recommended fix:** add a loop that verifies `barno[i][j] < barno[i][j+1]` and `bartime[i][j] < bartime[i][j+1]` for every recording and valid index.

### 3. No boundary value check on bar arrays

**Location:** Lines 25–31.

The test does not verify that `barno[i][0]` is 0, `bartime[i][0]` is 0, or that the final `barno` value is 139. These boundary assumptions are baked into `common.ts` and other consumers. **BT-v2:** RR-only — unguarded by test or `common.ts` (#104/#176 fixed the runtime consumers; the config values are correct); Q7 pins them, no ticket.

**Recommended fix:** add assertions for start and end boundary values per recording.

### 4. Version test only checks regex

**Location:** Lines 33–35.

The test asserts `config.version` matches `/^\d+\.\d+\.\d+/` but does not compare it to `package.json.version`. A stale or injected value would pass. **BT-v2:** RR-only — unguarded; Q7 (pin the injected version), trivial, no ticket.

**Recommended fix:** import `package.json` and assert `config.version === pkg.version`.

## Investigations

None. (Former I1 — v8 0% coverage for `config.ts` — resolved as a False Positive; see below.)

## False Positives

1. **`recording` / `recording_label` parity assertion missing** (was Tech Debt 1). **Guard-defended → False Positive (BT-v2 2026-06-17).** A length desync is impossible: `common.ts` throws at import if `config.recording.length !== 2` (line 139), and `config.test.ts` value-pins `recording_label` to its exact 2-element array (`toEqual`). Both are independently forced to length 2, so the parity the test would add is already guaranteed. Consistent with `refactor-config.ts.md` F3.

2. **`intro_beats` / `recording` parity assertion missing** (was Tech Debt 2). **Guard-defended → False Positive (BT-v2 2026-06-17).** Same mechanism: `recording` is forced to length 2 (the `common.ts` throw) and `intro_beats` is value-pinned to `[2, 4]` (`toEqual`), so a length desync cannot occur. Consistent with `refactor-config.ts.md` F3.

3. **v8 coverage reports 0% for `config.ts` despite active tests** (was Investigation I1). **False Positive (Item [#476](https://github.com/wainwright1000/spem-tools/issues/476), closed; classifier verdict FP).** `config.ts` is an object-literal-only module (one `import`, one `export default { literal }`, no executable statements), so under `@vitest/coverage-v8 4.1.8` its `coverage-final.json` entry has empty `statementMap`/`fnMap`/`branchMap` — nothing to count. The text reporter omits zero-entity files (earlier rounded to `0%`); the historical `100% (0/0)` was an older renderer of the same fact. Not a coverage gap; `config.ts` is verified by the `toEqual` data assertions. (Cross-report note: `refactor-config.ts.md` still records this "pending #476" — stale, since #476 is now closed.)

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- [#504](https://github.com/wainwmr/spem-player/issues/504) — (closed — not_planned) config.choirs: add length-parity assertion.
- Item [#123](https://github.com/wainwright1000/spem-tools/issues/123) — (closed — completed) v8 coverage reports 0% on plain object literal exports; superseded by Item [#476](https://github.com/wainwright1000/spem-tools/issues/476).
