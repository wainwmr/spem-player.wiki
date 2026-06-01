# Architecture — Scripts

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-19
- **Commit:** c0b846e

This page documents the local-only Python tooling in `scripts/` — board maintenance, ticket creation, audit utilities, wiki sync, and workspace coordination. It is the canonical reference for any ticket touching `scripts/*.py`.

## Overview

`scripts/` is local-only (excluded from upstream via `.git/info/exclude`). Files are mirrored to `~/spem-tools` via `sync_tools.py`. Each script is a standalone CLI tool; shared subprocess helpers live in `_gh_runner.py`.

New scripts that mutate state, perform I/O, or are non-trivial must have pytest coverage. Before writing the first test for any new script, read `tests-local/method-test-new-script.md` — it documents 7 recurring pytest patterns that cause false test failures in this codebase.

## Files in scope

| Script | Purpose | Mutates state? | Has tests? |
| --- | --- | --- | --- |
| `_gh_runner.py` | Shared subprocess helpers — `run()`, `run_gh_project()`, `run_gh_api()` with UTF-8 baked in | No | No (utility) |
| `apply_board_status.py` | Appends board ticket status annotations to refactor reports in `wiki/` | Yes (wiki files) | — |
| `board_check.py` | Lightweight board status printer — items grouped by status | No | — |
| `board_maintenance.py` | Detects board schema changes vs `board_baseline.json` | Yes (baseline, with `--update-baseline`) | — |
| `board_stats.py` | Verified board summary; delegates JSON parsing to `gh_project_helper.py` | No | — |
| `boot_check.py` | Session startup validation — board counts and open PRs | No | — |
| `branch_tidy.py` | Cross-references local branches against open PRs to identify stale branches | No (dry-run by default) | — |
| `check_encoding.py` | Scans `scripts/*.py` for `subprocess.run(text=True)` calls missing `encoding=` | No | — |
| `cleanup_duplicates.py` | Removes duplicate items from the board | Yes (with `--confirm`) | — |
| `count_tokens.py` | Token counting utility | No | — |
| `find_assigned.py` | Lists board items assigned to you that are not Done | No | — |
| `populate_board_fields.py` | Fills missing Type, Area, Difficulty fields on board items | Yes | — |
| `set_categories.py` | Batch-sets category fields on board items | Yes | — |
| `ticket.py` | Creates GitHub issues and adds them to the board | Yes | — |
| `update_wiki.py` | Syncs method files from `tests-local/` and `~/.local/bin/` to `wiki/`; runs markdownlint; commits and pushes | Yes (wiki repo) | — |
| `validate_refactor_report.py` | Validates a refactor report against the nine-section template | No | — |
| `workbench.py` | Manages Workbench project items — list, add, close, show | Yes | — |
| `lock.py` | Manages the `agent_lock` in `~/.local/share/agents/spem-lock.json` | Yes | Yes (`~/.local/bin/test_lock.py`, 18 tests) |

## Shared infrastructure

### `_gh_runner.py`

All scripts that invoke `gh` or `git` subprocess calls should import from `_gh_runner.py` rather than calling `subprocess.run()` directly. It provides:

- `run(cmd)` — generic subprocess wrapper with `encoding="utf-8"` and `capture_output=True`
- `run_gh_project(args)` — wrapper for `gh project` commands
- `run_gh_api(args)` — wrapper for `gh api` commands

Scripts that bypass `_gh_runner.py` and call `subprocess.run(..., text=True)` without an explicit `encoding=` parameter will default to `cp1252` on Windows, silently corrupting non-ASCII output. `check_encoding.py` detects these.

### `board_baseline.json`

Schema snapshot for the GitHub Project board. `board_maintenance.py` diffs the live schema against it on every session startup. Run with `--update-baseline` to accept detected changes. Never edit manually.

### `~/.local/share/agents/spem-lock.json`

Shared lock file for inter-agent coordination. One key is in use:

- `agent_lock` — managed by `lock.py`; all agents and operations use this single lock

## Agent lock (`lock.py`)

Written 2026-05-18 (as `workspace.py`), renamed and consolidated 2026-05-19.
Single lock for all inter-agent coordination: workspace operations, sync_tools, create-copilot.

**Lock format:**

