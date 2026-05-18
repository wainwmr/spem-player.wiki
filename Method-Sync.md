```text
report
sync [--push]
```

Synchronise with Mark's repository.

## report

Fetch upstream and report repository state. No mutation.

### Report steps

1. Pre-flight.

   - Verify `origin` and `fork` remotes exist.
   - Verify `gh` CLI is authenticated for github.com.
   - Verify current branch is not detached HEAD.
   - Report uncommitted changes if present.

2. Fetch.

   - `git fetch origin`
   - `git fetch fork`

3. Repository intelligence report.

   - Mark's commits on `origin/main` not yet in your branch:
     `git log --oneline HEAD..origin/main`
   - Your open PRs to Mark's repo with review status:
     `gh pr list --repo wainwmr/spem-player --state open --author @me --json number,title,updatedAt,reviewDecision`
     Flag any with `CHANGES_REQUESTED`.
   - Branch divergence against your fork:
     `git rev-list --left-right fork/main...main`
     Report commits ahead and behind.

4. Stop. Do not rebase, stash, or push.

## sync

Fetch upstream, report state, and mutate: stash, rebase, push, restore.

### Sync steps

1. Run `report` (steps 1-3 above).

2. Stash uncommitted changes if present.

   - Record the hash of the current top stash (if any):
     `git rev-parse stash@{0} 2>$null` (PowerShell) or `git rev-parse stash@{0} 2>/dev/null` (Bash).
   - If uncommitted changes exist, push a uniquely identified stash:
     `git stash push -m "sync auto-stash"`.
   - Record the new top stash hash after pushing.

3. Rebase current branch onto `origin/main`: `git rebase origin/main`.

4. Handle rebase failure. If rebase exits non-zero, print
   "Rebase failed. Conflicts detected." and the instructions
   `git rebase --continue` then restore the stash manually.
   **Stop immediately.** Do not push. Do not restore stash automatically.
   Exit with error.

5. Push to fork: `git push --force-with-lease fork <branch>`.
   - This keeps your fork in sync. Skip this step if you no longer use the fork.

6. Restore stashed changes only if we created one in step 2.

   - Query `git stash list` and verify `stash@{0}` has the message `sync auto-stash`.
   - If it matches, pop it: `git stash pop stash@{0}`.
   - If it does not match (e.g. a pre-existing stash is now at `stash@{0}`), do not pop.
     Report: "Stash not restored: top of stash list does not match the auto-stash created in step 2."
   - If `git stash list` is empty, do nothing.

7. Check `package-lock.json`.

   - After the rebase (step 3) and stash restore (step 6), check whether `package-lock.json` changed:
     `git diff --name-only HEAD@{1} HEAD | Select-String package-lock.json`
   - If it changed, run `npm install` to sync `node_modules` with the updated lockfile.
   - Report whether `npm install` was run.

8. Report final branch position.

9. Back up local tooling.

    - Run `python ~/spem-tools/sync_tools.py --auto-commit --agent <AGENT_NAME>`
      where `<AGENT_NAME>` is CLAUDE, KIMI, or COPILOT depending on which agent you are.
    - If the command exits non-zero with a "Warning: 'sync_tools' is already claimed" message,
      another agent is running concurrently. Report this to the user and skip this step.
    - This is a safety net against laptop failure. It is idempotent; if `bye` already ran it,
      this step completes instantly.
    - Report whether changes were detected and committed.

## Error handling

- **Rebase conflict:** Stop. Leave the auto-stash in place. User resolves manually.
- **Stash pop fails after successful rebase:** Stop. Report the stash reference. Do not continue.
- **Pre-existing stash at `stash@{0}` after rebase:** If step 6 detects that `stash@{0}` is not the auto-stash created in step 2, stop and report. Do not pop a stash you did not create.
- **Push fails:** Stop. Do not restore stash until push is resolved.
- **Detached HEAD:** Refuse to proceed.

## Item capture

After the sync is complete, review the session for process gaps before deciding whether any item is needed.

### Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: unexpected divergence, conflict resolution issues, or tooling failures.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether any finding warrants retooling a script, method, or skill.

The agent translates Bob's recommendations into concrete actions:

- One-off glitches → record in the handover document only; no persistent item.
- Repeatable process gaps → create a Workbench item via `python scripts/workbench.py add "<title>" --type Meta --source method-sync`.

### Decision gate

Create a Workbench item **only** if the session reveals a tool, script, or method that needs retooling. An item is a todo, not a historical record. The goal is zero open items.

If no retooling is needed, write a brief note in the handover document and move on.

If a persistent item is needed, run `python scripts/workbench.py add "<title>" --type Meta --source method-sync --body <body>`. See `tests-local/method-item.md` for the procedure.
