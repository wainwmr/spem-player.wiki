# Bug Hunting Group Plan for Spem Player — SVG Icons and Assets

- **Last updated:** 2026-05-04
- **Commit:** `9b6bc37`
- **Scope:** All SVG icon and asset files used by the application

## Goal

Systematically audit the SVG icon and asset corpus for XML integrity, path rot, accessibility gaps, and usage bloat. Treat the 9 files as a single unit and produce one refactor report.

**Output is a refactor report, not tickets.** SVG files are static assets, not executable logic. User-facing bugs (e.g., broken icon, missing logo) are possible but must be proven via visual inspection before ticketing. Until proven, findings stay in the refactor report.

## Classification Principles

1. **User-facing bug.** An SVG fails to render in the browser (e.g., broken path, missing viewBox, namespace error). Requires proof: screenshot showing the defect. If proven, ticket with full specify template.
2. **Tooling bug.** An SVG file breaks the build pipeline (Vite fails to inline or optimise it, or a loader crashes). If the breakage is current, ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Asset quality issue with no current user or tooling impact: oversized files, unused icons, missing `title` elements, redundant groups.
4. **Investigation item.** Anomaly that needs more research before classification. Example: an icon file is present but never referenced in source code.

## Scope and Target Files

### In scope

- `src/svg/bits.svg` — UI chrome asset
- `src/svg/stave.svg` — staff rendering asset
- `src/icons/darkswitch.svg` — theme toggle icon
- `src/icons/lighticon.svg` — light mode indicator
- `src/icons/muteicon.svg` — mute button icon
- `src/icons/pauseicon.svg` — pause button icon
- `src/icons/playicon.svg` — play button icon
- `src/icons/volumeicon.svg` — volume button icon
- `public/master-icon.svg` — favicon / PWA icon source

### Out of scope

- Generated score SVGs in `src/scores/` (covered by the SVG scores group plan).
- Any SVG in `node_modules/` or `dist/`.

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding.
- Visual inventory: what each icon represents, whether it is monochrome or multi-colour.

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Usage map:** preliminary guess at which HTML/TS files reference each SVG.
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs exported from a design tool.

### Step 2: Static analysis with checklist

Read each file end to end. Apply categories adapted for SVG:

- **XML well-formedness:** Does the file parse as valid XML? Is the SVG namespace declared?
- **Encoding compliance:** All files should be UTF-8 without BOM.
- **ViewBox and dimensions:** Does each icon have a `viewBox`? Are `width` and `height` present or intentionally omitted?
- **Path validity:** Are all path data strings (`d` attributes) syntactically valid? No unclosed paths or invalid commands?
- **ID uniqueness:** If IDs are used (e.g., gradients, clips), are they unique across the corpus? Duplicate IDs cause rendering collisions when multiple SVGs are inlined on the same page.
- **Accessibility:** Does each icon have a `<title>` element or `aria-label` equivalent? Decorative SVGs should have `aria-hidden="true"`.
- **Optimisation bloat:** Are there empty groups, redundant transforms, or unused definitions?
- **Colour assumptions:** Do icons rely on hard-coded colours that may not work in both dark and light themes? Do they use `currentColor` for theme adaptability?

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the markup says now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each SVG file, trace how it reaches the browser:

1. **Import path:** Search TypeScript source for `import` statements referencing the filename, or for dynamic `fetch`/`XMLHttpRequest`.
2. **HTML path:** Check `index.html` for `<img>`, `<object>`, `<embed>`, or inline `<svg>` references.
3. **Vite path:** Check whether Vite inlines small SVGs as data URIs or loads them as separate files. Verify the output in `dist/`.
4. **Orphan detection:** If an SVG file is present but never imported, fetched, or linked, it is dead data.

Document the consumption path for each file. Unverified paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven rendering failure in browser. Ticket it.
- **Tooling bug:** Current breakage of build or optimisation. Ticket it.
- **Refactor:** Asset quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-svg.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to the UI.
2. **File inventory.** Description blocks for each file:
   - File path
   - Purpose
   - Encoding
   - Consumption path (imported, linked, inlined, orphaned)
   - Last modified
   - Size
3. **XML integrity.** Parse errors, namespace issues, malformed paths.
4. **Accessibility.** Missing titles, labels, or aria attributes.
5. **Theme compatibility.** Hard-coded colours vs `currentColor`.
6. **ID collisions.** Duplicate IDs across the corpus.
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
git add refactor-svg.md
git commit -m "Add group refactor report for SVG icons and assets"
git push origin master
```

If push fails, stop and ask the user.

### Tidy

1. Delete all session files (working notes, comparison scripts) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.

## Constraints

- Do not modify any SVG file content during the audit.
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Homogeneous group of SVG files
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-svg.md`
- Test coverage - Mandatory section - Omitted (assets have no tests)
- Call frequency - Mandatory section - Omitted
- Markers - HACK/TODO/BUG/ARGH scan - Retained (SVG supports comments)
- Attack vectors - Edge-forcing probe tests - Omitted (static assets)
- Consumption path - Implicit - Explicit verification required
- Cross-file analysis - Optional - Central (ID uniqueness, theme colours)
