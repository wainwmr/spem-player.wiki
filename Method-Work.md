```text
work <issue-number>
```

Work a ticket test-first: take it from Todo through a tested, committed
change, ready to hand to `publish`. `publish` decides the terminal outcome —
a PR opened, the branch parked, or a hand-off to a Vera-capable agent — and
all are valid ends.

Steering principles: one coherent change per commit (a commit is a single
thought expressible in one sentence); TDD by default — write the failing test
first, then the minimal code to pass; do not expand scope without Bob's
agreement; do not reformat unrelated files in a bug-fix PR; treat the
ticket spec as a starting suggestion, not a binding requirement — if the
work reveals a better approach, take it. But any deviation from specified scope (a different approach, or
dropping a specified item or an adjacent refactor-report item the diff
genuinely touches) is implemented or surfaced as an explicit PCD, flagged
borderline where it is, never silently dropped. Discretion stays yours; what
you owe is the surfaced decision, not silent omission (CONTRIBUTING: preserve
behaviour unless changing it is the point).

`work` is a long method. Jot progress to your handover file as you go, so a
post-compaction session can resume. The handover is memory, not a gate — do
not wait on it.

`work` holds **no workspace lock**. It starts from the detached rest point, branches off
`origin/main`, and runs entirely in your own worktree: branch creation writes a
uniquely-named ref (no collision), the board move is item-scoped (no collision),
and the tests, code, and commit are all local. The one genuinely shared
mutation — the push to origin — lives in `publish`, not here. So work touches no
shared state and claims nothing. (See `t18-lock-principles.md` § B and
`plan-t18-rollout.md`: work is the decouple's poster child.)

**Every numbered step ends with a checkpoint** — its last action is

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "<n-1 Title>" --to-step "<n Title>"
```

— recording that you have **completed** step n. Because work holds no lock this
is a **lockless checkpoint**: it appends to your per-agent step-log and runs the
T18 order gate (which reads your current step from that log) without touching
the lock. `--method work` is required — it is what lets the call record with no
lock held. If you try to advance past a step you never recorded, the gate is
FATAL (exit 3/4): stop and reconcile, do not plough on. See AGENTS-LOCAL
§ Workspace coordination.

**Run entry and loop re-entry use the re-init form.** The opening step (1) and
any loop-back (bundling re-enters step 8) record with `--step "<n Title>"` and
**no** `--from-step`/`--to-step`. That skips the adjacency check, so a stale
step left in the log by a previous run — or the jump back to step 8 — does not
false-trip the gate. Every other step uses the `--from-step`/`--to-step`
transition form above.

**On failure, do not checkpoint.** If a step fails part-way (tests fail, build
breaks), do **not** run its checkpoint. Fix and re-run; the checkpoint fires
only when the step passes. Re-doing the current, still-unrecorded step is always
allowed, so a failure leaves you free to retry, never stuck.

## Steps

### 1. Pre-flight

- `git status --short` must be clean; `git rev-parse --abbrev-ref HEAD` is
  expected to print `HEAD` (detached at `origin/main`). Expected git state:
  detached at the `origin/main` rest point, clean, possibly behind a freshly
  fetched `origin/main`. On any mismatch — a feature branch, a dirty tree, or
  HEAD ahead of `origin/main` — report what was expected against what was
  found, and ask the user.

- Verify the `origin` and `fork` remotes exist.

- **Refuse an unapproved feature.** If the ticket is `Type: feature` and does not carry the `approved` label, **stop and do not create a branch**. Features are approved, not classified: only Andrew sets `approved`, after he and Mark agree the capability is wanted. Report that the ticket is unapproved and stop. **This is the timely enforcement point** (the audit rule is only a backstop, and it fires only when someone runs the audit). See the note on Workbench item #1295 (D3; the spec is deleted).

- **Refuse an unspecified ticket.** If the ticket carries no Vera trust label
  (`vera...`, `vera skip`, or `vera done`), `specify` has not run: **stop and
  do not create a branch**. Run `specify <NNN>` first, then `work`. Key on the
  trust label, not the spine: the spine is computed from ground truth, so a
  ticket can read `.WS2` (In Progress, branch exists) with no trust label at
  all (a ticket worked without a spec). Like the feature-approval refusal
  above, **this is the timely enforcement point** (the specify audit is only a
  backstop). The remedy is to run `specify`, then re-run `work`.

  ```console
  python scripts/work_preflight.py --require-spec <NNN>
  ```

  Non-zero: stop and report its message verbatim.

- **Epic-parent guard.** An epic (a ticket with native sub-issues) is an
  umbrella, not a unit of work — it has no branch and no PR. Query its
  sub-issue count (detection is the native summary, not a label):

  ```console
  gh api graphql -f query='query { repository(owner:"wainwmr", name:"spem-player") { issue(number:<NNN>) { subIssuesSummary { total } } } }' --jq '.data.repository.issue.subIssuesSummary.total'
  ```

  If the total is greater than 0, **refuse and redirect** — do not create a
  branch for the parent. List the children and stop:

  ```console
  gh api repos/wainwmr/spem-player/issues/<NNN>/sub_issues --jq '.[].number'
  ```

  Report: "Ticket `#<NNN>` is an epic (`<N>` sub-issues), an umbrella with no
  branch of its own. Run `work` on a child instead: `#<AAA>`, `#<BBB>`."

- **Check for an existing open PR from anyone.** Before creating a branch, ask
  perseus whether this ticket already has an open PR. Mark's PRs matter most:
  they do not enter the Review column, so anything keyed on board status is
  blind to them; key on the open PR instead.

  ```console
  python scripts/work_preflight.py <NNN>
  ```

  The helper searches open PR bodies for a reference to `#<NNN>` (`Fixes`,
  `Closes`, `See`, `Refs`, `References`, `Addresses`, `Towards`, `For`, or
  bare `#<NNN>`). If it
  exits non-zero, stop and report its message verbatim: "Ticket `#<NNN>`
  already has open PR `#<MMM>`, by `<author>`. Do not create a branch. Ask the
  coordinator whether to review that PR, wait, or take a different ticket."

```console
python ~/.local/bin/lock.py update <AGENT> --method work --step "1 Pre-flight"
```

### 2. Read material

- The full ticket specification (issue body) and every comment on it. Comments
  from Mark or the user may supersede the body.

- Refactor reports in `wiki/` for the files the ticket will touch, and the
  architecture page for the ticket's Area.

- Closely related Specified or Todo tickets.
- Existing test coverage for the affected files.
- Your open PRs (`python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open --author wainwright1000`); note any that touch the same files.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "1 Pre-flight" --to-step "2 Read material"
```

### 3. Evaluate spec consistency

Compare the ticket's recommended fix against the current codebase and the
refactor reports. Note any contradiction with established conventions, any
scope that touches files the ticket does not mention, and any gap where the
spec is unclear. Carry the findings into step 4. If the code contradicts the ticket, re-classify the finding. **Never on a feature:** there is no feature bucket, so re-classifying a `Type: feature` ticket pushes it down the tech-debt branch, which is the same landmine `specify` guards against, one method later. On a feature, a code-versus-spec contradiction is a **spec problem**: re-specify it, or escalate to Andrew. See the note on Workbench item #1295 (D5; the spec is deleted).

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "2 Read material" --to-step "3 Evaluate spec"
```

### 4. Consult Bob

The agent plays both roles. Bob gives recommendations on: whether to bundle
closely related tickets or keep the work atomic; whether the testing approach
is adequate; whether any trivial refactor belongs as a separate commit; the
branch name (`andrew/<issue>-<brief-description>`, per `doc/CONTRIBUTING.md`);
whether overlapping open PRs create a sequencing risk; whether the step-3 gaps
need clarifying with Mark before coding.

Translate Bob's recommendations into concrete actions: which tickets are
bundled, which test files to write, the exact branch name, the commit plan.
Do not ask the user to answer Bob's questions.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "3 Evaluate spec" --to-step "4 Consult Bob"
```

### 5. Fetch origin

```console
git fetch origin
```

Step 6 branches from `origin/main`, so a fetch is all that is needed to pick
up Mark's latest before branching. Read-only; work holds no lock anywhere.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "4 Consult Bob" --to-step "5 Fetch origin"
```

### 6. Create branch

```console
git checkout -b <branch> origin/main
```

Use the branch name agreed in step 4. The branch ref is uniquely named, so
creating it collides with no peer — no lock needed.

Set the wait-state spine to `.WS2` now the branch exists (an item-scoped label
edit, no lock):

```console
python scripts/ws.py set <NNN>
```

`ws set` recomputes from ground truth — a branch with no open PR is `.WS2` —
and clears any prior spine label. Keep keying `work`'s own logic on real state
(the branch, the open PR, the lock), never on the label.

You are now on `origin/main`'s code, which may carry a newer `package-lock.json`
than your last install in this worktree (Mark's dependency merges —
`report`/`consequences` flag these). If it changed, sync `node_modules` before
the test and build steps below, or they run against stale deps:

```console
pnpm install --frozen-lockfile
```

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "5 Fetch origin" --to-step "6 Create branch"
```

### 7. Prepare board

Run `ensure-board-fields` (`method-ensure-board-fields.md`) for the ticket; infer
and set Type, Area, and Difficulty if missing. Move the ticket to In
Progress with `python scripts/op.py --agent <AGENT> board-move <NNN> --to "In Progress"`
(the canonical Status move, #624). If bundling, move the bundled tickets too. (The board move is
item-scoped — no lock, per `publish-merge`'s board-move precedent.)

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "6 Create branch" --to-step "7 Prepare board"
```

### 8. Write tests (red)

Write the tests per Bob's guidance. Run them and confirm they fail. For UI,
Score, Canvas, Controls, or Audio tickets, verify the behaviour in a real
browser with Playwright (Chromium, Firefox, WebKit) — interaction, playback
state, keyboard shortcuts. Run `pnpm build:ohm` first if the tests import
the Ohm grammar bundle.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "7 Prepare board" --to-step "8 Write tests"
```

### 9. Write the fix

Write the minimal code to make the failing tests pass.

If you spot an adjacent issue in repo-tracked source during this step,
call `isitabug` (`tests-local/method-isitabug.md`) rather than ad-hoc
decide. If you spot an adjacent issue in local-only files (`scripts/`,
`tests-local/`, `AGENTS-LOCAL.md`, etc.), call `fixnow`
(`tests-local/method-fixnow.md`) rather than ad-hoc decide. Record the
outcome line before proceeding.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "8 Write tests" --to-step "9 Write fix"
```

### 10. Rerun tests (green)

Three sub-steps, each ending with a checkpoint. The inner loop iterates on 10a
until the affected tests pass; 10b and 10c run once each before commit.

If a sub-step's tests fail, treat the failure as a new TDD cycle (back to step 9
with the regression test as the new red) and do **not** checkpoint the failed
sub-step — re-running an unrecorded step is always allowed.

