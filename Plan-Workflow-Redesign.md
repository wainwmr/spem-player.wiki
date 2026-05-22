# Plan: Workflow Method Redesign

Status: implemented. The decisions (D1–D21) and the four method specs are
below. The edit pass is complete: the method files are rewritten, `lock.py`
is updated for D19, `ARCH.md` is updated, and the wiki is synced.

Last updated: 2026-05-22.

## Purpose

A review of the `work` / `redo-pr` / `publish` / `reopen` / `pause-work`
method chain found logic errors, reality-vs-design mismatches, and omissions.
This document captures the design decisions agreed during that review so they
survive context compaction and guide the rewrite. It is a working document,
not a final method file.

## Scope

Methods in scope for the rewrite:

- `method-work.md`
- `method-publish.md`
- `method-redo-pr.md`
- `method-reopen.md`
- `method-pause-work.md`
- `method-resume-work.md`
- `method-sub-vera-guidelines.md`
- `method-sub-vera-gate.md`
- `method-handover.md` (clarification only)
- `method-boot.md` (one wording change)

Documentation in scope:

- `tests-local/ARCH.md` — two new design principles, a rewritten compaction
  section, and a Workflow Methods section aligned to the rewrite.

## Locked decisions — Topic 2 (statelessness and Vera)

- **D1. Handover is compaction memory only.** The handover file
  (`temp/HANDOVER-<AGENT>.md`) persists memory across compaction events. It
  must never be load-bearing state the design depends on. A step may say
  "record X in the handover" as a nudge against skipping; no step may say "do
  not proceed unless X is in the handover".
- **D2. Remove handover-content gates.** The per-step "verify Step N-1 output
  exists in the handover document" gates in `work` and `redo-pr` are removed.
  Decision D6 governs what replaces them.
- **D3. The Vera decision moves into `publish`.** `work` step 9a is deleted;
  `work` carries no Vera state. `publish` owns both the decision (the former
  `method-sub-vera-guidelines.md`, called from work 9a) and the gate
  (`method-sub-vera-gate.md`). On entry, if the `Vera` label is not set,
  `publish` runs the guidelines and decides; if it decides to invoke, it sets
  the label. If the label is set (now or from a prior cycle), `publish` runs
  the gate.
- **D4. No agent-identity checks.** Methods say "run the Vera gate" with no
  capability note and no `if not Claude` check. An agent that cannot host the
  toolkit fails naturally at the toolkit launch; operational discipline is the
  guard. When another agent gains the toolkit, no method changes. Tracked:
  Workbench #88.
- **D5. `work` needs no state file.** Its progress is re-derivable from git
  (branch exists, commits present, tests green) plus the ticket spec.
  "Stateless work" means no state file at all, not a new one.
- **D6. Gate-pruning rule: verify reality, not paperwork.** A check that
  verifies a previous step wrote a summary verifies paperwork and is removed.
  A check that verifies a real artefact (branch exists, tests green, working
  tree clean, label set) verifies reality; it is stateless, cheap, and catches
  a genuine skip. Keep those, and add one where a load-bearing step lacks one.
- **D7. `publish` mode detection by open PR.** PRs are never closed (Bob's
  reasoning: history). `publish` detects mode by checking for an existing open
  PR for the branch: found → redo-pr mode; none → work mode. The former
  `--state closed` check is wrong.
- **D8. "Did Mark ask for changes" takes an OR.** Mark signals rework either
  via a `CHANGES_REQUESTED` review or via a comment, with no consistent rule.
  Every test of "did Mark ask for changes" accepts
  `reviewDecision == CHANGES_REQUESTED` OR a comment from Mark (scoped to
  Mark, latest round). Homes: `redo-pr` Step 2/3, `method-sync.md` report
  step 3.
- **D9. `method-boot.md` step 7 wording.** "Read your own handover file, never
  anyone else's" is too strong. Reword: an agent reads its own handover by
  default and must not assume another agent's file describes its state, but
  may read another agent's file deliberately (handover or recovery).

## Locked decisions — Topic 3 (refactor reports and arch docs)

- **D10. Reports and arch docs describe `main`.** A refactor report or
  architecture page is updated to reflect a change only after that change
  merges to `main`. The wiki has no feature-branch isolation, so writing to it
  pre-merge creates false "live" state.
