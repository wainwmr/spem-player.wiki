# Refactor Report — src/ohmjs/ly-grammar.ohm

- **Generated:** 2026-05-18 17:20 UTC
- **Updated:** 2026-05-18 17:20 UTC
- **Commit:** c0b846e
- **Scope:** src/ohmjs/ly-grammar.ohm
- **Target file hash:** 64dee76d9d005931734bd8475d0526f5c2060323e9e5651971f2a5a7360f168f

## 1. File-level summary

Ohm.js grammar definition for the LilyPond subset used by Spem. Defines lexical and syntactic rules for notes, rests, bar checks, commands, expressions, and file structure. Consumed at build time by `npm run build:ohm` to generate `ly-grammar.ohm-bundle.{js,d.ts}`, then imported by `src/ts/lily.ts` at runtime.

## 2. Code character

Declarative grammar notation. 58 lines. Mix of syntactic (capitalised) and lexical (lowercase) rules. Inconsistent indentation — tabs and spaces mixed. Minimal comments. The grammar is intentionally narrow: it supports only the constructs actually used in `spem.ly` and its included files.

## 3. Markers and attack vectors

No audit markers (AUDIT, BUG, HACK, TODO, FIXME, XXX) found.

Attack vectors:

- Grammar/semantic action drift between this file and `src/ts/lily.ts`.
- `#(...)` lexification operator edge cases (Workbench #65).
- Generated bundle staleness relative to grammar source.

## 4. Test coverage

No dedicated grammar tests. The grammar is exercised indirectly via `src/test/lily.test.ts`, which tests `lily.ts` semantics rather than grammar coverage. Coverage of grammar rules themselves is unmeasured.

Must: each top-level rule should have at least one positive and one negative test case.
Should: generated bundle freshness verification.
Skip: Ohm internals (tested upstream).

## 5. Call frequency

Entry point: `npm run build:ohm` (build time only). The bundled grammar is loaded once at runtime by `lily.ts`.

Import: `src/ts/lily.ts` via `ly-grammar.ohm-bundle`.

Handler: none.

## 6. Static analysis findings

Probe `probes/probe_ohm_parse.py` confirmed the grammar parses the full `spem.ly` (4,336 lines) and all 40 `\relative` clauses without error.

No grammar ambiguities detected. No constructs in `spem.ly` fall outside the grammar's coverage.

## 7. Refactor items

1. `ly-grammar.ohm` — Mixed tabs and spaces for indentation. Lines 1-6 use tabs; lines 19-22 use tabs and spaces inconsistently. Fix: standardise on spaces (2 or 4) to match project conventions.

2. `ly-grammar.ohm:48` — Redundant `#` operator: `fraction = #(digit+ ("/" digit+)?)`. `fraction` is already a lexical rule (lowercase name), so whitespace skipping does not apply. The `#` lexify operator has no effect here. Fix: remove `#` for clarity.

3. Missing dedicated grammar tests. `lily.test.ts` tests semantic actions, not grammar rule coverage. A minimal grammar test file should verify that each top-level rule matches expected input and rejects invalid input.

4. Bundle generation timestamp check. `ly-grammar.ohm-bundle.js` was generated on 2026-05-18 while `ly-grammar.ohm` was last modified on 2026-04-29. The bundle is newer than the source, which is correct, but there is no automated check that the bundle is regenerated when the grammar changes. Ticket #287 tracks git-tracking of these artefacts.

## 8. Investigation items

None identified. Workbench #65 (`#(...)` lexification edge cases) remains open but was not confirmed or disconfirmed by this session.

## 9. Already tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) Protect against grammar/switch divergence in Duration parsing (Todo)
- [#287](https://github.com/wainwmr/spem-player/issues/287) tooling: tidy git-tracking of Ohm grammar build artifacts (Todo unspecified)
