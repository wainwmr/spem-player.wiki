# Script: board_maintenance.py

Detect changes in the GitHub Project board schema.

## Description

Compares the current board schema (fields, options, descriptions) against a stored baseline in `scripts/board_baseline.json`. Reports changes and optionally updates the baseline.

## Usage

```console
python scripts/board_maintenance.py [--update-baseline]
```

## When to Run

Every session startup. Part of the `board` command workflow.

## Flags

- `--update-baseline` — update the baseline after reporting changes

## Exit Codes

- `0` — no changes detected (or baseline created)
- `1` — changes detected
- `2` — error

## Related

- [Script-Board-Stats](Script-Board-Stats) — consumes board data for reporting
- [Method-Board](Method-Board) — the `board` command
