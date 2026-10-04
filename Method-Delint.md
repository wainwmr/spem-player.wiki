# Method: Delint

RETIRED 2 October 2026 by Andrew's [OV]: no longer run after .md edits. Kept as a record.

```text
delint <file>
```

For a markdown file, also run
`python ~/.local/bin/check_fences.py <file>`. markdownlint cannot report a
code fence that is opened and never closed, because CommonMark says such a
fence legally runs to the end of the document; the file is valid and every
fence rule stays silent while the rest of the page stops being markdown.
This method's own file carried that defect from 20 July to 3 August.

Detect file type from extension and run the appropriate lint and fix pipeline.

## Markdown

Run all `markdownlint-cli2` commands from the project root so it resolves `.markdownlint.json` correctly, even when `<file>` is outside the project (e.g., `~/.local/bin/method-*.md`).

**Check the file count, every run. A path that does not exist lints clean.**
`markdownlint-cli2 <missing-path>` prints `Linting: 0 file(s)`, `Summary: 0
error(s)` and exits 0, so a typo, a stale path, or a file that lives somewhere
other than you assumed reads as a pass. The `Linting: N file(s)` line is the only
tell: N must equal the number of paths you gave it. This hid the fact that
`AGENTS-LOCAL.md` had never once been linted (it lives at `~/Spem/AGENTS-LOCAL.md`,
not in the worktree; a call passing both paths reported `Linting: 1 file(s)` and
success) until VERA noticed the count on 2026-07-08.

1. Run `markdownlint-cli2 --fix <file>`.
2. Run `fix_markdown.py <file>`.
3. Run `markdownlint-cli2 <file>` again. Fix any remaining errors manually:
   - MD022: add blank lines around headings.
   - MD031: add blank lines around fenced code blocks.
   - MD024: duplicate headings (requires context; append numbers only
     if references are unaffected).
   - MD041: first line must be h1 (add or correct the title).
4. Fix any remaining errors by rephrasing the text so it remains natural to read. Do not mechanically escape or backtick characters to silence a linter. If a lint error cannot be fixed without harming readability, ask the user before proceeding. Also consider whether the rule itself is wrong for this project; suggest editing `.markdownlint.json` to disable the rule.
5. Run `get_all_diagnostics` to check the VS Code Problems tab.

### Pre-check guidance for agents

Before running `fix_markdown.py`, scan the file for:

- **Corrupted closing fences** — closing fences must be bare (`\`\`\``).
  If a closing fence has a language tag appended (e.g.,`\`\`\`text`),
  `fix_markdown.py` will abort. Fix these manually first.
- **Fenced code blocks containing markdown content** — the script tags these
  `markdown` automatically, but verify the heuristic is correct for nested
  blocks (e.g., a `markdown` block inside another `markdown` block).
- **Empty fenced code blocks** (`\`\`\`\n\`\`\``) — the script removes these,
  but if they were intentional placeholders, restore them with a comment.
- **Tables** — the script converts tables to bullet lists. If the table is
  necessary, convert it to a GFM table or add `<!-- markdownlint-disable MD060 -->`.

### What `fix_markdown.py` handles automatically

- MD040 bare fences → tagged as `text` or `markdown` (smart detection).
- MD036 emphasis-as-heading → converted to proper heading.
- MD060 tables → converted to bullet lists.
- MD026 trailing punctuation on headings → stripped.
- Stray empty fences → removed.
- MD022/MD032 missing blank lines around headings and lists → inserted.

### What still requires agent judgement

- MD041 first-line h1 (script cannot know the title).
- MD024 duplicate headings (may break anchor links).
- MD031 blank lines around fenced code blocks inside other fenced blocks
  (context-dependent).
- Semantic content decisions (whether a block should be `text`, `markdown`,
  `console`, `python`, etc.).

## TypeScript and JavaScript

1. Run `prettier --write <file>`.
2. Run `eslint --fix <file>`.
3. If the file is a TypeScript source under `packages/pwa/src/`, run `tsc --noEmit` to catch type errors (`delint` runs it as `pnpm --filter @spem/pwa exec tsc --noEmit`).
4. Run `get_all_diagnostics`.

## Python

1. Only for a NEW file (or one you authored wholly this session): run `black <file>` or `ruff format <file>`. For a small edit to a pre-existing file, SKIP this step: the formatter reflows the whole file, burying a two-line fix in unrelated churn (KIMI job #28, 2026-07-12). `delint` matches this rule: it runs the formatter only with `--format`; the default skips it.
2. Run `ruff check --fix <file>`.
3. Run `get_all_diagnostics`.

## SCSS and CSS

1. Run `prettier --write <file>`.
2. Run `get_all_diagnostics`.

## Shell and Bash

1. Run `shellcheck <file>` if available.
2. Fix any warnings manually.

## PowerShell

1. Run `python ~/.local/bin/check_ps1_help.py <file>`. It checks the
   comment-based-help house rule (user skill § Style: `.SYNOPSIS`,
   `.DESCRIPTION`, at least one `.EXAMPLE`, and a `.PARAMETER` entry for
   every parameter) against the PowerShell parser's AST. It is advisory:
   it prints what is missing and exits 0 either way, so it never fails a
   run. Fix what it reports. A clean-looking run on a mistyped path is
   not possible: a missing file exits 2.
2. Run `get_all_diagnostics`.

## After every delint

Run `get_all_diagnostics` before responding. If errors or warnings
remain, fix them or ask the user before proceeding.
