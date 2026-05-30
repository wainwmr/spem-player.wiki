<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-05-19 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-05-19 21:12 UTC
- **Updated:** 2026-05-20 10:15 UTC
- **Commit:** c0b846e
- **Scope:** src/ohmjs/ly-grammar.ohm
- **Target file hash:** 64dee76d9d005931734bd8475d0526f5c2060323e9e5651971f2a5a7360f168f

## Summary

- Refactor items: 6
- Investigation items: 2
- Bugs filed: 0
- Audited: 2026-05-20

## 1. File-level summary

Ohm.js grammar definition for the LilyPond subset used by Spem. Defines lexical and syntactic rules for notes, rests, bar checks, commands, expressions, and file structure. Consumed at build time by `npm run build:ohm` to generate `ly-grammar.ohm-bundle.{js,d.ts}`, then imported by `src/ts/lily.ts` at runtime.

**Consumption path:** Build-time only. The bundled grammar is loaded once at runtime by `lily.ts`.

**File size:** 58 lines, 1475 bytes.

## 2. Code character

Declarative grammar notation. Mix of syntactic (capitalised) and lexical (lowercase) rules. Inconsistent indentation and CRLF line terminators. Minimal comments. The grammar is intentionally narrow: it supports only the constructs actually used in `spem.ly` and its included files.

## 3. Markers and attack vectors

No markers found.

**Attack vectors:**

- Grammar/semantic action drift between this file and `src/ts/lily.ts`
- `#(...)` lexification operator edge cases (Item #65)
- Generated bundle staleness relative to grammar source
- `slur` rule name implies broader coverage than implemented

## 4. Test coverage

No dedicated grammar tests. The grammar is exercised indirectly via `src/test/lily.test.ts`, which tests `lily.ts` semantics rather than grammar coverage. Coverage of grammar rules themselves is unmeasured.

**Categorisation:**

- Must: each top-level rule should have at least one positive and one negative test case
- Should: generated bundle freshness verification
- Skip: Ohm internals (tested upstream)

## 5. Call frequency

Entry point: `npm run build:ohm` (build time only). The bundled grammar is loaded once at runtime by `lily.ts`.

Import: `src/ts/lily.ts` via `ly-grammar.ohm-bundle`.

Handler: none.

## 6. Static analysis findings

1. **CRLF line terminators.** The file uses CRLF (`\r\n`) despite `.gitattributes` specifying `*.ts text eol=lf` (grammar files are not explicitly covered but project convention is LF).

2. **Mixed tabs and spaces for indentation.** Lines 1-6 use tabs; lines 19-22 use tabs and spaces inconsistently.

3. **Redundant `#` operator:** `fraction = #(digit+ ("/" digit+)?)`. `fraction` is already a lexical rule (lowercase name), so the `#` lexify operator has no effect. Fix: remove `#` for clarity.

4. **`slur` rule name is misleading.** `slur = "~"` only matches ties (`~`). The Hugh Keyte source contains 8 ties and 0 slurs. If slurs (`(` / `)`) are ever added to the source, the grammar would need extension.

5. **`expression` rule handles unused constructs.** The `expression` rule supports directional articulations (`^-.`, `_\fermata`) but the Hugh Keyte source contains 0 expressions of any kind. The OUP edition may differ.

6. **Grammar completeness verified for Hugh Keyte only.** Probe `probes/probe_ohm_parse.py` (2026-05-18) confirmed the grammar parses the full `spem.ly` (4,336 lines) and all 40 `\relative` clauses without error. No verification exists for the OUP edition.

## 7. Refactor items

1. Standardise indentation on spaces (2 or 4) to match project conventions
2. Convert CRLF line terminators to LF
3. Remove redundant `#` operator from `fraction` rule (line 48)
4. Rename `slur` rule to `tie` for accuracy, or extend it to handle slurs (`(` / `)`)
5. Add dedicated grammar tests covering each top-level rule with positive and negative cases
6. Document which `expression` constructs are expected in source versus supported by grammar

## 8. Investigation items

1. **Does the grammar support all constructs in the OUP edition source?**
   The grammar was validated against Hugh Keyte `spem.ly` only. The OUP edition may contain different accidentals, articulations, or other constructs not covered by the current grammar.
   **Resolved 2026-05-29:** False positive. A probe confirmed the OUP `spem.ly` fails to parse at line 4 (`ficta = { \once \set suggestAccidentals = ##t }`) because `=` and `##t` are not supported. However, the app only imports Hugh Keyte `spem.ly` (`src/ts/lily.ts:8`); the OUP edition is not consumed. The grammar is intentionally narrow and correctly scoped to its actual input.

2. **`#(...)` lexification edge cases.**
   Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) questions whether the `#` operator on `fraction` has edge cases. While the operator is redundant in this context, verify that removing it does not change parse behavior for any valid input.
   **Resolved 2026-05-28:** Refactor — `#` is redundant. Probe tests confirmed no parse behavior change across all valid inputs. Removed in branch `andrew/65-ohm-fraction-lexification`.

## 9. Already tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) — Protect against grammar/switch divergence in Duration parsing (Todo)
- [#287](https://github.com/wainwmr/spem-player/issues/287) — (closed — completed) tooling: tidy git-tracking of Ohm grammar build artifacts (Todo)
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (closed — completed) `#(...)` lexification edge cases (Spem, Todo)
