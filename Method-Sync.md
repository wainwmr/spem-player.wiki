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

2. Claim the workspace.

   First, check and report current state:

   ```console
   python scripts/lock.py status
   ```

   Then claim:

   ```console
   python scripts/lock.py claim <AGENT> <branch> --method sync --step "2 Claim"
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT) and
   `<branch>` with the current branch (`git branch --show-current`).
   If the claim fails (exit 1): run `workspace status`, report who holds it,
   and do not proceed.

3. Stash uncommitted changes if present.

   ```console
   python scripts/lock.py update <AGENT> --step "3 Stash" --from-step "2 Claim"
   ```

   - Record the hash of the current top stash (if any):
     `git rev-parse stash@{0} 2>$null` (PowerShell) or `git rev-parse stash@{0} 2>/dev/null` (Bash).

   - If uncommitted changes exist, push a uniquely identified stash:
     `git stash push -m "sync auto-stash"`.

   - Record the new top stash hash after pushing.

4. Rebase current branch onto `origin/main`.

   ```console
   python scripts/lock.py update <AGENT> --step "4 Rebase" --from-step "3 Stash"
   git rebase origin/main
   ```

5. Handle rebase failure. If rebase exits non-zero, print
   "Rebase failed. Conflicts detected." and the instructions
   `git rebase --continue` then restore the stash manually.
   **Stop immediately.** Do not push. Do not restore stash automatically.
   Exit with error.

6. Push to fork.

   ```console
   python scripts/lock.py update <AGENT> --step "6 Push to fork" --from-step "4 Rebase"
   git push --force-with-lease fork <branch>
   ```

   - This keeps your fork in sync. Skip this step if you no longer use the fork.
   - If the push fails, stop. Do not restore the stash until the push is resolved.
     Release the workspace manually once the issue is resolved.

7. Restore stashed changes only if we created one in step 3.

   ```console
   python scripts/lock.py update <AGENT> --step "7 Restore stash" --from-step "6 Push to fork"
   ```

   - Query `git stash list` and verify `stash@{0}` has the message `sync auto-stash`.
   - If it matches, pop it: `git stash pop stash@{0}`.
   - If it does not match (e.g. a pre-existing stash is now at `stash@{0}`), do not pop.
     Report: "Stash not restored: top of stash list does not match the auto-stash created in step 3."

   - If `git stash list` is empty, do nothing.

   After the stash restore completes (or if no stash was created), continue
   to step 8 before releasing the workspace.

8. Check `package-lock.json`.

   ```console
   python scripts/lock.py update <AGENT> --step "8 Check package-lock" --from-step "7 Restore stash"
   ```

   - After the rebase (step 4) and stash restore (step 7), check whether `package-lock.json` changed:
     `git diff --name-only HEAD@{1} HEAD | Select-String package-lock.json`

   - If it changed, run `npm install` to sync `node_modules` with the updated lockfile.
   - Report whether `npm install` was run.

   Then release the workspace:

   ```console
   python scripts/lock.py release
   ```

9. Report final branch position.

10. Back up local tooling.

    - Run `python C:/Users/Andrew/spem-tools/sync_tools.py --auto-commit --agent <AGENT_NAME> --called-from sync`
      where `<AGENT_NAME>` is CLAUDE, KIMI, or COPILOT depending on which agent you are.

    - If the command exits non-zero with a "Warning: 'sync_tools' is already claimed" message,
      another agent is running concurrently. Report this to the user and skip this step.

    - This is a safety net against laptop failure. It is idempotent; if `bye` already ran it,
      this step completes instantly.

    - Report whether changes were detected and committed.

11. Call `consequences`.

    Per `tests-local/method-consequences.md`. Walks what the rebase pulled
    in, surfaces actions / suggested actions / Mark activity, runs any
    auto-actions (currently `npm install` on package-lock change), and
    leaves `seen` advanced at the agent's judgement.

    Method chaining: proceed automatically. Do not ask for confirmation.

## Error handling

- **Rebase conflict:** Stop. Leave the auto-stash in place. User resolves manually.
- **Stash pop fails after successful rebase:** Stop. Report the stash reference. Do not continue.
- **Pre-existing stash at `stash@{0}` after rebase:** If step 7 detects that `stash@{0}` is not the auto-stash created in step 3, stop and report. Do not pop a stash you did not create.
- **Push fails:** Stop. Do not restore stash until push is resolved. Release the workspace manually once the push issue is resolved.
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
