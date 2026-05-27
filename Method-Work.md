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
not block on it.

`work` holds the workspace lock from step 6 (branch creation) until step 12
(return to main and release). It is the long-running task; if another
agent needs the workspace, the user pauses `work` and resumes it later.

**Every numbered step below opens with `lock.py update --step "<n
Title>" --from-step "<n-1 Title>"`. This call confirms you have
completed step n-1 (script refuses with FATAL if the lock is not
on that step) and yields to any queued peers before step n's work
begins. Together: it stops peer agents from stepping into a
half-finished window, and stops you from unknowingly skipping a
step. See AGENTS-LOCAL § Workspace coordination for the full
contract.**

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
python scripts/lock.py claim <AGENT> <branch> --method work --step "6 Create branch"
git checkout -b <branch> origin/main
```

Use the branch name agreed in step 4. The lock is claimed before the branch
is created and held for the rest of the implementation.

### 7. Prepare board

```console
python scripts/lock.py update <AGENT> --step "7 Prepare board" --from-step "6 Create branch"
```

Run `ensure-fields` (`method-ensure-board-fields.md`) for the ticket; infer
and set Type, Area, and Difficulty if missing. Set the ticket Status to In
Progress. If bundling, move the bundled tickets too.

### 8. Write tests (red)

```console
python scripts/lock.py update <AGENT> --step "8 Write tests" --from-step "7 Prepare board"
```

Write the tests per Bob's guidance. Run them and confirm they fail. For UI,
Score, Canvas, Controls, or Audio tickets, verify the behaviour in a real
browser with Playwright (Chromium, Firefox, WebKit) — interaction, playback
state, keyboard shortcuts. Run `npm run build:ohm` first if the tests import
the Ohm grammar bundle.

### 9. Write the fix

```console
python scripts/lock.py update <AGENT> --step "9 Write fix" --from-step "8 Write tests"
```

Write the minimal code to make the failing tests pass.

### 10. Rerun tests (green)

Three sub-steps with `update --step` between them. The inner loop iterates
on 10a until the affected tests pass; 10b and 10c run once each before
commit. Each sub-step is a yield point.

#### 10a. Tight-loop test

```console
python scripts/lock.py update <AGENT> --step "10a Tight test" --from-step "9 Write fix"
npx vitest run <changed-file>
```

(Re-entering 10a iteratively: the `--from-step` value remains "9 Write fix"
on the very first entry, then becomes "10a Tight test" on subsequent
re-entries within the same iteration loop.)

Run only the test file(s) that exercise the change. Iterate (edit, rerun)
until green. This is where most cycles happen; the fast feedback loop
is the point. Call `update --step` again when re-entering this sub-step
if the iteration took a non-trivial pause, so the auto-yield can fire.

#### 10b. Full vitest

```console
python scripts/lock.py update <AGENT> --step "10b Full vitest" --from-step "10a Tight test"
npm test
```

Catches regressions outside the affected file. If this fails, treat the
failure as a new TDD cycle (back to step 9 with the regression test as
the new red).

#### 10c. Full CI gate

```console
python scripts/lock.py update <AGENT> --step "10c Full CI" --from-step "10b Full vitest"
npm run ci
```

The canonical pre-commit gate — knip, format:check, lint, build:ohm, tsc,
build, depcruise, vitest. This mirrors the GitHub Actions CI workflow.
Do not skip this step in favour of 10a/10b alone; the gaps between them
and the full pipeline are exactly where PRs fail CI. Run e2e tests
separately if Playwright tests were added (browser binaries must be
installed).

If `npm run ci` fails on pre-existing formatting in unrelated files
(rare), verify the production build with `npx vite build`; do not
reformat unrelated files. If `origin/main` has moved since step 6,
rebase onto it now and rerun `npm run ci`.

The first `npm run ci` after a batch edit of LilyPond sources can take
10+ minutes as SVGs regenerate. This is a one-off; subsequent runs are
~4–5 minutes. See `doc/BUILD.md` § Timing for the mechanism and the
note about non-byte-identical rebuilds.

### 11. Commit

```console
python scripts/lock.py update <AGENT> --step "11 Commit" --from-step "10c Full CI"
```

One commit per coherent thought — the fix, the tests, a trivial refactor.
Clear message: a `fix:` / `feat:` / `docs:` / `refactor:` prefix, imperative
mood, no trailing period. Do not amend commits that have already been pushed.
If bundling, loop steps 8 to 11 for each bundled ticket.

### 12. Return to main and release the lock

```console
python scripts/lock.py update <AGENT> --step "12 Release" --from-step "11 Commit"
git checkout main
python scripts/lock.py release
```

This step is load-bearing. It maintains the **Lock-FREE-on-main between
methods** invariant: when this method ends, the workspace is on `main` and
the lock is free. Skipping it deadlocks the next method (typically
`publish`) which claims the lock fresh.

The feature branch still exists locally with the commit on it; `publish`
step 2 checks it out.

### 13. Bug-hunt opportunity

Assess honestly whether this session leaves context worth exploiting before it
is lost. Lead with the context temperature: a narrow mechanical fix taught you
little; a deep dive into a mechanism is warm. If warm, suggest up to three
targets (valid files or groups per `wiki/Architecture.md`), each with one
sentence on why now beats later. If the context is not warm, say so plainly;
do not manufacture suggestions.

### 14. Call publish

Hand to `method-publish.md`. Publish opens the PR, runs the Vera gate if
warranted, prepares the documentation updates, moves the board item to Review,
and returns to `main`.
