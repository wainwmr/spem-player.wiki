# Script: cleanup_duplicates.py

Remove duplicate tickets from the GitHub Project board.

## Description

Fetches all items from the board, groups them by normalised title, and reports or removes duplicates. Default is dry-run mode. Underlying issues are never modified; only board items are removed.

## Usage

```console
python scripts/cleanup_duplicates.py [--confirm]
```

## When to Run

Periodically, or when you suspect duplicate issues on the board.

## Flags

- `--confirm` — actually remove duplicate tickets from the board

## Exit Codes

- `0` — no duplicates found, or removal complete
- `1` — duplicates require manual review

## Related

- [Script-Ticket](Script-Ticket) — creates tickets (potential source of duplicates)
