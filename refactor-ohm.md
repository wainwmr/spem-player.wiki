- **Generated:** 2026-05-10 09:18 local time
- **Commit:** `9b6bc37`
- **Scope:** `src/ohmjs/ly-grammar.ohm`, `src/ohmjs/ly-grammar.ohm-bundle.js`, `src/ohmjs/ly-grammar.ohm-bundle.d.ts`

## Summary

- Refactor items: 2
- Investigation items: 2
- Bugs filed: 0
- Audited: 2026-05-20

## Group-level summary

The application uses an Ohm.js grammar to parse a subset of LilyPond syntax from `Hugh Keyte/spem.ly`. The grammar source (`ly-grammar.ohm`) is compiled into a JavaScript bundle (`ly-grammar.ohm-bundle.js`) with accompanying TypeScript declarations (`ly-grammar.ohm-bundle.d.ts`). All three files are tightly coupled: the bundle is generated from the grammar, and the declarations describe the bundle's semantic action interface.

The bundle and declarations were regenerated on 2026-05-02, after the last grammar edit on 2026-04-29, so they are fresh. Both generated files have `--skip-worktree` set locally, preventing accidental commits of local rebuilds.

## File inventory

- `src/ohmjs/ly-grammar.ohm` (1 475 bytes, UTF-8, last modified 2026-04-29 16:59) — Grammar source. Defines a subset of LilyPond syntax: versions, includes, relative clauses, notes, rests, barlines, bar checks, commands, comments, durations, accidentals, octaves, and slurs.
- `src/ohmjs/ly-grammar.ohm-bundle.js` (11 939 bytes, UTF-8, last modified 2026-05-02 11:21) — Generated JavaScript bundle. Produced by `ohm generateBundles` or `npm run build:ohm`. Has `--skip-worktree` set.
- `src/ohmjs/ly-grammar.ohm-bundle.d.ts` (4 042 bytes, UTF-8, last modified 2026-05-02 11:21) — Generated TypeScript declarations. Has `--skip-worktree` set.

## Grammar syntax and validity

The grammar uses valid Ohm.js syntax. Key constructs:

- `File = (Clause)*` — top-level file is a sequence of clauses.
- `Clause = RelativeClause | Version | Include` — clauses can be variable definitions, version declarations, or include statements.
- `RelativeClause = (variable "=")? ("\relative" note?)? "{" Music "}"` — music blocks with optional variable assignment and optional `\relative` prefix.
- `Music = ( Component | Command ) *` — music content is a sequence of notes, rests, barlines, or commands.
- `space += comment` — comments (`%...`) are treated as whitespace.

The grammar uses the `#(...)` lexification operator in `fraction = #(digit+ ("/" digit+)?)` to prevent whitespace between the numerator, slash, and denominator. This is correct Ohm syntax.

## Bundle integrity

**Freshness:** The bundle and `.d.ts` files (2026-05-02) are newer than the grammar source (2026-04-29), confirming they were regenerated after the last grammar change.

**Skip-worktree:** Both generated files have the `S` flag in `git ls-files -v`, meaning local modifications are ignored by git. This is the intended configuration documented in `AGENTS-LOCAL.md`.

**Parseability:** The bundle is imported and used successfully by `src/ts/lily.ts` in production. No runtime parse errors have been reported for the current `spem.ly` content.

## Grammar coverage

The grammar supports every LilyPond construct used in `Hugh Keyte/spem.ly`:

- **Notes and rests:** `note`, `rest`, `repeatedNote`, `barline`
- **Durations:** `\longa`, `\breve`, `1`, `2`, `4`, `8`, `16`, `32`, `64` with dots and multipliers (e.g., `\breve*14`)
- **Accidentals:** `is` (sharp), `es` (flat)
- **Octaves:** `'` (up), `,` (down)
- **Expressions:** `^\leadMark`, `\ficta`, and other `\word+` commands attached to notes
- **Commands:** Generic `\word+` commands are parsed as `command` and ignored by semantic actions
- **Bar checks:** `\barNumberCheck #NN`
- **Includes:** `\include "path"` — supports relative paths like `"../spem.ly"` because the string matcher uses `~"\"" any`
- **Comments:** `% ...` treated as whitespace
- **Variables:** `letter+` matches alphanumeric identifiers including uppercase (e.g., `notesIASoprano`)

