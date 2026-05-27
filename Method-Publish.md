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

If the `Vera` label is set — now, or from a prior cycle — check whether this
agent has the Vera capability:

```console
python ~/.local/bin/capability.py <AGENT> has-vera
```

Exit 0 (capable): run the Vera gate (`method-sub-vera-gate.md`). The gate
runs the toolkit, works through the findings, commits fixes to the branch,
and manages its own lock claims.

Exit 1 (not capable): the gate cannot run on this agent. Perform a tidy
bail so a capable agent can pick up later.

The bail mutates the workspace (commit, push, checkout) and the board
(label). All of those require the lock. The `work` method releases its
lock at step 12 before chaining here, so claim fresh:

1. `python scripts/lock.py claim <AGENT> <branch> --method publish --step "3 Vera deferred"`
2. Commit any pending workspace changes on the feature branch.
3. Set the `Vera` label if not already on the ticket:
   `gh issue edit <NNN> --repo wainwmr/spem-player --add-label "Vera"`
4. `git push --force-with-lease origin <branch>` — push so the capable
   agent can fetch.
5. `git checkout main` — preserve the lock-FREE-on-main invariant.
6. `python scripts/lock.py release`
7. Report: "Vera invoke for #<NNN>; not Vera-capable on `<AGENT>`. Ticket
   stays In Progress with the Vera label set. Resume with `publish <NNN>`
   on a Vera-capable agent."

Known limit: if `publish` is ever called under a caller-held lock (for
example, from a future `publish-queue` chain that keeps the lock through
the loop), the plain `claim` in step 1 would deadlock against the
caller's own lock. The CLI would need `claim_or_reuse` exposed as a
subcommand to handle that cleanly. Tracked as Workbench Item #253.

Exit publish — do not proceed to steps 4-12. When a capable agent later
runs `publish <NNN>`, step 1 will detect the existing PR (redo-pr mode) or
the In Progress ticket (work mode), step 3 will see the `Vera` label, the
capability check will pass, and the gate will run.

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
the lock-FREE invariant holds. Step 7 (conflict gate) is read-only and does
not need the lock; the workspace stays on `main` throughout.

### 7. Conflict gate

Mark's constraint is merge difficulty, not queue depth. Park only when the
candidate would conflict with an open PR already in Review; otherwise
proceed regardless of queue length.

The gate uses `git merge-tree --write-tree`, a true three-way merge
performed in memory. No working-tree mutation, no trial branches, no
lock claim needed.

#### Procedure

1. **List open Review PRs.** Get board items with status Review
   (`python scripts/board_check.py`), then for each ticket number find
   the matching open PR. Skip items with no associated open PR.

2. **Snapshot the candidate.** `candidate_head=$(git rev-parse <branch>)`.

3. **For each Review PR** (call it PR_R, ticket `R_num`):

   a. Fetch the PR head into a temp ref:

      ```bash
      git fetch origin "pull/<R_num>/head:refs/tmp/r-<R_num>"
      ```

   b. **File-overlap early exit.** If candidate and PR_R touch disjoint
      file sets, a textual conflict is impossible — skip this PR.

      ```bash
      candidate_files=$(git diff --name-only origin/main "$candidate_head")
      review_files=$(git diff --name-only origin/main "refs/tmp/r-<R_num>")
      ```

      Semantic conflicts (e.g. one branch changes an interface, another
      changes the only caller) are out of scope.

   c. **PR_R freshness check.** If PR_R does not merge cleanly into
      `origin/main`, PR_R itself is stale — skip this iteration.

      ```bash
      git merge-tree --write-tree origin/main "refs/tmp/r-<R_num>" >/dev/null
      ```

      Exit non-zero: stale; skip.

   d. **Conflict check.** Three-way merge with `origin/main` as base,
      candidate and PR_R as sides:

      ```bash
      git merge-tree --write-tree origin/main \
          "$candidate_head" "refs/tmp/r-<R_num>" >/dev/null
      ```

      Exit 0: no conflict; continue to the next Review PR.
      Exit non-zero: **the candidate is parked** — see step 7b.

   e. Clean up the temp ref: `git update-ref -d "refs/tmp/r-<R_num>"`.

4. **No conflicts after all Review PRs are checked.** The workspace is
   still on `main` from step 6 (no checkout in this step); proceed to
   step 8. Steps 8-10 do not require the feature branch to be checked
   out (`gh pr create --head <branch>`, `gh pr view`, `gh project
   item-edit` all take the branch by name).

Why `refs/tmp/r-<R_num>` instead of a feature-style branch?
`merge-tree` needs only a commit-ish, and refs under `refs/tmp/` do not
appear in `git branch` output or in `branch_tidy`'s view, so they cannot
collide with real work or leave debris. `git update-ref -d` removes the
ref unconditionally.

#### 7b. Park on conflict

If step 3d found a conflict with PR_R:

- Clean up the temp ref(s) created during this run:

  ```bash
  git for-each-ref --format='%(refname)' 'refs/tmp/r-*' \
    | xargs -r -I {} git update-ref -d {}
  ```

- Push the candidate branch to fork (claim the lock around the push,
  since it writes a remote ref):

  ```console
  python scripts/lock.py claim <AGENT> <branch> --method publish --step "7b Park"
  git push fork <branch>
  python scripts/lock.py release
  ```

  `git push` names the branch explicitly; no checkout needed. The
  workspace stays on `main`.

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
