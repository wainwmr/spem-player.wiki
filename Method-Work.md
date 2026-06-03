```text
work <issue-number>
```

Work a ticket: take it from Todo to an open PR, test-first.

Steering principles: one coherent change per commit (a commit is a single
thought expressible in one sentence); TDD by default — write the failing test
first, then the minimal code to pass; do not expand scope without Bob's
agreement; do not reformat unrelated files in a bug-fix PR; treat the
ticket spec as a starting suggestion, not a binding requirement — if the
work reveals a better approach, take it and note any significant
deviation on the ticket.

`work` is a long method. Jot progress to your handover file as you go, so a
post-compaction session can resume. The handover is memory, not a gate — do
not wait on it.

`work` holds the workspace lock from step 6 (branch creation) until step 13
(return to your home branch and release). It is the long-running task; if another
agent needs the workspace, the user pauses `work` and resumes it later.

**Every numbered step below opens with `lock.py update --step "<n
Title>" --from-step "<n-1 Title>"`. This call confirms you have
completed step n-1 (script refuses with FATAL if the lock is not
on that step) and yields to any queued peers before step n's work
begins. Together: it stops peer agents from stepping into a
half-finished window, and stops you from unknowingly skipping a
step. See AGENTS-LOCAL § Workspace coordination for the full
contract.**

**Pulsing within a multi-file step.** When one step writes or edits
several files (steps 8 and 9), call `lock.py update <AGENT> --step "<n>
<Title> <filename>"` after each file (basename only, no path). This is a
label refresh, not a transition, so pass neither `--from-step` nor
`--to-step`. The step number stays `<n>`, so the next step's opener
(`--from-step "<n> <Title>"`) still matches; `lock.py` compares the
number-token, not the label. Each pulse is an extra yield seam for
queued peers and shows them which file is in hand.

## Steps

### 1. Pre-flight

- `git status --short` must be clean; `git branch --show-current` is expected
  to be `main`. Expected git state: on `main`, clean, possibly behind
  `origin/main`. On any mismatch — a feature branch, a dirty tree, or `main`
  ahead of `origin/main` — report what was expected against what was found,
  and ask the user.
- Verify the `origin` and `fork` remotes exist.

### 2. Read material

- The full ticket specification (issue body) and every comment on it. Comments
  from Mark or the user may supersede the body.
- Refactor reports in `wiki/` for the files the ticket will touch, and the
  architecture page for the ticket's Area.
- Closely related Specified or Todo tickets.
- Existing test coverage for the affected files.
- Your open PRs (`gh pr list --repo wainwmr/spem-player --state open --author
  '@me' --json number,title`); note any that touch the same files.

### 3. Evaluate spec consistency

Compare the ticket's recommended fix against the current codebase and the
refactor reports. Note any contradiction with established conventions, any
scope that touches files the ticket does not mention, and any gap where the
spec is unclear. Carry the findings into step 4.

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

### 5. Call sync

Run `method-sync.md` to bring `main` level with `origin/main`.

