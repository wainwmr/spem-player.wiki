```text
publish <branch-name>
```

Carry a feature branch to one of its two terminal outcomes — a pull request
opened to Mark, or the branch parked on fork — through the Vera gate, the
documentation prep, and the conflict/Review-queue gate. Both are successful
ends; the conflict gate (step 7) routes between them. Either outcome is a
complete, expected result of `publish`: do not present the routing as a choice,
or treat a park as a shortfall. Run from the feature
branch.

`publish` may be called from `method-work.md` or `method-redo-pr.md`, or
directly by the user. It owns the Vera gate; the Vera decision now lives in `specify`.

`publish` itself claims the workspace lock only at the Vera-deferred hand-off in
step 3, around the commit / push / label / checkout sequence. The Vera gate
(step 3, capable path) and the child methods (`publish-merge`, `publish-park`)
manage their own claims. Every claim records the method and step, so the lock
file shows what is in progress.

**End-of-step checkpoints (T18).** Every numbered step ends with a checkpoint —
its last action records that you have **completed** the step:

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "<n-1 Title>" --to-step "<n Title>"
```

Publish's mainline holds **no workspace lock** (the push lives in the child
methods), so steps 1-7 are lockless checkpoints; `--method publish` is required
so the call records with no lock held. The opening step (1) uses the **re-init
form** (`--step "1 Detect mode"`, no `--from-step`/`--to-step`), which skips the
adjacency check. If you try to advance past a step you never recorded, the gate
is FATAL (exit 3/4): stop and reconcile, do not plough on. **On failure, do not
checkpoint** — fix and re-run the still-unrecorded step. The sole lock window is
the step-3 Vera-deferred hand-off (commit / push / label / checkout), which then
exits the method without checkpointing.

At step 7 the method splits in two. The conflict gate's outcome routes to
either `method-publish-merge.md` (no conflict, open the PR) or
`method-publish-park.md` (conflict, push to fork and park). Both child
methods end with `Repoint to detached origin/main` and `Retrospective`; the duplication
is shallow (each tail is a single short step pointing at canonical
patterns).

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

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --step "1 Detect mode"
```

### 2. Verify entry state

- **Refuse an unapproved feature.** If the ticket is `Type: feature` and lacks the `approved` label, **stop**: do not open a PR, and do not park. This is the last human-free chokepoint before the **autonomous** park-sweep pushes to Mark's repo. See the note on Workbench item #1295 (D7; the spec is deleted).

- `git status --short` is clean.
- `git fetch origin` first.
- Switch to the feature branch if not already on it:

  ```console
  git checkout <branch>
  ```

  Accept either the detached rest point (detached at `origin/main`) or the feature branch as the entry state. `work` and
  `redo-pr` both end detached at `origin/main` with the feature branch retained locally
  (preserving the "lock FREE implies workspace at its detached rest point" invariant);
  publish brings the feature branch back into the working tree here. A
  direct user invocation of `publish` from the detached rest point is also valid. Any
  other branch on entry is a user mistake — report and ask.

