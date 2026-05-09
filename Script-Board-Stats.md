# Script: board_stats.py

Print verified board stats for the Spem Player project.

## Description

Always inspects schema before reporting numbers. This script enforces the spoken-verification rule: sample keys and a sample assignee are printed before any statistics, making schema inspection inseparable from the query.

Delegates JSON parsing to `gh_project_helper.py`.

## Usage

```console
python scripts/board_stats.py
```

## When to Run

Part of the `board` command workflow ([Method-Board](Method-Board)). Usually invoked indirectly.

## Exit Codes

- `0` — success
- `1` — helper script not found

## Related

- [Script-Board-Maintenance](Script-Board-Maintenance) — schema guard
- [Method-Board](Method-Board) — the `board` command
