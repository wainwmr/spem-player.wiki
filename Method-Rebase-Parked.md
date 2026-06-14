```text
rebase-parked
```

Rebase all parked feature branches onto the current `origin/main`, squashing
messy commit sequences where appropriate, so that branches are ready for Mark
when the review queue opens.

Only parked branches are rebased (those in the Workbench with an associated
branch but no open PR). Branches currently in Review are left alone — rebasing
mid-review shifts line anchors for Mark's comments and re-triggers GitHub
notifications.

<!-- markdownlint-disable MD007 MD029 -->

## End-of-step checkpoints (T18)

Every numbered step ends with a checkpoint — its last action is

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "<n-1 Title>" --to-step "<n Title>"
```

Run entry and loop re-entry use the re-init form (`--step "<n Title>"`, no
`--from-step`/`--to-step`).

**Two-call rule for shared-state steps.** The push in step 3d and the
conflict-resolution pushes in step 5 touch shared state (origin refs). These
steps make **two** calls: a **claim at the step's start** (wrapping the shared
mutation), and the **checkpoint at the step's end**. Check the claim's exit code
before mutating.

**On failure, do not checkpoint.** If a step fails part-way (rebase conflict,
push rejected), do **not** run its checkpoint. Fix and re-run, or skip to the
next branch and revisit in step 5.

**Lockless local steps.** Fetch, branch inspection, checkout, rebase, squash,
and repointing to the detached rest point are local work in your isolated worktree and need no lock.

## Steps

### 0. Pre-flight

- Check the working tree: `git status --short`. If dirty, stop and ask the
  user whether to stash, commit, or abort. Do not proceed with a dirty tree.
- Check and report current lock state:

  ```console
  python ~/.local/bin/lock.py status
  ```

- Confirm you are at rest (detached at `origin/main`): `git rev-parse --abbrev-ref HEAD` prints `HEAD`.
- Record the starting state in the handover document.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --step "0 Pre-flight"
```

### 1. Fetch and repoint the detached rest point

```console
git fetch origin
git checkout --detach origin/main
```

`git fetch` updates the remote-tracking ref (`origin/main`); `git checkout
--detach origin/main` repoints your detached rest HEAD onto the fresh
snapshot, so any tooling that reads the worktree sees current state rather
than stale data. There is no home branch to advance — at rest the worktree
*is* `origin/main` — and the clean-tree check in step 0 guarantees no local
work is at risk.

Do not proceed to branch inspection until both commands are complete.
All downstream `origin/main` comparisons depend on this fresh state.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "0 Pre-flight" --to-step "1 Fetch and repoint"
```

### 2. Identify parked branches

Run `python scripts/branch_tidy.py` and collect the branches listed
under **Parked**. These are the candidates for this session. (This is **not** a
dry run: `branch_tidy.py` auto-deletes branches whose PR has merged and flags
anomalies by default, which is intended; pass `--dry-run` only for a preview.)

For each parked branch, run:

```console
git log origin/main..<branch> --oneline
```

Record the commit list in the handover document. Categorise each branch:

- **Clean** — one commit, or multiple commits that are each a coherent
  standalone change. Rebase only.
- **Squash candidate** — multiple commits that together form one logical
  change: iterative fixes, "fix the fix" sequences, or commits that would
  read as noise in Mark's review history (e.g. "fix typo", "address lint").

Apply the categorisation and act on it: squash the squash candidates without
pausing for approval. Report what you squashed in the closing summary so the
decision is visible after the fact.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "1 Fetch and repoint" --to-step "2 Identify parked branches"
```

### 3. For each parked branch (in order)

Repeat this step for each branch. Record the outcome in the handover
document as you go.

#### 3a. Checkout

```console
git checkout <branch>
```

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "2 Identify parked branches" --to-step "3a Checkout <branch>"
```

On subsequent branches, use the re-init form:

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --step "3a Checkout <branch>"
```

#### 3b. Rebase

```console
git rebase origin/main
```

Rebase **before** squashing. If the branch is significantly behind
`origin/main`, `git reset --soft origin/main` on the un-rebased branch
captures the diff between current `main` and the old branch state,
which includes reversals of every upstream change merged since the
branch diverged. A clean rebase first guarantees the squash captures
only the branch's own work.

If the rebase exits non-zero:

- Note the conflict in the handover document.
- Run `git rebase --abort` to restore the branch to its pre-rebase state.
- Skip the squash step and proceed to step 3e. Do not leave the repo
  in a mid-rebase state.
