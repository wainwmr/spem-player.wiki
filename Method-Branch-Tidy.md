```text
branch-tidy [--dry-run] [--include-origin] [--include-fork]
```

Tidy stale branches by cross-referencing local and origin branches against GitHub PRs.

## Scope

This method covers branch pruning for the Spem Player repository. Branches are pushed directly to `origin` (Mark's repository) under the naming convention `authorname/NNN-short-description`.

## Algorithm

branch-tidy classifies each branch found locally, on `origin`, or (only
with `--include-fork`) on `fork`
from three signals — the **board ticket's state** (via `perseus.issues`), the
branch's **PR(s)**, and its **hold labels** — applied in this precedence:

1. **`stop!` on the ticket → skip.** A human hold always wins; the branch is
   never touched whatever its other signals say.

2. **Any open PR → keep.** A branch may carry an old closed PR *and* a new
   open one, so the open PR wins (`find_pr_for_branch` prefers it) and live
   work is never deleted.

3. **Ticket closed (any reason), no open PR → safe to delete** (local, origin
   and fork). A closed board ticket means the work is done or dropped, so the
   branch is cruft — this beats a Workbench park (a park whose ticket has
   closed is stale).

4. **PR merged** (or closed with `mergedAt`) → **safe to delete**, *unless* the
   branch has commits dated after the merge (unreviewed work → **anomaly**).

5. **PR closed without merge, every commit already in `origin/main` → safe to
   delete.**

6. **Parked in Workbench (open ticket, no open PR) → parked**, left for the
   drain in step 7.
   This covers branches parked by `publish-park` (no PR) and branches parked
   after a cancelled PR; both are signalled by a matching Workbench item.

7. **No PR, ticket open with an OPEN blocker → stacked.** Not an orphan:
   the branch is deliberate work, cut from the blocker's own branch because
   it edits code that branch rewrote, and waiting for its base to merge
   (#757 on #762, #773 on #764, #776 on #775). Read via
   `perseus.open_blockers`, the same accessor the sweep uses (#633). A stacked
   branch is left alone: it needs no action, and it is never deleted.

8. **No PR, owner-prefixed, ticket open, no open blocker → anomaly**
   (orphan branch).

9. **Branch does not match the owner prefix → skip** (someone else's branch).

On deleting a closed-ticket branch, branch-tidy also clears the now-stale
`parked` label and reports it; for a kept branch whose `parked` label is
missing or wrong, it reports the mismatch rather than silently changing it. It
does not touch the `.WSx` spine (`ws.py` owns it) or the `conflict` label
(`rebase-parked` owns it — a `conflict` is moot at the tidy stage and never
blocks a delete).

## Safeguards

1. **Acts by default; `--dry-run` to preview.** A no-flag run *immediately
   deletes* the safe-to-delete **local** branches (origin and fork are left
   untouched unless their `--include-*` flag is passed). Pass `--dry-run` to
   print the report and exit without deleting anything.

2. **Ownership gate.** Only branches matching `andrew/*` or `wainwright1000/*` are candidates for deletion.
3. **Protected branches.** `main` and `dev` are never touched.
4. **Git merge verification.** Even for merged PRs, `git merge-base --is-ancestor` confirms all commits are in `origin/main`.
5. **Safe set only.** Only branches the report puts in *Safe to delete*
   (PR merged, or PR closed with every commit already in `origin/main`) are
   ever auto-deleted. Anomalies and Workbench-parked branches are never touched
   automatically.

6. **Remote deletion requires an explicit flag.** Local safe branches delete by
   default; deleting the **origin** copy requires `--include-origin`, and the
   **fork** copy `--include-fork` (the fork also has a grace-window hold before
   removal).

## Anomalies detected

- **Orphan branches** — no associated PR. Note: branches parked by `publish`
  when the Review queue was full appear here. Cross-reference Workbench before
  classifying — see step 3.

  A **stacked** branch is not an orphan and is reported in its own section, not
  this one: its ticket has an open blocker, so the branch is waiting by design
  and needs nothing from you. Before this was read (rule 7), every stacked
  branch surfaced here as an anomaly needing manual review, which is the false
  alarm that teaches a reader to wave anomalies through.

- **Merged PR with unmerged commits** — PR says merged but `git merge-base`
  disagrees.

- **Closed PR with unmerged commits** — PR was closed without merge but the
  branch has unique commits.

- **Stale open PRs** — branches with open PRs that have not been updated
  recently.

- **Local-only branches** — exist locally but not on origin.
- **Remote-only branches** — exist on origin but not locally.

## Known exceptions

Branches listed in `KNOWN_ORPHANS` in `scripts/branch_tidy_helper.py` are silently
skipped — they appear in the "Skipped" section rather than "Anomalies" and
require no action. Currently: `andrew/birthday-rickroll`.

A branch whose number matches a Workbench item but not a board ticket will be
reported as an orphan anomaly, because branch-tidy cross-references only board
tickets. Verify such branches manually before deleting.

Fork branches are discovered for categorisation only when `--include-fork` is
passed; without it they are invisible to branch-tidy.

## Steps

This method is **T18-gated** (end-of-step checkpoints). At the **end of every
step**, record the transition so a peer cannot step into a half-finished window:

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Pre-flight"`, no
`--from-step`). Most steps are lockless; the shared-state steps (5, 7) claim the
workspace lock only around the mutation itself. Steps 5 and 7 ring their
checkpoint **before** the lock claim (step 7's claim is conditional) — the claim
and the step's work happen under it, so the step-log must show that step in
flight while they run; the other checkpoints run lockless in the usual
end-of-step position.

### 1. Pre-flight

- Verify `gh` CLI is authenticated for `github.com`.
- Verify the working tree is clean (`git status --short`). If dirty, stop
  and ask the user whether to stash, commit, or abort.

- Verify `origin` remote points to `wainwmr/spem-player`.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --step "1 Pre-flight"
```

### 2. Collect data

- Run `python scripts/branch_tidy_helper.py --dry-run` to preview without deleting
  (a no-flag run would delete the safe local branches immediately).

- The script fetches all PRs, local branches, and origin branches
  automatically.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "1 Pre-flight" --to-step "2 Collect data"
```

### 3. Check open branches for external commits

For each open branch (`andrew/*`), check whether anyone other than you has
pushed commits since it diverged from `origin/main`. Mark may occasionally
push a tweak to your branch during review — if you then rebase or force-push
without knowing, you will overwrite his work.

```bash
git branch -r --list "origin/andrew/*" | while read b; do
  authors=$(git log origin/main..$b --format="%an" | sort -u)
  echo "$b: $authors"
done
```

If any branch lists an author other than you, **do not force-push it** until
you have reviewed those commits and decided whether to incorporate them.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "2 Collect data" --to-step "3 Check external commits"
```

### 4. Review the dry-run report

- Before reviewing the **Anomalies** section, check Workbench for parked
  PR items (title prefix "PR ready:"). Any orphan branch that has a
  matching Workbench item is a deliberate park, not a true anomaly —
  exclude it from anomaly handling and leave it for step 7.

- Check the **Safe to delete** section.
- Review remaining anomalies for any unexpected entries.
- Verify no branches you want to keep appear in **Safe to delete**.
- True anomalies can be deleted with explicit user instruction if you
  accept the risk.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "3 Check external commits" --to-step "4 Review report"
```

### 5. Execute deletions

The claim and the deletions are step 5's work, so ring the 4->5 checkpoint
**before** the lock claim, not after the release. (The default is end-of-step;
the exception here is that this step's work is a shared mutation under lock, so
record the move into step 5 before that mutation. The step-log then shows step 5
in flight, and a crash mid-deletion is attributed to step 5, not step 4.)

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "4 Review report" --to-step "5 Execute deletions"
```

Deleting **origin/fork** branches mutates shared state, so claim the
workspace lock around the deletion:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method branch-tidy --step "5 Execute deletions" --interval 1 --timeout 290
```

- Standard workflow (local and origin):
  `python scripts/branch_tidy_helper.py --include-origin`

- Local only: `python scripts/branch_tidy_helper.py`

Release the lock once the deletions are done:

```console
python ~/.local/bin/lock.py release
```

### 6. Post-execution verify

- Run `git branch -a` to confirm deleted branches are gone.
- If an origin branch was deleted by mistake, it can be restored from the
  local branch if it still exists locally.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "5 Execute deletions" --to-step "6 Post-execution verify"
```

### 7. Parked PR drain

Ring the 6->7 checkpoint **first**, before the conditional work below. Step 7's
drain may claim the lock and open PRs, or skip entirely (no parked items, or
Review already at its WIP limit); either way the step completes, and a
conditional / no-op step still records its checkpoint (as in `method-boot`,
`method-bug-hunt-3-analyse`, and `method-project-startup`). Recording the move
into step 7 up front means the step-log shows step 7 in flight during the drain,
so a crash mid-drain is attributed to step 7, not step 6.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "6 Post-execution verify" --to-step "7 Parked PR drain"
```

- List Workbench items with title prefix "PR ready:":

  ```console
  python scripts/workbench.py list --type Local --state OPEN
  ```

  Filter for items whose title starts with "PR ready:".

- If none exist, skip the drain (the step-7 checkpoint above has already recorded the step).

- If any exist:
  - Read the current Review WIP limit from the board baseline:

    ```console
    python -c "import json; data=json.load(open('scripts/board_baseline.json')); print(data.get('limits', {}).get('Review', 3))"
    ```

  - Count items currently in the Review column on the board (same query
    as `publish` step 5).

  - If count >= limit: report how many branches are parked and waiting; no
    further action this run.

  - If count < limit, opening PRs and moving board items mutates shared
    state — claim the workspace lock around the drain:

    ```console
    python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method branch-tidy --step "7 Parked PR drain" --interval 1 --timeout 290
    ```

    For each parked branch the user approves (oldest first; stop when the
    Review count reaches the limit):

    - Open the PR following `method-publish` steps 4–5 (source, target,
      `Fixes #NNN`, verify).

    - Move the board item from **In Progress** to **Review**.
    - Close the Workbench item: `python scripts/workbench.py close <issue-number>`.
    - Re-check the Review count before offering the next branch.

    Release the lock once the drain is done:

    ```console
    python ~/.local/bin/lock.py release
    ```

### 8. Triggered items check

#### (Pending Item [#94](https://github.com/wainwright1000/spem-tools/issues/94).)

When `python scripts/workbench.py triggered` is implemented, run it here.
It surfaces Workbench items whose linked Mark ticket has since closed or
merged — signalling that a follow-up action in this clone is now due.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "7 Parked PR drain" --to-step "8 Triggered items check"
```

## Commands

Preview, deletes nothing (recommended first step):

```console
python scripts/branch_tidy_helper.py --dry-run
```

Standard tidy (local and origin):

```console
python scripts/branch_tidy_helper.py --include-origin
```

Local only (safe local branches; no remote changes):

```console
python scripts/branch_tidy_helper.py
```

Use a different repository:

```console
python scripts/branch_tidy_helper.py --repo owner/repo
```
