# Scripts and Tools

This page catalogues every script, tool, and helper used by the project, organised by purpose. Scripts live in `scripts/` (local-only, excluded from git). External tools live in `~/.local/bin/`.

For human-facing commands that invoke these scripts, see [Commands](Commands).

## Board Management

Scripts that interact with the GitHub Project board.

- [Script-Board-Maintenance](Script-Board-Maintenance) — detect board schema changes
- [Script-Board-Stats](Script-Board-Stats) — print verified board summary
- [Script-Ticket](Script-Ticket) — create a new board ticket
- [Script-Cleanup-Duplicates](Script-Cleanup-Duplicates) — remove duplicate board items
- [Script-Populate-Board-Fields](Script-Populate-Board-Fields) — fill missing Type, Area, Difficulty

## Code Quality

Scripts that audit or validate the codebase.

- [Script-Audit-Markers](Script-Audit-Markers) — audit TODO / FIXME / HACK markers against the board
- [Script-Verify-Headers](Script-Verify-Headers) — check copyright headers in source files
- [Script-Validate-Refactor-Report](Script-Validate-Refactor-Report) — validate refactor report structure

## Wiki and Documentation

Scripts that sync or generate documentation.

- [Script-Update-Wiki](Script-Update-Wiki) — sync method files to the wiki repository

## Shared Infrastructure

Scripts imported by other scripts in `scripts/`.

- [Script-Gh-Runner](Script-Gh-Runner) — shared subprocess helpers with explicit UTF-8 encoding
- [Script-Check-Encoding](Script-Check-Encoding) — self-test for missing encoding parameters

## External Tools

Reusable tools in `~/.local/bin/` that are shared across projects.

- `safe_shell.py` — run commands via subprocess and return structured JSON. Use for anything involving pipes, quotes, or conditional execution.
- `gh_project_helper.py` — safe wrapper for `gh project` JSON parsing. Handles UTF-8 BOM on Windows.
- `fix_markdown.py` — fix common markdownlint errors that `markdownlint-cli2 --fix` cannot auto-fix (MD040, MD036, MD060).
- `parse_sessions.py` — parse Kimi session `wire.jsonl` files to extract Shell tool failures.
