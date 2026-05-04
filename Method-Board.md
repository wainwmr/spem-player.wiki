# Method: Board

```text
board
```text

Fetch fresh board data and produce an intelligent summary.

## Principle

Raw counts are not enough. This method interprets the board state in context: what changed, why it matters, and what the user might want to do next.

## Steps

### 1. Fetch fresh data

- Run `python scripts/board_maintenance.py` (schema guard).
- Run `python scripts/board_stats.py`.
- Run `python scripts/sync_upstream.py --fetch-only` if not already fetched this session.

  If `sync_upstream.py` does not support `--fetch-only`, run `git fetch upstream` and `git fetch origin` directly.

### 2. Verify schema before speaking

- Print and read aloud:
  - Sample item keys from `board_stats.py` output.
  - Sample assignee, status, and type.

  Only proceed once field parsing is confirmed.

### 3. Report core counts

- Open bugs (type = bug, status not Done or Ready for Main).
- Items needing specification (status = Todo or no status).
- Items assigned to you that are Todo or Specified.
- Items in In Progress.

### 4. Upstream intelligence

Check for new commits on `upstream/dev` since the user's last known base.

- Run `git log --oneline <user-last-base>..upstream/dev` or, if no recorded base, `git log --oneline --since="7 days ago" upstream/dev`.
- For each commit:
  - Print the title.
  - If the title is unclear, read the diff or commit body and explain what changed.
  - Flag significance for the user:
    - Test infrastructure changes (new browsers, new test commands, CI changes).
    - Build system changes (new dependencies, changed scripts).
    - Code changes that overlap with the user's assigned tickets.
    - Documentation changes that affect the user's workflow.
- If any commit requires action from the user (e.g. rebase a branch, update local tooling, change test commands), state the action explicitly.

### 5. Mark activity

Report what Mark has been doing beyond the commit list.

- Latest commit timestamp on `upstream/dev` (proxy for "last online").
- Recent issues or PRs opened by Mark (`gh issue list --author wainwmr --repo wainwmr/spem-player --state all --limit 10` and `gh pr list --author wainwmr --repo wainwmr/spem-player --state all --limit 10`).
- Recent review activity by Mark on the user's open PRs (`gh pr list --repo wainwmr/spem-player --state open --author @me`, then check reviews).
- Summarise: when was Mark last active, and what was he working on?

### 6. Ticket intelligence

Summarise tickets that need the user's attention.

- **Unspecified items:** List Todo items. For each, state whether it has Type, Area, and Difficulty defined. Flag which are ready to specify.
- **Assigned items:** List the user's Todo and Specified items. Group by theme if possible (e.g. input handling, playback state, build scripts).
- **Stale items:** Flag any In Progress item that has no recent commit activity on its branch, or any Specified item that has been idle for more than two weeks.

### 7. Consult Bob on groupings

Before presenting the final summary, ask Bob:

- "Here are the assigned tickets: [list]. Do you see any that share a root cause, files, or testing approach and should be bundled?"
- "Are there any tickets here that should be prioritised over others?"

Incorporate Bob's view into the summary.

### 8. PR intelligence

Report the status of open PRs.

- List each open PR: title, branch, age, review status.
- If a PR was merged or closed since the last session, report the change.
- If Mark has left review comments, summarise them.
- Flag PRs that are old (more than one week) and may need a nudge.

### 9. Decide what the user needs to know

Filter the above into a concise narrative. Priority order:

1. Actions required (rebase needed, tooling update, merge conflict).
2. New upstream work that affects the user's tickets.
3. PR status changes.
4. New or stale tickets assigned to the user.
5. Mark's recent activity (if unusual or relevant).

If nothing significant changed, say so in one sentence.

## Output format

Use short paragraphs, not bullet lists, where possible. Group related facts together. End with a concrete question or next-step suggestion rather than an open-ended "anything else?"
