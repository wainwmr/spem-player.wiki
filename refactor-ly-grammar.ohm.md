<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-11 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-24 01:10 UTC
- **Updated:** 2026-06-24 01:10 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/ohmjs/ly-grammar.ohm
- **Target file hash:** edd3b1ae46e630d77972a2717273f2ae85d1b2c302bf23f84377e303df77096d
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 1
- Tech Debt: 8
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-17
- Bug-hunt (bh3 full path, has-vera): 2026-06-17 — toolkit reviewers (code-simplifier / comment-analyzer / type-design-analyzer) RAN
- Bug-hunt (bh 2026-06-24, has-vera, TELE): byte-identical re-hunt; code-simplifier + comment-analyzer RAN. **REFUTED TD9 (R live: `R\breve` x370/edition) + TD6 (expression live: `\leadMark` x88 Hugh Keyte)** -> both reclassified False Positive (do NOT remove; would break parsing). lily.ts expression-drop rejected by-design (`leadMark` = `\markup` macro -> SVG). +1 RR-TD (optional comments). #568 re-confirmed OPEN.

## 1. File-level summary

Ohm.js grammar definition for the LilyPond subset used by Spem. Defines lexical and syntactic rules for notes, rests, bar checks, commands, expressions, and file structure. Consumed at build time by `npm run build:ohm` to generate `ly-grammar.ohm-bundle.{js,d.ts}`, then imported by `packages/pwa/src/ts/lily.ts` at runtime.

**Consumption path:** Build-time only. The bundled grammar is loaded once at runtime by `lily.ts`.

**File size:** 58 lines, 1475 bytes.

## 2. Code character

Declarative grammar notation. Mix of syntactic (capitalised) and lexical (lowercase) rules. Inconsistent indentation. Minimal comments. The grammar is intentionally narrow: it supports only the constructs actually used in `spem.ly` and its included files.

## 3. Markers and attack vectors

No markers found.

**Attack vectors:**

