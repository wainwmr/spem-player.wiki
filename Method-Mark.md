```text
mark
```

Report Mark's recent activity in detail.

## Principle

This is not a dashboard of raw data. It is a briefing: what Mark has been doing, when he was last active, and what it means for your work.

## Steps

1. Last seen.

   - `git log origin/main -1 --format="%H %ci %s"`
   - Report the **exact time** of Mark's last commit and **what the commit was**.
   - Calculate elapsed time since that commit using the current system time. Do not use cached or assumed times. Run `[System.DateTime]::Now` for local time.
   - If less than 4 hours: "Mark was active this morning/afternoon. Last commit at HH:MM: <commit message>."
   - If 4-12 hours: "Mark was active earlier today. Last commit at HH:MM: <commit message>."
   - If 12-24 hours: "Mark was active yesterday. Last commit at HH:MM: <commit message>."
   - If more than 24 hours: report exact hours elapsed and the last commit message.

2. Fast path.

   - If Mark has no commits in the last 48 hours, no recent issues, no recent PRs, and no review activity on your open PRs, output one sentence and stop.
   - Example: "Mark has not been active in the last 48 hours. No review activity on your PRs."

3. His commits.

   - `git log origin/main --since="48 hours ago" --oneline`
   - For each commit: state what it does in plain language.
   - Flag significance: test infrastructure, build system, overlapping tickets, workflow documentation.
   - Note any commits that touch files you are also working on.

4. His issues.

   - `python scripts/op.py --agent <AGENT> perseus issues --repo wainwmr/spem-player --author wainwmr --state all` (take the 10 most recent)
   - Report recently opened or closed issues.
   - Note any that overlap with your tickets.

5. His PRs.

   - `python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --author wainwmr --state all` (take the 10 most recent)
   - Report recently opened or merged PRs.

6. Review activity on your PRs.

   - `python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open --author wainwright1000`
   - For each open PR: state review status.
   - If `CHANGES_REQUESTED`: quote or summarise the feedback and note required action.
   - If `APPROVED`: note that it is waiting for merge.
   - If no decision: note that it is awaiting review.

7. Synthesise.

   - What time of day has Mark been working?
   - What area of the codebase is he focused on?
   - Is he in review mode or coding mode?
   - Does any of his activity require action from you (rebase, respond to feedback, avoid conflicting files)?
   - End with a concrete question or suggestion.