**Wide multi-cluster failure: fan out the triage.** When a green-gate rerun (10b
or 10c) returns many failures spanning *several distinct clusters* (different
files or subsystems, not one cluster's cascade), triage them in parallel rather
than in-window: resolve the spawn with the recipe helper
(`python scripts/op.py spawn-recipe --need search`) and spawn one such
subagent per cluster, each returning a one-line root cause for its
cluster. A single-cluster failure stays in-window; do not fan out on a narrow
failure. The fan-out is a #359 batch: spawn with `run_in_background`, treat any
subagent past ~15 minutes as a stall and `TaskStop` it, and on a stopped member
re-run it once then proceed without it (the gap rule), recording the skipped
cluster. The per-cluster root-cause lines return to the parent, which confirms
each and acts; the frontier judgement (which fix, whether a failure is a real
defect, the back-to-step-9 TDD cycle) stays with the parent. Same shape as the #458/#459
fan-outs (#422); `redo-pr` and bug-hunt coverage triage are the other
consumers.

### 10a. Tight-loop test

```console
pnpm --filter @spem/pwa exec vitest run <test-file-relative-to-packages/pwa>
```

Run only the test file(s) that exercise the change. The path is relative to
`packages/pwa` because the command runs inside that package. For example, for
`packages/pwa/src/test/common.test.ts` run `src/test/common.test.ts`. Iterate
(edit, rerun) until green. This is where most cycles happen; the fast feedback
loop is the point. Checkpoint only once the affected tests pass:

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "9 Write fix" --to-step "10a Tight test"
```

### 10a.5 Fold-review (RR-fold Pass 2)

With the ticket's own tests green, review the **actual diff** (`git diff origin/main...HEAD` plus any uncommitted change) for RR-fold opportunities — adjacency is only now judgeable against real hunks, which often go wider than `specify` anticipated. For each open tech-debt (Refactor) item in the refactor report(s) of the changed files, apply the **fold rule** (`method-specify` step 7); here the enclosing unit is the actual diff hunks plus the function/block they sit in. Fold the adjacent ones; leave the rest.

Each fold is RGR'd on the fast 10a loop and committed at **step 12** as its own `refactor:` commit — the single 10b/10c pass below then absorbs the ticket plus all folds, with no extra full-suite runs. A fold whose test fails is not an automatic back-out: RR items are defect-candidates, so investigate (the refactor is wrong, or it exposed a genuine defect → `isitabug`). Record the folds on the ticket; the refactor report is flipped to Resolved **post-merge** by `publish` step 5, never here (work holds no lock and edits no shared tree). With no adjacent RR tech-debt, record `fold: none`. The reactive `isitabug` at step 9 still covers genuinely-new spots.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "10a Tight test" --to-step "10a.5 Fold-review"
```

### 10b. Full unit tests

```console
pnpm test:unit
```

Catches unit-test regressions outside the affected file. Fast (~10–30s).

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "10a.5 Fold-review" --to-step "10b Full unit"
```

### 10c. Full CI gate

```console
pnpm run ci
```

The canonical pre-commit gate — `pnpm check` (knip, format:check,
lint, build:ohm, tsc, depcruise) + `pnpm build` + `pnpm test:unit`.
Mirrors the GitHub Actions `test` job, the PR-required check. Do not
skip this step in favour of 10a/10b alone; the gaps between them and
the full pipeline are exactly where PRs fail CI.

`pnpm run ci` does NOT include the LilyPond integration tests, and
neither does the PWA `test` job: they run in the Scores CI workflow
(`scores-ci.yml`), whose `packages/scores/**` path filter covers build
scripts, sources, and tests alike (#558's gap is closed). **If the
change touches `packages/scores/`** (build scripts, sources, or tests)
**also run** `pnpm run test:lilypond` here before checkpointing: CI
covers it only after a push, so the local run keeps a red inside the
inner loop. On Windows the script's glob
does not expand (#548) — pass the test file paths explicitly to
`pnpm --filter @spem/scores exec vitest run <test-file-relative-to-packages/scores>`. Run e2e tests separately if Playwright tests
were added (browser binaries must be installed).

If `pnpm run ci` fails on pre-existing formatting in unrelated files
(rare), verify the production build with `pnpm --filter @spem/pwa exec vite build`; do not
reformat unrelated files. If `origin/main` has moved since step 6,
rebase onto it now and rerun `pnpm run ci`.

The first `pnpm run ci` after a batch edit of LilyPond sources can take
10+ minutes as SVGs regenerate during the build step. This is a
one-off; subsequent runs are ~4–5 minutes. See `doc/BUILD.md` § Timing
for the mechanism and the note about non-byte-identical rebuilds.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "10b Full unit" --to-step "10c Full CI"
```

### 11. Review repo docs

Run `tests-local/method-sub-doc-review.md` in **update** mode: for each
`doc/*.md` the branch's changes map to (per `AGENTS-LOCAL.md` § Repo-doc
mapping), check the whole doc area against reality and edit it to match. Leave
the edits uncommitted — step 12 commits them with the code. If nothing maps,
record `doc review: not applicable`.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "10c Full CI" --to-step "11 Review repo docs"
```

### 12. Commit

One commit per coherent thought — the fix, the tests, a trivial refactor.
Clear message: a `fix:` / `feat:` / `docs:` / `refactor:` prefix, imperative
mood, no trailing period. Do not amend commits that have already been pushed.

If bundling, repeat steps 8–12 for each bundled ticket. Re-enter step 8 for each
subsequent ticket with the re-init form (`--step "8 Write tests"`, no
`--from-step`/`--to-step`), then checkpoint 9–12 normally within each pass.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "11 Review repo docs" --to-step "12 Commit"
```

### 13. Change-time change screens

With the commit in and `HEAD` at the branch tip (step 14 repoints next), derive
the changed-file list **once** and run both change-time screens over it — the
`expensive` classifier (13a) and the Windows anti-pattern screen (13b):

```console
CHANGED=$(git diff --name-only origin/main...HEAD)
```

Feed `$CHANGED` to each sub-step rather than re-running `git diff`.

### 13a. Set the expensive label

Reflect the branch's SVG-cache-bust cost on the board so the park-sweep and the
coordinator can read it cheaply. Classify the committed diff and set or clear
`expensive` to match:

```console
echo "$CHANGED" | python scripts/expensive_check.py
```

- `expensive` (the diff touches the score build — `packages/scores/build/**` or
  `.github/workflows/scores-ci.yml`) → add the label:
  `python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "expensive"`.

- otherwise → if the ticket carries a stale `expensive` (e.g. from an earlier
  `specify` prediction that the real diff no longer matches), remove it:
  `python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --remove-if-present "expensive"`.

The label is the cheap board projection; `publish` step 7 re-derives the class
from the actual diff at routing time, so a wrong label here cannot misroute —
it only keeps the board glance honest. The edit is item-scoped, so no lock,
like the `ws set` in step 6.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "12 Commit" --to-step "13a Set expensive label"
```

### 13b. Windows anti-pattern screen

Screen the changed files for Windows-hostile anti-patterns before they reach a
PR. The screen is **whole-file** (not changed-lines-only) so a pattern
reintroduced by a file move is caught — git rename-detection reports moved lines
as unchanged, so a changed-lines screen would look past it — and **advisory**,
never a gate, with a known-false-positive suppression list so only genuine,
genuinely-new hits surface:

```console
echo "$CHANGED" | python scripts/windows_screen.py
```

On each surfaced hit: record it, classify it (`isitabug` for repo source,
`fixnow` for local tooling), and add a suppression to
`tests-local/windows-antipattern-suppressions.json` **only** if it is a
confirmed known false positive. A clean run needs no action. The screen exits 0
either way; it informs, it does not block the commit.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "13a Set expensive label" --to-step "13b Windows screen"
```

### 14. Repoint to detached origin/main

```console
git checkout --detach origin/main
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "13b Windows screen" --to-step "14 Repoint to rest"
```

This step leaves the worktree at its detached rest point (`origin/main`), so a
post-compaction re-entry and the hand-off to `publish` both start from the
expected place. The feature branch still exists locally with the commit on it;
`publish` step 2 checks it out. (work held no lock, so there is nothing to
release.)

Stop anything you started that does not exit on its own (watch modes,
`playwright --ui`, background scripts, dev/preview servers): survivors
burn CPU unwatched, and a runaway writer can fill the disk.

### 15. Bug-hunt opportunity

Assess honestly whether this session leaves context worth exploiting before it
is lost. Lead with the context temperature: a narrow mechanical fix taught you
little; a deep dive into a mechanism is warm. If warm, suggest up to three
targets (valid files or groups per `wiki/Architecture.md`), each with one
sentence on why now beats later. If the context is not warm, say so plainly;
do not manufacture suggestions.

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "14 Repoint to rest" --to-step "15 Bug-hunt opportunity"
```

### 16. Publish hand-off

**Report PCDs.** In your hand-off report, include a *Potentially
controversial decisions* block for the calls made during this work — scope it
to work's own decisions (`publish` reports its own). See AGENTS-LOCAL §
Potentially controversial decisions.

Record the final checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method work --from-step "15 Bug-hunt opportunity" --to-step "16 Publish hand-off"
```

Then hand to `method-publish.md`, **regardless of your Vera capability**. The
Vera decision was made at `specify` (the trust label); `publish` reads it and
owns the capability hand-off: it opens the PR, runs the Vera gate if `vera...`
is owed, prepares the documentation updates, and moves the board item to
Review.

If `vera...` is owed and you are not Vera-capable, `publish` step 3 makes a
clean hand-off: it sets the `ready` label, pushes the branch, and leaves the
ticket In Progress for a Vera-capable agent to take via `resume <NNN>` ->
`publish`. That is a normal terminal outcome, not a failure: your branch and
commits are safe, and the gate is simply owed to a capable agent. If the trust
label is `vera skip` or `vera done`, `publish` completes the PR itself; Vera
capability is needed only to run the gate, not to publish.