- Verify the feature branch is current with `origin/main`. Check
  `git rev-list --count HEAD..origin/main`:

  - **Zero** — branch is current. **Proceed only if the check gate has already run
    against *this* `origin/main`.** It has when `work` step 10c or the Vera gate
    just ran it and main has not moved since; it has **not** when the branch was
    rebased by someone else earlier (`publish-queue` step 2 rebases the whole park
    up front, so a branch reaches here reporting zero-behind and untested against
    the main it was rebased onto). When in doubt, run it: the cost is a few minutes,
    and the alternative is red CI in front of Mark.

    ```console
    pnpm --filter @spem/pwa check
    pnpm test
    ```

  - **Non-zero, clean rebase available** (test with `git rebase origin/main`,
    no conflicts) — re-rebase before proceeding. This is the common case when
    `origin/main` moved during `redo-pr` step 6 or while waiting for a Vera gate.
    No user prompt needed, but **the rebase is not silent any more: re-run the
    check gate on the rebased tip before you go on.**

    ```console
    pnpm --filter @spem/pwa check
    pnpm test
    ```

    A clean rebase is not a working branch. Git detects clashing *text*; it cannot
    know that this branch's own new rule makes a file that arrived on main
    afterwards illegal. That is how PR #808 reached Mark with red CI on 2026-07-13
    (Item [#1305](https://github.com/wainwright1000/spem-tools/issues/1305)). If
    the gate fails, stop: do not open or update the PR, and fix the branch first.

  - **Non-zero, rebase conflicts** — abort the rebase, report which files
    conflicted, and ask the user. Manual resolution required.

- Other mismatches (dirty tree, branch not for ticket `NNN`): report and
  ask the user. Do not proceed on a guess.

- A ticket exists for the change. The branch name `andrew/NNN-...` requires a
  ticket number; if none exists, run `ticket` first.

- **Epic-parent guard.** An epic (a ticket with native sub-issues) is an
  umbrella with no branch or PR of its own. Query its sub-issue count (the
  native summary, not a label — see `work` step 1 for the exact query):

  ```console
  gh api graphql -f query='query { repository(owner:"wainwmr", name:"spem-player") { issue(number:<NNN>) { subIssuesSummary { total } } } }' --jq '.data.repository.issue.subIssuesSummary.total'
  ```

  If the total is greater than 0, **refuse and redirect**: "`#<NNN>` is an epic;
  publish its children, not the umbrella." Do not open a PR for the parent.

Step 2 records **no checkpoint of its own**: a `### N.` heading with a
`### Na.` sibling is dropped from the parsed step list (#1080), so the T18
gate refuses a `--to-step "2 ..."` (exit 4). Step 2a's checkpoint below
covers both steps; do not re-add a step-2 checkpoint command here.

### 2a. Likelihood gate (work mode; Item #1354)

Before spending a Vera gate, hold a candidate that is likely to conflict with
work already in play, so gate verdicts stop going stale in the park. Run the
decision (dry-run prints it; the classifier, whitelist and blocker choice live
in `scripts/publish_hold_gate.py`):

```console
python scripts/publish_hold_actions.py hold <NNN>
```

- `proceed` (no overlap, a whitelisted overlap, or a `high` candidate clear of
  in-review and `high` overlaps): continue to step 3.
- `hold`: re-run as
  `python scripts/publish_hold_actions.py --agent <AGENT> --execute hold <NNN>`
  (the flags precede the subcommand; under the workspace lock it pushes the
  branch to fork, sets the native blockedBy on the named blocker, posts the
  one-line ticket comment naming the intersecting files, and idempotently
  bumps the blocker to the top of its column), then EXIT publish. The ticket
  stays In Progress with its `.WS2` spine, no `parked` label and no gate run;
  the sweep cannot select it, and the merge-wake unblock scan
  (`method-sweep-parked.md`) picks it up when its blocker closes. The hold
  path does NOT set the `ready` label, does NOT file a Workbench park item,
  and does NOT touch `~/.tele-sweep-on`.

Redo-pr mode skips this gate: an open PR is already in play by definition.
A skipped gate still **records the checkpoint below** (a skip completes the
step), or step 3's gate refuses the advance.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "1 Detect mode" --to-step "2a Likelihood gate"
```

### 3. Vera gate

The Vera **decision** is made at `specify` (the trust label `vera...` or
`vera skip`); `publish` does not re-decide. **Read the ticket's Vera trust
label and obey it:**

- `vera skip`, or a still-fresh `vera done` (trustworthy): the gate is not
  owed. Skip to step 4. A `vera done` is fresh only against the base it was
  gated on, so before obeying it, expire it on base movement (Item #1342):
  run `_vera_expired_reason` in `scripts/sweep_publish.py` (it parses `Gated
  at base` from the ticket's latest synthesis comment and checks whether
  `origin/main` has since moved through the branch's footprint or past the
  provisional commit count K). A non-None verdict flips `vera done` back to
  `vera...` (`op.py issue-label <NNN> --repo wainwmr/spem-player
  --remove "vera done" --add "vera..."`) and the gate is owed. `vera skip`
  is never repainted.

- `vera...` (a gate is owed): run the gate, below. A ticket with no Vera trust
  label at all is treated as `vera...` (the safe default).

To run the gate, check whether this
agent has the Vera capability:

```console
python ~/.local/bin/capability.py <AGENT> has-vera
```

Exit 0 (capable): run the Vera gate (`method-sub-vera-gate.md`). The gate
runs the toolkit, works through the findings, commits fixes to the branch,
and manages its own lock claims. On a clean pass it flips `vera...` to
`vera done`.

Exit 1 (not capable): hand off cleanly here. The trust label already records
that the gate is owed; running the **gate** just needs a Vera-capable agent.
The hand-off is a normal terminal outcome, not a failure or a dead-end: the
branch is preserved and a capable agent takes the gate. Perceived triviality
is never grounds to skip the hand-off.

The hand-off mutates the workspace (commit, push, checkout) and the board
(labels), which require the lock. `work` holds no lock (it is lockless), so
claim fresh:

1. `python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish --step "3 Vera deferred"`
2. Commit any pending workspace changes on the feature branch.
3. Set the `ready` label so the hand-off is visible on the board (work is
   complete, awaiting the gate):
   `python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "ready"`

4. `git push --force-with-lease origin <branch>` to push, so the capable
   agent can fetch.

5. `git checkout --detach origin/main` to preserve the lock-FREE-at-rest invariant.
6. `python ~/.local/bin/lock.py release`
7. Report: "Vera gate owed for #<NNN> (`vera...`); not Vera-capable on
   `<AGENT>`, so the gate is handed off. Ticket stays In Progress with
   `ready` set. A Vera-capable agent takes it via `resume <NNN>` -> `publish`."

Chained invocation under a caller-held lock (for example, a future
`publish-queue` loop holding the lock across the queue) is handled by
the unified claim: each `claim` in this file and its children
auto-releases the caller's same-agent lock and proceeds under a fresh
one (exit 5 + retry), and the caller reclaims afterward. See
`AGENTS-LOCAL.md` § Workspace coordination.

Exit publish (do not proceed to steps 4-7). When a capable agent later runs
`publish <NNN>`, step 1 detects the existing PR (redo-pr mode) or the In
Progress ticket (work mode), step 3 reads `vera...` (gate owed), the
capability check passes, and the gate runs.

If the gate ran, run the bug-hunt-opportunity assessment while the gate's code
work is still warm: an honest context-temperature read, and up to three
suggested targets if the context is worth exploiting now.

Checkpoint step 3 on every path that does not hand off (the not-capable
hand-off above exits the method without advancing):

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "2a Likelihood gate" --to-step "3 Vera gate"
```

### 4. UI sign-off

The UI **decision** is made at `specify` (the trust label `UI...` or
`UI skip`); `publish` reads it and obeys, so an unattended re-publish knows
whether a human visual check is still owed:

- `UI skip` or `UI done` (trustworthy): no sign-off is owed. Skip to step 5.
- `UI...` (a sign-off is owed): list the UI-facing changes (each file with a
  one-line description of the visible change), then pause and ask the user to
  review in a browser and reply "sign off" or describe fixes. When the review
  runs against a served production build (`pnpm preview`), tell the reviewer to
  use a private window or unregister the site's service worker first: a
  previously cached PWA bundle otherwise serves the OLD app and silently
  invalidates the review (#861 sign-off, 2026-07-16). Wait for
  explicit sign-off. If fixes are requested, make them as new commits, rerun
  tests, and re-present this step. On sign-off, flip `UI...` to `UI done`
  (`python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "UI done" --remove "UI..."`).

If the ticket has no UI trust label, fall back to the Area test: pause for
sign-off when the Area is UI/Score/Canvas/Controls/Audio, otherwise skip.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "3 Vera gate" --to-step "4 UI sign-off"
```

### 5. Prepare documentation updates

Two kinds of documentation, handled differently.

**Repo docs (`doc/*.md`) — verify now.** Run
`tests-local/method-sub-doc-review.md` in **verify** mode. Repo docs ship in
this PR, so they must already match the branch — work/redo-pr's "Review repo
docs" step should have updated them. If the gate finds drift, follow the
sub-method's verify-mode reconcile: fix it on the branch here (a local
commit, no lock), or abort back to work/redo-pr if the drift shows the code
is wrong. Carry any upstream miss forward to the child method's
retrospective.

**Archidocs (refactor reports, architecture pages) — post-merge.** For every
file touched on the branch (`git diff --name-only origin/main...HEAD`), locate
the refactor report(s) in `wiki/` and any relevant architecture page. Write the
intended updates — timestamps, commit hashes, items closed as `Fixed in #NNN`,
coverage changes, new sections — into the post-merge Workbench item for this
ticket ("Post-merge: update docs for #NNN"). Find or create that item; there is
one per ticket, never a duplicate. Create it with:

```console
python scripts/workbench.py add "Post-merge: update docs for #<NNN>" \
    --type Spem --subtype doc --blocked-by <NNN> \
    --source method-publish --body-file <path>
```

where `<NNN>` is the board ticket and `<path>` contains the planned amendments.

If this branch **folded** in any RR tech-debt items (RR-fold, Item #620 — named in the ticket's Recommended fix and committed as `refactor:`), include in the same post-merge item: flip each folded item to **Resolved** in its refactor report (cite the merge commit) and move it out of the active tech-debt section. This is the only place the fold reaches the report; `specify`/`work` deliberately leave it unedited pre-merge. Applied post-merge with the rest of this item — never here.

Do not edit the wiki here. Refactor reports and architecture pages describe the
released state; the update is applied after the PR merges, by the
project-startup Workbench review.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "4 UI sign-off" --to-step "5 Prepare documentation updates"
```

### 6. Finalise the branch and hand off to the conflict gate

**Version bump.** If this PR carries user-facing changes, bump `packages/pwa/package.json` so
the build artifacts and the PR carry the right version. The bump is **once per PR
and idempotent** — it must not re-bump on a `redo-pr` re-run:

1. **Establish the version floor, which is not `origin/main` alone.** The next
   version must clear main **and every other open PR**. Computing it against main
   alone is how two builds ship under one version: two PRs in flight each read
   main, each claim the same next number, and the second to merge releases a
   different build under a version already published. That happened on
   2026-07-13, when PR #804 and PR #805 both shipped as 2.8.10. The version is
   injected into `index.html` at build time (`doc/CONTRIBUTING.md`, Key
   Conventions), so the collision is visible in the released artefact.

   Read main's version, then every open PR's, and take the highest as the floor:

   ```console
   git show origin/main:packages/pwa/package.json | grep '"version"'
   gh pr list --repo wainwmr/spem-player --state open --json number,headRefName
   git show origin/<headRefName>:packages/pwa/package.json | grep '"version"'
   ```

   Exclude **this branch's own** PR from the floor: on a `redo-pr` re-run its PR
   is already open at the bumped version, and counting it would make the branch
   bump on every run. The Review queue is WIP-capped, so this is two or three
   reads, not a sweep.

2. **Idempotence.** If the branch's version is already **strictly higher** than
   the floor, a previous publish of this branch bumped it: do nothing, and go to
   **Confirm the tip**. A version merely *equal* to the floor is NOT bumped. That
   is the collision this rule exists to prevent, so bump it clear.

3. **Does this PR change app source at all?** If it does not, **no bump is owed** and
   one is a defect: go to **Confirm the tip**. CI enforces this
   (`.github/workflows/version-check.yml`), and it FAILS a bump that is not owed, so an
   unowed bump cannot be cleared except by reverting it. App source is everything under
   `packages/pwa/` (bar the version file, tests, e2e and the lint/Playwright configs),
   `packages/scores/src/`, and `pnpm-lock.yaml`. A change confined to `packages/monitor/`,
   `packages/scores/build/`, `.github/` or `doc/` is not app source, however it is typed.
   `doc/CI.md` § `version-check.yml` is the single definition; this step follows it.

   ```console
   git diff --name-only origin/main...<branch>
   ```

4. Otherwise read the change type from the branch commits
   (`git log origin/main..<branch> --oneline`). The exact mapping from commit
   subject to bump/no-bump is enforced by CI in `.github/scripts/version-check.mjs`;
   treat that file as the single source of truth and do not re-derive it here.
   The semantic intent this step keeps in prose is the `perf:` distinction: a
   `perf:` change the user perceives (a stall removed, a faster load) is a
   patch-level bump; a `perf:` change only in build or tooling is internal and
   owes no bump. Ruled by TELE when publishing PR #804.

   Bump **up from the floor**, not up from main:

   - user-facing change to app source → bump by the minimum needed;
     `.github/scripts/version-check.mjs` decides whether the subject calls for
     **minor** or **patch**.
   - internal change, or no app-source change → no bump; go to **Confirm the tip**.

5. Edit `packages/pwa/package.json` and commit it on its own: `chore: bump version to X.Y.Z`.
   The fix is already committed by `work` / `redo-pr`; this is a separate,
   reviewable commit — do not amend the existing one.

**Nothing else catches this.** There is no CI check and no test on the version:
the only test that reads it (`packages/pwa/src/test/config.test.ts`) asserts the
string merely *matches* a semver shape, which a duplicate passes. This rule is the
sole guard, so a skipped step ships the defect.

Doing this before the gate routes means the bump rides the branch tip whether
step 7 goes to merge (origin push) or park (fork push) — a parked branch keeps
the right version for unparking.

**Confirm the tip.** The branch tip must carry every commit (including any
Vera-gate fixes) before step 7. Confirm with:

```console
git log origin/main..<branch> --oneline
```

**Return to the rest point.** The bump and tip-confirm above ran on the
feature branch; step 7 and both children need only the local ref, not the
working tree. Detach now:

```console
git checkout --detach origin/main
```

Step 7's conflict gate is read-only and operates on the local branch tip by
ref. No push happens at this point — the origin push (if step 7 routes to
merge) lives in `method-publish-merge.md` step 8a; the fork push (if it
routes to park) lives in `method-publish-park.md` step 7b. Both children
push from the local ref without a checkout, so the workspace stays at its
detached rest point from this detach on (their stated entry precondition).

This split exists because publish step 6 used to push to origin
unconditionally. When the conflict gate then found a conflict and routed
to park, the branch was left on both origin and fork — a loose end that
neither child method owned. Moving the push into the children removes
the dual-state.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "5 Prepare documentation updates" --to-step "6 Finalise the branch and hand off to the conflict gate"
```

### 7. Conflict gate

Five triggers park a candidate, and they coexist: a **throttle** on usage (work mode, only High publishes while usage is throttled; the check below); a **blocked-by** dependency (the candidate's ticket has an OPEN blocker, the check below); a **conflict** with an open
PR to `main` (merge difficulty — the gate below); in work mode, the
**Review WIP limit** already reached (queue depth — the check below); and, in
work mode, an **expensive** candidate when an expensive PR is already in Review
(SVG-cache-bust batching — the check below). Absent all five, proceed to a PR
regardless of queue length. Parking is an equally valid outcome:
the branch is queued for review, not shelved — see `method-publish-park.md`.

The gate uses `git merge-tree --write-tree`, a true three-way merge
performed in memory. No working-tree mutation, no trial branches, no
lock claim needed.

#### Throttle check (work mode only)

When usage is throttled, only High-priority work enters Review; everything else
parks until usage falls back (Item #646). This is the cheapest gate (one local
file read), so it runs **first**. Read the signal:

```console
python scripts/throttle_gate.py --quiet; echo $?
```

Exit 0 means throttling is active: the dedicated `~/.tele-throttle-on` switch is
on AND the monitor's latest `overallStatus` is `throttle` or `stop`. Exit 1 means
not throttling, which includes the dormant default (switch off) and every
fail-safe-off path (a missing or stale monitor series); on exit 1, skip this
trigger.

If throttling, check whether the candidate's ticket carries the `high` label:

```console
gh issue view <NNN> --repo wainwmr/spem-player --json labels -q '.labels[].name' | grep -qx high && echo HIGH || echo LOW
```

If throttling AND the ticket is not `high`, route immediately to
`method-publish-park.md` with reason
`throttle: usage <overallStatus>, only High publishes`. Like the WIP and
expensive checks it **short-circuits**: do not run the conflict-gate trial merges
below.

`stop` is treated the same as `throttle`: High still publishes (it is the
system-breaking-fix lane), the monitor's own critical-issue alert at `stop`
handles human escalation, and a genuine hard halt is the deliberate removal of
`~/.tele-throttle-on`. This trigger fires **only in work mode**; in redo-pr mode
the PR is already in Review, so do not apply it.

#### Blocked-by check (work mode only)

The sweep's candidate selection already excludes blocked tickets (the primary
gate, `sweep_parked_helper`); this is the belt-and-braces for a direct
`publish <branch>` of a blocked ticket. Query the ticket's open blockers (native
GitHub `blockedBy`):

```console
python scripts/op.py --agent <AGENT> perseus open-blockers <NNN>
```

A non-empty result means the ticket is blocked by an unmerged issue: route
immediately to `method-publish-park.md` with reason
`blocked by #<MMM> (not yet merged)`. Like the WIP and expensive checks it
**short-circuits** — do not run the conflict-gate trial merges. A CLOSED blocker
(merged or not_planned) does not count; the dependent unblocks automatically once
its blocker resolves. Fires in work mode (a blocked ticket should not enter
Review); in redo-pr mode the PR is already in Review, so do not apply it.

#### WIP-limit check (work mode only)

The Review column has a **soft WIP limit**, and parking enforces it. Mark merges
PRs singly: the first is CI-green so he just approves it, but every later PR must
be rebased and re-run through CI before it can merge — slow, tolerable at two in
Review, too slow at three or more. Read the limit from `board_baseline.json`
(Mark's live column pill, captured by `board_maintenance.py`'s Playwright
`fetch_limits`):

```console
python -c "import sys; sys.path.insert(0, 'scripts'); from suppression_window import effective_review_limit; v = effective_review_limit(); print('' if v is None else v)"
```

An empty result means no Review limit is set — skip the WIP trigger entirely. A `0` means the pre-dependabot suppression window is active (or the limit is genuinely 0): the count is always at or above it, so work-mode publish parks. See `tests-local/plan-dependabot-suppression-window.md`.

The **count** is the number of open Review PRs (open PRs to `origin/main`
awaiting review), full stop. **Count heads only:** every open Review PR counts,
whether or not it merges cleanly into `origin/main`. Do not skip stale PRs when
counting.

In work mode, if the limit is set and the count is already ≥ the limit, route
immediately to `method-publish-park.md` with reason
`Review WIP limit reached (<count> >= <limit>)`. Do not run the conflict-gate
trial merges below; their result would be discarded when parking. This trigger
fires **only in work mode** — a new PR entering Review. In redo-pr mode the PR is
already in Review and already counted, so the limit must never block it; do not
apply the count check in redo-pr mode.

#### Expensive check (work mode only)

A sibling of the WIP-limit check, holding the **one-expensive-PR-in-Review
invariant**: at most one `expensive` PR — one that busts the SVG cache, forcing
a full LilyPond re-render of every score on merge — sits in the Review queue at
a time. Derive the candidate's class from its **actual diff**, never the stored
label (the label is the cheap board projection; the diff is the truth):

```console
git diff --name-only origin/main...<branch> | python scripts/expensive_check.py
```

Park when **both** of these hold:

1. the candidate classifies `expensive`, **and**
2. an open Review PR already carries the `expensive` label.

For (2), read the `=== Review ===` block of `python scripts/board_check.py`
(it prints each Review item's labels) and check for `expensive`. If both hold,
route immediately to `method-publish-park.md` with reason
`expensive batching: an expensive PR is already in Review`. Like the WIP check
it **short-circuits** — do not run the conflict-gate trial merges below; their
result would be discarded when parking.

This trigger fires **only in work mode** — a new PR entering Review. In redo-pr
mode the PR is already in Review and counted, so the expensive check must never
block it; do not apply it in redo-pr mode. Both trust gates settle earlier
(Vera at step 3, UI at step 4), so an expensive-park satisfies the
`parked => both trust gates settled` invariant by construction.

#### Conflict-gate procedure

**Call the shared gate. Do not hand-roll the trial merge.** The logic lives in
one tested place, `scripts/conflict_check.py`, which `sweep_publish.py` also
calls, so the supervised and the unattended paths cannot drift apart (Item
[#1305](https://github.com/wainwright1000/spem-tools/issues/1305)).

1. **List the open PRs to `main`.** The conflict candidates are every
   open PR based on `main`, minus the candidate's own (a redo-pr
   candidate already has its PR in Review, and a branch never conflicts
   with itself). This drops the board-Review-column dependency, so a PR
   Mark opened directly (his ticket never enters Review) is now seen.
   `board_check.py` still serves the expensive check above; it just
   stops being the conflict gate's source.

   ```console
   python -c "import sys; sys.path.insert(0,'scripts'); import perseus; [print(p['number']) for p in perseus.prs('wainwmr/spem-player', state='open') if p.get('baseRefName')=='main' and p.get('headRefName')!='<branch>']"
   ```

   Each printed number is an open PR to trial-merge against. An empty
   list means there is no open PR to `main` but this one; proceed to the
   decision.

2. **For each candidate PR** (number `<PR_num>`), fetch its head and ask
   the gate:

   ```console
   git fetch origin "pull/<PR_num>/head:refs/tmp/r-<PR_num>"
   python scripts/conflict_check.py <branch> "refs/tmp/r-<PR_num>"
   git update-ref -d "refs/tmp/r-<PR_num>"
   ```

   Exit 0 (`clean`): no conflict; continue to the next candidate PR.
   Exit 1 (`conflict`): record the conflicting PR number and go to the decision
   below.
   Exit 3 (`version-line-only`): the only overlap with that PR is the
   top-level `version` line of `packages/pwa/package.json`. Record the
   conflicting PR number and both versions, then go to the decision below;
   this route opens the PR with a version-line overlap note rather than parking.
   Exit 2: an error (a ref did not resolve); stop and report, do not guess.

3. **No conflict after every candidate PR.** The workspace is still at its detached
   rest point from step 6 (this step does not check out). Proceed to the decision.

**Why the old recipe is gone, so nobody re-adds it.** Step 7 used to compute the
trial merge with `--merge-base origin/main`, and to pre-filter on file lists taken
with a two-dot `git diff origin/main <head>`. Both are only valid when **both**
heads are current with main, and a candidate PR often is not. On 2026-07-13 PR #808
sat two commits behind main, so measured against main it read as *reverting* main's
version bump; healthy PR #711 was then flagged as conflicting with it over
`packages/pwa/package.json`, a file the two branches do not share, and would have
been parked on a phantom. The two-dot diff had the same defect from the other end:
for a head behind main it reports main's own commits as that branch's changes.

`conflict_check.py` bases the merge on the **two heads' own merge-base**, which is
the correct base for the question "if these two land, do they clash?", and is
therefore immune to either side being stale. Semantic conflicts (one branch changes
an interface, another changes its only caller) remain out of scope, as before.

Why `refs/tmp/r-<PR_num>` instead of a feature-style branch?
`merge-tree` needs only a commit-ish, and refs under `refs/tmp/` do not
appear in `git branch` output or in `branch_tidy_helper`'s view, so they cannot
collide with real work or leave debris. `git update-ref -d` removes the
ref unconditionally.

#### Decision: route to merge or park

- **Conflict found** with that PR → `method-publish-merge.md`'s sibling
  `method-publish-park.md`: push to fork, set the `parked` label, file the park
  item naming the conflict, run the closing steps.

- **Version-line-only overlap** with that PR → `method-publish-merge.md`
  (not park): open/update the PR, append a one-sentence note naming the
  overlapping PR and both versions, verify it, move the board item to Review,
  run the closing steps.

- **No conflict** → `method-publish-merge.md`: open/update the PR, verify it,
  move the board item to Review, run the closing steps.

Record step 7 complete before chaining to the child method:

```console
python ~/.local/bin/lock.py update <AGENT> --method publish --from-step "6 Finalise the branch and hand off to the conflict gate" --to-step "7 Conflict gate"
```

Method chaining: invoke the chosen child method immediately. Do not pause
or ask. The lock is FREE (the mainline never claims it) and the workspace is
at its detached rest point at this boundary (step 6 ends with the detach).

## After Mark merges

`Fixes #NNN` auto-closes the ticket on merge. Branch cleanup is handled by
`branch-tidy`. The post-merge documentation update prepared in step 5 is
applied by the project-startup Workbench review once the ticket is closed.

## After parking

A parked branch is a finished, preserved outcome, equal to an open PR: the
branch is safe on fork, the ticket carries `parked`, and the Workbench item
records the blocking PR or WIP limit. Unparking is **automatic when the park-sweep is enabled**
(`~/.tele-sweep-on`; Item #444), and **manual otherwise** — when Mark merges from the Review queue, project-startup surfaces
it as a **cue** to run `rebase-parked` and then re-`publish` the affected
branches. A growing park is expected; the human sees the cue and actions it.
