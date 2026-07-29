```text
redo-pr <pr-number>
```

Rework a PR after Mark has asked for changes — through a `CHANGES_REQUESTED`
review, or through a comment. Run when Mark has reviewed an open PR and wants
changes.

`redo-pr` holds **no workspace lock**. It runs entirely in your own worktree —
checkout, rebase, commit, and doc edits are all local; the one shared mutation
(the push to the open PR) lives in `publish`, not here. So redo-pr touches no
shared state and claims nothing.

**End-of-step checkpoints (T18).** Every numbered step ends with a checkpoint —
its last action records that you have **completed** the step:

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "<n-1 Title>" --to-step "<n Title>"
```

`--method redo-pr` is required (the call records with no lock held). The opening
step (1) and the step-3 skip-to-7 branch use the **re-init form** (`--step "<n
Title>"`, no `--from-step`/`--to-step`), which skips the adjacency check. If you
try to advance past a step you never recorded, the gate is FATAL (exit 3/4): stop
and reconcile. On failure, do not checkpoint — fix and re-run the
still-unrecorded step.

## Evaluating Mark's feedback (moved from AGENTS-LOCAL, 2026-07-12)

Mark's review comments and `CHANGES_REQUESTED` decisions are hypotheses to
evaluate, not commands to obey. Before implementing feedback:

1. Evaluate it against project conventions, TDD principles, and the existing
   codebase.

2. If you think Mark is wrong, say so. Frame disagreement as a question
   designed to uncover the unshared assumption. Example form: "If that is so,
   then how do we guard against...?" or "In that case, why can we not...?"

3. Do not implement feedback you believe is incorrect just to avoid friction.

**Establish the premise's facts before you push, defer, or ask.** Name the
factual premise under Mark's objection and establish it with evidence (read the
code, compute, measure on the deploy preview). The decision follows from the
facts, not from the authority of his framing; overreacting to perceived
authority in either direction, capitulating or resisting, is the same failure.
Measure the quantitative shape: a 1px impossibility, a 5%-of-taps risk, and a
pervasive ~100% infeasibility are three different decisions. Language tells: a
weak "I'd rather X" invites pushback when we hold information he lacks; a strong
"...unless there's a good reason why not" explicitly invites that reason.

**Mark's tickets are his to dispose of.** Assignment is the owner signal:
"Mark's" means assigned to Mark, "ours" means assigned to us, and an unassigned
ticket takes no possessive (name it neutrally, by number). Never close or
otherwise dispose of a ticket assigned to Mark; post an evidence-backed
recommendation and leave it open. Reversing a wrong close means reopen, restore
the Status column, and un-archive (close to Done auto-archives off the board).
When Mark is actively grabbing tickets, self-assign before starting so the
assignee field stays honest.

## Steps

### 1. Pre-flight

`git status --short` must be clean. Expected git state on entry: a clean
working tree. On a mismatch, report it and ask the user before going further.
The PR branch is checked out in step 5.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --step "1 Pre-flight"
```

### 2. Gather PR information

```console
gh pr view <num> --repo wainwmr/spem-player --json number,title,state,body,headRefName,baseRefName,reviewDecision
gh pr view <num> --repo wainwmr/spem-player --json reviews,comments,latestReviews
gh api repos/wainwmr/spem-player/pulls/<num>/comments
gh pr diff <num> --repo wainwmr/spem-player
```

The first gives metadata and `reviewDecision`. The next two give general and
inline review comments — read both; watch for irony, Mark sometimes states
the opposite to make a point. The diff shows what the PR changed.

**Also read the ticket, not just the PR.** The PR's comment thread is not the ticket's. The current specification lives in the ticket body, and any **re-specification** — for example a spec revised mid-PR after Mark's feedback — is posted as a comment **on the ticket**, not on the PR. Take the ticket number from the branch (`andrew/<NNN>-…`) or the PR's `Fixes #NNN`, and read the ticket body and **all** its comments (`gh issue view <NNN> --repo wainwmr/spem-player --json body,comments`) so you rework against the latest spec, not a stale one.

