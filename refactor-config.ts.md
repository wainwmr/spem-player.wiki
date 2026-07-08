- **Generated:** 2026-06-23 18:56 UTC
- **Updated:** 2026-06-23 18:56 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/ts/config.ts
- **Target file hash:** bf7e1b1d9bacc80b06eb719ad74f37ee4031dfbd33371fe173687c42d6afe607
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 0
- False Positives: 4
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17
- bh3 (via config.test.ts hunt) 2026-06-23 (TELE): +1 Tech Debt (item 4, `as const` immutability) from the type-design reviewer. 0 defects.
- bh12 (config.ts direct hunt) 2026-06-23 (TELE): config.ts formally hunted; reviewer insurance BANKED from the config.test.ts hunt (type-design + silent-failure ran on config.ts directly). Source byte-identical (hash bf7e1b1d) → 0 new findings, 0 defects; report confirmed current.

## File-level summary

`packages/pwa/src/ts/config.ts` is a static configuration module exporting a single default object. It defines parts, score types, audio/SVG prefixes, recording metadata, choir display names, intro bar beat counts, bar-to-time mapping arrays for both recordings (ALC and CotE), and the canonical `choirHues: number[]` array — 8 HSL hue values (0–360) for the choir colour system.

The file also imports `package.json` to expose the package version at runtime (`version: pkg.version`).

### Architecture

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
- **Array length desynchronisation:** `barno[v]` and `bartime[v]` must have equal length for every recording `v`. `common.ts` validates this at module load and **throws** (fails fast), so a mismatch never reaches `getBarFromTime`/`getTimeFromBar`. **Guarded → False Positive (F1).**
- **Cross-array desynchronisation:** `recording_label[v]` and `intro_beats[v]` must exist for every recording `v`. `config.test.ts` value-pins `recording`, `recording_label`, and `intro_beats`, so any divergence fails CI. **Guarded → False Positive (F3).**
- **Monotonicity violation:** `barno[v]` and `bartime[v]` must be strictly increasing for every recording `v`. Attack vector: introduce a non-monotonic value and observe incorrect interpolation in `getBarFromTime()` or `getTimeFromBar()`.
- **Implicit choir count:** `config.choirs[0].length` is used as the canonical choir count throughout the app. There is no explicit `choirCount` property, and the relationship between ALC names (`choirs[0]`) and CotE names (`choirs[1]`) is not documented in code.
- **Missing type safety:** The export has no explicit type annotation, but TypeScript infers the shape structurally, so renaming/removing a *used* property errors at every consumer (TS2339) and blocks CI `check:types`. **Not a safety gap → False Positive (F2).**

## Test coverage

