# Script: populate_board_fields.py

Populate missing Type, Area, and Difficulty fields on a board item.

## Description

Fetches a board item by issue number, detects which of Type, Area, and Difficulty are empty, and sets them if values are provided.

## Usage

```console
python scripts/populate_board_fields.py <issue-number> [--dry-run]
python scripts/populate_board_fields.py <issue-number> --type <bug|feature|tech debt> --area <area> --difficulty <XS|S|M|L>
```

## When to Run

When a ticket has empty required fields, or during batch cleanup of older tickets.

## Flags

- `--dry-run` — report missing fields without setting them
- `--type` — set the Type field
- `--area` — set the Area field
- `--difficulty` — set the Difficulty field

## Exit Codes

- `0` — all fields already set, or values applied successfully
- `1` — missing fields detected (dry-run only)
- `2` — error

## Related

- [Script-Board-Stats](Script-Board-Stats) — identifies items with missing fields
