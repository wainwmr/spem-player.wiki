# Script: ticket.py

Create a ticket on the Spem Player GitHub Project board.

## Description

Creates a GitHub issue, adds it to the project board, sets Status to Todo, and optionally sets Type and Area.

## Usage

```console
python scripts/ticket.py "Title of the ticket" [--type bug|feature|tech debt] [--area <area>] [--body <text>|--body-file <path>]
```

## When to Run

When you want to add a new item manually.

## Flags

- `--type` — ticket type (bug, feature, tech debt)
- `--area` — ticket area (e.g. UI, Score, Canvas)
- `--body` — ticket body text
- `--body-file` — path to a file containing the ticket body (UTF-8)

## Exit Codes

- `0` — ticket created and added to board
- `1` — issue created but not added to board

## Related

- [Method-Ticket](Method-Ticket) — the human-facing command
- [Script-Cleanup-Duplicates](Script-Cleanup-Duplicates) — removes duplicates created by mistakes