- **D11. Prepare while warm, apply post-merge.** The update is prepared during
  `work` / `publish`, while the agent still understands the change. It is
  applied to the wiki only after merge. Prepare and apply are separate.
- **D12. Prepared content lives in the post-merge Workbench item.** One item
  per ticket ("Post-merge: update docs for #NNN"), find-or-create — never a
  duplicate per redo cycle. Its body holds the full prepared update.
- **D13. `publish` step 0c stops touching the wiki.** It no longer commits to
  the wiki and drops the "safe to commit now vs branch-specific" split (which
  wrongly classified "Fixed in #NNN" as a permanent fact). It only writes the
  prepared update into the post-merge item.
- **D14. Accepted downside and backstop.** The Workbench becomes slightly
  load-bearing for Spem documentation. If a post-merge apply is missed, the
  next bug hunt on the relevant target refreshes the docs. Acceptable.

## Further locked decisions

- **D15. `work`'s end-of-session steps.** The four end-of-session sub-steps
  (14a-14d) are re-homed:
  - Bob retrospective and process-gap item gate (14a/14b): deleted from
    `work`; `publish` step 8 already performs this.
  - Lessons (14c): dissolved. "File insight" goes into the post-merge doc
    item (D12); "what would have prevented this / retooling needed" is the
    `publish` step 8 retrospective.
  - Bug-hunt-opportunity assessment (14d): runs at the end of `work`, and
    again at the end of the Vera gate, where deep code work also happens. It
    does not run in a non-Vera `publish`, which does no code work. The agent
    assesses context temperature honestly and may conclude nothing is worth
    flagging.
- **D16. Post-merge apply trigger.** The project-startup Workbench review
  applies the post-merge doc update. When it sees a "Post-merge: update docs
  for #NNN" item, it checks whether `#NNN` has merged (the `Fixes #NNN` line
  closes the ticket on merge, so a closed ticket is the signal); if merged, it
  applies the item body to the wiki and closes the item; if not, it leaves the
  item. Backstop: the next bug hunt on the target (D14). Project startup
  itself is a separate accreted mess and needs replanning after this redesign,
  tracked as Workbench #194.
- **D17. Workspace-lock ownership and duration.**
  - Stateless ownership: a method claims the lock immediately before mutating
    the workspace and releases it immediately after. No method stops, pauses,
    or hands off while holding the lock. Rule: about to mutate, claim; about
    to stop, release.
  - Short holds: keep every hold as short as practical. In a loop, release at
    the end of each iteration, wait briefly, and reclaim; do not hold across
    iterations.
  - Five-minute ceiling: no single hold should approach the 5-minute claim
    timeout. An operation that would must be restructured (per-iteration
    release, or a different shape).
  - Delays are an acceptable coordination tool. A short delay (0-2 s, ideally
    gated by a quick check of whether the lock is contended) to let another
    agent claim is preferred over more complex coordination. Longer waits
    while the other agent finishes are fine; the single user can pause or
    switch.
  - YAGNI: build no lock machinery beyond this. The single user is itself a
    guard rail. An agent that cannot claim the lock and either does something
    else sensible or reports and stops is acceptable, not a bug to design
    around.
- **D18. One return command.** `reopen NNN` and `resume work` collapse into a
  single return command. It claims the lock, checks out the branch for `NNN`,
  inspects git state, and reports whether the work looks complete; the user or
  agent then continues `work` or proceeds to `publish`. `pause work` stays as
  the separate suspend operation (commit WIP, checkout main, release lock).
  The command name is a cleanup-pass detail.
- **D19. Git-state re-derivation (OQ5).** Resolved. The lock claim is the
  state checkpoint; the prior state lives in the lock file, not agent memory;
  the agent compares actual git state to the expected state and asks the user
  on a mismatch. Full design in the "OQ5 resolved" section below.
- **D20. Every step titled, one topic.** Every step of a method has a short
  title (a few words) and covers one topic. The title is the practical test:
  a step that resists a short title is multi-topic and should be split. The
  lock's `step` field quotes the title verbatim.
- **D21. "Addressed" is a GitHub-timeline test, not a git-timestamp test.**
  Whether Mark's feedback has been addressed is determined by GitHub timeline
  order: is Mark's most recent review or comment more recent than the agent's
  most recent PR comment. Never compare against git commit timestamps, which
  rebasing rewrites. The agent's redo-pr response comment (posted by
  `publish`) is the "addressed" marker.

