# Bug Hunting Group Plan for Spem Player — Ohm Grammar and Bundle

- **Last updated:** 2026-05-04
- **Commit:** `9b6bc37`
- **Scope:** All Ohm grammar files and their generated bundles

## Goal

Systematically audit the Ohm grammar corpus for syntax validity, bundle desync, type declaration drift, and grammar coverage of the actual LilyPond source. Treat the three tightly coupled files as a single unit and produce one refactor report.

**Output is a refactor report, not tickets.** Grammar files are declarative; they do not execute application logic. User-facing bugs (e.g., parse failure causing missing notes in the canvas) are possible but must be proven via runtime reproduction before ticketing. Until proven, findings stay in the refactor report.

## Classification Principles

1. **User-facing bug.** A grammar mismatch causes `lily.ts` to fail parsing a valid LilyPond construct, resulting in missing or incorrect notes in `music-canvas`. Requires proof: run the app with the affected `.ly` file and observe the canvas defect. If proven, ticket with full specify template.
2. **Tooling bug.** The grammar or bundle breaks the build (`npm run build:ohm` fails, or the bundle is unparseable by `ohm-js`). If the breakage is current, ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Grammar quality issue with no current user or tooling impact: redundant rules, unclear rule names, missing comments, inconsistent naming conventions.
4. **Investigation item.** Anomaly that needs more research before classification. Example: a LilyPond construct used in `spem.ly` is not covered by any grammar rule, but the parser still succeeds (suggesting silent fallback or partial parse).

## Scope and Target Files

### In scope

- `src/ohmjs/ly-grammar.ohm` — source grammar
- `src/ohmjs/ly-grammar.ohm-bundle.js` — generated JavaScript bundle
- `src/ohmjs/ly-grammar.ohm-bundle.d.ts` — generated TypeScript declarations

### Out of scope

- `node_modules/ohm-js/` — third-party library.
- Any other `.ohm` files in `node_modules/`.

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding.
- Build toolchain version: `ohm-js` version in `package.json`.
- `--skip-worktree` status: are local changes to the bundle files being ignored?

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Generated freshness:** compare mtime of `.ohm` vs `.ohm-bundle.js` vs `.ohm-bundle.d.ts`.
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.

### Step 2: Static analysis with checklist

Read each file end to end. Apply categories adapted for Ohm grammar:

- **Grammar syntax validity:** Does the `.ohm` file parse as a valid Ohm grammar? Does it compile with `ohm-js` without errors?
- **Bundle parseability:** Does the `.ohm-bundle.js` file load without syntax errors in Node.js? Can `ohm-js` instantiate a grammar from it?
- **Declaration consistency:** Does `.ohm-bundle.d.ts` accurately describe the exports of `.ohm-bundle.js`? Are type names consistent with the actual runtime objects?
- **Grammar coverage:** Identify every LilyPond construct used in `src/lilypond/Hugh Keyte/spem.ly` and its includes. For each, verify that a corresponding grammar rule exists. Report any gaps.
- **Rule redundancy:** Are there duplicate or overlapping rules that could be simplified?
- **Start rule correctness:** Does the grammar's start rule match the entry point used by `lily.ts`?
- **Semantic action drift:** If semantic actions are defined in `lily.ts`, verify they match the grammar's rule names and arities. A renamed rule in the grammar without a corresponding update in the actions is a silent failure.

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the grammar or bundle says now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each grammar file, trace how it reaches the application:

1. **Build path:** Does `npm run build:ohm` regenerate the bundle from the `.ohm` file? Is this step part of `npm run build`?
2. **Import path:** How does `lily.ts` import the bundle? Is it a static `import` or a dynamic `require`? Does the import path match the actual file location?
3. **Runtime path:** Is the grammar instantiated at app startup or lazily? If lazily, what triggers the first parse?
4. **Orphan detection:** If the `.ohm` source is edited but the bundle is not regenerated, the application runs with a stale grammar. This is a desync, not an orphan, but it has the same effect: the source is ignored.

Document the consumption path for each file. Unverified paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven runtime parse failure affecting the canvas or score. Ticket it.
- **Tooling bug:** Current breakage of build or bundle generation. Ticket it.
- **Refactor:** Grammar quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-ohm.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to the parser and the application.
2. **File inventory.** Description blocks for each file:
   - File path
   - Purpose
   - Encoding
   - Consumption path (imported by lily.ts, built by npm script, ignored via skip-worktree)
   - Last modified
   - Generated status (fresh or stale)
3. **Grammar syntax and validity.** Parse errors, compilation failures.
4. **Bundle integrity.** Desync between `.ohm`, `.js`, and `.d.ts`.
5. **Grammar coverage.** LilyPond constructs not covered by the grammar.
6. **Semantic action alignment.** Mismatches between grammar rules and `lily.ts` actions.
7. **Refactor items.** Brief description plus recommended fix.
8. **Investigation items.** Suspicious but unconfirmed. Note what would be needed to confirm or rule them out.
9. **Already tracked.** Bugs or tickets already covering these files, with ticket numbers.

If a section has no content, write "None identified." Do not omit sections.

#### Header block at the top of the file

```markdown
- **Generated:** YYYY-MM-DD HH:MM local time
- **Updated:** YYYY-MM-DD HH:MM local time
- **Commit:** <short git rev-parse HEAD>
- **Scope:** <list of files covered>
```

Get the current local time from the system: `[System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm:ss")`. Do not use cached or assumed times.

After writing the report, validate it with the refactor report validator if appropriate. Group reports may fail a per-file validator; note the limitation in the header and move on.

Then commit and push:

```console
cd wiki
git add refactor-ohm.md
git commit -m "Add group refactor report for Ohm grammar and bundle"
git push origin master
```

If push fails, stop and ask the user.

### Tidy

1. Delete all session files (working notes, comparison scripts) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.

## Constraints

- Do not modify any grammar or bundle file content during the audit.
- Do not regenerate the bundle unless explicitly instructed.
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Tightly coupled group of grammar files
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-ohm.md`
- Test coverage - Mandatory section - Omitted (grammar has no dedicated tests)
- Call frequency - Mandatory section - Omitted
- Markers - HACK/TODO/BUG/ARGH scan - Retained (Ohm grammar supports comments)
- Attack vectors - Edge-forcing probe tests - Omitted (declarative grammar)
- Consumption path - Implicit - Explicit verification required
- Cross-file analysis - Optional - Central (source vs bundle vs declarations)
