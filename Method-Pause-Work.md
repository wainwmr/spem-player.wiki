```text
pause work
```

Safely suspend an active work session. Commits any uncommitted changes as a
WIP save point, returns to `main`, and releases the workspace lock.

Use `reopen NNN` to return to the branch later (followed by `publish NNN` if
ready, or manual work if changes are still needed).

## Steps

0. Record the current branch in the handover document.

   Run `git branch --show-current`. Write to the handover document:

   ```text
   ## Paused Branch
   <branch-name> — paused <timestamp>
   ```

1. Commit any uncommitted changes.

   Run `git status --short`. If the working tree is dirty:

   ```console
   git add -A
   git commit -m "WIP: <brief description of work in progress>"
   ```

   Use a meaningful message prefixed with `WIP:` so it is easy to identify
   and amend before publish. If the tree is already clean, skip. Do not
   create an empty commit.

2. Return to `main`.

   ```console
   git checkout main
   ```

3. Release the workspace lock.

   ```console
   python scripts/lock.py release
   ```

   This is idempotent — safe to run even if the lock is not held.