## ARCH.md design principles to add

- **Handover is never load-bearing state** (from D1).
- **Verify reality, not paperwork** (from D6).
- **Reports and arch docs describe `main`; prepare while warm, apply
  post-merge** (from D10 and D11).
- **Locks: claim late, release early, hold briefly** (from D17).
- **State lives in the world, not in agent memory** (from D5 and D19).
- **One step, one topic; every step has a short title** (from D20).
- **Git commit timestamps are not stable; key logic to GitHub timeline order,
  not commit dates** (from D21).

## Findings the rewrite resolves

- **F1 (critical)** — `publish` work mode never pushes the branch before
  `gh pr create`, so a PR created after a Vera gate omits the gate's fix
  commits. Fix: `publish` pushes (`--force-with-lease`) before the queue gate
  and PR creation, in both modes.
- **F2 (critical)** — `redo-pr` leaks the workspace lock when it calls
  `publish` directly (no release step). Resolved by D17.
- **F3** — `work` step 9a ignored an already-set `Vera` label. Resolved by D3.
- **F7** — `redo-pr` Step 5 gate checks for sections that are never created.
  Resolved by D2.
- **F9** — the Vera path skips `work`'s end-of-session retrospective and
  bug-hunt-opportunity assessment. Resolved by D15.
- **F10 / F11 / F12** — refactor and arch doc timing. Resolved by Topic 3.
- **F18** — mode detection assumed closed PRs. Resolved by D7.

Minor inconsistencies to clean during the rewrite (F8): three divergent
"needs visual check" area lists; `work` step 0 verifies a non-existent
`upstream` remote; `redo-pr` Step 6 asserts a "Marker audit pass" with no
marker-audit step; `reopen` claims the lock with an unexpanded `andrew/NNN-*`
glob.

## Open questions (not yet decided)

None remaining. The five open questions are resolved by D15, D16, D17, D18,
and D19.

## OQ5 resolved: git-state re-derivation

An entry point is a place an agent arrives without continuous context of how
the workspace reached its current state. OQ5 (git-state re-derivation) is
designed per entry point. The points fall on two axes.

**Axis A (context loadout).** How much is loaded; git interaction is light.

- **EP1 Preboot.** Agent has nothing loaded.
- **EP2 Minimal boot.** Boot method only: skills, `AGENTS-LOCAL.md`, the git
  and lock checks; nothing else.
- **EP3 Boot plus project startup.** EP2 plus project startup (sync, board,
  bug-hunt rerank, and so on). Intended to run once a day, not every boot.
- **EP4 Boot plus workflow enablers (Future1).** EP2 plus the context needed
  for `ticket`, `specify`, `work`, `redo-pr`, and similar. Contents to be
  defined.
- **EP5 Boot plus tooling context (Future2).** EP2 plus the context needed to
  redesign methods and processes (`ARCH.md`, `CONTRIBUTING.md`,
  `Architecture.md`). Local and Spem tooling not split.

**Axis B (workflow and git re-entry).** Git state matters sharply.

- **EP6 Return command.** The D18 command (merged `reopen` plus `resume
  work`): return to a feature branch for `NNN`.
- **EP7 Post-compaction, cold.** Compaction left the agent effectively blank;
  treated like EP1, then steered to EP2 or EP3.
- **EP7a Post-compaction, after boot.** Compaction mid-work; the handover doc
  is highly relevant. This is the model case for `recover`, though `recover`
  may run from any Axis B entry point.
- **EP9 Concurrency re-entry.** The agent resumes after yielding the workspace
  (released the lock, user switched away) while another agent may have acted.
  Source of the "12 commits ahead, what happened" confusion: the agent does
  not realise it lost continuity.

**EP8 (method-to-method handoff) dissolves.** A handoff with continuous
context needs no steer. A handoff that lost continuity is EP6, EP7a, or EP9.
There is no unbounded entry-point class: re-entry never needs to identify the
exact method or step. Per D5, the agent reads the world and decides what is
next.

Capture for Workbench #194: an undocumented project-startup principle is that
work which need not run every boot (bug-hunt reranking and similar) is fine
run once a day or less; staleness there is cheap.