- The branch will be revisited in step 5 (walkthrough resolution).

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3a Checkout <branch>" --to-step "3b Rebase <branch>"
```

#### 3c. Squash (if a squash candidate in Step 2)

```console
git reset --soft origin/main
git commit -m "<agreed commit message>"
```

Use `git reset --soft origin/main` rather than interactive rebase — it
collapses all branch commits into a single staged change and creates
one clean commit. Because step 3b already rebased the branch onto
`origin/main`, the soft-reset captures only the branch's own changes,
not upstream history. The commit message should follow the
conventional commit format used by the project (`feat:`, `fix:`,
`docs:`, `build:`, etc.).

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3b Rebase <branch>" --to-step "3c Squash <branch>"
```

#### 3d. Push

Claim the workspace for the shared-state mutation:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-parked --step "3d Push <branch>" --interval 1 --timeout 290
```

Then push (to **fork** — parked branches live on fork, never origin; see
ARCH § Origin carries live PRs):

```console
git push --force-with-lease fork <branch>
```

Release immediately after the push:

```console
python ~/.local/bin/lock.py release
```

`--force-with-lease` refuses if the remote branch has been updated since
your last fetch, preventing silent overwrites. If it fails, investigate
before retrying.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3c Squash <branch>" --to-step "3d Push <branch>"
```

(If squash was skipped in 3c, use the re-init form `--step "3d Push <branch>"`
instead: `--to-step` refuses the 3b->3d jump because the skipped 3c is not
adjacent.)

#### 3e. Repoint to detached origin/main and yield

```console
git checkout --detach origin/main
```

If the rebase in 3b failed, use the re-init form (3b was never recorded):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --step "3e Next branch"
```

Otherwise:

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3d Push <branch>" --to-step "3e Next branch"
```

If a queued peer is waiting and the remaining branches will take a while,
the queue-pressure line is your cue to `pause-work`. Then proceed to the
next branch.

### 4. Confirm at rest

Verify you are detached at `origin/main` (`git rev-parse --abbrev-ref HEAD` prints `HEAD`). Step 3e repoints to
detached `origin/main` after each branch, so this should always be true. If not, run
`git checkout --detach origin/main`.

If step 3 ran (branches were found):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3e Next branch" --to-step "4 Confirm at rest"
```

If no branches were found (step 3 did not run):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --step "4 Confirm at rest"
```

### 5. Conflict-resolution walkthrough (only if step 3 saw conflicts)

Claim the workspace once for the entire conflict-resolution cluster:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-parked --step "5 Resolve conflicts" --interval 1 --timeout 290
```

For each branch that aborted with conflicts during step 3, in order:

1. Restart the rebase:
   `git checkout <branch>; git rebase origin/main`.
2. Read both sides of each conflicting hunk — what the parked branch
   intended (commit + diff) versus what `origin/main` now has.
3. **If a sensible resolution is obvious — including semantic ones —
   apply it and report**: show both sides and the edit you made so the
   user can spot-check. The user prefers a recommendation already
   applied to a puzzle to solve. Bias toward action.
4. **Only if the conflict is genuinely ambiguous** (semantic
   incompatibility, two equally plausible readings), surface it
   briefly and wait for direction.
5. Finish: `git diff --check`, `git rebase --continue` per hunk, then
   `git push --force-with-lease fork <branch>` (fork, not origin — parked
   branches live on fork). Repoint to detached `origin/main` and yield as in
   step 3e.

A branch left unresolved stays on its old base; note it in the step 6
report.

After all conflict branches are handled, release the workspace:

```console
python ~/.local/bin/lock.py release
```

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3e Next branch" --to-step "5 Resolve conflicts"
```

### 6. Report

Summarise in the handover document:

```markdown
## rebase-parked — YYYY-MM-DD HH:MM

| Branch | Squashed | Rebased | Conflicts | Resolved |
|--------|----------|---------|-----------|----------|
| andrew/297-help-icon | yes | yes | none | — |
| andrew/298-centre-playhead | no | yes | none | — |
```

Report to the user:

- Which branches were rebased cleanly.
- Which were squashed before rebasing.
- Which had conflicts and how each was handled (resolved in step 5
  with a one-line summary of the edit, or left for later with the
  conflicting file noted).
- Whether any branch was already up-to-date (no commits behind
  `origin/main` after rebase — rare but possible if the branch was
  rebased recently).

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "5 Resolve conflicts" --to-step "6 Report"
```

If step 5 did not run, use the re-init form `--step "6 Report"` instead:
`--to-step` refuses the 4->6 jump because the skipped step 5 is not adjacent.

## Error handling

- **Dirty working tree at Step 0:** Stop. Do not stash automatically. Ask
  the user.
- **Rebase conflict:** Abort the rebase, note the branch, continue to the
  next. Never leave the repo mid-rebase.
- **Push fails (`--force-with-lease` rejected):** Do not retry blindly.
  Run `git fetch fork` and inspect what changed on the remote branch
  before deciding whether to push.
- **Branch not found locally:** It may exist only on fork (pushed by
  another agent). Run `git checkout -t fork/<branch>` to track it, then
  proceed.
