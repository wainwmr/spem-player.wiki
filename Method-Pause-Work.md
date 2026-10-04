```text
pause work
```

Suspend an active work session: commit any work in progress, repoint to
the detached rest point, and release the workspace lock. Return later with the `resume`
command.

## Steps

### 1. Commit WIP

Stop any long-running local processes that would survive a handover
(`pnpm dev`, `pnpm preview`, `--watch` modes, Playwright UI).

Run `git status --short`. If the working tree is dirty:

```console
git add -A
git diff --cached --name-status
git diff --cached
git commit -m "WIP: <brief description of work in progress>"
```

Inspect the staged paths and content after `git add -A`. Remove unrelated or sensitive paths from the index before committing, leaving their worktree files in place.

The `WIP:` prefix marks the commit for amendment before publish. If the tree
is already clean, skip; do not create an empty commit.

### 2. Repoint to detached origin/main

```console
git checkout --detach origin/main
```

### 3. Release the lock

```console
python ~/.local/bin/lock.py release
```

`release` records the git state at the moment of release and is idempotent —
safe to run even if the lock is not held.