### Resolution

**General rule (mismatch handler).** At every Axis B entry point, before
acting: observe the current branch, clean or dirty, and position versus
`origin/main`; compare to the expected state; on a match or a named benign
exception, proceed; on a mismatch, stop, state plainly what was expected and
what was found, and ask the user. Do not reason it out silently. "Git state"
means the Spem repo unless the method explicitly involves spem-tools or wiki.

**Expected state per entry point:**

- EP1 / EP7: none; do not touch git until booted to EP2.
- EP2 / EP4 / EP5: Spem repo, on `main`, clean; behind `origin/main` is fine.
- EP3: as EP2 on entry; after `sync`, `main` clean and level with
  `origin/main`.
- EP6: clean working tree on entry; target `andrew/NNN-*` exists and is not
  behind `origin/main`.
- EP7a: the handover doc is the reference; run `recover` to reconcile.

**Named benign exceptions (proceed).** A feature branch ahead of `origin/main`
by any number of commits. `main`, or a feature branch's base, behind
`origin/main` because Mark or the other agent merged. Discriminator: ahead on
a feature branch is normal; `main` itself ahead of `origin/main` is a
mismatch.

**Mechanism: the lock claim is the checkpoint.** The workspace can only change
under an agent while it does not hold the lock, so the only moment that
matters is the next claim. D17 already requires a claim before any mutation,
so the general rule attaches to the claim with no new structural step. Yield
points (interactive ends, walkthrough pauses, method ends) funnel into the
next claim; the check fires once per claim, not per mutation. D17 and OQ5 thus
become one mechanism: the lock claim is both permission to mutate and the
state checkpoint.

The "before" for the comparison lives in the lock file, not agent memory:
`lock.py release` records the git state at release, and `lock.py claim` reads
it back and reports the factual delta. This is immune to compaction, crash,
restart, and hallucination, since the agent supplies none of the prior state.
If no reliable prior record exists, `claim` says so and the agent falls back
to the static expectation or asks. This solves EP9; EP7a (own memory lost
while the workspace was stable) remains `recover`'s job.

### agent-locks.json redesign

Active-lock record:

- `agent` — kept.
- `branch` — kept; the Spem repo branch (the workspace the lock protects).
- `method` — replaces `operation`; the claiming method, written as a chain
  when claimed from a submethod (for example `publish > vera-gate`).
- `step` — new; the claiming step's number and title, verbatim from the
  method (for example `6: Push`), passed as a claim argument.
- `since` — dropped; no timeout, unused.

Release-state object, a separate object written by `lock.py release` and read
by `lock.py claim`: `agent`, `at` (timestamp), `branch`, `head` (sha), and
position versus `origin/main`.

One workspace lock only; the file name stays `agent-locks.json` (plural). A
second lock is deferred (YAGNI) unless contention between a long task and a
short one proves it necessary.

## Lock-coverage audit (step 2)

Every workspace-mutating operation must sit behind a lock claim (D17, D19).
The audit of the workflow methods found three concrete gaps and one
structural root. These feed the rewrite spec.

- **Gap 1, `work` step 4.** The feature branch is created (`git checkout -b`)
  before the lock is claimed. `sync` within the same step claims and releases
  its own lock, so the branch creation falls in an unlocked window.
- **Gap 2, `sync` step 8.** `npm install` (when `package-lock.json` changed)
  runs after step 7 has released the lock.
- **Gap 3, `publish`.** `publish` claims only at step 7, but mutates earlier:
  the Vera gate (step 0b) commits to the branch. `publish` relies on the
  caller holding the lock and owns no claim for steps 0b to 0d.
- **Structural root.** `publish` and `method-sub-vera-gate` do not own their
  lock discipline; they assume the caller holds the lock. F2 (redo-pr leaking
  the lock) is the same family. The rewrite makes each method own its own
  claim and release.