Mark asks for rework either through a `CHANGES_REQUESTED` review or through a
comment; treat either as a request for changes. If the PR state is `MERGED`,
stop — this is the wrong method.

Check branch state: whether the branch still exists locally and on `origin`,
and whether it needs rebasing onto `origin/main`. List your other open PRs
and note any that touch the same files.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "1 Pre-flight" --to-step "2 Gather PR information"
```

### 3. Evaluate each point

Assess each point of Mark's feedback against project conventions, TDD, and the
existing code: valid (a real defect or gap), debatable (plausible but you
disagree — frame the disagreement as a question), or wrong (note why).

**Mark the rework on the board.** Mark bounced the PR, so the ball is in our
court: set `rework!` (the ticket is `.WS3`, an open PR) and reset the trust
gates the reworked diff must re-clear. Use the canonical label helper:

```console
python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "rework!"
```

Then reset any settled trust gate the reworked diff must re-clear. These
commands are safe to run unconditionally: they add the owed label and remove
the done label only if it is present.

- `vera done` → `vera...`:

  ```console
  python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "vera..." --remove-if-present "vera done"
  ```

- `UI done` → `UI...`:

  ```console
  python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "UI..." --remove-if-present "UI done"
  ```

Leave `vera skip` and `UI skip` exactly as they are (a deliberate skip stays
skipped through rework). `publish-merge` clears `rework!` when it re-publishes
the PR.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "2 Gather PR information" --to-step "3 Evaluate each point"
```

If accepting the valid points would not change the code or tests at all, skip
to step 7; `publish` posts the comment explaining your position on the
debatable points. Record the jump with the re-init form (a legitimate skip of
steps 4-6), then go to step 7:

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --step "7 Call publish"
```

Otherwise continue.

### 4. Consult Bob

The agent plays both roles. Bob gives recommendations on the testing approach,
any tests to add or change beyond what Mark asked, whether to keep the rework
atomic, and the commit strategy. Translate them into concrete actions. Do not
ask the user to answer Bob's questions.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "3 Evaluate each point" --to-step "4 Consult Bob"
```

### 5. Prepare branch

Checkout and rebase are local to your worktree — no lock (P2):

```console
git checkout <branch>
git rebase origin/main
```

If the branch is not local but exists on `origin`, run `git checkout -b
<branch> origin/<branch>` first. If the rebase conflicts, resolve them, then
run `git diff --check` to catch leftover conflict markers. `git status
--short` must be clean before proceeding.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "4 Consult Bob" --to-step "5 Prepare branch"
```

### 6. Implement changes

Five sub-steps, each ending with a checkpoint. The checkpoints carry
`--from-step` declaring the step you just finished; the gate refuses the
transition if your recorded step is not that one, catching a missed sub-step.
All lockless — the work here is local to your worktree. See AGENTS-LOCAL §
Workspace coordination for the full contract.

### 6a. Implement (test-first)

Make the minimal changes the valid feedback requires. Test-first: a new
test Mark wants is written failing first; a test he wants rewritten is
changed to fail against current code first; a code change without test
changes still gets a test that would have caught the issue.

If you spot an adjacent issue in repo-tracked source during this step,
call `isitabug` (`tests-local/method-isitabug.md`) rather than ad-hoc
decide. Local-only findings go through `fixnow`
(`tests-local/method-fixnow.md`). Record the outcome line before proceeding.

**No proactive RR-fold here (deliberate, Item #620).** Unlike `work` step 10a.5 and `specify`, `redo-pr` does not sweep the refactor report for adjacent tech-debt to fold: scope is frozen on an in-review PR — Mark is reviewing a specific diff, and widening it mid-review invalidates his review. The reactive `isitabug` above stays, for genuinely-new adjacent spots. The asymmetry with `work`/`specify` is intended; do not "fix" it back into scope creep.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "5 Prepare branch" --to-step "6a Implement"
```

### 6b. Tight-loop test

