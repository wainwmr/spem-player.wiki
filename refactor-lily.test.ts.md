# refactor-lily.test.ts.md

- **Generated:** 2026-05-18 16:07 UTC
- **Updated:** 2026-05-25
- **Commit:** 451ee0e
- **Scope:** src/test/lily.test.ts
- **Target file hash:** 3ded01878fea32f9c5a47ee8221059b67821ad0f84431b2a3fe83cce4b3d933d

## Summary

- Refactor items: 7
- Investigation items: 2
- Bugs filed: 0
- Audited: 2026-05-21

## File-level summary

`src/test/lily.test.ts` contains Vitest unit tests for `src/ts/lily.ts`, the LilyPond parser module. It tests `romanise`, Ohm grammar matching, `setupLilypondParser`, `processLilypond`, `noteToPitchClass`, and `detectFalseRelations`. The test file is 167 lines with 10 tests. Consumed via `npm test`, `npm run coverage`, and CI.

## Code character

Compact and focused. Mixes `const`, `let`, and `var` inconsistently. Test names are descriptive. The `processLilypond` test has an incorrect loop bound that silently skips 80% of the data it claims to verify.

## Markers and attack vectors

No markers in the test file. The source file `lily.ts` contains one mapped marker:

- `HACK` at lily.ts:237 — `fraction()` ignores the denominator, returning the numerator only.

Attack vectors: mutable global state (`dict`, `ranges`) shared across tests; parser performance degrades 2-3x under full suite CPU load.

## Test coverage

Coverage for `lily.ts` (via `npx vitest run --coverage src/test/lily.test.ts`):

- Statements: 97.5%
- Branch: 84.72%
- Functions: 100%
- Lines: 97.24%

Untested branches (categorized):

- **Must**: None. Core parsing and false-relation logic are exercised.
- **Should**: `detectFalseRelations` branch at lily.ts:123-124 (note pitch-class changes during consecutive false relations).
- **Should**: `noteToPitchClass` with invalid or null note names (defensive path).
- **Skip**: `processLilypond` fallback at lily.ts:265 (semantics re-initialisation) and grammar-failure logging at lily.ts:271 — both are error paths that are hard to trigger without corrupting the grammar bundle or source file.

## Call frequency

`processLilypond` is called once per test run (per test file that imports it). The first call in a session performs the full Ohm parse (~500–700ms isolated, longer under suite load); subsequent calls return the cached `LilypondData` reference. Tests force a re-parse via `exportedForTesting.resetLilypondCache()`.

**Test suite changes from PR [#376](https://github.com/wainwmr/spem-player/issues/376):** test count moved from 15 to 16. The idempotency test was rewritten to exercise parse determinism via `resetLilypondCache()`. A new "cache identity" test pins that `processLilypond()` returns the same object reference on repeated calls. The throws-on-parse-failure test additionally asserts the cache is not poisoned by a thrown call.

## Static analysis findings

1. Line 64: `for (var p = 0; p < 1; p++)` checks only part 0 of each choir. The comment says "5 parts" but the loop iterates once. Parts 1-4 are never verified.
2. Lines 33, 51, 63: `var` used where `const` or `let` would suffice.
3. `setupLilypondParser` test asserts `dict.length === 0` and `ranges.length === 0`. These are module-level mutable globals. The assertion is correct because Vitest isolates modules per test file, but it is fragile if isolation is ever disabled.
4. `noteToPitchClass` accidentals tests cover C, E, and B only. D, F, G, and A with accidentals are untested.
5. `romanise(9.2)` asserts truncation to `"IX"` but the test name does not document this edge case.
6. "check lilypond parses OK" test mixes positive and negative grammar cases in a single block without grouping or comments.

## Refactor items

1. Fix `processLilypond` range verification loop: change `p < 1` to `p < config.parts.length` (or `p < 5`).
2. Add `noteToPitchClass` tests for accidentals on D, F, G, and A.
3. Add `noteToPitchClass` test for invalid/null note name (defensive path).
4. Add `detectFalseRelations` test for note pitch-class change during consecutive false relations (cover lily.ts:123-124).
5. Document `romanise` truncation behaviour in test name or inline comment.
6. Replace `var` with `const`/`let` throughout the test file.
7. Split "check lilypond parses OK" into positive-case and negative-case tests with descriptive names.

## Investigation items

1. `processLilypond` takes ~2.3s under full Vitest suite vs ~0.7s isolated. CPU contention from parallel test files appears to slow parser initialisation. Same pattern observed in `score.test.ts` (ticket #307).
2. `barCount` calculation in `processLilypond` uses `Math.floor(barCount) - 1`. The subtraction of 1 is undocumented and fragile if the piece length changes.

## Already tracked

- [#321](https://github.com/wainwmr/spem-player/issues/321) — (closed — completed) Restore fraction denominator parsing. Fixed in PR [#346](https://github.com/wainwmr/spem-player/pull/346); two new tests added: `fraction multiplier parses with denominator (#321)` (the bug case, `a4*3/4 → 0.75`) and `fraction multiplier parses without denominator (#321 regression)` (regression guard for the integer path).
- [#178](https://github.com/wainwmr/spem-player/issues/178) — (closed — completed) `processLilypond()` accumulates duplicate entries in `dict` on repeated calls.
- [#170](https://github.com/wainwmr/spem-player/issues/170) — (Todo) Protect against grammar/switch divergence in Duration parsing.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (Todo) `dict` global in `lily.ts` has vague name and opaque nested-array type.
- [#106](https://github.com/wainwmr/spem-player/issues/106) — (Todo) `ranges` triple-nested array in `lily.ts` lacks semantic type.
- [#107](https://github.com/wainwmr/spem-player/issues/107) — (closed — completed) `processLilypond()` mutates global variables instead of returning parsed data.
- Item [#139](https://github.com/wainwright1000/spem-tools/issues/139) — (closed — completed) processLilypond takes ~2.3s in full Vitest suite vs 0.7s isolated — parallel CPU contention?
  **Resolved 2026-05-28:** False positive — CPU contention is real but is the expected trade-off of `maxWorkers: 4`. Full suite finishes in 27.5s (parallel) vs 54.2s (sequential). No fix needed.
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) — (closed — completed) barCount uses Math.floor(barCount) - 1 in processLilypond — the -1 subtraction is undocumented