### 6. Create branch

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method work --step "6 Create branch"
git checkout -b <branch> origin/main
```

Use the branch name agreed in step 4. The lock is claimed before the branch
is created and held for the rest of the implementation.

### 7. Prepare board

```console
python ~/.local/bin/lock.py update <AGENT> --step "7 Prepare board" --from-step "6 Create branch" --to-step "7 Prepare board"
```

Run `ensure-fields` (`method-ensure-board-fields.md`) for the ticket; infer
and set Type, Area, and Difficulty if missing. Set the ticket Status to In
Progress. If bundling, move the bundled tickets too.

### 8. Write tests (red)

```console
python ~/.local/bin/lock.py update <AGENT> --step "8 Write tests" --from-step "7 Prepare board" --to-step "8 Write tests"
```

Write the tests per Bob's guidance. Run them and confirm they fail. For UI,
Score, Canvas, Controls, or Audio tickets, verify the behaviour in a real
browser with Playwright (Chromium, Firefox, WebKit) — interaction, playback
state, keyboard shortcuts. Run `npm run build:ohm` first if the tests import
the Ohm grammar bundle.

After each test file you write, pulse the lock label (see "Pulsing within
a multi-file step" in the intro): `python ~/.local/bin/lock.py update <AGENT>
--step "8 Write tests <filename>"`.

### 9. Write the fix

```console
python ~/.local/bin/lock.py update <AGENT> --step "9 Write fix" --from-step "8 Write tests" --to-step "9 Write fix"
```

Write the minimal code to make the failing tests pass.

After each file you edit, pulse the lock label (see the intro):
`python ~/.local/bin/lock.py update <AGENT> --step "9 Write fix <filename>"`.

### 10. Rerun tests (green)

Four sub-steps with `update --step` between them. The inner loop iterates
on 10a until the affected tests pass; 10b–10d run once each before
commit. 10d is conditional on the change touching build-related paths.
Each sub-step is a yield point.

If any sub-step's tests fail, treat the failure as a new TDD cycle (back
to step 9 with the regression test as the new red).

#### 10a. Tight-loop test

```console
python ~/.local/bin/lock.py update <AGENT> --step "10a Tight test" --from-step "9 Write fix" --to-step "10a Tight test"
npx vitest run <changed-file>
```

(Re-entering 10a iteratively: the `--from-step` value remains "9 Write fix"
on the very first entry, then becomes "10a Tight test" on subsequent
re-entries within the same iteration loop.)

Run only the test file(s) that exercise the change. Iterate (edit, rerun)
until green. This is where most cycles happen; the fast feedback loop
is the point. Call `update --step` again when re-entering this sub-step
if the iteration took a non-trivial pause, so peers see your live
position.

#### 10b. Full unit tests

```console
python ~/.local/bin/lock.py update <AGENT> --step "10b Full unit" --from-step "10a Tight test" --to-step "10b Full unit"
npm run test:unit
```

Catches unit-test regressions outside the affected file. Fast (~10–30s).

#### 10c. Full CI gate

```console
python ~/.local/bin/lock.py update <AGENT> --step "10c Full CI" --from-step "10b Full unit" --to-step "10c Full CI"
npm run ci
```

The canonical pre-commit gate — `npm run check` (knip, format:check,
lint, build:ohm, tsc, depcruise) + `npm run build` + `npm run test:unit`.
Mirrors the GitHub Actions `test` job, the PR-required check. Do not
skip this step in favour of 10a/10b alone; the gaps between them and
the full pipeline are exactly where PRs fail CI.

`npm run ci` does NOT include integration tests; 10d covers those when
relevant.

If `npm run ci` fails on pre-existing formatting in unrelated files
(rare), verify the production build with `npx vite build`; do not
reformat unrelated files. If `origin/main` has moved since step 6,
rebase onto it now and rerun `npm run ci`.

The first `npm run ci` after a batch edit of LilyPond sources can take
10+ minutes as SVGs regenerate during the build step. This is a
one-off; subsequent runs are ~4–5 minutes. See `doc/BUILD.md` § Timing
for the mechanism and the note about non-byte-identical rebuilds.

#### 10d. Integration tests (conditional)

```console
python ~/.local/bin/lock.py update <AGENT> --step "10d Integration" --from-step "10c Full CI" --to-step "10d Integration"
npm run test:integration
```

**Run only if the change touches build-related paths** — the same paths
that gate the GitHub Actions `integration` job. See `doc/CI.md`
§ integration job for the canonical list (do not duplicate it here).

If the change does not touch those paths, **skip 10d entirely** and
proceed to step 11 directly; step 11's `update --step` then uses
`--from-step "10c Full CI"`. Do not call `update --step "10d
Integration"` and then skip the work — the step must actually run to be
recorded.

Run e2e tests separately if Playwright tests were added (browser
binaries must be installed).

### 11. Review repo docs

```console
python ~/.local/bin/lock.py update <AGENT> --step "11 Review repo docs" --from-step "<10c Full CI or 10d Integration>" --to-step "11 Review repo docs"
```

Use `10c Full CI` if 10d was skipped (change did not touch build paths);
use `10d Integration` if 10d ran.

Run `tests-local/method-sub-doc-review.md` in **update** mode: for each
`doc/*.md` the branch's changes map to (per `AGENTS-LOCAL.md` § Repo-doc
mapping), check the whole doc area against reality and edit it to match. Leave
the edits uncommitted — step 12 commits them with the code. Pulse the lock label
per doc updated. If nothing maps, record `doc review: not applicable`.

### 12. Commit

```console
python ~/.local/bin/lock.py update <AGENT> --step "12 Commit" --from-step "11 Review repo docs" --to-step "12 Commit"
```

One commit per coherent thought — the fix, the tests, a trivial refactor.
Clear message: a `fix:` / `feat:` / `docs:` / `refactor:` prefix, imperative
mood, no trailing period. Do not amend commits that have already been pushed.
If bundling, loop steps 8 to 12 for each bundled ticket.

### 13. Return to your home branch and release the lock

```console
python ~/.local/bin/lock.py update <AGENT> --step "13 Release" --from-step "12 Commit" --to-step "13 Release"
git checkout <AGENT>
python ~/.local/bin/lock.py release
```

This step is load-bearing. It maintains the **Lock-FREE-on-home-branch between
methods** invariant: when this method ends, the workspace is on your home branch (`<AGENT>`) and
the lock is free. Skipping it deadlocks the next method (typically
`publish`) which claims the lock fresh.

The feature branch still exists locally with the commit on it; `publish`
step 2 checks it out.

### 14. Bug-hunt opportunity

Assess honestly whether this session leaves context worth exploiting before it
is lost. Lead with the context temperature: a narrow mechanical fix taught you
little; a deep dive into a mechanism is warm. If warm, suggest up to three
targets (valid files or groups per `wiki/Architecture.md`), each with one
sentence on why now beats later. If the context is not warm, say so plainly;
do not manufacture suggestions.

### 15. Call publish

Hand to `method-publish.md`. Publish opens the PR, runs the Vera gate if
warranted, prepares the documentation updates, moves the board item to Review,
and returns to `main`.