Scripts: no script in `scripts/` mutates the Spem workspace git state.
`update_wiki.py` mutates the wiki repo (lock interaction tracked by
Workbench #188); `sync_tools.py` mutates spem-tools. Both are out of scope
for the workspace lock.

## Rewrite specs (step 3)

Step-by-step specs for the rewritten methods, built against the decisions
above. These are the source for the eventual method-file edits (step 5).

### publish

1. **Detect mode.** An existing open PR for the branch is redo-pr mode (record
   the PR number); none is work mode (D7). Backstop: in redo-pr mode, if
   Mark's feedback is unaddressed (D21), stop and tell the user to run
   `redo-pr` first; do not bounce the PR back unchanged.
2. **Verify entry state.** On the feature branch for `NNN`, working tree
   clean, a ticket exists for the change. Apply the D19 entry check: expected
   is on the feature branch, clean, not behind `origin/main`; on a mismatch,
   report and ask.
3. **Vera.** If the `Vera` label is not set, assess the change against the
   guidelines and, if the assessment says invoke, set the label. If the label
   is set, run the Vera gate (`method-sub-vera-gate`); it loops over findings,
   commits fixes, and manages its own lock claims. If the gate ran, run the
   bug-hunt-opportunity assessment (D15).
4. **UI sign-off.** If the ticket's Area is UI, Score, Canvas, Controls, or
   Audio: list the UI-facing changes, pause, and wait for explicit sign-off.
   Fixes requested become new commits; re-run tests and re-present.
5. **Prepare doc updates.** For files touched (`git diff --name-only
   origin/main...HEAD`), write the refactor-report and arch-doc updates into
   the post-merge Workbench item for `NNN` (find-or-create, one per ticket).
   The wiki is not touched (D10 to D13).
6. **Push.** Claim the lock, `git push --force-with-lease origin <branch>`,
   release. The branch must carry the Vera-gate commits before the PR (F1).
7. **Review queue gate.** If the Review column is at its WIP limit, park the
   branch (a brief claim for the fork backup push, the `pr park` label, a park
   Workbench item) and skip to step 11. Otherwise proceed.
8. **Open or update the PR.** Work mode: `gh pr create` to `main` with a body
   that includes `Fixes #NNN`. Redo-pr mode: update the body, post a signed
   comment (Vera findings, contested-feedback responses), and re-request
   review. There is no reopen; PRs are never closed.
9. **Verify the PR** is open and its description current.
10. **Move the board item** to Review.
11. **Return to main.** Claim the lock, `git checkout main`, release.
12. **Retrospective.** Bob reviews for process gaps; create a Meta Workbench
    item only if retooling is needed. If the Vera gate ran, also do the Vera
    guidelines calibration review.

### work

Preamble: the steering principles hold (one coherent change per commit, TDD by
default, no unrequested scope, no reformatting of unrelated files). `work` is
a long method; jot progress to the handover for compaction recovery. The
handover is memory, not a gate.

1. **Pre-flight.** D19 entry check: expected on `main`, clean; on a mismatch,
   report and ask. Verify the `origin` and `fork` remotes exist.
2. **Read material.** Ticket spec and all comments, refactor reports and arch
  pages for the area, related Specified or Todo tickets, existing test
  coverage, open-PR overlap.
3. **Evaluate spec consistency.** The ticket's recommended fix against the
  codebase and the reports; note contradictions, scope expansion, and gaps.
4. **Consult Bob.** Bundling, testing approach, trivial-refactor commits,
  branch name, overlap risk, spec gaps; translate to concrete actions.
5. **Call sync.** Run `method-sync`.
6. **Create branch.** Claim the lock, then create the feature branch from
   `origin/main` (claim before creation, audit Gap 1).
7. **Prepare board.** Run `ensure-board-fields`; set the ticket and any
   bundled tickets to In Progress.
8. **Write tests (red).** Per Bob's guidance; confirm they fail. Browser
   checks for visual tickets.
9. **Write the fix.**
10. **Rerun tests (green).** Full Vitest, lint, `tsc`; e2e if added; mid-work
    rebase if `origin/main` moved.
11. **Commit.** One commit per coherent thought. Loop steps 8 to 11 for each
    bundled ticket. Release the lock after the final commit.
12. **Bug-hunt opportunity.** An honest context-temperature assessment; up to
    three targets (D15).
13. **Call publish.** Hand to `method-publish`.

Steps that invoke another method are titled `Call <method>`, so the title
reads unambiguously in the lock's `step` field.

### redo-pr

1. **Pre-flight.** D19 entry check: working tree clean; on a mismatch, report
   and ask. The PR branch is checked out in step 5.
2. **Gather PR information.** PR metadata and `reviewDecision`; review
   comments, general and inline; the diff; branch state (local, needs rebase);
   open-PR overlap. Read Mark's intent: he asks for rework via
   `CHANGES_REQUESTED` or a comment (D8). If the PR is merged, stop; this is
   the wrong method.
3. **Evaluate each point.** Mark's feedback, each point valid, debatable, or
   wrong. If accepting the valid points changes nothing, skip to step 7.
   Otherwise continue.
4. **Consult Bob.** Testing approach, extra tests, bundling, commit strategy;
   translate to concrete actions.
5. **Prepare branch.** Claim the lock; check out the PR branch; rebase onto
   `origin/main` if needed; verify clean.
6. **Implement changes.** The minimal changes for the valid feedback;
   test-first discipline; full test suite, lint, `tsc`; commit. Release the
   lock after the final commit.
7. **Call publish.** Hand to `method-publish`, which detects redo-pr mode and
   owns the Vera decision and gate.

### pause work

Suspend an active work session. Three steps.

1. **Commit WIP.** If the working tree is dirty, commit as
   `WIP: <short description>`.
2. **Return to main.** `git checkout main`.
3. **Release the lock.** `lock.py release`, which records the release-state
   (D19).

No paused-branch state is recorded anywhere; the return command finds the
branch from `NNN` (D5).

### resume (return command)

Merged `reopen` and `resume work`; working name `resume` (the final name is a
cleanup detail). Returns to the branch for `NNN` and routes to the right next
method.

1. **Pre-flight.** Working tree clean; on dirty, ask before going further.
2. **Claim and check out.** Resolve `NNN` to the feature branch: try
   `andrew/NNN-*`, and if `NNN` is a PR number, map it through the PR to its
   branch. If several branches match, ask which. Claim the lock with the
   resolved branch name, not the glob (F8); check out the branch. The claim
   runs the D19 check (EP6).
3. **Report state and route.** Show `git log --oneline -3`; confirm the tree
   is clean; flag a `WIP:` top commit if present. Re-derive the situation and
   recommend the next method:
   - open PR with unaddressed Mark feedback (D21) gives `redo-pr`;
   - branch mid-implementation, no PR, gives continue `work`;
   - branch complete, no PR or a parked PR, gives `publish`.

## Files removed

The rewrite deletes two method files:

- `method-sub-vera-guidelines.md` — its content folds into `publish` step 3
  (D3).
- One of `method-reopen.md` and `method-resume-work.md` — the two merge into
  a single return command (D18); keep one as that command and delete the
  other.

No other method file is made redundant. `method-sub-vera-gate`,
`method-sub-update-architecture`, and `method-pause-work` all keep live
callers after the rewrite.

## Cross-cutting cleanup (final pass)

Apply these once step content is settled, across all rewritten method files:

- **One step, one topic.** Review each method: split a step that spans
  multiple topics; combine fragments. A single-topic step is easier for an
  agent to grasp and less error-prone.
- **Every step has a short title.** A few words, on every step method-wide,
  not only lock-claiming steps. The lock's `step` field quotes the title
  verbatim, so the method and the lock record stay in sync. A step that
  resists a short title is multi-topic: that is the practical test for
  one-step-one-topic above.
- **Step renumbering.** Eliminate the `step 0 / 0b / 0c` scheme. Use
  contiguous integers. Do this after combine/split, so numbers are assigned
  once.
- **Formatting consistency.** Make heading levels, bullet style, and structure
  consistent across the method files. No headings appearing mid-flow
  inconsistently. The exact style is open; the bar is that formatting must not
  get in the way.

## Implementation sequence

1. Resolve the open questions above. (Done.)
2. Audit every workspace-mutating operation across the methods and scripts and
   confirm each sits behind a lock claim. The OQ5 checkpoint depends on this;
   expect to find gaps. Feed any gaps into the rewrite spec.
3. Spec the step-by-step rewrite of `work`, `publish`, `redo-pr` (and the
   pause / reopen / resume cluster) against these decisions.
4. Apply the cross-cutting cleanup pass (combine/split, renumber, formatting).
5. Edit the method files; `delint` each.
6. Run `update_wiki.py` to sync method files to the wiki.
7. Update `ARCH.md`: design principles, compaction section, Workflow Methods
   section.
