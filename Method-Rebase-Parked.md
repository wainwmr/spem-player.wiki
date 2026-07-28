```text
rebase-parked
```

Rebase all parked feature branches onto the current `origin/main`, squashing
messy commit sequences where appropriate, so that branches are ready for Mark
when the review queue opens.

This is the judgment half of the parking freshening pipeline. The autonomous
park-sweep's mechanical half (`scripts/rebase_all_parked.py`) keeps each parked
branch's local copy current between manual runs, conflict-flagging failures and
auto-clearing resolved conflicts. This method handles the judgment work the
mechanical half cannot do: squashing messy commit sequences, resolving
non-trivial conflicts inline, and pushing the result to `fork`.

Only parked branches are rebased (those in the Workbench with an associated
branch but no open PR). The `parked` label and the fork-only branch are the
other parked-state signals. Branches currently in Review are left alone —
rebasing mid-review shifts line anchors for Mark's comments and re-triggers
GitHub notifications. Branches held by a human `stop!` label are also left
alone; the mechanical sweep skips them for the same reason.

<!-- markdownlint-disable MD007 MD029 -->

## End-of-step checkpoints (T18)

Every numbered step ends with a checkpoint — its last action is

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "<n-1 Title>" --to-step "<n Title>"
```

Run entry and loop re-entry use the re-init form (`--step "<n Title>"`, no
`--from-step`/`--to-step`).

**Claim only around each push.** Step 3 pushes each branch to fork, the one
shared-state touch. Claim the lock immediately before each `git push` and
release immediately after; never hold it across the local work (checkout,
rebase, conflict resolution, squash, repoint) or across a wait for the user.
Check the claim's exit code before pushing. Step 3 records a single end-of-step
checkpoint once the whole branch loop has run.

**On failure, do not checkpoint.** If a branch fails part-way (a conflict you
cannot resolve, a rejected push), leave it on its old base, note it for the
step 4 report, and move to the next branch. Do not record step 3's checkpoint
until the loop completes.

**Lockless local steps.** Fetch, branch inspection, checkout, rebase, conflict
resolution, squash, and repointing to the detached rest point are local work in
your isolated worktree and need no lock.

## Steps

### 0a. Pre-flight

- Check the working tree: `git status --short`. If dirty, stop and ask the
  user whether to stash, commit, or abort. Do not proceed with a dirty tree.

- Check and report current lock state:

  ```console
  python ~/.local/bin/lock.py status
  ```

- Confirm you are at rest (detached at `origin/main`): `git rev-parse --abbrev-ref HEAD` prints `HEAD`.
- **Pause the live sweep for this run** (so it cannot unpark a branch you are
  mid-rebase on): if `~/.tele-sweep-on` is present, record that it was on and
  `rm ~/.tele-sweep-on`. TELE's always-on Monitor stays alive but its wakes stop
  acting; restore the flag in step 4.

- Record the starting state in the handover document.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --step "0a Pre-flight"
```

### 0b. Load Eric nuggets

