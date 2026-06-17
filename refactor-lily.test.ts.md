# refactor-lily.test.ts.md

- **Generated:** 2026-05-18 16:07 UTC
- **Updated:** 2026-06-17
- **Commit:** 5b25a8c
- **Scope:** packages/pwa/src/test/lily.test.ts
- **Target file hash:** 4fc0816c89736102146478dfbf4651064ba05f6670b768f8b19b905c7972eba6

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/lily.test.ts` contains Vitest unit tests for `packages/pwa/src/ts/lily.ts`, the LilyPond parser module. It tests `romanise`, Ohm grammar matching, `setupLilypondParser`, `processLilypond`, `noteToPitchClass`, and `detectFalseRelations`. The test file is 227 lines with 16 tests. Consumed via `npm test`, `npm run coverage`, and CI.

## Code character

Compact and focused. Mixes `const`, `let`, and `var` inconsistently. Test names are descriptive. The `processLilypond` range loop was previously truncated (`p < 1`) but is now fixed; one older test still couples to the module-level `barCount` global while newer tests use the result-object API.

## Markers and attack vectors

No markers in the test file. The source file `lily.ts` contains one mapped marker:

- `HACK` at lily.ts:261 — `barCount` is still exported as a module-level variable consumed by `MusicControls.ts`.

Attack vectors: module-level mutable state (`barCount`, `scores`) shared across tests; parser performance degrades 2–3x under full suite CPU load.

## Test coverage

Coverage for `lily.ts` (via `npx vitest run --coverage packages/pwa/src/test/lily.test.ts`):

- Statements: 98.82%
- Branch: 87.83%
- Functions: 100%
- Lines: 98.7%

Untested branches (categorized):

- **Must**: None. Core parsing and false-relation logic are exercised.
- **Should**: `detectFalseRelations` branch at lily.ts:123-124 (note pitch-class changes during consecutive false relations).
- **Should**: `noteToPitchClass` with invalid or null note names (defensive path).
- **Skip**: `processLilypond` fallback at lily.ts:265 (semantics re-initialisation) and grammar-failure logging at lily.ts:271 — both are error paths that are hard to trigger without corrupting the grammar bundle or source file.

## Call frequency

`processLilypond` is called once per test run (per test file that imports it). The first call in a session performs the full Ohm parse (~500–700ms isolated, longer under suite load); subsequent calls return the cached `LilypondData` reference. Tests force a re-parse via `exportedForTesting.resetLilypondCache()`.

**Test suite changes from PR [#376](https://github.com/wainwmr/spem-player/issues/376):** test count moved from 15 to 16. The idempotency test was rewritten to exercise parse determinism via `resetLilypondCache()`. A new "cache identity" test pins that `processLilypond()` returns the same object reference on repeated calls. The throws-on-parse-failure test additionally asserts the cache is not poisoned by a thrown call.

## Static analysis findings

1. Line 77: `for (var p = 0; p < 1; p++)` checks only part 0 of each choir. The comment says "5 parts" but the loop iterates once. Parts 1-4 are never verified. **Fixed in [#537](https://github.com/wainwmr/spem-player/issues/537)** (merged 32ea49e; Vera 537-01, folded into the spem.test.ts fix as the same truncated-loop defect).
2. Lines 37, 55, 76, 77: `var` used where `const` or `let` would suffice.
3. `setupLilypondParser` test previously asserted `dict.length === 0` and `ranges.length === 0`. These module-level mutable globals have been removed from `lily.ts` (PRs [#105](https://github.com/wainwmr/spem-player/issues/105)/[#106](https://github.com/wainwmr/spem-player/issues/106)); the assertion was updated accordingly.
4. `noteToPitchClass` accidentals tests cover C, E, and B only. D, F, G, and A with accidentals are untested.
5. `romanise(9.2)` asserts truncation to `"IX"` but the test name does not document this edge case.
6. "check lilypond parses OK" test mixes positive and negative grammar cases in a single block without grouping or comments.

## Defects

None identified.

## Tech Debt

1. Add `noteToPitchClass` tests for accidentals on D, F, G, and A. (Coverage gap; RR-only — small, rides along with adjacent work.)
2. Add `noteToPitchClass` test for invalid/null note name (defensive path). (Coverage gap; RR-only — small, rides along with adjacent work.)
3. Add `detectFalseRelations` test for note pitch-class change during consecutive false relations (cover lily.ts:123-124). *(Probe confirmed 2026-06-10: the branch behaves correctly — when pitch class changes mid-span, the old location is closed and a new one opened.)* (Coverage gap; RR-only — small, rides along with adjacent work.)
4. Document `romanise` truncation behaviour in test name or inline comment. (Test clarity; RR-only — trivial.)
5. Replace `var` with `const`/`let` throughout the test file. (Style consistency; RR-only — trivial.)
6. Split "check lilypond parses OK" into positive-case and negative-case tests with descriptive names. (Test organisation; RR-only — small.)
7. Align `processLilypond` test API usage: the test at line 71 couples to the module-level `barCount` global (line 74) while the newer test at line 85 uses the result object (`result.barCount`). Migrate the older test to the result-object API for consistency. (Test consistency; RR-only — small.)

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#321](https://github.com/wainwmr/spem-player/issues/321) — (closed — completed) Restore fraction denominator parsing. Fixed in PR [#346](https://github.com/wainwmr/spem-player/pull/346); two new tests added: `fraction multiplier parses with denominator (#321)` (the bug case, `a4*3/4 -> 0.75`) and `fraction multiplier parses without denominator (#321 regression)` (regression guard for the integer path).
- [#178](https://github.com/wainwmr/spem-player/issues/178) — (closed — completed) `processLilypond()` accumulates duplicate entries in `dict` on repeated calls.
- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed) `dict` global in `lily.ts` has vague name and opaque nested-array type.
- [#106](https://github.com/wainwmr/spem-player/issues/106) — (closed — completed) `ranges` triple-nested array in `lily.ts` lacks semantic type.
- [#107](https://github.com/wainwmr/spem-player/issues/107) — (closed — completed) `processLilypond()` mutates global variables instead of returning parsed data.
- [#537](https://github.com/wainwmr/spem-player/issues/537) — `processLilypond` range verification loop checked only part 0 (`p < 1`). Fixed in 32ea49e; loop now iterates all five parts (`p < 5`). Verified against `packages/pwa/src/test/lily.test.ts` lines 76–82.
- Item [#139](https://github.com/wainwright1000/spem-tools/issues/139) — (closed — completed) processLilypond takes ~2.3s in full Vitest suite vs 0.7s isolated — parallel CPU contention? **Resolved 2026-05-28:** False positive — CPU contention is real but is the expected trade-off of `maxWorkers: 4`. Full suite finishes in 27.5s (parallel) vs 54.2s (sequential). No fix needed.
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) — (closed — completed) barCount uses Math.floor(barCount) - 1 in processLilypond — the -1 subtraction is undocumented.