### Not covered (and not needed for `spem.ly`)

- Chord syntax (`<c e g>`)
- Nested `\relative` blocks
- `\repeat`, `\alternative`, `\markup`
- `\override`, `\set`, `\with` (these appear in part files but not in `spem.ly`)

## Semantic action alignment

The semantic actions in `src/ts/lily.ts` align with the grammar rules:

- `Version` - `Version(_, _2, _v, _3) {}` - Ignored (OK)
- `Include` - `Include(_, _2, _filename, _3) {}` - Ignored (OK)
- `RelativeClause` - `RelativeClause(variable, _, _2, _3, _4, music, _6) { ... }` - Active
- `Component` - `Component(comp) { return comp.parse(); }` - Active
- `command` - `command(_, _2) { /* ignored */ }` - Ignored (OK)
- `BarCheck` - `BarCheck(_, _2, _3) { /* ignored */ }` - Ignored (OK)
- `barline` - `barline(_) { return new BarLine(); }` - Active
- `note` - `note(notename, accidental, octave, _, duration, _2, slur) { ... }` - Active
- `repeatedNote` - `repeatedNote(duration, slur) { ... }` - Active
- `rest` - `rest(restname, duration) { ... }` - Active
- `duration` - `duration(duration, dotted) { ... }` - Active
- `durationScaled` - `durationScaled(duration, _, multiplier) { ... }` - Active
- `fraction` - `fraction(a, _, _2) { return parseInt(a.sourceString); }` - Active (denominator ignored)
- `variable` - `variable(v) { return v.sourceString; }` - Active
- `_iter` - `_iter(...children) { return children.map((c) => c.parse()); }` - Active

No orphaned semantic actions were found. All actions correspond to existing grammar rules.

## Refactor items

1. **Document the denominator hack.** The `fraction` action explicitly ignores the denominator with a `HACK` comment. If `spem.ly` ever contains a dotted duration with a true fractional multiplier (e.g., `*3/2`), the parser will silently truncate it to the numerator. Consider adding a warning or assertion if a denominator is present.

2. **Add grammar regression test.** A simple test that runs `lyGrammar.match(spem)` and asserts success would catch accidental grammar breakages early. This could be added to `src/test/lily.test.ts` or similar.

## Investigation items

1. **`#(...)` lexification edge cases.**
**Investigation document:** `scripts/investigations/ohm-lexification-edge-cases.md` (status: unprocessed) The `#(digit+ ("/" digit+)?)` rule in `fraction` uses Ohm's lexification operator. While it works for the current `spem.ly`, it is a less common Ohm feature. If the grammar is ever extended, contributors may not understand why `#` is needed. A comment in the `.ohm` file would help.

2. **Bundle generation reproducibility.**
**Investigation document:** `scripts/investigations/ohm-bundle-generation-reproducibility.md` (status: unprocessed) The bundle was generated on 2026-05-02, but the exact command (`npm run build:ohm` vs manual `ohm generateBundles`) is not recorded. If Mark updates the grammar upstream and the bundle format changes, rebasing may conflict. The `--skip-worktree` configuration handles working-tree changes, but it does not prevent merge conflicts in the bundle files themselves.

## Already tracked

- [#89](https://github.com/wainwmr/spem-player/issues/89) — (closed — completed) "Visual effect for false relations" (In Progress). This uses `\ficta` markup, which the grammar parses correctly as a generic command.
- Commit `b82f9a5` (2025-09-21) fixed parsing of `\ficta` and `\barcheck` — this was a prior grammar bug that has been resolved.
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (Todo) #(…) lexification edge cases.