Run `python scripts/op.py --agent <AGENT> eric load --method rebase-parked` and read the output before the steps below. These are the method-tier rules for `rebase-parked`. An empty result is normal, not a failure.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "0a Pre-flight" --to-step "0b Load Eric nuggets"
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
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "0b Load Eric nuggets" --to-step "1 Fetch and repoint"
```

### 2. Identify parked branches

Run `python scripts/branch_tidy_helper.py` and collect the branches listed
under **Parked**. These are the candidates for this session. (This is **not** a
dry run: `branch_tidy_helper.py` auto-deletes branches whose PR has merged and flags
anomalies by default, which is intended; pass `--dry-run` only for a preview.)

Skip any branch held by a `stop!` label — it is a human hold, not a mechanical
rebase-conflict. Include `conflict`-flagged branches: the mechanical sweep may
have flagged them, and this method resolves them (the `conflict` label is
cleared on a successful push in step 3).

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

### 3. Process each parked branch

Loop over the parked branches from step 2, in order. Each branch runs the same
cycle whether it rebases cleanly or conflicts, so there is no separate conflict
pass. Record each branch's outcome in the handover document as you go.
Everything here is local worktree work except the push, which holds the lock for
its moment only.

For each branch, in order:

1. **Checkout** with `git checkout <branch>`.
2. **Rebase** with `git rebase origin/main`. Rebase before squashing, so the
   squash captures only the branch's own work, not upstream history.

3. **Resolve conflicts inline if the rebase stops** (lock-free: do not hold the
   lock while reading, reasoning, or waiting for the user). Read both sides of
   each conflicting hunk, what the parked branch intended (its commit and diff)
   versus what `origin/main` now has. If a sensible resolution is obvious,
   including a semantic one, apply it and show both sides and your edit so the
   user can spot-check; the user prefers a recommendation already applied to a
   puzzle to solve, so bias toward action. Only if the conflict is genuinely
   ambiguous (a semantic incompatibility, or two equally plausible readings)
   surface it briefly and wait for direction; no lock is held during that wait.
   Finish with `git diff --check` and `git rebase --continue` per hunk. If the
   conflict is genuinely unresolvable, run `git rebase --abort`, leave the branch
   on its old base, note it for step 4, and move to the next branch; never leave
   the repo mid-rebase.

4. **Squash if step 2 flagged this branch as a squash candidate**, with
   `git reset --soft origin/main` then one `git commit -m "<agreed message>"`.
   Because the rebase already replayed onto `origin/main`, the soft-reset
   captures only the branch's own changes. Use the project's conventional-commit
   format (`feat:`, `fix:`, `docs:`, `build:`, and so on).

5. **Push** to fork under a momentary lock claim (commands below).
6. **Repoint and move on** with `git checkout --detach origin/main`, then take
   the next branch. If a peer is queued and branches remain, the queue-pressure
   line is your cue to `pause-work` between branches.

The push (item 5 above) is the only shared-state action, so it is the only point that
claims the lock (claim, push to fork, release):

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-parked --step "3 Process branches" --interval 1 --timeout 290
git push --force-with-lease fork <branch>
# If the ticket for <branch> carries the `conflict` label, the clean rebase resolved it
# Extract <NNN> from the branch name (`andrew/NNN-...`) and clear the label while the push lock is held
python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --remove conflict
python ~/.local/bin/lock.py release
```

Push to **fork**, never origin: parked branches live on fork. `--force-with-lease` refuses if the remote moved since your
last fetch; if it does, run `git fetch fork` and inspect before retrying rather
than forcing blindly. Only clear the `conflict` label after a successful push; if the rebase aborted or the push failed, leave the label in place.

Record step 3's checkpoint once, after the loop has run for every branch (this
holds even when step 2 found no parked branches, because the step still
completes):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "2 Identify parked branches" --to-step "3 Process branches"
```

### 4. Confirm at rest and report

Confirm you are detached at `origin/main` (`git rev-parse --abbrev-ref HEAD`
prints `HEAD`). Step 3 repoints after each branch, so this should already hold;
if it does not, run `git checkout --detach origin/main`.

Summarise in the handover document and report to the user, as a list rather than
a table:

```markdown
## rebase-parked — YYYY-MM-DD HH:MM

- andrew/297-help-icon: squashed, then rebased clean.
- andrew/298-centre-playhead: rebased clean.
- andrew/3xx-...: conflict resolved inline (<one-line summary of the edit>).
- andrew/3yy-...: conflict left unresolved (<file>); stays on its old base.
```

Cover which branches rebased cleanly, which were squashed first, which hit
conflicts and how each was handled (resolved inline with a one-line summary, or
left for later with the file noted), and whether any branch was already
up-to-date.

**Restore the sweep** if you paused it in step 0: `touch ~/.tele-sweep-on`, then
run `python scripts/sweep_detect.py` so Argus re-evaluates `due` now and triggers
the sweep immediately on a fresh edge (no 1-min wait). Restore the flag FIRST,
then run sweep_detect, or the wake is suppressed.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-parked --from-step "3 Process branches" --to-step "4 Confirm at rest and report"
```

## Error handling

- **Dirty working tree at Step 0:** Stop. Do not stash automatically. Ask
  the user.

- **Rebase conflict:** resolve it inline in step 3 (lock-free). Only if it is
  genuinely unresolvable, abort, leave the branch on its old base, note it, and
  continue to the next. Never leave the repo mid-rebase.

- **Push fails (`--force-with-lease` rejected):** Do not retry blindly.
  Run `git fetch fork` and inspect what changed on the remote branch
  before deciding whether to push.

- **Branch not found locally:** It may exist only on fork (pushed by
  another agent). Run `git checkout -t fork/<branch>` to track it, then
  proceed.
