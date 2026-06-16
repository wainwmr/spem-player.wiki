```text
ticket-status
```

Report the current state of Mark's board.

## Steps

1. Run `python scripts/board_maintenance.py`.

   - This checks for schema changes against the local baseline.
   - If schema changes are detected, pause and offer to update scripts and
     documentation before proceeding.

2. Fetch fresh board data.

   - Run `python scripts/board_stats.py`.
   - Do not reuse cached data from earlier in the session.

3. Unspecified tickets.

   - List Todo tickets that are not assigned to Mark and do not have the
     `.WS1` (or legacy `specified`) label.
   - These need specification before work can start.
   - Report count and titles.

4. Your active work.

   - List tickets assigned to you that are not in Review or Done.
   - Report count and titles.

5. Review queue.

   - Count items currently in Review.
   - Report: "Review queue: N items."
   - Mark's constraint is merge difficulty, not queue depth — the queue is
     never "full". `publish` step 7 (conflict gate) decides whether a new PR
     can join based on file overlap, not count.

## Output format

Use short paragraphs, not bullet lists, where possible.
