```text
pause work
```

Safely suspend an active work session so another agent or the user can
take the workspace. Commits any uncommitted changes as a WIP save point,
returns to `main`, and releases the workspace lock.

## When to Use

Run `pause work` when you need to yield the workspace mid-session — for
example, to let another agent run `sync` or `publish`, or when handing
over to the user for manual git operations.

Do not use `pause work` as a substitute for `handover`. Use `handover`
at the end of a session; use `pause work` for a temporary mid-session
suspension when you intend to resume.

## Steps

1. Verify the working state.

   - Run `git branch --show-current`. If the result is `main` or empty
     (detached HEAD), stop and report — there is no work session to pause.
   - Record the current branch name. This is the branch to resume on.
   - Run `git status --short` to check for uncommitted changes.

2. Save uncommitted changes as a WIP commit (if any).

   If `git status --short` shows any changes (staged or unstaged):

   ```console
   git add -A
   git commit -m "WIP: work paused"
   ```

   If the working tree is already clean, skip this step. Do not create an
   empty commit.

3. Record the paused branch in the handover document.

   Append or update a `## Paused Branch` section in
   `temp/HANDOVER-CLAUDE.md`:

   ```text
   ## Paused Branch

   Branch: <branch-name>
   Paused: <YYYY-MM-DD HH:MM>
   WIP commit: <yes — run git log -1 to confirm> | <no — tree was clean>
   ```

4. Return to `main`.

   ```console
   git checkout main
   ```

5. Release the workspace lock.

   ```console
   python scripts/workspace.py release
   ```

   This is idempotent — safe to run even if the lock was not held.

6. Report to the user.

   Confirm:

   - Branch paused and the name of the branch.
   - Whether a WIP commit was created (and its hash if so).
   - Workspace lock released.
   - What `resume work` will do when the session resumes.
