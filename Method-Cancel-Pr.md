```text
cancel-pr <pr-number-or-ticket>
```

Take work **out of Review** by cancelling its open PR and returning the ticket to
In Progress, so the branch waits **parked** rather than burning Netlify
deploy-previews and CI on every push (an open PR keeps both firing). The branch
is **preserved locally**; only the origin head and the PR itself go. A later
`publish` re-parks it, pushing to fork then. Use this, not a silent close, when a
PR must come back for rework or to clear the Review queue.

`cancel-pr` does **not** re-spec or re-work. It hands back at In Progress on the
branch; invoke `specify` / `work` / `publish` next as needed.

**Lock discipline.** Only the origin-head delete (step 3) mutates shared state and
claims the workspace lock. The PR close, the comment, the board move, and the
label edits are item-scoped and lock-free.

**End-of-step checkpoints (T18).** Every numbered step ends with

```console
python ~/.local/bin/lock.py update <AGENT> --method cancel-pr --from-step "<n-1 Title>" --to-step "<n Title>"
```

Step 1 uses the re-init form (`--step "1 Pre-flight"`, no `--from-step`).
`--method cancel-pr` is required so the call records with no lock held; steps 1,
2, 4, and 5 are lockless, step 3 holds the lock only around the push. On a failed
step, do not checkpoint — fix and re-run.

## Steps

### 1. Pre-flight

Resolve the PR from the argument (a PR number, or the ticket's open PR), and
validate it as `redo-pr` step 1 does:

- It is **ours** — head `andrew/NNN-...` on `wainwmr/spem-player` — and maps to
  ticket `NNN`.
- It is **OPEN**. If it is already closed or merged, **stop and report**
  ("nothing to cancel"): the open-only guard is the whole point of this method.
- `git status --short` is clean. Note the branch name and `NNN`.

```console
python ~/.local/bin/lock.py update <AGENT> --method cancel-pr --step "1 Pre-flight"
```

### 2. Withdraw and close the PR

Post a brief, **signed** withdrawal comment — the PR is being cancelled and the
ticket returned to In Progress for rework or queue management — then close it:

```console
python "$USERPROFILE/.local/bin/gh_safe_post.py" issue-comment --repo wainwmr/spem-player <PR> <comment-file>
gh pr close <PR> --repo wainwmr/spem-player
```

Item-scoped; no lock.

```console
python ~/.local/bin/lock.py update <AGENT> --method cancel-pr --from-step "1 Pre-flight" --to-step "2 Withdraw and close"
```

### 3. Drop the origin head (the only locked step)

Remove the origin head so `origin` lists live PRs only (`ARCH.md` § Origin
carries live PRs; parked branches live on fork). This mutates an origin ref, so
claim the lock around just the push:

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method cancel-pr --step "3 Drop origin head" --interval 1 --timeout 290
git push origin --delete <branch>
python ~/.local/bin/lock.py release
```

Do **not** delete the local branch, and do **not** push to fork here — `publish`
pushes to fork when the reworked branch re-parks (one fork push, not two). The
local branch is the preserved work.

```console
python ~/.local/bin/lock.py update <AGENT> --method cancel-pr --from-step "2 Withdraw and close" --to-step "3 Drop origin head"
```

### 4. Return the ticket to In Progress

```console
python scripts/op.py --agent <AGENT> board-move <NNN> --to "In Progress"
python scripts/ws.py set <NNN>
```

`board-move` is item-scoped; `ws set` repaints the spine to `.WS2` from ground
truth (a branch with no open PR). Then remove whichever of `ready` and `parked`
are present — the ticket is active In Progress work now, neither ready nor parked
until it is re-published; `publish-park` re-adds them when the reworked branch
re-parks (`ready` must mean genuinely-ready, not was-ready-before-we-reopened-it):

```console
gh issue edit <NNN> --repo wainwmr/spem-player --remove-label "ready" --remove-label "parked"
```

```console
python ~/.local/bin/lock.py update <AGENT> --method cancel-pr --from-step "3 Drop origin head" --to-step "4 Return to In Progress"
```

### 5. Repoint and hand off

```console
git checkout --detach origin/main
```

This leaves the worktree lock-free at its detached rest point, the ticket In
Progress on its local branch. Report what was cancelled and that the next move is
the user's: `specify` (if the scope changed), then `work`, then `publish`.

**Report PCDs** for any material call (for example, cancelling rather than
leaving the PR open), and run the brief retrospective as the other workflow
methods do.

```console
python ~/.local/bin/lock.py update <AGENT> --method cancel-pr --from-step "4 Return to In Progress" --to-step "5 Repoint and hand off"
```
