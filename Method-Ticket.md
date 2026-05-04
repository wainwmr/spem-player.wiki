# Method: Ticket Creation

```text
ticket <title> [--type bug|todo|hack|build] [--area <area>] [--body <text>|--body-file <path>]
```

Create a new ticket on the board. The agent runs `scripts/ticket.py`.
Creates issue, adds to board, sets Status to **Todo**.

## Body Passing

For tickets with long or complex bodies (code snippets, non-ASCII characters, or markdown formatting), write the body to a temporary file and use `--body-file` instead of `--body`. This avoids PowerShell encoding issues. `Get-Content` without `-Encoding UTF8` reads files as cp1252 on Windows, corrupting UTF-8 characters such as en-dashes into mojibake.

Preferred pattern:

```console
python scripts/ticket.py "Title" --type bug --area UI --body-file temp/ticket-body.md
```

Deprecated pattern (only for short ASCII bodies):

```console
python scripts/ticket.py "Title" --type bug --area UI --body "$(Get-Content temp/file.md -Encoding UTF8 -Raw)"
```

## Duplicate Scan

For **bug** tickets, the agent first runs an early duplicate scan on open board items (status not Done, not Ready for Main), matching on file name, function name, and symptom keywords. Threshold is conservative; a shared file name alone is not enough. If an obvious duplicate is found, the agent reports it and asks whether to add a comment to the existing ticket instead. If no duplicate is found, the ticket is created as normal.

For **todo**, **hack**, and **build** tickets, the agent creates the ticket immediately without a duplicate scan.
