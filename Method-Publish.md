```text
publish <branch-name>
```

Open or update the pull request for a feature branch, and carry it through the
Vera gate, the documentation prep, the Review queue gate, and the board move.
Run from the feature branch.

`publish` may be called from `method-work.md` or `method-redo-pr.md`, or
directly by the user. It owns both the Vera decision and the Vera gate.

`publish` claims the workspace lock only around its own mutations — the push
in step 6, the park backup in step 7, the checkout in step 11. The Vera gate
manages its own claims. Every claim records the method and step, so the lock
file shows what is in progress.

## Steps

### 1. Detect mode

Check for an open PR on this branch:

```console
gh pr list --repo wainwmr/spem-player --head <branch> --state open \
  --json number,title,reviewDecision
```

- Open PR found: redo-pr mode. Record the PR number.
- None: work mode.

Backstop: in redo-pr mode, if Mark's feedback is unaddressed — his most recent
review or comment is more recent than the agent's most recent PR comment —
stop and tell the user to run `redo-pr` first. Do not bounce the PR back
unchanged.

### 2. Verify entry state

- `git status --short` is clean.
- `git fetch origin` first.
- Switch to the feature branch if not already on it:

  ```console
  git checkout <branch>
  ```

  Accept either main or the feature branch as the entry state. `work` and
  `redo-pr` both end on main with the feature branch retained locally
  (preserving the "lock FREE implies workspace on main" invariant);
  publish brings the feature branch back into the working tree here. A
  direct user invocation of `publish` from main is also valid. Any
  other branch on entry is a user mistake — report and ask.

- Verify the feature branch is current with `origin/main`. Check
  `git rev-list --count HEAD..origin/main`:
  - **Zero** — branch is current; proceed.
  - **Non-zero, clean rebase available** (test with `git rebase origin/main`,
    no conflicts) — re-rebase silently before proceeding. This is the common
    case when `origin/main` moved during `redo-pr` step 6 or while waiting
    for a Vera gate. No user prompt needed.
  - **Non-zero, rebase conflicts** — abort the rebase, report which files
    conflicted, and ask the user. Manual resolution required.
- Other mismatches (dirty tree, branch not for ticket `NNN`): report and
  ask the user. Do not proceed on a guess.
- A ticket exists for the change. The branch name `andrew/NNN-...` requires a
  ticket number; if none exists, run `ticket` first.

### 3. Vera

If the `Vera` label is not set on the ticket, assess whether to invoke
Vera. **Default: invoke.** Vera has caught critical defects (shared-state
aliasing, comment-to-code drift) on small refactors that every previous
heuristic said to skip. The cost of running Vera on a small change is
roughly five minutes; the cost of shipping a latent defect from a small
change is unbounded.

Skip Vera only when:

- The change is a pure docs / comment / formatting edit (no
  executable code touched).
- The change is a single-line value tweak — e.g. a config constant or
  CSS variable — with no logic change, no new dependency, no new
  exported surface.
- The change is a mechanical rename refactor handled by the IDE or
  `git mv`, with no semantic edits.

