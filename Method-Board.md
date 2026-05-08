```text
board
```

Fetch fresh board data and produce a grouped ticket summary.

## Principle

Raw counts are not enough. This method interprets the board state in context: what changed, why it matters, and what the user might want to do next.

## Steps

1. Board maintenance.

   - Run `python scripts/board_maintenance.py` (schema guard).
   - If schema changes are detected, pause and offer to update scripts and documentation before proceeding.

2. Fetch fresh board data.

   - Run `python scripts/board_stats.py`.
   - Always re-fetch fresh data; do not reuse a cached JSON file from earlier in the session.

3. Verify schema before speaking.

   - Print and read aloud:
     - Sample item keys (to confirm schema shape).
     - Sample assignee, status, and type (to confirm field parsing).
   - Only proceed once field parsing is confirmed.

4. Report core counts.

   - Open bugs (type = bug, status not Done or Ready for Main).
   - Items needing specification (status = Todo or no status, without `specified` label).
   - Items assigned to you that are Todo without the `specified` label.
   - Items in In Progress.

5. Check Review items for stale PRs.

   - For each item in `Review` status, inspect its linked pull requests.
   - Query each PR: `gh pr view <number> --repo wainwmr/spem-player --json state,mergedAt`.
   - If any linked PR is `merged`, the ticket should be in **Ready for Main**, not **Review**. Report the stale status.
   - If any linked PR is `closed` with `mergedAt: null` (closed without merging), the board link is stale. This happens when a PR was bundled into another or abandoned. Suggest action: update the board item's linked PR to the replacement PR, or move the ticket back to **In Progress** if new work is needed.

6. Grouped ticket summary (consult Bob).

   Follow the consultation protocol in the dev-coach skill. The agent plays both roles.

   - **Kimi presents:** Summarise tickets that need the user's attention:
     - Unspecified items (Todo without `specified` label, ready to specify or not).
     - Assigned items (Todo without `specified` label).
     - Stale items (In Progress with no recent branch activity, Todo with `specified` label idle for two weeks, or Review with a closed linked PR).
   - **Bob responds** (clearly introduced, e.g. `**Bob:**`):
     - Whether any tickets share a root cause, files, or testing approach and should be bundled.
     - Whether any tickets should be prioritised over others.
   - **Kimi responds** to Bob — agreeing, disagreeing, or synthesising — before proceeding.
   - Present the ticket list in Bob's suggested groups.
   - Return the grouped summary to the caller (`method-startup.md`).

## Output format

Use short paragraphs, not bullet lists, where possible. Group related facts together.
