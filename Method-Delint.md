# Method: Delint

```text
delint <file>
```

Detect file type from extension and run the appropriate lint and fix pipeline.

## Markdown

1. Run `markdownlint-cli2 --fix <file>`.
2. Run `fix_markdown.py <file>`.
3. Run `markdownlint-cli2 <file>` again. Fix any remaining errors manually:
   - MD022: add blank lines around headings.
   - MD031: add blank lines around fenced code blocks.
   - MD024: duplicate headings (requires context; append numbers only if references are unaffected).
   - MD041: first line must be h1 (add or correct the title).
4. Run `get_all_diagnostics` to check the VS Code Problems tab.

## TypeScript and JavaScript

1. Run `prettier --write <file>`.
2. Run `eslint --fix <file>`.
3. If the file is in `src/ts/`, run `npx tsc --noEmit` to catch type errors.
4. Run `get_all_diagnostics`.

## Python

1. Run `black <file>` or `ruff format <file>`.
2. Run `ruff check --fix <file>`.
3. Run `get_all_diagnostics`.

## SCSS and CSS

1. Run `prettier --write <file>`.
2. Run `get_all_diagnostics`.

## Shell and Bash

1. Run `shellcheck <file>` if available.
2. Fix any warnings manually.

## After every delint

Run `get_all_diagnostics` before responding. If errors or warnings remain, fix them or ask the user before proceeding.
