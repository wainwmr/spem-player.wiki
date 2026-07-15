# Refactor Report — grammar-consistency.test.ts

- **Generated:** 2026-07-04 18:04 UTC
- **Updated:** 2026-07-04 18:04 UTC
- **Commit:** 7f314e3
- **Scope:** packages/pwa/src/test/grammar-consistency.test.ts
- **Target file hash:** 643982795c7736eb57e47fec8ba28ff2bc27497ec7f0bbcb3847165a56312e3c
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 6
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-04

## 1. File-level summary

A single-test Vitest suite (73 lines) guarding the implicit coupling between the
Ohm grammar's `duration` rule
(`packages/pwa/src/ohmjs/ly-grammar.ohm:51`) and the `switch (this.duration)` in
the `Duration` constructor (`packages/pwa/src/ts/music-classes.ts:14-50`). It is
the regression guard for [#170](https://github.com/wainwmr/spem-player/issues/170)
(added by PR [#574](https://github.com/wainwmr/spem-player/pull/574)): if a
duration literal is added to one side and not the other, the test fails at CI
naming the literal. Both sides are extracted from source TEXT via
`readFileSync` + regex (the comparison is between literals as written, never
resolved through either language's escape semantics). Collected by Vitest's
default include and run in pwa-ci on every push and PR; passes 1/1 (verified
this hunt). Reads its subjects with cwd-relative paths per the Node-API hygiene
convention (`Architecture-Test`).

## 2. Code character

Clean, deliberate, heavily commented — over a third of the file is a header
comment documenting the extraction's formatting assumptions. Failure messages
name the divergence direction. The style survives review well; the weaknesses
are in what the regexes silently tolerate (section 8), and the header's claims
about its own assumptions are partly wrong (also section 8).

## 3. Markers and attack vectors

- No TODO/FIXME/HACK/XXX markers found.
- Attack vectors this hunt: the two text extractions (comment-blindness,
  truncation, anchoring), the set-difference comparison (duplicate tolerance),
  and the escape-semantics premise of text-vs-text comparison.

## 4. Test coverage

Not applicable in the instrumentation sense (the target is itself a test file;
coverage of its subjects is tracked in their reports). What THIS test proves and
does not prove, per the spem-pr-test-analyzer pass this hunt:

- Proves: source-literal parity between grammar rule and switch labels, both
  directions, with the offending literal named.
- Does not prove, but covered elsewhere (Must-gaps: none):
  - Runtime sfths mapping — pinned per literal in `music-classes.test.ts:12-20`.
  - Parser sourceString → case-label bridge — exercised end-to-end by the
    `processLilypond` tests (`lily.test.ts:78-136`) parsing the real `spem.ly`
    (~496 breve/longa tokens); an escape mismatch throws loudly there.
  - Dotted/multiplier arithmetic — pinned in `music-classes.test.ts:33-45`.
- Should (optional, rated 2-3 by the reviewer): a dedicated semantics-level
  bridge test (parse a snippet containing a breve; assert the emitted Duration's
  sfths) to make the bridge coverage deliberate rather than incidental.

## 5. Call frequency

Invoked once per `pnpm --filter @spem/pwa test:unit` run — locally in the inner
loop and in pwa-ci on every push/PR. Test body cost is sub-millisecond (two
file reads + two regex passes); environment setup dominates (~27s jsdom
startup when run alone).

## 6. Static analysis findings

- `scripts/grep_windows_antipatterns.py`: no Windows-hostile patterns (W01-W10
  clean).
- The two extraction regexes are comment-blind and structure-blind; see Tech
  Debt items 1-4.

## 7. Defects

None identified.

## 8. Tech Debt

Items 1-5 are bundled into board ticket
[#756](https://github.com/wainwmr/spem-player/issues/756) (tech debt, Test, S,
~maint): one coherent hardening of the two extraction regexes plus the header
rewrite.

1. **Comment-blind case scan — a commented-out case still counts as handled.**
   Line 52: `/case "([^"]+)":/g` matches inside `//` and `/* */` comments.
   Probe-proven this hunt (in-memory): with the `case "\\breve":` clause
   commented out, the extraction still captures `\\breve`, both set differences
   stay empty, and the test passes while the constructor throws
   `Unknown duration: \breve` on every parsed breve. The suite as a whole still
   fails downstream (`processLilypond` parses real spem.ly), but the guard's
   fail-first, name-the-literal job is silently lost. The dangerous direction of
   the exact drift the guard exists to catch. [#756](https://github.com/wainwmr/spem-player/issues/756)

2. **Switch slice already truncates inside the default case, not at the switch's
   close.** Lines 48-51: `source.indexOf("}", switchStart)` stops at the `}`
   inside the default's template literal `${this.duration}`
   (music-classes.ts:49). Verified by computation this hunt: the slice ends at
   line 49; all nine cases are captured only because the default clause is last.
   A case added after the default with no grammar counterpart would be silently
   invisible (one with a counterpart fails loud via missingFromSwitch).
   [#756](https://github.com/wainwmr/spem-player/issues/756)

3. **Grammar capture stops at the first `)` — silent in the dangerous
   direction.** Line 30: `[^)]+` cannot see past an inner group. Restructuring
   the alternation with an inner group and appending a new literal after the
   group's `)` in the same edit leaves the new literal outside the comparison
   with the switch unchanged — green test, unhandled parser string. The header
   claims this assumption is fail-loud; that holds only when truncation drops a
   literal the switch already has. (spem-silent-failure-hunter.)
   [#756](https://github.com/wainwmr/spem-player/issues/756)

4. **Unanchored, comment-blind grammar regex reads the first textual match, not
   the live rule.** Line 30: a commented-out stale copy of the rule above line
   51 (Ohm grammars accept `//` and `/* */` comments) would be compared instead
   of the live rule — silent pass; and any future rule name ending in
   `duration` with a parenthesised body earlier in the file would shadow it —
   fail-loud direction. Neither shape exists today (verified: grammar line 16's
   `comment = "%"...` is a lexical rule of LilyPond, not an Ohm comment).
   [#756](https://github.com/wainwmr/spem-player/issues/756)

5. **Header comment misstates its own assumptions.** Lines 12-25, three
   inaccuracies: (a) "no `{` in a case body" is claimed true today — it is
   already violated by the default's `${this.duration}` (item 2); the guard
   survives on default-last clause order, which the comment never names.
   (b) "Backslash escaping matches" presents a coincidence as an invariant —
   Ohm terminal escaping and JS string escaping are different grammars that
   happen to agree while both sides restrict escapes to `\\`; every
   constructible divergence fails loud somewhere, but the premise is unstated.
   (c) The "stays on one line" assumption is stricter than the code requires
   (`[^)]+` matches newlines; alternatives are trimmed after split). Rewrite
   once, alongside the regex hardening. (spem-code-reviewer,
   spem-silent-failure-hunter.) [#756](https://github.com/wainwmr/spem-player/issues/756)

6. **Duplicate-literal blindness — declined.** Lines 56-61: the set-difference
   comparison (filter/includes) tolerates duplicates on either side. Deliberately
   not fixed: ESLint `no-duplicate-case` (eslint:recommended, active) guards the
   switch side at lint time, and a duplicated grammar alternation literal is
   behaviourally inert in Ohm (first alternative wins, same sourceString). A
   length-equality assertion would close it but the marginal risk does not
   justify the noise. RR-only.

7. **The guard reads the `.ohm` source; the shipped parser reads the generated
   bundle.** `grammar-consistency.test.ts:29` reads `src/lily/ly-grammar.ohm`,
   but `lily.ts:6` imports `./ly-grammar.ohm-bundle`, a checked-in artefact
   embedding its own copy of the grammar text. `build:ohm` runs in neither CI
   path, and nothing compares bundle to source, so the guard is a two-party
   check over a three-party system and the third party is what ships. Fix
   shape: roughly six lines in `ohm-eol.test.ts` (which already reads the
   bundle) asserting the embedded source equals the `.ohm` file after LF
   normalisation. Was Ticket
   [#842](https://github.com/wainwmr/spem-player/issues/842), closed to this
   report 2026-07-15 on retro-triage: cold `defect-verifier` ruled refactor
   (it diffed the bundle's embedded grammar against the source; they match
   today, so divergence needs a developer edit that skips the regen), and cold
   `smell-weigher` ruled qualifying-but-ride-along (Q7 only, area-weighted
   down as build tooling; rides with adjacent Ohm work). Provenance: #756 Vera
   gate cycle 1 finding 756-10, two independent reviewers.

8. **Nothing type-checks this file** (`packages/scores/tsconfig.json` includes only
   `src/lily` and `build/buildLilyData.ts`, so `check:types` never sees `test/`;
   vitest's transform strips types unchecked). Surfaced by two reviewers on the
   #756 cycle-2 Vera gate (2026-07-15, finding 756-29) and cold-verified
   `refactor` (real, not broken: the cold verifier ran `tsc` over `test/` with
   the package's own options and found latent type errors, a stale
   `buildScores.d.mts` declaring 2 of 7 runtime exports among them, all
   runtime-benign). **Already ticketed and declined:**
   [#787](https://github.com/wainwmr/spem-player/issues/787) (closed
   not_planned) covers exactly this; recorded here so the finding is not
   re-flagged. If the decline is ever revisited, the cold verifier's error list
   is the sizing evidence.

9. **Two unpinned hardening details** (pass-2 of the #756 cycle-2 gate,
   2026-07-15, pr-test-analyzer; both Q2-No, rr-grade, deliberately not patched
   post-panel). (a) The `ruleEnd` head-pattern widening to `[+:]?=` is exercised
   by no fixture; the regression direction is a loud false red, and the
   ready-made pin is a rider fixture, `duration = ("\\longa") "."*` followed by
   `noteName += "x"`, expecting `["\\longa"]` (verified red under the old
   `\s*=` pattern). (b) `Object.freeze(DURATION_SFTHS)` is unpinned, matching
   the package's convention (the `serialise.ts:91` and `lily.ts:377` freezes are
   equally unpinned). Both ride along with the next touch of this file.

10. **The tail tolerates zero `"."*` occurrences** (#756 cycle-2 gate, finding 756-37, silent-failure-hunter, LOW; adjudicated rr-only with the working recorded in the gate synthesis). Deleting the dot-modifier suffix outright leaves an all-whitespace tail and both scans stay green while every dotted form leaves the parseable set. Not fixed on the branch: the one-line presence pin breaks four legitimate suffix-less fixtures, and the harm is structurally incapable of silence (~1,260 dotted durations in spem.ly fail the build immediately). If the extractor contract is ever reworked, a suffix-presence assertion belongs in the main test.

11. **Four Low wording nits from gate passes 4-5** (2026-07-15, comment-analyzer; queued for the next comment touch, deliberately not churned post-panel): (a) "the exact `\".\"*` suffix" admits layout variants and repeats, all Ohm-identical, which the wording does not say; (b) a hard-wrapped header line reads awkwardly; (c) the header bullet's "cannot resolve those shapes" clause is inaccurate for the ordering item (the scan resolves it fine; the set comparison is order-blind); (d) the prefix fixture's "that ordering is now enforced" overstates: the check enforces prefix-safety, not longest-first as such (any admitted order is language-identical).

## 9. Investigations

None identified.

## 10. False Positives

None identified. (One reviewer suggestion declined without a record as
cosmetic-by-construction: replacing the guarded `grammarMatch!` non-null
assertion with an if-throw for type narrowing — style only, no behaviour or
risk change.)

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.

## Cross-file notes

- The adjacent `Duration` mutability and dead-guard observations surfaced by
  the reviewer pass this hunt were already recorded in
  `refactor-music-classes.ts.md` (items 7 and 1 respectively); no new entries
  filed there.
- The source-text-extraction guard pattern (this file, `ohm-eol.test.ts`,
  `docs.test.ts`) and its comment-blindness class are noted on the
  `Architecture-Test` page alongside the existing cwd-reads convention.
