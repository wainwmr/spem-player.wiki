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

## Steps

### 0. Pre-flight

- Check the working tree: `git status --short`. If dirty, stop and ask the
  user whether to stash, commit, or abort. Do not proceed with a dirty tree.
- Claim the workspace. First, check and report current state:

  ```console
  python ~/.local/bin/lock.py status
  ```

  Then claim:

  ```console
  python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-parked --step "0 Pre-flight"
  ```

  Replace `<AGENT>` with your agent name (CLAUDE, KIMI, COPILOT, VERA, TELE, or ZIMI).
  If the claim fails (exit 1): run `workspace status`, report who holds it,
  and do not proceed.
- Confirm you are on your home branch (`<AGENT>`): `git branch --show-current`.
- Record the starting state in the handover document.

### 1. Fetch and fast-forward your home branch

```console
git fetch origin
git merge --ff-only origin/main
```

`git fetch` updates the remote-tracking ref (`origin/main`) but does **not**
move your home branch. Fast-forwarding your home branch to `origin/main`
keeps it current, so any tooling that reads it sees fresh state rather than
stale data. The `--ff-only` flag refuses if a non-fast-forward would be
required, which guards against accidentally merging local work; on a
clean rebase-parked entry there should be no local commits on your home branch.

Do not proceed to branch inspection until both commands are complete.
All downstream `origin/main` comparisons depend on this fresh state.

### 2. Identify parked branches

Run `python scripts/branch_tidy.py` (dry run) and collect the branches listed
under **Parked**. These are the candidates for this session.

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

### 3. For each parked branch (in order)

Repeat this step for each branch. Record the outcome in the handover
document as you go.

#### 3a. Checkout

```console
python ~/.local/bin/lock.py update <AGENT> --step "3a Checkout <branch>" --from-step "0 Pre-flight" --to-step "3a Checkout <branch>"
git checkout <branch>
```

(On the first branch, `--from-step` is `"0 Pre-flight"`. On
subsequent branches, the prior loop iteration ended with step 3e, so
`--from-step` is `"3e Next branch"`.)

#### 3b. Rebase

```console
python ~/.local/bin/lock.py update <AGENT> --step "3b Rebase <branch>" --from-step "3a Checkout <branch>" --to-step "3b Rebase <branch>"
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

#### 3c. Squash (if a squash candidate in Step 2)

```console
python ~/.local/bin/lock.py update <AGENT> --step "3c Squash <branch>" --from-step "3b Rebase <branch>" --to-step "3c Squash <branch>"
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

#### 3d. Push

```console
python ~/.local/bin/lock.py update <AGENT> --step "3d Push <branch>" --from-step "3c Squash <branch>" --to-step "3d Push <branch>"
git push --force-with-lease origin <branch>
```

(If squash was skipped in 3c, use `--from-step "3b Rebase <branch>"`
instead.)

`--force-with-lease` refuses if the remote branch has been updated since
your last fetch, preventing silent overwrites. If it fails, investigate
before retrying.

#### 3e. Return to your home branch and yield

Return to your home branch:

```console
git checkout <AGENT>
```

If more branches remain, update the step so peers can see your progress
through the loop:

```console
python ~/.local/bin/lock.py update <AGENT> --step "3e Next branch" --from-step "3d Push <branch>" --to-step "3e Next branch"
```

`update --step` is an in-place label update; it does not yield. Peers
see you advance and the T18 gate records the transition. If a queued
peer is waiting and the remaining branches will take a while, the
queue-pressure line is your cue to `pause-work`. Then proceed to the
next branch.

### 4. Confirm on your home branch

Verify you are on your home branch (`git branch --show-current`). Step 3e returns to
your home branch (`<AGENT>`) after each branch, so this should always be true. If not, run
`git checkout <AGENT>`.

### 5. Conflict-resolution walkthrough (only if step 3 saw conflicts)

For each branch that aborted with conflicts during step 3, in order:

1. Reclaim the lock (the prior step depends on whether the loop in
   step 3 ran to completion; pass `--from-step "3e Next branch"` if
   step 3 produced conflicts mid-loop, otherwise the prior step is
   whichever ran last):
   `python ~/.local/bin/lock.py update <AGENT> --step "5 Resolve <branch>" --from-step "3e Next branch" --to-step "5 Resolve <branch>"`.
2. Restart the rebase:
   `git checkout <branch>; git rebase origin/main`.
3. Read both sides of each conflicting hunk — what the parked branch
   intended (commit + diff) versus what `origin/main` now has.
4. **If a sensible resolution is obvious — including semantic ones —
   apply it and report**: show both sides and the edit you made so the
   user can spot-check. The user prefers a recommendation already
   applied to a puzzle to solve. Bias toward action.
5. **Only if the conflict is genuinely ambiguous** (semantic
   incompatibility, two equally plausible readings), surface it
   briefly and wait for direction.
6. Finish: `git diff --check`, `git rebase --continue` per hunk, then
   `git push --force-with-lease origin <branch>`. Return to your home
   branch and yield as in step 3e.

A branch left unresolved stays on its old base; note it in the step 6
report.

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

Release the workspace:

```console
python ~/.local/bin/lock.py release
```

## Error handling

- **Dirty working tree at Step 0:** Stop. Do not stash automatically. Ask
  the user.
- **Rebase conflict:** Abort the rebase, note the branch, continue to the
  next. Never leave the repo mid-rebase.
- **Push fails (`--force-with-lease` rejected):** Do not retry blindly.
  Run `git fetch origin` and inspect what changed on the remote branch
  before deciding whether to push.
- **Branch not found locally:** It may exist only on origin (pushed by
  another agent). Run `git checkout -t origin/<branch>` to track it, then
  proceed.
