# refactor-lily.test.ts.md

- **Generated:** 2026-05-18 16:07 UTC
- **Updated:** 2026-06-23 00:23 UTC
- **Commit:** c2ad87f
- **Scope:** packages/scores/test/lily.test.ts
- **STALE (2026-07-21, Item #1411):** the target moved from `packages/pwa/src/test/` and its contents changed in [#804](https://github.com/wainwmr/spem-player/issues/804) (commit 7ad3a8b); the recorded hash and every line reference below predate that move. A re-hunt is owed.
- **Target file hash:** 4fc0816c89736102146478dfbf4651064ba05f6670b768f8b19b905c7972eba6
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 14
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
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

1. Add `noteToPitchClass` tests for accidentals on D, F, G, and A. *(Narrowed 2026-06-23: the naturals test now covers all seven letters incl. D/F/G/A; the remaining gap is those letters WITH accidentals.)* (Coverage gap; MOOT 2026-07-21 (Item #1411): `noteToPitchClass` was deleted from the codebase by [#804](https://github.com/wainwmr/spem-player/issues/804) (commit 7ad3a8b); the finding has no referent.)
2. Add `noteToPitchClass` test for invalid/null note name (defensive path). (Coverage gap; MOOT 2026-07-21 (Item #1411): `noteToPitchClass` was deleted from the codebase by [#804](https://github.com/wainwmr/spem-player/issues/804) (commit 7ad3a8b); the finding has no referent.)
3. Add `detectFalseRelations` test for note pitch-class change during consecutive false relations (cover lily.ts:123-124). *(Probe confirmed 2026-06-10: the branch behaves correctly.)* (Coverage gap; **TICKETED** [#877](https://github.com/wainwmr/spem-player/issues/877). Re-judged 2026-07-21 (Item #1411): QUALIFIES Q7 and is app-weighted, because `frLocations` drives user-visible false-relation highlighting, so the test guards app-facing output even though the code under test is build-time. The branch is now at `lily.ts:100-113`, not the 123-124 recorded above.)
4. Document `romanise` truncation in the test name or a comment — `romanise(9.2) -> "IX"`. Mechanism: `romanise` never coerces to int; 9.2 works only because the residual 0.2 is below every lookup value, so `romanise(0.5)` returns `""` (also untested, arguably surprising). (Test clarity; MOOT 2026-07-21 (Item #1411): `romanise` was deleted from the codebase by [#804](https://github.com/wainwmr/spem-player/issues/804) (commit 7ad3a8b); the finding has no referent.)
5. Split "check lilypond parses OK" into positive-case and negative-case tests with descriptive names. (Test organisation; RR-only. Re-judged 2026-07-21 (Item #1411): test-organisation tidying in build-time parser code, qualifies under none of Q5-Q7.)
6. Migrate the `processLilypond` test at line 71 off the module-level `barCount` global to the result object (the line-85 test already uses `result.barCount`). (Test consistency; MOOT 2026-07-21 (Item #1411): neither `processLilypond` nor the module-level `barCount` remains in this test file after [#804](https://github.com/wainwmr/spem-player/issues/804); the finding has no referent.)
7. **(Headline, 2026-06-23) Add value-level assertions to the LilyPond parser test suite.** The parser's semantic-action outputs are never value-asserted — only the two `fraction` tests (lines 62, 68) check a parsed value; the note/rest/barline/duration/octave handlers are exercised only transitively via `processLilypond`, which asserts solely `.size`/counts/`barCount`. A handler returning structurally-wrong-but-non-crashing output (swapped notename/accidental, dropped octave, mis-computed `sfths`, wrong range split) would pass the entire suite. Concrete untested branches to cover: rest-driven range split (lily.ts:365-372); `detectFalseRelations` close-out branches (lily.ts:145-148, 151-157); `repeatedNote` (lily.ts:201-207 — also a latent `lastNote` null-deref if a repeatedNote is the first component, unreachable from normal `spem.ly`, so not a defect). Clears #484 Q7 in the abstract; kept RR-only per Mark's [#630](https://github.com/wainwmr/spem-player/issues/630) steer (maintainability ticketability is weaker for non-production/test code) and this report's RR-TD convention. (Test quality; RR-only — the headline gap.)
8. The two `noteToPitchClass` tests (lines 131-174) pin a function with no production caller (confirmed: only its definition and `exportedForTesting` export; `detectFalseRelations` does not call it). Their fate follows [#703](https://github.com/wainwmr/spem-player/issues/703) — delete with the function if removed as dead code, or keep as the future-API guard. (Design/coverage; RR-only.)
9. `NoteEntry` and `ActiveNote` (lily.ts:11,17) are byte-identical structural twins, so TypeScript treats them as interchangeable and the role distinction is unenforced (surfaced via the test importing only `ActiveNote`). Folds into the source typing tickets [#700](https://github.com/wainwmr/spem-player/issues/700) / #652. (Type design; RR-only.)
10. The single-position false-relation test (lines 184-187) asserts `result[0].c===0`/`result[1].c===1`, an ordering that is an artefact of `Map` insertion order + the terminal `activeLocs` flush (lily.ts:160), not a contracted invariant; a semantics-preserving flush-order change would break it. Assert on a sorted/set view or document the ordering contract. (Test brittleness; RR-only.)
11. The `a.p === b.p` half of the same-part false-relation guard (lily.ts:102) is never exercised with a differing `p` — every `ActiveNote` literal uses `p:0`, so the guard could weaken to `a.c === b.c` alone and 3 of 4 tests still pass. Add a `{c:0,p:0}` vs `{c:0,p:1}` case. (Behaviour-pinning gap; RR-only.)
12. The "throws on parse failure" test (lines 94-109) proves only that `processLilypond` threw and that a later call returns non-empty data (`size>0`); it does NOT prove the cache stayed un-poisoned, despite its name/comment (`size>0` passes whether or not the cache is poisoned). Strengthen to a reference-inequality (`not.toBe` a captured pre-throw object) or an invariant (`barCount===139`). (Weak assertion / false confidence; RR-only.)
13. The `setupLilypondParser` test (lines 54-57) asserts only `toBeTruthy()` — it would pass on a misconfigured semantics object. Low value (the parser is exercised functionally elsewhere). (Test strength; RR-only — low.)
14. The `isis`/`eses` assertions in the accidentals test (lines 163-167) pin input shapes the grammar can never produce (`accidental?` allows at most one; `aisis` fails to parse), so they test dead branches of an orphaned function — compounds [#703](https://github.com/wainwmr/spem-player/issues/703). (Overfit; RR-only.)

Cross-reference: courtesy accidentals (`?`) have no test, and lily.ts has no `courtesy` semantic action though the grammar accepts the token (ly-grammar.ohm:30,46) — they are parsed-then-dropped. This is the test-side of bug [#568](https://github.com/wainwmr/spem-player/issues/568); the regression test belongs to #568's fix, not a separate RR item.

## Investigations

None identified.

## False Positives

- `var` vs `const`/`let` in the test file (lines 37, 55, 76, 77). Previously tracked as a Tech Debt item (old #5); reclassified 2026-06-23 to False-Positive-by-construction — `doc/CONTRIBUTING.md § Code Style` holds to existing patterns rather than re-standardising legacy code, so `var`-vs-`let` is not a lens finding.
- `new Duration("4")` in the note constructors is logically irrelevant to what `noteToPitchClass`/`detectFalseRelations` assert, but is required for `Note` construction not to throw; `"4"` is valid, so it is safe. Verified, not a defect.
- `mockReturnValueOnce` (line 102) correctly targets the single cold-path `lyGrammar.match` call and `restoreAllMocks` ordering is correct; safe (fragile only to a hypothetical second match call, which would fail noisily, not silently). Verified.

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
- [#537](https://github.com/wainwmr/spem-player/issues/537) — (closed — completed) `processLilypond` range verification loop checked only part 0 (`p < 1`). Fixed in 32ea49e; loop now iterates all five parts (`p < 5`). Verified against `packages/pwa/src/test/lily.test.ts` lines 76–82.
- Item [#139](https://github.com/wainwright1000/spem-tools/issues/139) — (closed — completed) processLilypond takes ~2.3s in full Vitest suite vs 0.7s isolated — parallel CPU contention? **Resolved 2026-05-28:** False positive — CPU contention is real but is the expected trade-off of `maxWorkers: 4`. Full suite finishes in 27.5s (parallel) vs 54.2s (sequential). No fix needed.
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) — (closed — completed) barCount uses Math.floor(barCount) - 1 in processLilypond — the -1 subtraction is undocumented.
