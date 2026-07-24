- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-10 (Updated header backfilled from Generated; Item #1396)
- **Commit:** `9b6bc37`
- **Scope:** `packages/pwa/src/ohmjs/ly-grammar.ohm`, `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js`, `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.d.ts`

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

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

1. **Document the denominator hack.** The `fraction` action explicitly ignores the denominator with a `HACK` comment. If `spem.ly` ever contains a dotted duration with a true fractional multiplier (e.g., `*3/2`), the parser will silently truncate it to the numerator. Consider adding a warning or assertion if a denominator is present.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (a warning/assertion would remove a specific silent-truncation hazard), but `spem.ly` does not currently use fractional multipliers, so the fix is low value and rides along with any future grammar work.

2. **Add grammar regression test.** A simple test that runs `lyGrammar.match(spem)` and asserts success would catch accidental grammar breakages early. This could be added to `packages/pwa/src/test/lily.test.ts` or similar.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (pins the grammar against accidental breakage), but a one-line smoke test is trivial and rides along with any future grammar or test work.

3. **Add a comment explaining the `#(...)` lexification operator in `fraction`** (was Investigation 1).

   **Location:** `packages/pwa/src/ohmjs/ly-grammar.ohm` line 48.

   The `#(digit+ ("/" digit+)?)` rule uses Ohm's lexification operator. While it works for the current `spem.ly`, it is a less common Ohm feature. A comment in the `.ohm` file would help future contributors who extend the grammar.

   **Tracked:** Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) (closed-completed) covered the lexification edge cases; the explanatory comment remains a small documentation gap.

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (a comment removes ambiguity for future editors), but a one-line comment is trivial and rides along with item 1.

4. **Decide whether tracked generated bundles are the right long-term choice** (was Investigation 2).

   **Location:** `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.{js,d.ts}`.

   The 2026-06-16 drift check confirmed the bundles are tracked at `packages/pwa/src/ohmjs/` and the repo-root `.gitignore` line `src/ohmjs/ly-grammar.ohm-bundle.*` is a dead path that ignores nothing. Freshness is guaranteed by `prebuild` and `check`. The only open question is whether build-generated artifacts should be tracked or ignored.

   **Tracked:** Ticket [#637](https://github.com/wainwmr/spem-player/issues/637).

   **BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q6/Q7-qualifying in principle, but the reproducibility concern is resolved (CI regenerates the bundles) and the design decision is already tracked by Ticket #637.

## Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#89](https://github.com/wainwmr/spem-player/issues/89) — (closed — completed) "Visual effect for false relations" (In Progress). This uses `\ficta` markup, which the grammar parses correctly as a generic command.
- Commit `b82f9a5` (2025-09-21) fixed parsing of `\ficta` and `\barcheck` — this was a prior grammar bug that has been resolved.
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (closed — completed) #(…) lexification edge cases.
