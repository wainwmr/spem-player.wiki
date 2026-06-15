<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-11 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-05-19 21:12 UTC
- **Updated:** 2026-06-15
- **Commit:** 96cfce4
- **Scope:** packages/pwa/src/ohmjs/ly-grammar.ohm
- **Target file hash:** 64dee76d9d005931734bd8475d0526f5c2060323e9e5651971f2a5a7360f168f

## Summary

- Defects: 0
- Tech Debt: 8
- Investigations: 0
- False Positives: 0
- Dispositions: open 7, fixed 1, accepted 0, resolved 0
- Bugs filed: 1
- Audited: 2026-05-19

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

1. **CRLF line terminators — fixed in [#611](https://github.com/wainwmr/spem-player/issues/611).** `.gitattributes` now covers grammar files with `*.ohm text eol=lf`, so `ly-grammar.ohm` checks out LF and `build:ohm` produces a deterministic bundle across platforms.

2. **Mixed tabs and spaces for indentation.** Lines 1-6 use tabs; lines 19-22 use tabs and spaces inconsistently.

3. **Redundant `#` operator:** `fraction = #(digit+ ("/" digit+)?)`. `fraction` is already a lexical rule (lowercase name), so the `#` lexify operator has no effect. Fix: remove `#` for clarity. A branch (`andrew/65-ohm-fraction-lexification`) implemented this fix but was never merged to main; the operator remains in the source.

4. **`slur` rule name is misleading.** `slur = "~"` only matches ties (`~`). The Hugh Keyte source contains 8 ties and 0 slurs. If slurs (`(` / `)`) are ever added to the source, the grammar would need extension.

5. **`expression` rule handles unused constructs.** The `expression` rule supports directional articulations (`^-.`, `_\fermata`) but the Hugh Keyte source contains 0 expressions of any kind. The OUP edition may differ.

6. **Grammar completeness verified for Hugh Keyte only.** Probe `probes/probe_ohm_parse.py` (2026-05-18) confirmed the grammar parses the full `spem.ly` (4,336 lines) and all 40 `\relative` clauses without error. No verification exists for the OUP edition.

7. **`note` semantic action silently drops `courtesy` and `expression` children.** The grammar supports both (`note = noteName accidental? octave? courtesy? durationScaled? expression? slur?`), but the `note` semantic action in `lily.ts` (line 208) captures them as unnamed parameters `_` and `_2` and passes no data to the `Note` constructor.
   - **Courtesy marks (`?`):** REACHABLE. The Hugh Keyte `spem.ly` contains 86 courtesy marks (e.g. `fis?`, `bes?`). They parse successfully but are discarded. Filed as [#568](https://github.com/wainwmr/spem-player/issues/568).
   - **Expression marks (`^-.`, `_\fermata`, etc.):** UNREACHABLE. No score source (Hugh Keyte or OUP) contains any expression marks. Dead thread: grammar support is speculative; remove from grammar or document as unsupported.

8. **`accidental` grammar only matches `is`/`es`, but `noteToPitchClass` handles `isis`/`eses`.** The grammar rule `accidental = "is" | "es"` does not support double sharps or double flats. The `noteToPitchClass` function in `lily.ts` (lines 77-80) defensively handles `isis` and `eses`, but the grammar would reject any source containing them. **UNREACHABLE:** no score source (Hugh Keyte or OUP) contains double accidentals. Dead thread: remove the dead handling code from `noteToPitchClass` or extend the grammar if future sources require it.

## Defects

None identified.

## 7. Tech Debt

1. Standardise indentation on spaces (2 or 4) to match project conventions `open`
2. Convert CRLF line terminators to LF — fixed in [#611](https://github.com/wainwmr/spem-player/issues/611) (`*.ohm text eol=lf` in `.gitattributes`) `fixed`
3. Remove redundant `#` operator from `fraction` rule (line 48) — branch exists but unmerged `open`
4. Rename `slur` rule to `tie` for accuracy, or extend it to handle slurs (`(` / `)`) `open`
5. Add dedicated grammar tests covering each top-level rule with positive and negative cases `open`
6. Document which `expression` constructs are expected in source versus supported by grammar `open`
7. Align `note` semantic action with grammar for `courtesy`: add a `courtesy` field to `Note` and pass the parsed mark through from `lily.ts` (see [#568](https://github.com/wainwmr/spem-player/issues/568)). For `expression`: remove from grammar or document as unsupported (unreachable — dead thread). `open`
8. Align `accidental` grammar with `noteToPitchClass`: remove the dead `isis`/`eses` handling code from `noteToPitchClass` (unreachable — dead thread) or extend the grammar if future sources require it. `open`

## 8. Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing (Todo)
- [#287](https://github.com/wainwmr/spem-player/issues/287) — (closed — completed) tooling: tidy git-tracking of Ohm grammar build artefacts
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (closed — completed) `#(...)` lexification edge cases
- [#611](https://github.com/wainwmr/spem-player/issues/611) — (closed — completed) Windows: build:ohm baked CRLF into the bundle; fixed by `*.ohm text eol=lf`
