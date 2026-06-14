# Method: Publish Queue

```text
publish-queue [--dry-run]
```

Plan a publication sweep across the entire park: compute file footprints
and a conflict graph for every parked branch, suggest an order, then
loop `publish` over the queue. Each branch ends in one of two successful
outcomes — a PR opened, or a re-park; both are fine. After the opened PRs
land, reorder Mark's Review column so the top item is what we recommend he
merge first.

The conflict gate inside `publish` is the real safety check. The
planner's order is a starting suggestion; the agent may rearrange it.
A re-park during the loop is a normal outcome, not a failure.

When chained methods (`rebase-parked` in step 2, `publish` in step 6)
attempt their own `claim`, the unified-claim auto-release fires: the
parent's lock is released with a WARNING and exit 5; the child's
retry then claims fresh and proceeds. The parent reclaims after the
child returns. See ARCH § Locking Mechanism for the contract.

## When to call

- After clearing a backlog of parked work, to push it through Review.
- When Mark has just merged a tranche and Review has space (or genuinely
  uncoordinated PRs would otherwise pile up out of order).
- Not for a single branch — that's `publish <branch>`.

## Steps

### 1. Pre-flight

```console
python ~/.local/bin/lock.py status
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method publish-queue --step "1 Pre-flight"
git status --short          # must be clean
git rev-parse --abbrev-ref HEAD   # must print HEAD (detached at origin/main)
git fetch origin
```

If the working tree is dirty, stop and ask. If a peer agent holds the
lock, wait. Replace `<AGENT>` with `CLAUDE`, `KIMI`, `COPILOT`, `VERA`, `TELE`, or `ZIMI`.

### 2. Rebase the park

Parked branches must be current against `origin/main` before the
planner runs — otherwise the file-footprint diffs include reversals of
upstream changes (`doc/CI.md`-style false overlaps).

```console
python ~/.local/bin/lock.py update <AGENT> --step "2 Rebase parked" --from-step "1 Pre-flight" --to-step "2 Rebase parked"
```

Invoke `tests-local/method-rebase-parked.md` for all parked branches.
On completion, repoint to the detached rest point. The planner in step 3 checks for any
remaining behind-`origin/main` branches and will warn.

### 3. Plan

```console
python ~/.local/bin/lock.py update <AGENT> --step "3 Plan" --from-step "2 Rebase parked" --to-step "3 Plan"
python scripts/park_planner.py --human --json-out temp/publish-queue-$(date +%Y-%m-%d).json
```

Read the JSON and the human table. The script suggests an order using
a deterministic heuristic (type weight → size → age). The output also
includes a conflict graph (`predicted_conflicts` per branch).

### 4. Agent reasons over the order

The script's suggestion is not necessarily the best plan. Reason over
the data using these factors at your discretion:

- **Conflict-free preferred.** Front-load branches with no predicted
  conflicts; sequence branches that share files behind their siblings.
- **Smaller diffs first.** Easier for Mark to review.
- **Bugs > features > tech debt** by default.
- **Vera passed** signals confidence; tiebreaker only.
- **Age** as a tiebreaker — older items have been waiting.
- **Dependencies** (rare): if branch B logically builds on branch A, A first.

Produce a final ordered list with one-line reasoning per branch.
Present to the user. Then release the lock before the user-input pause
in step 5 (no method holds the lock across an idle wait):

```console
python ~/.local/bin/lock.py release
```

### 5. Approval

Wait for explicit user approval of the order. If the user rearranges,
update the list. Acceptable approval signals: "yes", "do it", "ok",
"approved", "proceed".

### 6. Publish loop

Reclaim the lock for the loop boundary; each individual `publish`
invocation manages its own claims internally (see the banner at the
top of this file for the structural limit this currently runs into):

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method publish-queue --step "6 Publish loop"
```

For each branch in the approved order:

```console
python ~/.local/bin/lock.py update <AGENT> --step "6 Publish <branch>" --from-step "<prev>" --to-step "6 Publish <branch>"
```

(On the first iteration `<prev>` is `"6 Publish loop"`. On subsequent
iterations it is the previous iteration's step label.)

Invoke `tests-local/method-publish.md` against the branch. Both outcomes are
successful ends — record which:

- **PR opened:** add to the opened list.
- **Parked (conflict gate tripped, or WIP limit):** record the reason and
  continue with the next branch — a normal outcome, not a failure. Do not
  abort the sweep.

Update the JSON log file with each outcome.

### 7. Reorder Mark's Review column

After the loop completes, list the items that successfully reached
Review and reorder Mark's board to match the recommended merge order.
Top of column = first to merge.

```console
python ~/.local/bin/lock.py update <AGENT> --step "7 Reorder Review" --from-step "<last publish iteration>" --to-step "7 Reorder Review"
```

GitHub Projects v2 supports item position via GraphQL. Iterate **in
forward order** (top of column first), passing each item's predecessor
as `afterPositionId`. The top item passes `afterPositionId: null`; each
subsequent item passes the node ID of the item placed immediately
above it.

```console
gh api graphql -f query='
mutation($project: ID!, $item: ID!, $after: ID) {
  updateProjectV2ItemPosition(input: {
    projectId: $project,
    itemId: $item,
    afterPositionId: $after
  }) { clientMutationId }
}' -F project=<PROJECT_NODE_ID> -F item=<ITEM_NODE_ID> -F after=<AFTER_NODE_ID>
```

Use `python ~/.local/bin/gh_project_helper.py items` to look up node
IDs. Project node ID for Mark's board: see
`tests-local/ARCH.md § Moving board items via GraphQL`.

### 8. Per-branch Workbench updates

```console
python ~/.local/bin/lock.py update <AGENT> --step "8 Workbench updates" --from-step "7 Reorder Review" --to-step "8 Workbench updates"
```

For each parked branch's existing "PR ready" Workbench item, append a
short comment with the position and reasoning:

```text
Queued at position N of M; reasoning: <agent's one-line justification>.
Outcome: <PR #NNN opened | re-parked: conflict with #X>.
```

Close items whose PRs successfully opened (those tickets are now in
Review; the Workbench item has done its job).

### 9. Report

```console
python ~/.local/bin/lock.py update <AGENT> --step "9 Report" --from-step "8 Workbench updates" --to-step "9 Report"
```

Summarise to the user:

- Total branches considered.
- Number of PRs opened.
- Number that re-parked, with the conflicting PR.
- Final Review column order.

Release the workspace:

```console
python ~/.local/bin/lock.py release
```

## Error handling

- **Planner reports branches behind `origin/main`:** Stop. Re-run
  step 2 (rebase the park) before proceeding.
- **Publish loop fails for non-gate reasons** (test fail, push fail,
  unrelated): stop the sweep; report the branch and the failure;
  release the lock; ask the user.
- **GraphQL position update fails:** report and continue. Mark can
  reorder manually if necessary.

## After this method

Mark works through the Review column in the order presented. Each
merge triggers `branch-tidy` cleanup. Once the column drains, run
`publish-queue` again on the remaining park (re-parked items plus any
new ones).
