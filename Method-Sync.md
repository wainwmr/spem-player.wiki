```text
report
sync [--push]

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

2. Confirmation gate.

   - If Mark has new commits, list them and ask whether to proceed.
   - If your branch is ahead of origin, warn that force-push will rewrite history.
   - If any PR has `CHANGES_REQUESTED`, warn that new work may conflict with pending fixes.
   - If uncommitted changes exist, confirm they will be stashed.

3. Stash uncommitted changes if present.

   - Record the hash of the current top stash (if any):
     `git rev-parse stash@{0} 2>$null` (PowerShell) or `git rev-parse stash@{0} 2>/dev/null` (Bash).
   - If uncommitted changes exist, push a uniquely identified stash:
     `git stash push -m "sync auto-stash"`.
   - Record the new top stash hash after pushing.

4. Rebase current branch onto `origin/main`: `git rebase origin/main`.

5. Handle rebase failure. If rebase exits non-zero, print
   "Rebase failed. Conflicts detected." and the instructions
   `git rebase --continue` then restore the stash manually.
   **Stop immediately.** Do not push. Do not restore stash automatically.
   Exit with error.

6. Push to fork: `git push --force-with-lease fork <branch>`.
   - This keeps your fork in sync. Skip this step if you no longer use the fork.

7. Restore stashed changes only if we created one in step 3.

   - Query `git stash list` and verify `stash@{0}` has the message `sync auto-stash`.
   - If it matches, pop it: `git stash pop stash@{0}`.
   - If it does not match (e.g. a pre-existing stash is now at `stash@{0}`), do not pop.
     Report: "Stash not restored: top of stash list does not match the auto-stash created in step 3."
   - If `git stash list` is empty, do nothing.

8. Check `package-lock.json`.

   - After the rebase (step 4) and stash restore (step 7), check whether `package-lock.json` changed:
     `git diff --name-only HEAD@{1} HEAD | Select-String package-lock.json`
   - If it changed, run `npm install` to sync `node_modules` with the updated lockfile.
   - Report whether `npm install` was run.

9. Report final branch position.

10. Back up local tooling.

    - Run `python ~/spem-tools/sync_tools.py --auto-commit`.
    - This is a safety net against laptop failure. It is idempotent; if `bye` already ran it, this step completes instantly.
    - Report whether changes were detected and committed.

## Error handling

- **Rebase conflict:** Stop. Leave the auto-stash in place. User resolves manually.
- **Stash pop fails after successful rebase:** Stop. Report the stash reference. Do not continue.
- **Pre-existing stash at `stash@{0}` after rebase:** If step 7 detects that `stash@{0}` is not the auto-stash created in step 3, stop and report. Do not pop a stash you did not create.
- **Push fails:** Stop. Do not restore stash until push is resolved.
- **Detached HEAD:** Refuse to proceed.

## Adjustment capture

After the sync is complete, review the session for process gaps before deciding whether any adjustment is needed.

### Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: unexpected divergence, conflict resolution issues, or tooling failures.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether any finding warrants retooling a script, method, or skill.

Kimi translates Bob's recommendations into concrete actions:

- One-off glitches → record in the handover document only; no persistent adjustment.
- Repeatable process gaps → create an adjustment document in `scripts/adjustments/YYYY-MM-DD-sync-<topic>.md` and append to `scripts/ADJUSTMENTS.md`.

### Decision gate

Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

If no retooling is needed, write a brief note in the handover document and move on.

If a persistent adjustment is needed, write the adjustment document to `scripts/adjustments/YYYY-MM-DD-sync-<topic>.md`. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.
