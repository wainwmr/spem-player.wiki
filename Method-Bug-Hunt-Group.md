- **Last updated:** 2026-05-04
- **Commit:** <to be filled at runtime>
- **Scope:** All repository JSON files (configuration, data dumps, runtime config)

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed.

At the end of each **phase**, append a structured summary to `temp/HANDOVER.md` under `## Bug Hunt Session — Group`. Phases are:

1. Pre-flight + preparation
2. Static analysis + consumption-path verification
3. Bob consultation (if needed)
4. Classification
5. Refactor report writing
6. Session wrap-up (adjustment + post-mortem + tidy)

If context compaction occurs, read `temp/HANDOVER.md` to determine which phase is current.

### HANDOVER.md structure for group bug hunt sessions

```markdown
## Bug Hunt Session — Group — YYYY-MM-DD

### Target group
- <name of group, e.g., JSON configs>

### Pre-flight
- Branch: <name>
- Working tree: clean / dirty
- Safe to proceed: yes / no

### Findings summary
- User-facing bugs: <count>
- Tooling bugs: <count>
- Refactors: <count>
- Investigation items: <count>

### Bob consultation
- Topics: <list>
- Decisions: <list>

### Adjustment
- <what was learned>

### Post-mortem
- Method gaps: <list>
- Direct fixes: <list>
- Reminders: <list>

### Tidy
- Session files deleted: yes / no
- Working tree clean: yes / no
```

## Goal

Systematically audit a group of related files for static errors, configuration drift, dead data, schema inconsistencies, and cross-file contradictions. Unlike the per-source-file plan, this plan treats the group as a single corpus and produces one refactor report.

The group model applies to any homogeneous file set: JSON configs, build scripts, SCSS partials, LilyPond sources, or SVG assets. This pilot targets JSON.

**Default output is a refactor report, not tickets.** For non-executable groups (JSON, SCSS, SVG, LilyPond), files do not run application logic. User-facing bugs are possible but must be proven via a runtime reproduction path before ticketing. Until proven, findings stay in the refactor report.

**Executable groups (shell scripts, build tools, grammar definitions)** may contain logic bugs, cross-platform failures, or conditional errors. For these groups, write probe tests where the appropriate runtime can force the condition. If a bug is confirmed, ticket it directly.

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

### Step 0: Pre-flight

Before starting the audit, check the working tree:

```console
git status --short
git branch --show-current
```

- If the working tree is **dirty**, stop and ask: "Working tree has uncommitted changes on branch `<branch>`. Stash, commit, or abort?"
- If the working tree is **clean**, proceed.

Also verify the group target files exist and are accessible.

Record in `temp/HANDOVER.md` under `## Bug Hunt Session — Group`:

```markdown
### Pre-flight
- Branch: <name>
- Working tree: clean / dirty
- Target files accessible: yes / no
- Safe to proceed: yes / no
```

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding (detect UTF-8 vs UTF-16 vs other).
- Schema comparison: do files with similar purposes share the same structure?

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Schema drift:** where two files that should share a structure do not.
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.
- **Architecture docs:** after completing the pre-group report, check `wiki/Architecture.md` for architecture pages related to the group. If one exists, read it before proceeding with static analysis. Architecture pages contain cross-cutting knowledge that refactor reports do not cover.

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

#### Probe applicability by group type

For executable groups, write probe tests that force edge conditions in the appropriate runtime:

- **Shell scripts (`sh`):** Write bash probes in `probes/`. Execute with `bash probes/<name>.sh`.
- **Ohm grammar (`ohm`):** Write Node.js probes that parse test inputs with the grammar. Execute with `npx tsx probes/<name>.ts`.
- **LilyPond (`ly`):** Write LilyPond source files that exercise edge cases. Execute with `lilypond probes/<name>.ly`.
- **Build tools / scripts:** Execute the tool with malformed inputs and verify error handling.

For non-executable groups (JSON, SCSS, static SVG), probes are not applicable. Use code inspection and static analysis only.

For rendering-sensitive groups (SCSS, SVG scores, Canvas), consider Playwright or Chrome DevTools screenshots to detect visual regressions. Note this in the test plan if ticketing.

Probe principles (applicable groups only):

- One probe per attack vector.
- Force extremes: zero, negative, maximum, null, empty, rapid repetition.
- Probes live in `probes/`, never in `src/test/`.
- Delete probes after ticketing or recording findings.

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

### Step 4: Consult Bob

**When to consult:** After static analysis (Step 2) and consumption-path verification (Step 3) are complete. If findings are unambiguous (all files pass static analysis with zero cross-file inconsistencies), skip Bob and proceed to Step 5.

**When to skip:** If all files pass with zero inconsistencies and zero dead data, Bob adds no value. Proceed directly.

Bob gives recommendations on:

- Whether cross-file inconsistencies are real bugs or schema drift.
- Whether consumption-path anomalies warrant tickets.
- Whether the group report structure is adequate.

