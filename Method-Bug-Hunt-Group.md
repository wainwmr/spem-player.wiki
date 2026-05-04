# Bug Hunting Group Plan for Spem Player

- **Last updated:** 2026-05-04
- **Commit:** <to be filled at runtime>
- **Scope:** All repository JSON files (configuration, data dumps, runtime config)

## Goal

Systematically audit a group of related files for static errors, configuration drift, dead data, schema inconsistencies, and cross-file contradictions. Unlike the per-source-file plan, this plan treats the group as a single corpus and produces one refactor report.

The group model applies to any homogeneous file set: JSON configs, build scripts, SCSS partials, or LilyPond sources. This pilot targets JSON.

**Output is a refactor report, not tickets.** JSON files contain data and configuration; they do not execute logic in the user-facing application (with rare exceptions like `spem.json`). User-facing bugs originating from JSON values are possible but must be proven via a runtime reproduction path before ticketing. Until proven, findings stay in the refactor report.

## Classification Principles

Every finding is sorted into one of four buckets:

1. **User-facing bug.** A JSON value is consumed at runtime and produces incorrect app behaviour. Requires proof: trace the value from JSON file through to a UI or audio failure. If proven, ticket with full specify template.
2. **Tooling bug.** A JSON value breaks the developer workflow: build fails, type check fails, linter crashes, CI halts. These are developer-facing, not user-facing. If the breakage is current (not hypothetical), ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Data quality issue with no current user or tooling impact: dead config, unused fields, encoding non-compliance, schema drift between files, outdated values. Excluded: mechanical formatting Mark handles via prettier/eslint.
4. **Investigation item.** Anomaly that needs more research before classification. Example: a JSON file is served but its consumption path is unverified.

## Scope and Target Files

### In scope

- `public/spem.json` — runtime config (choir count, parts, tempo, paths)
- `.postcssrc.json` — PostCSS configuration
- `tsconfig.json` — TypeScript compiler configuration
- `package.json` — dependency and script manifest
- `package-lock.json` — lockfile (read-only audit)
- `scripts/board_baseline.json` — GitHub Project board field baseline
- `scripts/marker_registry.json` — HACK/TODO/BUG/ARGH marker index
- `temp/assigned.json` — board dump (assigned items)
- `temp/board.json` — board dump (all items)
- `probes/board-items.json` — board item snapshot
- `probes/fields.json` — board field definitions

### Out of scope

- `node_modules/**/*.json` — third-party, immutable
- Any `.json` in `.git/` — internal git state

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding (detect UTF-8 vs UTF-16 vs other).
- Schema comparison: do files with similar purposes share the same structure?

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Schema drift:** where two files that should share a structure do not.
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.

### Step 2: Static analysis with checklist

Read each file end to end. Apply categories adapted for JSON:

- **Syntax validity:** Parse every file with a strict JSON parser. Report any parse failure immediately.
- **Encoding compliance:** All JSON files should be UTF-8 without BOM. UTF-16, UTF-32, or BOM presence is a static error.
- **Schema validity:** Do the values match the expected shape? (e.g., `spem.json` must have numeric `choirs`, array `parts`, etc.)
- **Cross-file consistency:** Does `package.json` agree with `tsconfig.json`? Does `board_baseline.json` match `fields.json`? Does `spem.json` agree with `src/ts/config.ts`?
- **Dead data:** Fields present in JSON but not consumed by any code path. Fields present in code but missing from JSON.
- **Path validity:** URLs and file paths in JSON values: do the targets exist? Do spaces or special characters require escaping that is not provided?
- **Version drift:** Dependency versions in `package.json` vs installed versions in `node_modules` vs lockfile.
- **Placeholder values:** Empty strings, `""`, `0`, `-1`, `null` where a real value is expected.

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the data says now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each JSON file that claims to be "runtime config" or "consumed by the app", trace the consumption path:

1. Search the TypeScript source for `import`, `fetch`, or dynamic references to the filename.
2. If no direct reference exists, check `index.html` for `<script>` tags or data attributes.
3. If still no reference, check Vite config for special handling (e.g., `public/` directory auto-serving).
4. If the file is served but never fetched, it is **dead data**.

Document the consumption path for each file. Unverified consumption paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven runtime consumption + incorrect value + reproducible failure. Ticket it.
- **Tooling bug:** Current breakage of build, test, or CI. Ticket it.
- **Refactor:** Data quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-json.md`:

1. **Group-level summary.** What files, what they do, how they relate to each other and to the application.

2. **File inventory.** Table-like list (use description blocks, not pipe tables per markdownlint rules):
   - File path
   - Purpose
   - Encoding
   - Consumption path (imported, fetched, served-but-unused, script-only)
   - Last modified

3. **Static errors.** Syntax, encoding, schema violations.

4. **Cross-file inconsistencies.** Where JSON files contradict each other or the TypeScript source.

5. **Data quality.** Missing fields, empty values, placeholder data, inconsistent enumeration values.

6. **Refactor items.** Brief description plus recommended fix.

7. **Investigation items.** Suspicious but unconfirmed. Note what would be needed to confirm or rule them out.

8. **Already tracked.** Bugs or tickets already covering these files, with ticket numbers.

If a section has no content, write "None identified." Do not omit sections.

#### Header block immediately after the title

```markdown

- **Generated:** YYYY-MM-DD
- **Commit:** <short git rev-parse HEAD>
- **Scope:** <list of files covered>

```text

After writing the report, validate it:

```console
python scripts/validate_refactor_report.py wiki/refactor-json.md
```text

Note: the validator expects the nine-section template. If sections are renamed or omitted for the group model, validation may fail. In that case, skip the validator or adapt it; do not contort the report to satisfy a per-file validator.

Then commit and push:

```console
cd wiki
git add refactor-json.md
git commit -m "Add group refactor report for JSON files"
git push origin master
```text

If push fails, stop and ask the user.

## Session Files and Working Notes

Any file created during a group audit session (working notes, findings summaries, schema dumps, scratch scripts) is ephemeral. After the session ends, every finding must be in one of three canonical places:

1. **Board ticket** — confirmed user-facing or tooling bugs.
2. **Wiki refactor report** — refactors, cross-file inconsistencies, and investigation items.
3. **Deleted** — false positives, probe scripts, and working data.

Session files must not persist as parallel records. If a finding in a session file is not captured in a ticket or the refactor report, merge it there before deleting the session file.

## Constraints

- Do not modify any JSON file content during the audit.
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.
- Mechanical issues (formatting, sorting) are out of scope; Mark handles via prettier.
- Group reports are a new format. If the validator rejects them, note the limitation in the report header and move on.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Homogeneous group of files
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-<group>.md`
- Test coverage - Mandatory section - Omitted (JSON has no tests)
- Call frequency - Mandatory section - Omitted (JSON is data, not code)
- Markers - HACK/TODO/BUG/ARGH scan - Omitted (JSON has no comments)
- Attack vectors - Edge-forcing probe tests - Omitted (no executable logic)
- Consumption path - Implicit (source files are imported) - Explicit verification required
- Cross-file analysis - Optional - Central to the methodology