```json
{
  "agent_lock": {
    "agent": "CLAUDE",
    "branch": "main",
    "since": "2026-05-19T13:00",
    "operation": "sync"
  }
}
```

**Python API:**

- `status(path) -> dict | None` — returns lock dict if held, `None` if free
- `release(path) -> None` — idempotent; safe to call when not held
- `claim(agent, branch, operation, path, timeout=300, interval=1) -> bool` — blocks with retry; prints on first block and every 30s; exits `True` on success, `False` on timeout

**CLI:**

```console
python ~/.local/bin/lock.py claim AGENT BRANCH OP [--timeout N] [--interval N]
python ~/.local/bin/lock.py release
python ~/.local/bin/lock.py status
```

**Atomicity:** read-check-write is not atomic. The race window is acceptable on a single-developer workstation where agents take turns. Do not use in a multi-writer environment without a true atomic lock.

**Method integration:** all methods that mutate the git working tree claim the lock before git operations and release after. `release()` is always the final step so it executes even on error. The `sleep 2` between release and re-claim in iterative methods (rebase-parked, rebase-pr) gives other agents one full poll cycle to acquire the lock.

## Encoding conventions

Windows defaults to `cp1252` when `text=True` is passed to `subprocess.run()` without an explicit `encoding=`. This corrupts non-ASCII GitHub content silently.

**Rules:**

- Always pass `encoding="utf-8"` (or `"utf-8-sig"` for BOM-prefixed `gh` output) explicitly
- Use `_gh_runner.py` helpers instead of bare `subprocess.run()`
- When parsing `gh project item-list --format json` output, use `encoding="utf-8-sig"` to handle the BOM that the `gh` CLI emits on Windows

Run `python scripts/check_encoding.py` after adding any new script to verify compliance.

## GitHub API conventions

### Pagination

`gh project item-list`, `gh issue list`, and `gh pr list` all paginate. The CLI may return fewer records than `totalCount` in the JSON metadata. Never assume the first page is complete.

Pattern: compare `len(items)` against `page.get("totalCount")` and fetch additional pages via `--cursor` if they differ.

### GraphQL node IDs

`gh project item-edit` requires GraphQL node IDs, not human-readable numbers:

- `--project-id` — the project's GraphQL ID (not the integer project number)
- `--single-select-option-id` — the option's GraphQL ID (not the option name)

Use `python ~/.local/bin/gh_project_helper.py fields --project 2 --owner wainwmr` to retrieve field and option IDs.

### `assignees` field shape

The `assignees` field in `gh project item-list` JSON is not uniform. It may be a string, a list of strings, a list of dicts, or absent. Write defensive parsing that handles all four cases.

### Field option objects

`gh project field-list` option objects contain only `id` and `name`. They do not contain `description` or other metadata. Do not assume field presence without inspecting the actual JSON keys.

## Known fragility

- **`cp1252` trap in new scripts** — any script added without importing `_gh_runner.py` will inherit the Windows default encoding. `check_encoding.py` catches this but only for `subprocess.run(text=True)` patterns; other open calls may slip through.
- **Pagination gaps** — not all scripts use the fully paginated fetch pattern. Scripts that call `gh project item-list` and assume the first page is complete may silently miss items on large boards.
- **lock.py race window** — `claim()` is read-check-write, not atomic. On a multi-agent workstation, two agents could both read "FREE" and both write their lock simultaneously. Acceptable in practice (agents take turns; the window is milliseconds) but not production-safe.
- **`update_wiki.py` source dependency** — the script discovers method files by scanning `tests-local/` and `~/.local/bin/`. Method files edited directly in `wiki/` will be overwritten on the next sync. Always edit the source file, never the wiki copy.
- **`board_baseline.json` staleness** — if Mark changes the board schema between sessions and `board_maintenance.py` is not run, scripts that hardcode field or option IDs will silently operate on stale IDs.

## Testing

`lock.py` has 18 pytest tests in `~/.local/bin/test_lock.py` covering: status (free/held/other-keys), release (idempotent, preserves other keys), claim (success, timeout, succeeds-after-release), and CLI (all three subcommands). Run with `pytest ~/.local/bin/test_lock.py`.

All other scripts currently lack automated tests. Coverage gap tracked as Item [#9](https://github.com/wainwright1000/spem-tools/issues/9).
