```text
ticket-status
```

Report the current state of Mark's board.

## Steps

1. Run `python scripts/board_maintenance.py`.

   - This checks for schema changes against the local baseline.
   - If schema changes are detected, pause and offer to update scripts and
     documentation before proceeding.
   - During the pre-dependabot suppression window the script skips with a
     notice (exit 0); treat that as no-change. An error (exit 2) means the
     fetch failed; report it rather than proceeding on the old baseline.

2. Fetch fresh board data.

   - Run `python scripts/board_stats.py` (a fresh command run each time; its
     Perseus board cache may be up to 15 minutes old, which is the estate's
     freshness contract).
   - Do not reuse remembered output from earlier in the session.

3. Unspecified tickets.

   - List Todo tickets that do not have the `.WS1` label (the "Todo needing
     specification" set board_stats.py prints).
   - These need specification before work can start.
   - Report count and titles.

4. Your active work.

   - List tickets assigned to you that are not in Review or Done.
   - Report count and titles.

5. Review queue.

   - Count items currently in Review.
   - Report: "Review queue: N items."
   - Queue depth matters: `publish` step 7's gates run cheapest-first — the
     usage throttle, the soft Review WIP limit (work mode only), `expensive`
     batching, then the conflict gate on file overlap. The limit's purpose is
     Mark's single-merge CI cost, not merge difficulty (ARCH § PR parking
     lifecycle).

## Output format

Use short paragraphs, not bullet lists, where possible.
