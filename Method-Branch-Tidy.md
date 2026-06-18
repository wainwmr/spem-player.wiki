```text
branch-tidy [--confirm] [--include-origin]
```

Tidy stale branches by cross-referencing local and origin branches against GitHub PRs.

## Scope

This method covers branch pruning for the Spem Player repository. Branches are pushed directly to `origin` (Mark's repository) under the naming convention `authorname/NNN-short-description`.

## Algorithm

The source of truth is GitHub PR state. For each branch found locally or on `origin`:

1. Find the PR whose `headRefName` matches the branch name.
2. If the PR state is `MERGED` and all commits are reachable from `origin/main` → **safe to delete**.
3. If the PR state is `CLOSED` without `mergedAt` and all commits are reachable from `origin/main` → **safe to delete**.
4. If the PR state is `OPEN` → **keep**.
5. If no PR is found and the branch matches the owner prefix → **anomaly** (orphan branch).
6. If the branch does not match the owner prefix → **skip** (someone else's branch).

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

## Steps

This method is **T18-gated** (end-of-step checkpoints). At the **end of every
step**, record the transition so a peer cannot step into a half-finished window:

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Pre-flight"`, no
`--from-step`). Most steps are lockless; only the shared-state steps (5, 7)
claim the workspace lock, and only around the mutation itself — the checkpoint
`update` runs lockless after release.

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
git branch -r | grep "origin/andrew/" | while read b; do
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

End-of-step checkpoint (lockless, after release):

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "4 Review report" --to-step "5 Execute deletions"
```

### 6. Post-execution verify

- Run `git branch -a` to confirm deleted branches are gone.
- If an origin branch was deleted by mistake, it can be restored from the
  local branch if it still exists locally.

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "5 Execute deletions" --to-step "6 Post-execution verify"
```

### 7. Parked PR drain

- List Workbench items with title prefix "PR ready:":

  ```console
  python scripts/workbench.py list --type Meta --state OPEN
  ```

  Filter for items whose title starts with "PR ready:".

- If none exist, skip the drain (still record the checkpoint below).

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

End-of-step checkpoint (lockless, after release):

```console
python ~/.local/bin/lock.py update <AGENT> --method branch-tidy --from-step "6 Post-execution verify" --to-step "7 Parked PR drain"
```

### 8. Triggered items check

*(Pending Item [#94](https://github.com/wainwright1000/spem-tools/issues/94).)*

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
