# Architecture — Scripts

- **Generated:** 2026-05-16
- **Updated:** 2026-05-18
- **Commit:** c0b846e

This page documents the local-only Python tooling in `scripts/` — board maintenance, ticket creation, audit utilities, and wiki sync. It is the canonical reference for any ticket touching `scripts/*.py`.

## Overview

`scripts/` is local-only (excluded from upstream via `.git/info/exclude`). Files mirrored to `spem-tools` via `sync_tools.py`. Each script is a standalone CLI tool; shared subprocess helpers live in `_gh_runner.py`.

## Files in scope

Categorised by purpose:

- **Board maintenance:** `board_maintenance.py`, `board_check.py`, `board_stats.py`, `populate_board_fields.py`, `apply_board_status.py`, `cleanup_duplicates.py`
- **Ticket / Workbench:** `ticket.py`, `workbench.py`, `find_assigned.py`
- **Audit:** `check_encoding.py`, `boot_check.py`
- **Validation:** `validate_refactor_report.py`
- **Wiki sync:** `update_wiki.py`
- **Shared:** `_gh_runner.py`

## Shared conventions

- **Subprocess encoding:** Always pass an explicit `encoding=` parameter to `subprocess.run(..., text=True)`. On Windows the default is `cp1252`, which mangles non-ASCII characters in GitHub issue titles and JSON output.
- **BOM handling:** `gh project item-list` and `gh project field-list` prepend a UTF-8 BOM on Windows. Use `encoding="utf-8-sig"` for these commands. Use `encoding="utf-8"` for `gh api`, `git`, and `npm`.
- **Shared wrapper:** `_gh_runner.py` provides `run()`, `run_gh_project()`, and `run_gh_api()` with explicit UTF-8 encoding baked in. Prefer importing these over inlining `subprocess.run`.
- **JSON parsing:** The `gh project` JSON schema is a subset of what the GraphQL API exposes. Never assume field presence without first inspecting actual JSON keys. The `assignees` field in particular has polymorphic shape (string, list of strings, list of objects, or absent).

## Testing

Per AGENTS-LOCAL.md: every Python script that mutates state, performs I/O, or is non-trivial must have pytest coverage. Before writing the first test for any new script, consult `tests-local/method-test-new-script.md` (7 recurring pytest patterns that have caused false test failures in this codebase).

## Known fragility

- `apply_board_status.py:96-102` — Status annotations accumulate when a ticket's status changes. The regex replacement does not strip old annotations before inserting new ones.
- `apply_board_status.py:39-53` — Sequential `gh api` calls with no rate limiting or batching. Large ticket sets may hit API limits.
- `apply_board_status.py:21-25` — No error handling for `gh_project_helper.py` failure. A non-zero exit or malformed JSON crashes the script.
- `apply_board_status.py:57-66` — Ticket discovery regex is not scoped to "Already tracked" sections, causing unnecessary API calls.
