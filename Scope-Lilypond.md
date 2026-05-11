# Bug Hunting Group Plan for Spem Player — LilyPond Source Files

- **Last updated:** 2026-05-04
- **Commit:** `9b6bc37`
- **Scope:** All `.ly` files in `src/lilypond/` (Hugh Keyte and OUP editions)

## Goal

Systematically audit the LilyPond source corpus for syntax errors, cross-variant drift (early vs modern), cross-edition divergence (Hugh Keyte vs OUP), Ohm grammar compatibility, and generated-artifact desync. Treat the 41 files as a single corpus and produce one refactor report.

**Output is a refactor report, not tickets.** LilyPond files are notation source, not executable application logic. User-facing bugs (e.g., wrong notes, missing bars) are possible but must be proven via playback or score rendering before ticketing. Until proven, findings stay in the refactor report.

## Classification Principles

1. **User-facing bug.** A notation error is rendered in the SVG score or affects the audio sync (e.g., wrong bar count, missing repeat). Requires proof: play the affected part and observe the defect. If proven, ticket with full specify template.
2. **Tooling bug.** A `.ly` file breaks the build pipeline (`lilypond --svg` fails, Ohm parser crashes, or `buildScore.sh` exits non-zero). If the breakage is current, ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Notation quality issue with no current user or tooling impact: inconsistent clefs, mixed bar numbering, dead includes, formatting drift between early and modern variants.
4. **Investigation item.** Anomaly that needs more research before classification. Example: the OUP edition is present but never loaded by the application.

## Scope and Target Files

### In scope

- `src/lilypond/Hugh Keyte/spem.ly` — main include file
- `src/lilypond/Hugh Keyte/basic.ly` — shared definitions
- `src/lilypond/Hugh Keyte/spem words.ly` — lyrics
- `src/lilypond/Hugh Keyte/early/*.ly` — 8 choir parts + `layout.ly`
- `src/lilypond/Hugh Keyte/modern/*.ly` — 8 choir parts + `layout.ly`
- `src/lilypond/OUP/spem.ly`
- `src/lilypond/OUP/spem words.ly`
- `src/lilypond/OUP/early/*.ly` — 8 choir parts + `layout.ly`
- `src/lilypond/OUP/modern/*.ly` — 8 choir parts + `layout.ly`

### Out of scope

- Generated SVGs in `src/scores/` (covered by the SVG scores group plan).
- `node_modules/` or any third-party LilyPond libraries.

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding (detect UTF-8 vs other).
- Structural inventory: which files are includes, which are standalone parts, which are layout files.

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Variant symmetry:** identify early/modern pairs that should be structurally identical.
- **Edition divergence:** note where Hugh Keyte and OUP files differ in structure.
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.

### Step 2: Static analysis with checklist

Read each file end to end. Apply categories adapted for LilyPond:

- **Syntax validity:** Can `lilypond --svg` parse the file without errors? Do include paths resolve?
- **Encoding compliance:** All `.ly` files should be UTF-8 without BOM.
- **Variant consistency:** For each choir part, compare `early/` and `modern/` versions. They should differ only in notation style (mensural vs modern noteheads, clefs, barlines), not in pitch, rhythm, or bar count. Report any structural divergence.
- **Edition consistency:** Compare Hugh Keyte and OUP editions for the same choir and variant. They represent the same musical content; large divergences are suspicious.
- **Ohm grammar compatibility:** The application parser (`src/ts/lily.ts`) uses a strict Ohm subset. Identify any LilyPond constructs in the source that the grammar may not support (e.g., complex macros, custom commands, nested includes).
- **Bar count integrity:** The application expects 140 bars (0-139). Does each part contain the correct number of bars? Are barlines placed consistently?
- **Dead includes:** Include files referenced but not present, or present but never included.
- **Placeholder data:** Empty variables, TODO comments, or incomplete parts.

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the source says now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each LilyPond file, trace how it reaches the application:

1. **Build path:** Does `build/buildAllScores.sh` reference the file? Is it in the loop over `src/lilypond/Hugh Keyte/`?
2. **Parser path:** Does `src/ts/lily.ts` import or parse the file? Does the Ohm grammar consume it directly, or does it consume a transformed representation?
3. **Runtime path:** Is the file served in `public/` or referenced in `index.html`?
4. **Orphan detection:** If a file is present but never built, never parsed, and never served, it is dead data. The OUP edition is the primary suspect here.

Document the consumption path for each file. Unverified paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven runtime effect on score rendering or audio sync. Ticket it.
- **Tooling bug:** Current breakage of build or parser. Ticket it.
- **Refactor:** Notation quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-lilypond.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to each other and to the application.
2. **File inventory.** Description blocks for each file:
   - File path
   - Purpose
   - Encoding
   - Consumption path (built, parsed, served, orphaned)
   - Last modified
   - Variant pair (early/modern) and edition (Hugh Keyte/OUP)
3. **Static errors.** Syntax, encoding, include resolution failures.
4. **Cross-file inconsistencies.** Early vs modern divergence, Hugh Keyte vs OUP divergence.
5. **Ohm grammar compatibility.** Constructs that may break the parser.
6. **Bar count and structural integrity.** Missing bars, incorrect bar numbering.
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
git add refactor-lilypond.md
git commit -m "Add group refactor report for LilyPond source files"
git push origin master
```

If push fails, stop and ask the user.

### Tidy

1. Delete all session files (working notes, comparison scripts) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.

## Constraints

- Do not modify any `.ly` file content during the audit.
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.
- Mechanical formatting issues (indentation, line length) are out of scope unless they affect parser compatibility.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Homogeneous group of `.ly` files
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-lilypond.md`
- Test coverage - Mandatory section - Omitted (notation source has no tests)
- Call frequency - Mandatory section - Omitted
- Markers - HACK/TODO/BUG/ARGH scan - Retained (LilyPond supports comments)
- Attack vectors - Edge-forcing probe tests - Omitted (no executable logic)
- Consumption path - Implicit - Explicit verification required
- Cross-file analysis - Optional - Central (early/modern, HK/OUP)