Kimi translates Bob's recommendations into concrete actions mapped to subsequent steps:

- Cross-file inconsistencies → bug ticket or refactor report entry (feeds Step 5).
- Consumption-path anomalies → ticket or investigation item (feeds Step 5).
- Report structure → sections to add or modify (feeds Step 6).

Kimi verifies that every topic Bob advised on has a corresponding concrete action. She records the mapping in `temp/HANDOVER.md` under the session's Bob consultation section.

The user must never be asked to answer Bob's questions.

#### Verification gate before classification

Before classifying findings (Step 5), verify:

- [ ] Static analysis is complete for all target files.
- [ ] Consumption-path verification is complete.
- [ ] Bob consultation is recorded (if conducted).

If any are missing, return to the missing step. Do not classify until analysis is solid.

### Step 5: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven runtime consumption + incorrect value + reproducible failure. Ticket it.
- **Tooling bug:** Current breakage of build, test, or CI. Ticket it.
- **Refactor:** Data quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 6: Write group refactor report

Create `wiki/refactor-json.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to each other and to the application.

2. **File inventory.** List using description blocks:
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

#### Header block at the top of the file

```markdown

- **Generated:** YYYY-MM-DD HH:MM local time
- **Updated:** YYYY-MM-DD HH:MM local time
- **Commit:** `git rev-parse --short HEAD` (7-12 characters; the validator rejects full 40-character hashes)
- **Scope:** <list of files covered>

```

Get the current datetime from the system before writing these fields. Do not use cached or assumed times from context. Run `[System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm:ss")` for local time.

After writing the report, validate it:

```console
python scripts/validate_refactor_report.py wiki/refactor-json.md
```

Note: the validator expects the nine-section template. If sections are renamed or omitted for the group model, validation may fail. In that case, skip the validator or adapt it; do not contort the report to satisfy a per-file validator.

Then commit and push:

```console
cd wiki
git add refactor-json.md
git commit -m "Add group refactor report for JSON files"
git push origin master
```

If push fails, stop and ask the user.

After writing and pushing the group refactor report, review whether the session revealed cross-cutting architectural knowledge. If so, run `method-update-architecture-doc.md` to capture it. Record in `temp/HANDOVER.md` whether architecture docs were updated.

### Step 7: Record adjustment

After the group audit is complete, capture local adjustments:

1. Write to `temp/HANDOVER.md` for session continuity:

   ```markdown
   ### Adjustment

   - **Patterns discovered:** <group-level patterns>
   - **Surprises:** <findings that were unexpected>
   - **Method gaps:** <where the checklist missed something>
   ```

2. Consult Bob on whether any cross-cutting finding warrants retooling.

   **Decision gate:** Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

   If retooling is needed, write a persistent adjustment document to `scripts/adjustments/YYYY-MM-DD-<group>-bug-hunt.md` for any cross-cutting local findings. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.

Include enough detail to survive compaction. A future session must be able to read this and adjust the audit strategy.

### Step 8: Post-mortem process review

For the session as a whole, consult Bob. The agent plays both roles.

Bob gives recommendations on:

- Whether the checklist caught everything or missed a category.
- Whether schema comparison was effective.
- Whether consumption-path tracing was adequate.
- Whether the method itself has gaps.

Kimi translates Bob's recommendations into concrete actions:

- Checklist gaps → update the static analysis checklist in Step 2.
- Schema comparison → note which comparison techniques were most effective.
- Consumption-path tracing → update the verification steps in Step 3.
- Method gaps → fix directly (if low-risk) or add reminder to `AGENTS-LOCAL.md` (if requires discussion).

Record in `temp/HANDOVER.md`:

```markdown
### Post-mortem

- **Checklist gaps:** <list>
- **Schema comparison effectiveness:** <notes>
- **Method fixes applied:** <list>
- **Reminders added:** <list>
```

**Decision gate:** Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

If retooling is needed, write a persistent adjustment document to `scripts/adjustments/YYYY-MM-DD-bug-hunt-post-mortem.md` for any post-mortem insights that apply beyond this session. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.

### Step 9: Tidy

1. Delete all session files (schema dumps, cross-file comparison scripts, working notes) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.
4. Record in `temp/HANDOVER.md`:

```markdown
### Tidy
- Session files deleted: yes / no
- Working tree clean: yes / no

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
- Test coverage - Mandatory section - Omitted for non-executable groups (JSON, SCSS, SVG)
- Call frequency - Mandatory section - Omitted for non-executable groups
- Markers - HACK/TODO/BUG/ARGH scan - Omitted for groups without comments (JSON, SVG)
- Attack vectors - Edge-forcing probe tests - Omitted for non-executable groups; apply for shell scripts, build tools, and grammar definitions
- Consumption path - Implicit (source files are imported) - Explicit verification required
- Cross-file analysis - Optional - Central to the methodology
