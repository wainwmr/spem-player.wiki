# Method: Startup

```text
startup
```text

Run project-specific startup checks for the Spem Player project.

## Steps

1. Check git state concisely.

   - `git status --short` for uncommitted changes.
   - `git log --oneline main..upstream/dev` for upstream commits not yet rebased.
   - `git log --oneline origin/main..main` for local commits not yet pushed.
   - `gh pr list --repo wainwmr/spem-player --state open` for open PRs.

2. Run `python scripts/sync_upstream.py`.

   - Fetch upstream and origin.
   - Report time elapsed since Mark's last commit on `upstream/dev`.
   - If the rebase produced conflicts, report them and stop.

3. Upstream intelligence.

   - Check for new commits on `upstream/dev` since the last session.
   - For each commit: print the title, explain if unclear, flag significance.
   - Significance categories: test infrastructure, build system, overlapping tickets, workflow documentation.
   - State any action required (rebase branch, update tooling, change commands).

4. Mark activity and PR intelligence.

   - Latest commit timestamp on `upstream/dev` (proxy for "last online").
   - Recent issues and PRs opened by Mark.
   - Review activity by Mark on the user's open PRs.
   - Status of open PRs. Run:
     ```console
     gh pr list --repo wainwmr/spem-player --state open --author wainwright1000 --json number,title,reviewDecision
     ```text
     Report any PR with `reviewDecision == CHANGES_REQUESTED`.
   - Summarise: when was Mark last active and what was he working on?

5. Delegate board intelligence to `tests-local/method-board.md`.

6. Synthesise what the user needs to know.

   - Combine findings from upstream intelligence, Mark/PR activity, and the board method.
   - Priority order:
     1. Actions required (rebase, tooling update, merge conflict).
     2. New upstream work that affects the user's tickets.
     3. PR status changes.
     4. New or stale tickets assigned to the user.
     5. Mark's recent activity (if unusual or relevant).
   - If nothing significant changed, say so in one sentence.
   - End with a concrete question or next-step suggestion.

7. Do not auto-assess, auto-specify, or auto-work on tickets without explicit user instruction.
