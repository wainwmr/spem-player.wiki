```text
redo-pr <pr-number>
```

Rework a PR after Mark has asked for changes — through a `CHANGES_REQUESTED`
review, or through a comment. Run when Mark has reviewed an open PR and wants
changes.

`redo-pr` claims the workspace lock at step 5, before checking out the branch,
and releases it after the final commit in step 6. It never hands to `publish`
while holding the lock.

## Steps

### 1. Pre-flight

`git status --short` must be clean. Expected git state on entry: a clean
working tree. On a mismatch, report it and ask the user before going further.
The PR branch is checked out in step 5.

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

Mark asks for rework either through a `CHANGES_REQUESTED` review or through a
comment; treat either as a request for changes. If the PR state is `MERGED`,
stop — this is the wrong method.

Check branch state: whether the branch still exists locally and on `origin`,
and whether it needs rebasing onto `origin/main`. List your other open PRs
and note any that touch the same files.

### 3. Evaluate each point

Assess each point of Mark's feedback against project conventions, TDD, and the
existing code: valid (a real defect or gap), debatable (plausible but you
disagree — frame the disagreement as a question), or wrong (note why).

If accepting the valid points would not change the code or tests at all, skip
to step 7; `publish` posts the comment explaining your position on the
debatable points. Otherwise continue.

### 4. Consult Bob

The agent plays both roles. Bob gives recommendations on the testing approach,
any tests to add or change beyond what Mark asked, whether to keep the rework
atomic, and the commit strategy. Translate them into concrete actions. Do not
ask the user to answer Bob's questions.

### 5. Prepare branch

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method redo-pr --step "5 Prepare branch"
git checkout <branch>
git rebase origin/main
```

If the branch is not local but exists on `origin`, run `git checkout -b
<branch> origin/<branch>` first. If the rebase conflicts, resolve them, then
run `git diff --check` to catch leftover conflict markers. `git status
--short` must be clean before proceeding.

### 6. Implement changes

Five sub-steps with `update --step` between them. Each call carries
`--from-step` declaring the step you just finished — the script refuses
the transition if the lock is not on that step, catching missed
sub-steps before you can step on a peer's work. See AGENTS-LOCAL §
Workspace coordination for the full contract.

#### 6a. Implement (test-first)

```console
python ~/.local/bin/lock.py update <AGENT> --step "6a Implement" --from-step "5 Prepare branch" --to-step "6a Implement"
```

Make the minimal changes the valid feedback requires. Test-first: a new
test Mark wants is written failing first; a test he wants rewritten is
changed to fail against current code first; a code change without test
changes still gets a test that would have caught the issue.

#### 6b. Tight-loop test

```console
python ~/.local/bin/lock.py update <AGENT> --step "6b Tight test" --from-step "6a Implement" --to-step "6b Tight test"
npx vitest run <changed-file>
```

Iterate on the affected test file(s) until green.

#### 6c. Full CI gate

```console
python ~/.local/bin/lock.py update <AGENT> --step "6c Full CI" --from-step "6b Tight test" --to-step "6c Full CI"
npm run ci
```

The full local pipeline — `npm run check` (knip, format:check, lint,
build:ohm, tsc, depcruise) + `npm run build` + `npm run test:unit`.
Mirrors the GitHub Actions `test` job, the PR-required check. Do not
skip in favour of 6b alone; the gaps are exactly where PRs fail CI.

`npm run ci` does NOT include integration tests. If your rework
touches build-related paths, also run `npm run test:integration` — see
`doc/CI.md` § integration job for the canonical path list.

Run e2e tests separately if Playwright tests changed.

(Note: redo-pr has no separate "Full unit" sub-step between 6b and 6c
— unlike `work`'s 10b. The narrower scope of a rework makes that
intermediate fast-feedback step less valuable, and `npm run ci` runs
`test:unit` anyway so unit coverage isn't skipped.)

#### 6d. Review repo docs

```console
python ~/.local/bin/lock.py update <AGENT> --step "6d Review repo docs" --from-step "6c Full CI" --to-step "6d Review repo docs"
```

Run `tests-local/method-sub-doc-review.md` in **update** mode: for each
`doc/*.md` the rework's changes map to (per `AGENTS-LOCAL.md` § Repo-doc
mapping), check the whole doc area against reality and edit it to match. Leave
the edits uncommitted — 6e commits them with the code. If nothing maps, record
`doc review: not applicable`.

#### 6e. Commit + return to your home branch

```console
python ~/.local/bin/lock.py update <AGENT> --step "6e Commit" --from-step "6d Review repo docs" --to-step "6e Commit"
```

New commits on top — do not amend pushed commits. One commit per
coherent thought; a `fix:` or `refactor:` prefix, imperative mood. Each push
to the open PR runs the full CI workflows (a `test` run and the Netlify
preview deploy), so don't push partial work yourself — let `publish` make the
single push once the rework is complete. After the final commit, return the
workspace to your home branch and release the lock:

```console
git checkout <AGENT>
python ~/.local/bin/lock.py release
```

The checkout-home-branch step preserves the invariant that the workspace is on
your home branch whenever the lock is FREE, so the next agent's claim — whether
this agent's own `publish` step or an unrelated peer — arrives on a
clean home branch. `publish` step 2 will check the feature branch back out.

### 7. Call publish

Hand to `method-publish.md`. It detects redo-pr mode, runs the Vera gate if
the `Vera` label is set, updates the PR, posts the review-response comment,
and returns to your home branch.
