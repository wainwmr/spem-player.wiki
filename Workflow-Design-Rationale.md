# Workflow Design Rationale

The design decisions behind the workflow-method redesign of May 2026
(work, publish, redo-pr, pause-work, resume, Vera). The redesign is
implemented; this file preserves the reasoning. The current method files
are the source of truth for behaviour; this file explains why they look the
way they do.

## Purpose

A review of the `work` / `redo-pr` / `publish` / `reopen` / `pause-work`
method chain found logic errors, reality-vs-design mismatches, and omissions.
This document captures the design decisions, the findings they resolve, the
entry-point analysis behind the locking model, and the lock-coverage audit
that drove the rewrite.

## Decisions — Topic 2 (statelessness and Vera)

- **D1. Handover is compaction memory only.** The handover file
  (`temp/HANDOVER-<AGENT>.md`) persists memory across compaction events. It
  must never be load-bearing state the design depends on. A step may say
  "record X in the handover" as a nudge against skipping; no step may say "do
  not proceed unless X is in the handover".
- **D2. Remove handover-content gates.** The per-step "verify Step N-1 output
  exists in the handover document" gates in `work` and `redo-pr` are removed.
  D6 governs what replaces them.
- **D3. The Vera decision moves into `publish`.** `work` step 9a is deleted;
  `work` carries no Vera state. `publish` owns both the decision (the former
  `method-sub-vera-guidelines.md`, called from `work` 9a) and the gate
  (`method-sub-vera-gate.md`). On entry, if the `Vera` label is not set,
  `publish` runs the guidelines and decides; if it decides to invoke, it sets
  the label. If the label is set (now or from a prior cycle), `publish` runs
  the gate.
- **D4. No agent-identity checks.** Methods say "run the Vera gate" with no
  capability note and no `if not Claude` check. An agent that cannot host the
  toolkit fails naturally at the toolkit launch; operational discipline is the
  guard. When another agent gains the toolkit, no method changes. Tracked:
  Item [#88](https://github.com/wainwright1000/spem-tools/issues/88).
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
  anyone else's" is too strong. An agent reads its own handover by default and
  must not assume another agent's file describes its state, but may read
  another agent's file deliberately (handover or recovery).

## Decisions — Topic 3 (refactor reports and arch docs)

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

## Decisions — further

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
  itself is a separate accreted mess and needs replanning, tracked as
  Item [#194](https://github.com/wainwright1000/spem-tools/issues/194).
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
  single return command (`resume`). It claims the lock, checks out the branch
  for `NNN`, inspects git state, and reports whether the work looks complete;
  the user or agent then continues `work` or proceeds to `publish`. `pause
  work` stays as the separate suspend operation (commit WIP, checkout main,
  release lock).
- **D19. Git-state re-derivation (OQ5).** The lock claim is the state
  checkpoint; the prior state lives in the lock file, not agent memory; the
  agent compares actual git state to the expected state and asks the user on
  a mismatch. Full design in the OQ5 section below.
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

## ARCH.md design principles

These principles, derived from the decisions above, are now recorded in
`tests-local/ARCH.md`:

- Handover is never load-bearing state (D1).
- Verify reality, not paperwork (D6).
- Reports and arch docs describe `main`; prepare while warm, apply
  post-merge (D10, D11).
- Locks: claim late, release early, hold briefly (D17).
- State lives in the world, not in agent memory (D5, D19).
- One step, one topic; every step has a short title (D20).
- Git commit timestamps are not stable; key logic to GitHub timeline order,
  not commit dates (D21).

## Findings resolved

- **F1 (critical).** `publish` work mode never pushed the branch before
  `gh pr create`, so a PR created after a Vera gate omitted the gate's fix
  commits. Fix: `publish` pushes (`--force-with-lease`) before the queue gate
  and PR creation, in both modes.
- **F2 (critical).** `redo-pr` leaked the workspace lock when it called
  `publish` directly (no release step). Resolved by D17.
- **F3.** `work` step 9a ignored an already-set `Vera` label. Resolved by D3.
- **F7.** `redo-pr` Step 5 gate checked for sections that are never created.
  Resolved by D2.
- **F8 (minor).** Three divergent "needs visual check" area lists; `work`
  step 0 verified a non-existent `upstream` remote; `redo-pr` Step 6 asserted
  a "Marker audit pass" with no marker-audit step; `reopen` claimed the lock
  with an unexpanded `andrew/NNN-*` glob. Cleaned during the rewrite.
- **F9.** The Vera path skipped `work`'s end-of-session retrospective and
  bug-hunt-opportunity assessment. Resolved by D15.
- **F10 / F11 / F12.** Refactor and arch doc timing. Resolved by Topic 3.
- **F18.** Mode detection assumed closed PRs. Resolved by D7.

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
- **EP4 Boot plus workflow enablers.** EP2 plus the context needed for
  `ticket`, `specify`, `work`, `redo-pr`, and similar. Contents to be
  defined.
- **EP5 Boot plus tooling context.** EP2 plus the context needed to redesign
  methods and processes (`ARCH.md`, `CONTRIBUTING.md`, `Architecture.md`).
  Local and Spem tooling not split.

**Axis B (workflow and git re-entry).** Git state matters sharply.

- **EP6 Return command.** The D18 command (`resume`): return to a feature
  branch for `NNN`.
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

### agent-locks.json schema (D19)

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

## Lock-coverage audit (motivating the rewrite)

Every workspace-mutating operation must sit behind a lock claim (D17, D19).
The audit of the workflow methods found three concrete gaps and one
structural root, all of which fed the rewrite.

- **Gap 1, `work` step 4.** The feature branch was created (`git checkout
  -b`) before the lock was claimed. `sync` within the same step claimed and
  released its own lock, so the branch creation fell in an unlocked window.
- **Gap 2, `sync` step 8.** `npm install` (when `package-lock.json` changed)
  ran after step 7 had released the lock.
- **Gap 3, `publish`.** `publish` claimed only at step 7, but mutated
  earlier: the Vera gate (step 0b) committed to the branch. `publish` relied
  on the caller holding the lock and owned no claim for steps 0b to 0d.
- **Structural root.** `publish` and `method-sub-vera-gate` did not own
  their lock discipline; they assumed the caller held the lock. F2 (redo-pr
  leaking the lock) is the same family. The rewrite makes each method own
  its own claim and release.

Scripts: no script in `scripts/` mutates the Spem workspace git state.
`update_wiki.py` mutates the wiki repo and now claims via `--called-from`;
`sync_tools.py` mutates spem-tools and does the same. Both are out of scope
for the workspace lock proper.

The post-redesign lock-call-site sweep (Item [#196](https://github.com/wainwright1000/spem-tools/issues/196), closed) migrated all
remaining methods to the `--method/--step` claim form and confirmed lens-1
coverage across the bug-hunt chain, project-startup, recover, sync, and the
rebase methods.
