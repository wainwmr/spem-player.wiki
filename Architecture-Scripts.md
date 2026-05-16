# Architecture — Scripts

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-16
- **Commit:** _stub — to be populated by first bug-hunt covering these files_

This page documents the local-only Python tooling in `scripts/` — board maintenance, ticket creation, audit utilities, and wiki sync. It is the canonical reference for any ticket touching `scripts/*.py`.

## Overview

`scripts/` is local-only (excluded from upstream via `.git/info/exclude`). Files mirrored to `spem-tools` via `sync_tools.py`. Each script is a standalone CLI tool; shared subprocess helpers live in `_gh_runner.py`.

## Files in scope

Categorised by purpose:

- **Board maintenance:** `board_maintenance.py`, `board_check.py`, `board_stats.py`, `populate_board_fields.py`, `apply_board_status.py`, `cleanup_duplicates.py`
- **Ticket / Workbench:** `ticket.py`, `workbench.py`, `find_assigned.py`
- **Audit:** `audit_markers.py`, `check_encoding.py`, `boot_check.py`
- **Validation:** `validate_refactor_report.py`
- **Wiki sync:** `update_wiki.py`
- **Shared:** `_gh_runner.py`

## Shared conventions

_(stub — populated by bug-hunt sessions; expected topics: gh wrapper patterns, encoding rules, subprocess.run(text=True) cp1252 trap, BOM handling with `utf-8-sig`)_

## Testing

Per AGENTS-LOCAL.md: every Python script that mutates state, performs I/O, or is non-trivial must have pytest coverage. Before writing the first test for any new script, consult `tests-local/method-test-new-script.md` (7 recurring pytest patterns that have caused false test failures in this codebase).

## Known fragility

_(stub — populated by bug-hunt sessions)_
