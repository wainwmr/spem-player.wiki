```text
ticket-status
```

Report the current state of Mark's board.

## Steps

1. Run `python scripts/board_maintenance.py`.

   - This refreshes the local Review WIP limit and checks for schema changes.
   - If schema changes are detected, pause and offer to update scripts and
     documentation before proceeding.

2. Fetch fresh board data.

   - Run `python scripts/board_stats.py`.
   - Do not reuse cached data from earlier in the session.

3. Unspecified tickets.

   - List Todo tickets that are not assigned to Mark and do not have the
     `specified` label.
   - These need specification before work can start.
   - Report count and titles.

4. Your active work.

   - List tickets assigned to you that are not in Review or Done.
   - Report count and titles.

5. Review queue depth.

   - Count items currently in Review.
   - Read the WIP limit from the board baseline.
   - Report: "Review queue: N / limit M."
   - If N >= M: note that the queue is full; no new PRs should be opened until
     a slot clears.

## Output format

Use short paragraphs, not bullet lists, where possible.
