# Refactor report — scripts/*.py

- **Generated:** 2026-06-12 16:52 UTC
- **Updated:** 2026-06-12 16:52 UTC
- **Commit:** 6359c9e
- **Scope:** scripts/*.py

## Summary

- Refactor items: 0
- Investigation items: 0
- Bugs filed: 0
- Tooling bugs filed: 0
- Audited: 2026-06-12

## Group-level summary

`scripts/*.py` contains local-only helper scripts that support the Spem agent
workflow: board queries, branch tidy, bug-hunt list management, GitHub CLI
wrappers, wiki sync, and Workbench item management. These files are excluded
from upstream git via `.git/info/exclude`; they are shared across all agent
worktrees through directory junctions. They are backed up to
`~/Spem/spem-tools` via `sync_tools.py`.

The scripts are invoked directly (`python scripts/<name>.py`), via `op.py`
subcommands, or imported by other scripts. All scripts have pytest coverage in
`scripts/test/`.

## File inventory

- `scripts/_gh_runner.py` — Shared subprocess helpers with explicit UTF-8
  encoding. Imported by most scripts in `scripts/`.
- `scripts/apply_board_status.py` — Append board status to wiki refactor
  report "Already tracked" sections.
- `scripts/apply_shared.py` — Atomic anchored-edit transaction under one short
  lock hold (`op.py apply-shared`).
- `scripts/backfill_bughunt_stats.py` — Backfill missing `bughunt-stats.json`
  entries from existing refactor reports.
- `scripts/board_check.py` — Lightweight board state checker.
- `scripts/board_maintenance.py` — Detect changes in the GitHub Project board
  schema.
- `scripts/board_stats.py` — Print verified board stats.
- `scripts/boot_check.py` — Session startup validation.
- `scripts/boot_data.py` — Project-startup gather for `op.py boot-data`.
- `scripts/branch_tidy.py` — Tidy stale branches by cross-referencing PRs.
- `scripts/bughunt_list.py` — Bug-hunt list gadget (`op.py bughunt`).
- `scripts/check_encoding.py` — Scan `scripts/*.py` for missing `encoding=` on
  `subprocess.run` calls.
- `scripts/check_rr_freshness.py` — Check refactor report freshness against a
  target file.
- `scripts/cleanup_duplicates.py` — Remove duplicate board tickets.
- `scripts/find_assigned.py` — List board items assigned to the user.
- `scripts/grep_windows_antipatterns.py` — Grep a target for Windows-hostile
  anti-patterns.
- `scripts/op.py` — Central Oppy gateway for agent-facing operations.
- `scripts/park_planner.py` — Plan publish-queue sweeps across parked branches.
- `scripts/perseus.py` — Canonical GitHub read gateway with caching.
- `scripts/populate_board_fields.py` — Populate missing board item fields.
- `scripts/queue_check.py` — Queue-pressure surfacing for helper scripts.
- `scripts/rerank_bughunt.py` — Re-rank the bug-hunt list deterministically.
- `scripts/retrofit_summary.py` — Retrofit `## Summary` blocks into group
  refactor reports.
- `scripts/set_categories.py` — Set the Category field on open board tickets.
- `scripts/ticket.py` — Create board tickets.
- `scripts/update_bughunt_stats.py` — Update a single `bughunt-stats.json`
  entry.
- `scripts/update_wiki.py` — Sync method files to the wiki repository.
- `scripts/validate_bughunt_list.py` — Validate the bug-hunt list.
- `scripts/validate_refactor_report.py` — Validate refactor report structure.
- `scripts/workbench.py` — Query and manage Workbench items.

## Static errors

- None identified.

## Cross-file inconsistencies

- None identified.

## Tooling-specific notes

All scripts use `_gh_runner.run()` or `subprocess.run(..., encoding="utf-8")`
to avoid Windows cp1252 default encoding bugs. `check_encoding.py` enforces
this. The full `scripts/` pytest suite passes (813/813).

## Refactor items

None identified.

## Investigation items

None identified.

## Already tracked

None.
