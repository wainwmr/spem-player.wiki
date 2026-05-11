# Bug Hunting Group Plan for Spem Player — SCSS / CSS / Theme

- **Last updated:** 2026-05-04
- **Commit:** `9b6bc37`
- **Scope:** All stylesheet files in `src/scss/` and their generated artifacts

## Goal

Systematically audit the stylesheet corpus for syntax errors, generated-artifact desync, theme variable drift, dead selectors, and build toolchain rot. Treat the SCSS source, generated CSS, and source map as a single unit and produce one refactor report.

**Output is a refactor report, not tickets.** Stylesheets are declarative, not executable logic. User-facing bugs (e.g., invisible text in dark mode, broken layout) are possible but must be proven via visual inspection or browser rendering before ticketing. Until proven, findings stay in the refactor report.

## Classification Principles

1. **User-facing bug.** A CSS value causes incorrect rendering in the browser (e.g., missing dark-mode variable, wrong z-index, broken flex layout). Requires proof: screenshot or DOM inspection showing the defect. If proven, ticket with full specify template.
2. **Tooling bug.** A stylesheet breaks the build pipeline (`sass-embedded` crashes, Vite fails to process, or source map generation errors). If the breakage is current, ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Style quality issue with no current user or tooling impact: dead selectors, unused variables, inconsistent units, vendor prefixes that are no longer needed.
4. **Investigation item.** Anomaly that needs more research before classification. Example: a CSS custom property is defined but never consumed by any component.

## Scope and Target Files

### In scope

- `src/scss/style.scss` — SCSS source of truth
- `src/scss/style.css` — generated CSS (present in repo)
- `src/scss/style.css.map` — generated source map

### Out of scope

- `dist/assets/*.css` — Vite production build output (ephemeral)
- Any third-party CSS in `node_modules/`

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding.
- Build toolchain version: `sass-embedded` version in `package.json` and `node_modules/.

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Generated freshness:** compare mtime of `.scss` vs `.css` vs `.css.map`. If CSS is older than SCSS, the generated files are stale.
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.

### Step 2: Static analysis with checklist

Read each file end to end. Apply categories adapted for stylesheets:

- **Syntax validity:** Does `style.scss` compile without errors? Is the generated `style.css` valid CSS? Does the `.css.map` parse as valid JSON?
- **Encoding compliance:** All files should be UTF-8 without BOM.
- **Theme variable coverage:** The application uses CSS custom properties for dark/light theming. List all `--*` variables defined in `style.scss`. For each, verify it is consumed by at least one selector. Report any orphan variables.
- **Selector usage:** Search the TypeScript source and `index.html` for class names, IDs, and custom properties defined in the SCSS. Report any selectors that are defined but never referenced.
- **Generated consistency:** Compare the generated `style.css` against what `sass-embedded` would produce from `style.scss`. Discrepancies indicate manual edits to generated files or toolchain drift.
- **Dark/light parity:** Every colour, background, or border definition for light mode should have a corresponding dark-mode override. Report any missing overrides.
- **Responsive breakpoints:** If media queries exist, verify they are consistent and cover the intended viewport ranges.
- **Z-index stacking:** If `z-index` values are used, verify they form a coherent stacking order without collisions.

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the stylesheet says now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each stylesheet file, trace how it reaches the browser:

1. **Vite dev path:** Does `vite.config.ts` reference the SCSS? Is it imported in `index.ts` or loaded via `index.html`?
2. **Production build path:** Does `npm run build` include the SCSS in the output? Is the source map correctly linked?
3. **Component path:** Do the custom elements (`music-score`, `music-canvas`, etc.) rely on global styles, shadow DOM, or scoped CSS? If shadow DOM is used, verify that styles are not leaking or missing.
4. **Orphan detection:** If a selector or variable is defined but never consumed by any HTML/TS element, it is dead code.

Document the consumption path for each rule or variable of interest. Unverified paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven visual defect in browser. Ticket it.
- **Tooling bug:** Current breakage of build or dev server. Ticket it.
- **Refactor:** Style quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-scss.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to the application build.
2. **File inventory.** Description blocks for each file:
   - File path
   - Purpose
   - Encoding
   - Consumption path (imported by Vite, linked in HTML, generated)
   - Last modified
   - Generated status (fresh or stale)
3. **Static errors.** Syntax, encoding, parse failures.
4. **Theme variable analysis.** Orphan variables, missing dark/light overrides.
5. **Selector usage.** Dead selectors, unused classes.
6. **Generated artifact integrity.** CSS and map consistency with SCSS source.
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
git add refactor-scss.md
git commit -m "Add group refactor report for SCSS and CSS"
git push origin master
```

If push fails, stop and ask the user.

### Tidy

1. Delete all session files (working notes, comparison scripts) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.

## Constraints

- Do not modify any stylesheet file content during the audit.
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.
- Mechanical formatting (indentation, property ordering) is out of scope; Mark handles via prettier.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Homogeneous group of stylesheet files
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-scss.md`
- Test coverage - Mandatory section - Omitted (stylesheets have no unit tests)
- Call frequency - Mandatory section - Omitted
- Markers - HACK/TODO/BUG/ARGH scan - Retained (SCSS supports comments)
- Attack vectors - Edge-forcing probe tests - Omitted (declarative, not executable)
- Consumption path - Implicit - Explicit verification required
- Cross-file analysis - Optional - Central (source vs generated)