```console
pnpm --filter @spem/pwa exec vitest run <changed-file relative to packages/pwa>
```

Iterate on the affected test file(s) until green.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6a Implement" --to-step "6b Tight test"
```

### 6c. Full CI gate

```console
pnpm run ci
```

The full local pipeline — `pnpm check` (knip, format:check, lint,
build:ohm, tsc, depcruise) + `pnpm build` + `pnpm test:unit`.
Mirrors the GitHub Actions `test` job, the PR-required check. Do not
skip in favour of 6b alone; the gaps are exactly where PRs fail CI.

`pnpm run ci` does NOT include integration tests. If your rework
touches build-related paths, also run `pnpm test:integration` — see
`doc/CI.md` § integration job for the canonical path list.

Run e2e tests separately if Playwright tests changed.

(Note: redo-pr has no separate "Full unit" sub-step between 6b and 6c
— unlike `work`'s 10b. The narrower scope of a rework makes that
intermediate fast-feedback step less valuable, and `pnpm run ci` runs
`test:unit` anyway so unit coverage isn't skipped.)

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6b Tight test" --to-step "6c Full CI"
```

### 6d. Review repo docs

Run `tests-local/method-sub-doc-review.md` in **update** mode: for each
`doc/*.md` the rework's changes map to (per `AGENTS-LOCAL.md` § Repo-doc
mapping), check the whole doc area against reality and edit it to match. Leave
the edits uncommitted — 6e commits them with the code. If nothing maps, record
`doc review: not applicable`.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6c Full CI" --to-step "6d Review repo docs"
```

### 6e. Commit

New commits on top — do not amend pushed commits. One commit per
coherent thought; a `fix:` or `refactor:` prefix, imperative mood. Each push
to the open PR runs the full CI workflows (a `test` run and the Netlify
preview deploy), so don't push partial work yourself — let `publish` make the
single push once the rework is complete.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6d Review repo docs" --to-step "6e Commit"
```

### 6f. Windows anti-pattern screen

Screen the reworked diff for Windows-hostile anti-patterns before it reaches the
PR — the same whole-file advisory screen `work` runs at step 13b (see there for
why whole-file). The commit is in and `HEAD` is the branch tip, so classify the
committed diff:

```console
git diff --name-only origin/main...HEAD | python scripts/windows_screen.py
```

On each surfaced hit: record it, classify it (`isitabug` for repo source,
`fixnow` for local tooling), and add a suppression to
`tests-local/windows-antipattern-suppressions.json` only if it is a confirmed
known false positive. The screen is advisory (exit 0); it informs, it does not
block.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6e Commit" --to-step "6f Windows screen"
```

### 6g. Repoint to detached origin/main

After the screen, repoint the workspace to its detached rest point (a local
checkout — no lock):

```console
git checkout --detach origin/main
```

The repoint step leaves the workspace at its detached rest point (`origin/main`)
between methods, so the next method — whether this agent's own
`publish` step or an unrelated peer — arrives at a clean rest point. `publish`
step 2 will check the feature branch back out.

Stop anything you started that does not exit on its own (watch modes,
`playwright --ui`, background scripts, dev/preview servers): survivors
burn CPU unwatched, and a runaway writer can fill the disk.

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6f Windows screen" --to-step "6g Repoint"
```

### 7. Call publish

**Report PCDs.** Include a *Potentially controversial decisions* block for your
rework calls (which of Mark's points you accepted, pushed back on, or
reinterpreted) — see AGENTS-LOCAL § Potentially controversial decisions. Scope it
to redo-pr's decisions; `publish` reports its own.

If you came through step 6 (the normal path), checkpoint step 7 complete (the
skip-to-7 branch already recorded it with the re-init form at step 3):

```console
python ~/.local/bin/lock.py update <AGENT> --method redo-pr --from-step "6g Repoint" --to-step "7 Call publish"
```

Hand to `method-publish.md`. It detects redo-pr mode, runs the Vera gate if
the `vera...` trust label is owed, updates the PR, posts the review-response comment,
and repoints to the detached rest point.
