- **Generated:** 2026-05-10 09:18 local time
- **Commit:** `9b6bc37`
- **Scope:** `packages/pwa/src/ohmjs/ly-grammar.ohm`, `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js`, `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.d.ts`

## Summary

- Defects: 0
- Tech Debt: 2
- Investigations: 2
- False Positives: 0
- Dispositions: open 4, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-05-10

## Group-level summary

The application uses an Ohm.js grammar to parse a subset of LilyPond syntax from `Hugh Keyte/spem.ly`. The grammar source (`ly-grammar.ohm`) is compiled into a JavaScript bundle (`ly-grammar.ohm-bundle.js`) with accompanying TypeScript declarations (`ly-grammar.ohm-bundle.d.ts`). All three files are tightly coupled: the bundle is generated from the grammar, and the declarations describe the bundle's semantic action interface.

The bundle and declarations are generated from `ly-grammar.ohm` by `npm run build:ohm` (the `prebuild` and `check` package.json scripts both invoke it, so CI and local builds always see a freshly regenerated bundle). They are currently **tracked** in git at `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.{js,d.ts}` (verified by `git ls-files`); the `.gitignore` line `src/ohmjs/ly-grammar.ohm-bundle.*` is a dead repo-root path that does not match the post-restructure location and ignores nothing. Whether a build-generated bundle should be tracked or ignored is an open design call (Ticket [#637](https://github.com/wainwmr/spem-player/issues/637); see the Drift-found note below).

## File inventory

- `packages/pwa/src/ohmjs/ly-grammar.ohm` (1 475 bytes, UTF-8, last modified 2026-04-29 16:59) — Grammar source. Defines a subset of LilyPond syntax: versions, includes, relative clauses, notes, rests, barlines, bar checks, commands, comments, durations, accidentals, octaves, and slurs.
- `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js` — Generated JavaScript bundle. Produced by `npm run build:ohm` (wraps `npx ohm generateBundles --withTypes packages/pwa/src/ohmjs/ly-grammar.ohm`). Currently tracked in git (see Tracking, below).
- `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.d.ts` — Generated TypeScript declarations. Currently tracked in git (see Tracking, below).

## Grammar syntax and validity

The grammar uses valid Ohm.js syntax. Key constructs:

- `File = (Clause)*` — top-level file is a sequence of clauses.
- `Clause = RelativeClause | Version | Include` — clauses can be variable definitions, version declarations, or include statements.
- `RelativeClause = (variable "=")? ("\relative" note?)? "{" Music "}"` — music blocks with optional variable assignment and optional `\relative` prefix.
- `Music = ( Component | Command ) *` — music content is a sequence of notes, rests, barlines, or commands.
- `space += comment` — comments (`%...`) are treated as whitespace.

The grammar uses the `#(...)` lexification operator in `fraction = #(digit+ ("/" digit+)?)` to prevent whitespace between the numerator, slash, and denominator. This is correct Ohm syntax.

## Bundle integrity

**Freshness:** Guaranteed by the `prebuild` and `check` scripts, both of which run `npm run build:ohm` before any consumer (build, tsc, knip, tests). A stale bundle cannot reach CI.

**Tracking:** The bundle and `.d.ts` are currently **tracked** in git at `packages/pwa/src/ohmjs/` (verified by `git ls-files`), although PR [#313](https://github.com/wainwmr/spem-player/pull/313) had untracked them; they have been re-added since. The `.gitignore` line `src/ohmjs/ly-grammar.ohm-bundle.*` is a dead repo-root path that no longer matches the post-restructure location, so it ignores nothing. No `--skip-worktree` flag is involved. Whether a build-generated bundle should be tracked or ignored is an open design call (Ticket [#637](https://github.com/wainwmr/spem-player/issues/637)).

**Parseability:** The bundle is imported and used successfully by `packages/pwa/src/ts/lily.ts` in production. No runtime parse errors have been reported for the current `spem.ly` content.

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

The semantic actions in `packages/pwa/src/ts/lily.ts` align with the grammar rules:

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

## Defects

None identified.

## Tech Debt

1. **Document the denominator hack.** The `fraction` action explicitly ignores the denominator with a `HACK` comment. If `spem.ly` ever contains a dotted duration with a true fractional multiplier (e.g., `*3/2`), the parser will silently truncate it to the numerator. Consider adding a warning or assertion if a denominator is present. `open`

2. **Add grammar regression test.** A simple test that runs `lyGrammar.match(spem)` and asserts success would catch accidental grammar breakages early. This could be added to `packages/pwa/src/test/lily.test.ts` or similar. `open`

## Investigations

1. **`#(...)` lexification edge cases.** `open`
**Investigation document:** `scripts/investigations/ohm-lexification-edge-cases.md` (status: unprocessed) The `#(digit+ ("/" digit+)?)` rule in `fraction` uses Ohm's lexification operator. While it works for the current `spem.ly`, it is a less common Ohm feature. If the grammar is ever extended, contributors may not understand why `#` is needed. A comment in the `.ohm` file would help.

2. **Bundle generation reproducibility.** `open`
**Investigation document:** `scripts/investigations/ohm-bundle-generation-reproducibility.md` (status: resolved) The bundle was generated on 2026-05-02, but the exact command (`npm run build:ohm` vs manual `ohm generateBundles`) is not recorded. If Mark updates the grammar upstream and the bundle format changes, rebasing may conflict. The `--skip-worktree` configuration handles working-tree changes, but it does not prevent merge conflicts in the bundle files themselves.

**Drift found 2026-06-16:** The claim above is false against current `main`. `git ls-files | grep ohm-bundle` shows the bundles are tracked at `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.{js,d.ts}`, and `.gitignore:14` (`src/ohmjs/ly-grammar.ohm-bundle.*`) is a dead path that ignores nothing. Whether the bundles should be tracked or ignored is an unresolved design call; tracked as Ticket [#637](https://github.com/wainwmr/spem-player/issues/637). The bundles are build-regenerated by `pnpm build:ohm` (chained into `prebuild` and `check`).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#89](https://github.com/wainwmr/spem-player/issues/89) — (closed — completed) "Visual effect for false relations" (In Progress). This uses `\ficta` markup, which the grammar parses correctly as a generic command.
- Commit `b82f9a5` (2025-09-21) fixed parsing of `\ficta` and `\barcheck` — this was a prior grammar bug that has been resolved.
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (closed — completed) #(…) lexification edge cases.