In every other case, invoke. The previous heuristic ("narrow defect
fix, no TypeScript logic changed") proved too permissive: small
refactors that look benign can introduce shared-reference aliasing,
silently invalidate assumptions held elsewhere, or commit
comment-to-code drift. If you are tempted to skip on the grounds that
"it's a one-line change", that is the case Vera is most likely to
surprise you on.

If the assessment says invoke:

```console
gh issue edit <NNN> --add-label "Vera" --repo wainwmr/spem-player
```

If the `Vera` label is set — now, or from a prior cycle — run the Vera gate
(`method-sub-vera-gate.md`). The gate runs the toolkit, works through the
findings, commits fixes to the branch, and manages its own lock claims.

If the gate ran, run the bug-hunt-opportunity assessment while the gate's code
work is still warm: an honest context-temperature read, and up to three
suggested targets if the context is worth exploiting now.

### 4. UI sign-off

If the ticket's Area is UI, Score, Canvas, Controls, or Audio: list the
UI-facing changes (each file with a one-line description of the visible
change), then pause and ask the user to review in a browser and reply "sign
off" or describe fixes. Wait for explicit sign-off. If fixes are requested,
make them as new commits, rerun tests, and re-present this step.

If the Area is none of those, skip.

### 5. Prepare documentation updates

For every file touched on the branch (`git diff --name-only
origin/main...HEAD`), locate the refactor report(s) in `wiki/` and any
relevant architecture page. Write the intended updates — timestamps, commit
hashes, items closed as `Fixed in #NNN`, coverage changes, new sections —
into the post-merge Workbench item for this ticket ("Post-merge: update docs
for #NNN"). Find or create that item; there is one per ticket, never a
duplicate.

Do not edit the wiki here. Refactor reports and architecture pages describe
`main`; the update is applied after the PR merges, by the project-startup
Workbench review.

### 6. Push

```console
python scripts/lock.py claim <AGENT> <branch> --method publish --step "6 Push"
git push --force-with-lease origin <branch>
git checkout main
python scripts/lock.py release
```

The branch must carry every commit, including any Vera-gate fixes, before the
PR is opened or updated. After the push, return the workspace to `main` so
the lock-FREE invariant holds: any agent that claims while we are between
sub-steps arrives on a clean main. Step 7 will re-claim and stay on main
throughout the conflict gate (trial merges run on throwaway branches).

### 7. Conflict gate

Mark's constraint is merge difficulty, not queue depth. Park only when the
candidate would conflict with an open PR already in Review; otherwise
proceed regardless of queue length.

The gate is a real trial merge, not a heuristic. Trial merges run on a
throwaway branch under the workspace lock; nothing touches `main` or the
candidate's own branch.

#### Procedure

1. **List open Review PRs.** Get board items with status Review
   (`python scripts/board_check.py`), then for each ticket number find the
   matching open PR. Skip items with no associated open PR.

2. **Claim the lock** for the trial work:

   ```console
   python scripts/lock.py claim <AGENT> <branch> --method publish --step "7 Conflict gate"
   ```

3. **Clean up any leftover trial branches** from a prior failed run.
   All trial branches use the `andrew/trial-<NNN>` (or other-owner) form
   so they sort with the owner's normal work in branch listings, but the
   `trial-` segment marks them as transient:

   ```bash
   git branch | grep -E '/trial-' | xargs -r git branch -D
   ```

4. **Snapshot candidate.** Record `candidate_head=$(git rev-parse HEAD)`.

5. **For each Review PR** (call it PR_R, head SHA `R_head`):

   - Fetch the PR head: `git fetch origin pull/<R_num>/head:andrew/trial-fetch-<R_num>`.
   - **File overlap check (early exit).** Compare the candidate's files against
     the Review PR's files:

     ```bash
     candidate_files=$(git diff --name-only origin/main...HEAD)
     review_files=$(git diff --name-only origin/main...andrew/trial-fetch-<R_num>)
     ```

     If the two sets share no files, skip the trial merge for this PR and
     proceed to the next. A textual git conflict is impossible when the file
     sets are disjoint. This does not catch semantic conflicts (e.g., one
     branch changes an interface, another changes the only caller); those are
     out of scope for this gate.
   - Create a trial branch from `origin/main`:
     `git checkout -b andrew/trial-publish-<R_num> origin/main`.
   - Merge PR_R into trial (no commit, no fast-forward):
     `git merge --no-commit --no-ff andrew/trial-fetch-<R_num>`. If this
     conflicts, abort the merge (`git merge --abort`) and skip this PR —
     PR_R itself is stale against `origin/main`, not our problem.
   - Merge candidate into trial:
     `git merge --no-commit --no-ff <candidate_head>`. If this conflicts,
     **the candidate is parked** — see step 7b.
   - Abort the merge and discard the trial branch:
     `git merge --abort; git checkout main; git branch -D andrew/trial-publish-<R_num>`.
   - Delete the fetched ref: `git branch -D andrew/trial-fetch-<R_num>`.

6. **No conflicts after all Review PRs are checked.** The trial cleanup
   above already left the workspace on `main`. Release the lock from `main`
   so the lock-FREE invariant holds, then proceed to step 8. Steps 8-10
   do not require the feature branch to be checked out (`gh pr create
   --head <branch>`, `gh pr view`, `gh project item-edit` all take the
   branch by name).

Branch naming rationale: owner prefix (`andrew/`) keeps these visible in
`branch_tidy` under the owner's set rather than "Skipped (not owner)";
the `trial-` middle segment makes them obviously transient and
distinguishable from real ticket branches like `andrew/NNN-...`. Never
push a trial branch to origin — they are local-only by design.

#### 7b. Park on conflict

If step 5 found a conflict with PR_R:

- Abort and clean up the trial branch as above (this leaves the workspace
  on `main`).
- Push the candidate branch to fork:

  ```console
  git push fork <branch>
  ```

  `git push` does not require the candidate to be checked out — the branch
  is named explicitly. Stay on `main`.

- Release the lock from `main` so the lock-FREE invariant holds.
- Add the `pr park` label to the candidate's ticket:
  `gh issue edit <NNN> --add-label "pr park" --repo wainwmr/spem-player`.
- Create a Workbench item: `PR ready: <branch> (#NNN) — conflict with PR #<R_num>`.
- Skip to step 11; do not open a PR.

The parked branch will be rebased onto `origin/main` periodically by
`rebase-parked`. Once Mark merges PR_R, the next `rebase-parked` will pull
the conflicting change into `main`; the rebase will surface the conflict for
local resolution. After resolution, rerun `publish` — the trial merge will
then pass.

### 8. Open or update the PR

If the ticket carries a `pr park` label from an earlier deferral, remove it.

Work mode: `gh pr create`, source `wainwmr/spem-player:<branch>`, target
`main`. The body includes `Fixes #NNN`, so the PR links to the board item and
closes the ticket on merge.

Redo-pr mode: update the PR body if needed (`gh pr edit <num> --body-file`).
Post a comment via `gh_safe_post.py` explaining which Vera findings were
addressed or deferred, and responding to any contested feedback as questions;
end it with a blank line and `- <Agent>`. Re-request Mark's review. There is
no reopen; PRs are not closed.

### 9. Verify the PR

`gh pr view <num>` — confirm the PR is open and its description current.

### 10. Move the board item

Set the ticket's Status from In Progress to Review.

### 11. Return to main

```console
python scripts/lock.py claim <AGENT> <branch> --method publish --step "11 Return to main"
git checkout main
python scripts/lock.py release
```

### 12. Retrospective

Bob reviews the session for process gaps: was anything a one-off glitch or a
repeatable gap; does any finding warrant retooling a script, method, or skill.
Create a Meta Workbench item only if retooling is genuinely needed; the goal
is zero open items.

If the Vera gate ran, also calibrate: how many findings Vera produced, how
many were genuine, whether any would have shipped undetected. Adjust the
step 3 indicators if the evidence warrants. No change is a valid outcome.

## After Mark merges

`Fixes #NNN` auto-closes the ticket on merge. Branch cleanup is handled by
`branch-tidy`. The post-merge documentation update prepared in step 5 is
applied by the project-startup Workbench review once the ticket is closed.