- **File:** `packages/pwa/src/test/config.test.ts`
- **Status:** 3 tests pass.
- **Coverage:** `0%` under Vitest 4 + `@vitest/coverage-v8` for `config.ts`. The module contains only a static `export default { ... }` object literal, which v8 does not count as executable statements. Item [#476](https://github.com/wainwright1000/spem-tools/issues/476) is closed-completed; the 0% coverage is a confirmed false positive because v8 does not count static object literals.

### Must test

- Array length parity for `barno` and `bartime` per recording (already covered by existing test).
- Array length parity for `recording_label` and `intro_beats` against `recording`.
- Monotonicity of `barno` and `bartime` per recording.
- Choir name count parity between ALC and CotE.

### Should test

- `intro_beats` values are positive and reasonable (for example, not 0 or negative).

### Skip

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

All three items qualify under Q7 (Maintainable) because each pins or documents a specific invariant, but each is a one-line/trivial change. Under the BT-v2 worth-the-cost rule they are **potentially ticketable but not worth a standalone ticket**, so they ride along in the report. Examined 2026-06-15; re-confirmed under BT-v2 2026-06-17.

### 1. `choirs[0]`/`choirs[1]` length-parity is unpinned `open`

**Location:** Lines 15–18.

`config.choirs[0].length` is the canonical choir count app-wide, but nothing pins `choirs[0].length === choirs[1].length`: no runtime guard, and `config.test.ts` asserts only `choirs.length === 2` and `choirs[0].length === 8`. Growing `choirs[0]` without `choirs[1]` would hand CotE an undefined label at the extra choir (`setChoir` clamps against `choirs[0].length`, but labels index `choirs[r]`). Correct today; a future-edit hazard only — RR-TD.

**Recommended fix (with item 2):** add a `choirs[0].length === choirs[1].length` assertion to `config.test.ts`.

**Tracked:** Ticket [#504](https://github.com/wainwmr/spem-player/issues/504) was closed as tech debt (not_planned) under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)) — i.e. settled as rr-only.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying (a parity test removes a specific future-edit hazard), but adding one `toBe` assertion is trivial and not worth a standalone ticket.

### 2. `barno`/`bartime` monotonicity is unpinned `open`

**Location:** Lines 27–37.

`getBarFromTime()`/`getTimeFromBar()` assume `barno[v]` and `bartime[v]` are strictly increasing, but nothing checks it: no runtime guard, and `config.test.ts` checks only their lengths, not values or order. A non-monotonic edit would invert the interpolation. Correct today; a future-edit hazard only — RR-TD.

**Recommended fix (with item 1):** add a monotonicity assertion to `config.test.ts`.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying (monotonicity test removes a specific future-edit hazard), but the assertion is trivial and rides along with item 1.

### 3. `intro_beats` values are undocumented magic numbers `open`

**Location:** Line 26.

`intro_beats: [2, 4]` has no inline comment explaining that these are the intro-bar (bar 0) beat counts per recording, why ALC (2) and CotE (4) differ, or how they relate to the first `bartime` interval. Sparse-but-not-wrong docs — RR-TD.

**Recommended fix:** add the explanatory comment (rides along with items 1–2).

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying (clear comment removes ambiguity for future editors), but a one-line comment is trivial and not worth a standalone ticket.

### 4. Config export is a mutable singleton (no `as const` / `readonly`)

**Location:** Line 6 (the `export default { ... }`).

`config` is exported as a mutable object of mutable arrays, so any importer can reassign a field or mutate an array (`config.choirHues.push(...)`, `config.barno[0].length = 0`) and corrupt a module-level singleton that `common.ts` reads at import (`defaultColors`, line 111) and on every `getBarFromTime`/`getTimeFromBar` call. The authors already defend against exactly this **by hand**: `common.ts:111` clones with `[...config.choirHues]` and `common.ts:121` rebuilds the fallback array on every call specifically "so callers cannot mutate the canonical config array". A single `export default { ... } as const` (optionally `satisfies` a corrected `Config`) makes `readonly` propagate, turning those defensive clones into compiler-guaranteed immutability and making the clone-comments unnecessary. Not broken now (no consumer mutates it).

**bh3 2026-06-23 (TELE, type-design reviewer — "the one win worth taking").** Real + not broken → tech-debt branch. **Qualifier: Q7** (a specific way to use the code wrongly — mutating the shared singleton — removed by a compiler-enforced invariant) **and Q6** (removes the two hand-written defensive clones in `common.ts`). **Borderline Ticketable-TD; held RR-TD by default** (sweep rule) and flagged for Andrew, because it is the same immutable-domain-model theme as the music-classes `readonly` finding and the setbar `Bar` smart-constructor finding already held for his call — a coherent cross-file readonly hardening, not three isolated one-liners. The `Config` type at `common.ts:90-97` is unused and incorrect (tracked: `refactor-common.ts.md` item 10), so a `satisfies` would need that type corrected first.

## Investigations

None identified.

## False Positives

### F1. Array length parity has no runtime guard in `config.ts` (was Tech Debt 1)

The claim "no runtime validation … causes silent boundary errors" is false: `common.ts` validates `barno[v].length === bartime[v].length` at module load and **throws** (fails fast), so a mismatch never reaches `getBarFromTime`/`getTimeFromBar`. The only residual — "the guard belongs in `config.ts` not `common.ts`" — is a code-locality preference (`common.ts` hosts the consumers and `RecordingIndex`), clearing no bar. Reclassified 2026-06-15.

### F2. No explicit type annotation (was Tech Debt 3)

The claim "renaming or removing a property will not be caught" is false: TypeScript infers the shape structurally, so a rename/remove/type-change of any *used* property errors at every consumer (TS2339) and blocks CI `check:types`. An explicit interface would only relocate the error to the module — no added safety. Reclassified 2026-06-15.

### F3. `recording_label`/`intro_beats` not validated against `recording` (was Tech Debt 4)

The claim "no validation … undefined behaviour" is false: `config.test.ts` value-pins `recording`, `recording_label`, and `intro_beats` (`toEqual` the literals), so any length or content divergence fails `test:unit` in CI. The recommended runtime guard is redundant with the existing value-pins. Reclassified 2026-06-15.

**Root (cf. Item #554).** All three were flagged without weighting an existing guard — and the guards came in three forms: a runtime throw (F1), the TypeScript type system + CI (F2), and value-pinning tests (F3). Tracing the guard (runtime consumer, type system, *and* the test suite) before classifying would have caught all three.

### F4. v8 coverage reports 0% for `config.ts` despite active tests

**Location:** `packages/pwa/src/ts/config.ts` / `packages/pwa/src/test/config.test.ts`.

Vitest with `@vitest/coverage-v8` reports 0% statement, branch, function, and line coverage for `config.ts`, even though `packages/pwa/src/test/config.test.ts` has three passing tests that directly assert on config values. The module contains only a static `export default { ... }` object literal; v8 does not count this as executable code.

#### Evidence gathered

- `packages/pwa/src/test/config.test.ts` has 3 passing tests that read `config.parts`, `config.scores`, `config.audio_prefix`, `config.svg_prefix`, `config.recording`, `config.recording_label`, `config.choirs`, `config.intro_beats`, `config.barno`, `config.bartime`, and `config.version`.
- Running `pnpm exec vitest run packages/pwa/src/test/config.test.ts --coverage` reports `config.ts` at 0% across all coverage dimensions.
- The coverage report itself says "All files 100%" because `config.ts` contributes zero countable statements.

**BT-v2 reclassification 2026-06-17:** False Positive. The 0% coverage reported by v8 is real (v8 does not count the static object literal as executable code) but not broken; tests pass and CI is green. Item [#476](https://github.com/wainwright1000/spem-tools/issues/476) closed-completed with the same confirmation.

**Tracked:** Item [#476](https://github.com/wainwright1000/spem-tools/issues/476) (closed-completed, FP confirmed).

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#101](https://github.com/wainwmr/spem-player/issues/101) — (closed — completed) Centralise choir hues in config.ts. Fixed in PR [#357](https://github.com/wainwmr/spem-player/pull/357); introduced `choirHues: number[]` as the single source of truth. Vera gate ran and surfaced a shared-reference aliasing bug that was also fixed in the same PR (Vera 101-01, 101-14).
- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation may fail at boundaries if `bartime`/`barno` arrays are out of sync.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- [#504](https://github.com/wainwmr/spem-player/issues/504) — (closed — not_planned) config.choirs: add length-parity assertion. Closed as tech debt under #483 / Epic #481; captured in refactor item 2 above.
- Item [#130](https://github.com/wainwright1000/spem-tools/issues/130) — (closed — completed) HDSQTIME hardcodes ALC tempo calculation for all recordings.
- Item [#119](https://github.com/wainwright1000/spem-tools/issues/119) — (closed — completed) CotE sparse tempo mapping may reduce interpolation precision.
- Item [#476](https://github.com/wainwright1000/spem-tools/issues/476) — (closed — completed) v8 coverage 0% for config.ts confirmed false positive (static object literal not counted by v8).
