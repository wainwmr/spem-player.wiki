```text
resume work
```

Resume a previously paused work session. Claims the workspace, returns to
the feature branch, and reports the current state so work can continue.

## When to Use

Run `resume work` after `pause work` has been used to suspend a session.
The workspace lock must be free (or will be claimed once the current holder
releases it).

## Steps

1. Identify the branch to resume.

   - Read `temp/HANDOVER-CLAUDE.md` and look for a `## Paused Branch`
     section.
   - If found, extract the branch name from that section.
   - If not found, ask the user which branch to resume before continuing.

2. Check and report workspace state.

   ```console
   python scripts/workspace.py status
   ```

   Report the result to the user: free (proceeding) or held by another
   agent (will wait up to 5 minutes).

3. Claim the workspace.

   ```console
   python scripts/workspace.py claim <AGENT> <branch-name> work
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT).
   This command blocks until the workspace is free or the timeout expires.

   If the claim fails (exit 1): run `workspace status`, report who still
   holds it, and do not proceed.

4. Check out the feature branch.

   ```console
   git checkout <branch-name>
   ```

   If the checkout fails (branch not found), release the workspace and
   report to the user:

   ```console
   python scripts/workspace.py release
   ```

5. Report session state.

   - Run `git log --oneline -3` and show the top commits. If the most
     recent commit starts with `WIP:`, note that this is the save point
     from `pause work` — the WIP commit captures the state at pause time
     and does not need to be amended or squashed now (that happens at
     the end of the work session before publishing).
   - Run `git status --short` to confirm the working tree is clean.
   - Report the branch, the most recent commit, and confirm the workspace
     lock is held by this agent.

## WIP commit handling

The `WIP: work paused` commit is a save point, not a final commit. Before
publishing, it must be either:

- **Amended** into the preceding logical commit if the WIP changes belong
  to it, or
- **Committed normally** with a proper commit message if the WIP changes
  are a complete, standalone unit of work.

Do not publish a branch whose top commit starts with `WIP:`.
