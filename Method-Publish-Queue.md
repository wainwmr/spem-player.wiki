# Method: Publish Queue

```text
publish-queue [--dry-run]
```

Plan a publication sweep across the entire park: compute file footprints
and a conflict graph for every parked branch, suggest an order, then
loop `publish` over the queue. Each branch ends in one of two successful
outcomes — a PR opened, or a re-park; both are fine. After the publish loop completes, reorder Mark's Review column so the top item is what we recommend he
merge first.

The conflict gate inside `publish` is the real safety check. The
planner's order is a starting suggestion; the agent may rearrange it.
A re-park during the loop is a normal outcome, not a failure.

When chained methods (`rebase-parked` in step 2, `publish` in step 6)
attempt their own `claim`, the unified-claim auto-release fires: the
parent's lock is released with a WARNING and exit 5; the child's
retry then claims fresh and proceeds. The parent reclaims after the
child returns. See `AGENTS-LOCAL.md` § Workspace coordination for the unified-claim contract.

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

Pause the live sweep for this run (so TELE cannot unpark a branch you are
about to publish): if `~/.tele-sweep-on` is present, record that it was on and
`rm ~/.tele-sweep-on`. TELE's always-on Monitor stays alive but its wakes stop
acting; restore the flag in step 9.

If the working tree is dirty, stop and ask. If a peer agent holds the
lock, wait. Replace `<AGENT>` with `CLAUDE`, `KIMI`, `COPILOT`, `VERA`, `TELE`, or `ZIMI`.

The doubled `<AGENT> <AGENT>` is deliberate, not a typo: `claim` takes
`agent branch`, and for a sweep method operating on shared state the branch
slot takes your agent identifier (`AGENTS-LOCAL.md` § Claim a lock).

### 2. Rebase the park

Parked branches must be current against `origin/main` before the
planner runs — otherwise the file-footprint diffs include reversals of
upstream changes (`doc/CI.md`-style false overlaps).

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-queue --from-step "1 Pre-flight" --to-step "2 Rebase parked"
```

Invoke `tests-local/method-rebase-parked.md` for all parked branches.
On completion, repoint to the detached rest point. The planner in step 3 checks for any
remaining behind-`origin/main` branches and will warn.

### 3. Plan

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-queue --from-step "2 Rebase parked" --to-step "3 Plan"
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
- **The `expensive` and `high` scheduling flags.** `publish` step 7 enforces
  both (at most one `expensive` PR in Review at a time; while the usage
  throttle is on, only `high` publishes), so sequence a second `expensive`
  candidate behind the first's merge, and front-load `high` when throttled.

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
invocation manages its own claims internally, releasing this parent claim
via the unified-claim auto-release described in the intro above:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method publish-queue --step "6 Publish loop"
```

For each branch in the approved order, pulse the fixed step label (a
same-number re-entry with no transition check; T18 validates only titles
from the `## Steps` headings, so a per-branch label would fail the gate —
the branch name goes in the pulse detail, never in a new label):

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-queue --step "6 Publish loop (<branch>)"
```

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
python ~/.local/bin/lock.py update <AGENT> --method publish-queue --from-step "6 Publish loop" --to-step "7 Reorder Review"
```

GitHub Projects v2 item position is set with `op.py board-reorder`
(Item #638), the position counterpart to `board-move`: it resolves the
node IDs internally and self-clears the board cache. Iterate **in forward
order** (top of column first): place the top ticket at the top, then each
subsequent ticket immediately after its predecessor.

```console
# top of the column
python scripts/op.py --agent <AGENT> board-reorder --top <top-ticket>
# each subsequent ticket, after the one placed immediately above it
python scripts/op.py --agent <AGENT> board-reorder --after <predecessor-ticket> <ticket>
```

(Option order is free — `board-reorder <ticket> --after <pred>` parses
identically; the forms above mirror the `--help` usage string.)

Tickets are issue numbers; the node IDs are resolved internally (see
`AGENTS-LOCAL.md § Moving board items via GraphQL`).

### 8. Per-branch Workbench updates

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-queue --from-step "7 Reorder Review" --to-step "8 Workbench updates"
```

For each parked branch's existing "PR ready" Workbench item, append a
short comment with the position and reasoning:

```text
Queued at position N of M; reasoning: <agent's one-line justification>.
Outcome: <PR #NNN opened | re-parked: conflict with #X>.
```

Close items whose PRs successfully opened:

```console
python scripts/workbench.py close <issue-number>
```

Those tickets are now in Review; the Workbench item has done its job.

### 9. Report

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-queue --from-step "8 Workbench updates" --to-step "9 Report"
```

Summarise to the user:

- Total branches considered.
- Number of PRs opened.
- Number that re-parked, with the conflicting PR.
- Final Review column order.

Restore the live sweep if you paused it in step 1:

```console
touch ~/.tele-sweep-on
python scripts/sweep_detect.py
```

Restore the flag first, then run `sweep_detect`, or the wake is suppressed.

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