- Grammar/semantic action drift between this file and `packages/pwa/src/ts/lily.ts`
- `#(...)` lexification operator edge cases (Item #65)
- Generated bundle staleness relative to grammar source
- `slur` rule name implies broader coverage than implemented

## 4. Test coverage

No dedicated grammar tests. The grammar is exercised indirectly via `packages/pwa/src/test/lily.test.ts`, which tests `lily.ts` semantics rather than grammar coverage. Coverage of grammar rules themselves is unmeasured.

**Categorisation:**

- Must: each top-level rule should have at least one positive and one negative test case
- Should: generated bundle freshness verification
- Skip: Ohm internals (tested upstream)

## 5. Call frequency

Entry point: `npm run build:ohm` (build time only). The bundled grammar is loaded once at runtime by `lily.ts`.

Import: `packages/pwa/src/ts/lily.ts` via `ly-grammar.ohm-bundle`.

Handler: none.

## 6. Static analysis findings

1. **CRLF line terminators — fixed in [#611](https://github.com/wainwmr/spem-player/issues/611); re-verified 2026-06-17.** `.gitattributes` covers grammar files with `*.ohm text eol=lf`, so `ly-grammar.ohm` checks out LF and `build:ohm` produces a deterministic bundle. **Bug-hunt 2026-06-17:** a Windows working tree was observed with CRLF, and `build:ohm` from it baked `\r\n` into the bundle's embedded grammar source (would diverge from CI). Decisive test — `rm` + `git checkout` returned the file as **LF** (0 CRLF), git-clean: the CRLF was a stale pre-#611 local checkout that self-heals; CI and fresh clones build LF. **#611 is effective; the divergence is not reachable in normal use — recorded as False Positive (see False Positives).**

2. **Mixed tabs and spaces for indentation.** Lines 1-6 use tabs; lines 19-22 use tabs and spaces inconsistently.

3. **Redundant `#` operator:** `fraction = #(digit+ ("/" digit+)?)`. `fraction` is already a lexical rule (lowercase name), so the `#` lexify operator has no effect. Fix: remove `#` for clarity. A branch (`andrew/65-ohm-fraction-lexification`) implemented this fix but was never merged to main; the operator remains in the source.

4. **`slur` rule name is misleading.** `slur = "~"` only matches ties (`~`). The Hugh Keyte source contains 8 ties and 0 slurs. If slurs (`(` / `)`) are ever added to the source, the grammar would need extension.

5. **`expression` rule is LIVE (prior "0 expressions" claim refuted 2026-06-24).** The `expression` rule supports `^`/`_` directional markup. Bug-hunt 2026-06-24 (code-simplifier, verified by Grep): Hugh Keyte `spem.ly` contains **88** `^\leadMark` markup expressions, parsed via the rule's `("\\" letter+)` branch. The rule is reachable and load-bearing; **do NOT remove** (see False Positive 3). `leadMark` is a `\markup` macro (`basic.ly:3`).

6. **Grammar completeness verified for Hugh Keyte only.** Probe `probes/probe_ohm_parse.py` (2026-05-18) confirmed the grammar parses the full `spem.ly` (4,336 lines) and all 40 `\relative` clauses without error. No verification exists for the OUP edition.

7. **`note` semantic action silently drops `courtesy` and `expression` children.** The grammar supports both (`note = noteName accidental? octave? courtesy? durationScaled? expression? slur?`), but the `note` semantic action in `lily.ts` (line 208) captures them as unnamed parameters `_` and `_2` and passes no data to the `Note` constructor.
   - **Courtesy marks (`?`):** REACHABLE. The Hugh Keyte `spem.ly` contains 86 courtesy marks (e.g. `fis?`, `bes?`). They parse successfully but are discarded. Filed as [#568](https://github.com/wainwmr/spem-player/issues/568).
   - **Expression marks (`^\leadMark`, etc.):** REACHABLE (corrected 2026-06-24). Hugh Keyte `spem.ly` has 88 `^\leadMark` expressions. The grammar parses them; the `note` action drops the parsed `expression` child (`_2`), which is **by design** — `leadMark` is a `\markup` macro rendered by LilyPond into the SVG score, and the runtime parse feeds only the canvas note-position data. Not a defect (see False Positive 3).

8. **`accidental` grammar only matches `is`/`es`, but `noteToPitchClass` handles `isis`/`eses`.** The grammar rule `accidental = "is" | "es"` does not support double sharps or double flats. The `noteToPitchClass` function in `lily.ts` (lines 77-80) defensively handles `isis` and `eses`, but the grammar would reject any source containing them. **UNREACHABLE:** no score source (Hugh Keyte or OUP) contains double accidentals. Dead thread: remove the dead handling code from `noteToPitchClass` or extend the grammar if future sources require it.

## Defects

1. **Courtesy accidentals silently dropped during LilyPond parsing.** The grammar parses `courtesy?` marks (86 in the Hugh Keyte `spem.ly`, e.g. `fis?`, `bes?`), but the `note` semantic action in `lily.ts` (line 208) captures the parsed mark as an unnamed `_` and passes nothing to the `Note` constructor, so courtesy accidentals never render. Real, broken on a reachable path, and user-facing. Filed as [#568](https://github.com/wainwmr/spem-player/issues/568) (open; verified still real against `lily.ts` on 2026-06-17; re-confirmed OPEN 2026-06-24 via `gh issue view`).

## 7. Tech Debt

1. Standardise indentation on spaces (2 or 4) to match project conventions. RR-only: formatting, no countable complexity reduction (#484).
2. Remove redundant `#` operator from `fraction` rule (line 48) — a branch exists but is unmerged. RR-only: a trivial one-line simplification, rides along with adjacent work.
3. Rename `slur` rule to `tie` for accuracy, or extend it to handle slurs (`(` / `)`). RR-only: a misleading rule name; clarity-only and does not clear the #484 bar.
4. Add dedicated grammar tests covering each top-level rule with positive and negative cases. RR-only: generic coverage, not a specific named regression (#484 Tests prong).
5. Document which `expression` constructs are expected in source versus supported by grammar. RR-only: sparse-but-not-wrong docs.
6. **RECLASSIFIED -> False Positive (bug-hunt 2026-06-24).** The prior "remove speculative `expression?` support" rested on a false premise: `expression` is LIVE (88 `^\leadMark` in Hugh Keyte). **Do NOT remove.** The `lily.ts` note-action dropping the parsed `expression` child is by design (markup renders in the SVG score, not the canvas). See False Positive 3. (The `courtesy?` half remains a real, broken defect — [#568](https://github.com/wainwmr/spem-player/issues/568).)
7. Align `accidental` grammar with `noteToPitchClass`: remove the dead `isis`/`eses` handling from `noteToPitchClass` (lines 77-80), or extend the grammar if future sources require it. Unreachable — no score source contains double accidentals; dead thread. RR-only: trivial simplification. (Bug-hunt 2026-06-17: confirmed — the grammar's `accidental?` is singular, so double accidentals do not parse; the `noteToPitchClass` branches are dead.)

8. **Engage the generated `LilypondActionDict<T>` types so semantic-action arity is compile-checked (Q7 Maintainable — ticketable-TD, surfaced for the coherent-unit gate).** Bug-hunt 2026-06-17, step-9 type-design-analyzer + comment-analyzer. `lily.ts` types the semantics as plain `ohm.Semantics` (`lily.ts:35`) and passes an untyped object literal to `addOperation("parse", {...})` (`lily.ts:182`), so the strongly-typed dict the bundle already generates (`ly-grammar.ohm-bundle.d.ts:14`, with the 7-arity `note` signature at `.d.ts:32` and a typed `addOperation` at `.d.ts:55`) **is never engaged**. The grammar `note` rule has 7 optional children that map **positionally** to the 7 action params; reorder or insert a grammar term and every arg silently shifts (accidental reads octave, etc.) with **no type error** — the exact silent-drift class that produced [#568](https://github.com/wainwmr/spem-player/issues/568). Typing the dict as `LilypondActionDict<Component>` / using `LilypondSemantics` makes a wrong param count a compile error at zero runtime cost. **Evidence-honest caveat:** it enforces arity, not *use* — Ohm params stay weakly typed (`Node`/`IterationNode`), so a correctly-named-but-ignored `courtesy`/`expression` still type-checks; it guards the positional-drift half of #568's class, not the drop itself. Touches `lily.ts`, not the grammar. **Recommended action:** one small refactor ticket (cross-ref #568); not auto-filed (tech debt, not a bug). Also flagged (comment-analyzer): a load-bearing `// arg order must match lily.ts note() action; positions are load-bearing` comment on the `note` rule, RR-only, pending the type fix.

9. **RECLASSIFIED -> False Positive (bug-hunt 2026-06-24).** `R` / `wholeBarRest` is NOT dead: `R\breve*N` whole-bar rests appear **370x in EACH** of Hugh Keyte and OUP `spem.ly` (740 total, `R\breve` Grep count). Removing the branch would break parsing of every whole-bar rest in both editions. **Do NOT remove.** See False Positive 2.

10. **Two optional "why" comments (bug-hunt 2026-06-24, comment-analyzer).** (a) line 33 `repeatedNote` depends on module-level `lastNote` set by the preceding `note()` action (`lily.ts:201`/`216`) — a one-line note would flag the hidden cross-call coupling; (b) lines 16-17 `space += comment` is the Ohm idiom that makes `%` comments skippable everywhere — a "why" line helps. Both low-value/optional; add alongside the line-30 `note`-sync comment (Tech Debt 8) when it lands. RR-only.

## 8. Investigations

None identified.

## False Positives

1. **`build:ohm` bakes CRLF into the bundle (non-determinism across platforms).** Bug-hunt 2026-06-17. Observed: a Windows working tree with CRLF line terminators; `build:ohm` from it produced a bundle whose embedded grammar source carried `\r\n` (would diverge from CI's LF build). **Reclassified False Positive after the decisive test:** `rm` + `git checkout` of the file returned it as **LF** (0 CRLF pairs, git-clean), confirming `*.ohm text eol=lf` (#611) is effective on any fresh checkout. The CRLF was a stale **pre-#611 local checkout** that self-heals; CI and fresh clones build LF, so the divergence is not reachable in normal use. Not a defect. (The grammar's own working copy was normalised to LF during this hunt; the target hash above reflects the LF/fresh-clone state.) **Reconciled post-[#648](https://github.com/wainwmr/spem-player/issues/648)** (merged PR #667): #648 added the `build:ohm` LF-normalisation guard, so the agents' own long-lived CRLF worktrees — a reachable build path this FP under-counted — are now guarded. Treat as **Resolved / guarded by #648**.

2. **`R` / `wholeBarRest` removability (refuted 2026-06-24).** Prior Tech Debt 9 gated removing the `R` branch on "no whole-bar rests in any edition." Bug-hunt 2026-06-24 (code-simplifier, verified by Grep): `R\breve*N` appears 370x in each of Hugh Keyte and OUP `spem.ly`. Heavily reachable; removal would break parsing. Not removable, not a simplification.

3. **`expression` rule removability (refuted 2026-06-24).** Prior Tech Debt 6 / Static finding 5 claimed the source contains "0 expressions of any kind." Bug-hunt 2026-06-24 (code-simplifier, verified by Grep): Hugh Keyte `spem.ly` has 88 `^\leadMark` markup expressions parsed via the `expression` rule. Reachable; removal would break parsing. The `lily.ts` note-action dropping the parsed child is by design (`leadMark` = `\markup` macro -> SVG score, not the canvas).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing (Todo)
- [#287](https://github.com/wainwmr/spem-player/issues/287) — (closed — completed) tooling: tidy git-tracking of Ohm grammar build artefacts
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (closed — completed) `#(...)` lexification edge cases
- [#611](https://github.com/wainwmr/spem-player/issues/611) — (closed — completed) Windows: build:ohm baked CRLF into the bundle; fixed by `*.ohm text eol=lf`
