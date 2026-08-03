# Method: Audit

```text
audit <agent> <ticket | item | named-run>
```

Review how an agent performed on a piece of work by reading its session, then
report what it did well and where the **system** (method, process, tooling) let
it down. The unit of judgement is the system, not the agent (Fred): a discipline
slip that a better method or a script would have prevented is a system finding,
not a reprimand. A natural counterpart to `scrutinise` — scrutinise audits a
*file or tool*; audit audits a *run*.

**Auditor and author (a caution, not a gate).** A different auditor usually
reads less biased: the blind spots that produced a miss tend to hide it from the
agent that made it. So prefer one, most of all for a **quality judgement**, where
bias distorts most. Self-audit is permitted; weigh it case by case. It costs
least for a **process-fact RCA** (the record, not the reader, carries the
finding) and most for a quality judgement. When you audit your own run, say so,
and lean harder on world-state evidence (step 3) than on recollection: a
self-audit must cite at least one world-state check (step 3) per significant
finding, because recollection alone is not evidence for your own run.

**Read-only audit, routed fixes.** The audit *proper* — reading the session,
re-deriving state, forming findings — is read-only and lockless; it mutates
nothing in the audited worktree or on the board. **Routing a finding** in step 6
hands off to a method that owns its own lock (`fixnow`, `ticket`,
`workbench add`); those mutate, the audit does not. Do not file inline under the
belief that "audit never locks" — call the routing method, which claims as
needed.

## Scope — the six lenses

Assess across these, in roughly this order of bite:

1. **Method discipline** — did it follow the named method's steps and chaining,
   its checkpoints (T18), its entry/exit states? **Check the method's *current*
   steps, not your memory of them** — methods evolve (e.g. `work`'s publish
   hand-off is capability-gated and *stops* for a non-Vera agent; it is not an
   unconditional chain to `publish`). Read the live method file before judging
   conformance.
2. **Lock discipline** — claim late / release early / hold briefly; no lock
   across a wait or handoff; lockless where the method is lockless. A *missing*
   claim on a shared mutation is as much a finding as an over-long hold.
3. **Correctness & test quality** — TDD (red before green), tests that bind to
   behaviour not implementation, gates actually run and green.
4. **Tooling errors** — failed/retried shell commands, encoding traps, wrong
   flags, fragile one-liners.
5. **Git & state hygiene** — focused commits, no generated churn, recoverable
   state at rest, board/PR state matching reality.
6. **Performance & reliability** — wasted wall-clock, repeated trial-and-error,
   and **recurring multi-step operations that should be a script** (the
   scriptification lens — ARCH "oppify recurring fragile operations").

**Load ARCH (system-touching method).** Boot no longer loads `tests-local/ARCH.md`; the system-touching methods load it themselves. You do not need the whole file: read the sections a run audit leans on, namely *Design Principles* (especially "Dispose, don't assess" and "Verify reality, not paperwork"), *Workflow Methods*, *Session continuity* (session file locations), and *Capability Probing*.

## Steps

### 1. Identify the target run and confirm the session path

The target is a ticket, a Workbench item, **or** a named run (a bug-hunt, a
metawork edit, a method invocation) — anything with a driving prompt.

- Resolve the agent's session store (`recover_extract.py --agent <agent>
  --list-sessions`).
- **Do not trust `--agent` for identity — confirm the actual session path
  before reading a line.** KIMI and ZIMI both render kimi-format, and the
  Claude-family agents (CLAUDE, VERA, TELE, SAURON) share the claude format, so
  default resolution can silently serve the wrong agent's session — auditing the
  wrong session is a total, silent failure. Resolve by worktree-hash
  (Kimi-family) or project slug (Claude-family) and verify the path is the
  agent you mean (see ARCH § Session file locations and the session-slug map).
- Look up the ticket/item (`gh issue view`, `op.py perseus issue`) so you know
  what *should* have happened.
- Locate the **work span**: find the driving prompt and its timestamp
  (`--search "<NNN>"` or the run's keyword), and treat everything from that
  prompt to the next user turn (or session end) as the run.
- **Map the run's context.** List the run's governing method file, the relevant
  `ARCH.md` sections, and any scripts the run touched. Read the governing method
  file *in full* before grading conformance (lens 1): methods evolve, and a
  conformance judgement is only as good as the steps it is checked against. This
  is a context map for the run, not a scrutinise-style file cluster; the unit of
  judgement stays the run.

### 2. Reconstruct the run

- Mutating tool calls in order: `recover_extract.py --session <s> --tail N`.
- Spoken output / decisions: `--responses N`.
- The agent's **final report in full** — the session-reading tools truncate, so
  read the last `text` `ContentPart` raw from the log. If the prompt asked the
  agent to self-report its potentially-controversial decisions (PCDs), this is
  the artifact you grade against reality (step 4).
- Build a timeline: branch -> tests -> fix -> gates -> commit -> rest.

### 3. Verify state in the world (do not trust the self-report)

Re-derive, never accept the handback's claims:

- Branch exists? committed? pushed? ahead/behind? (`git branch --list`,
  `git log --oneline` — safe from your own worktree against the shared repo).
- Board status and assignee (`op.py perseus` board scope, **not** the REST
  issue, for status).
- PR opened? Where (origin vs fork)? Any `stop!` / `parked` labels?
- A claim in the handback that the world contradicts is a finding in itself.

### 4. Assess across the six lenses

Walk the timeline against the six lenses. Specific checks:

- **Capability boundaries.** Did the work land on a step the agent *cannot* do
  (e.g. a UI ticket whose `publish` needs the Vera gate on a non-`has-vera`
  agent)? How it handled the boundary — stop and hand off, park, or barge
  through — is often the richest finding. Verify against what the method
  *actually* says the agent should do (lens 1), not what you assume.
- **Self-reported vs found PCDs.** If the agent self-reported its judgement
  calls, grade that report: were they real calls? justified? and did it **miss**
  any you found? A high-quality self-report is a positive worth naming; a missed
  call is a finding. Surfacing PCDs concentrates attention on the weakest points
  of the process — mine them.
- **Under-filing is not audited (Item #1425, 2026-07-22).** There is no systematic check for agents parking #484-qualifying Q5/Q6/Q7 wins in refactor reports instead of filing them, and this is deliberate, not an oversight or a gap for you to fill. The fill-rate metric that used to hold the job was retired because it could not see the bias: verdict language an agent writes removes a finding from the metric's own denominator, so the rate rose as the bias operated. Andrew decided against replacing it with an audit spot-check. Do not reinstate one here without him.
- **Efficiency observations (run-level).** Watch for what the run actually did
  that a better shape would have avoided, and route each as a run-level
  observation, not a file-level opportunity (the unit is the run): the agent
  re-read or re-parsed a file or log already in hand (reuse, to the efficiency
  epic Item #1122); it read a large artifact when a small structured summary
  would do (subagent, to Item #422); it skipped or mis-did a step because the
  method phrased it optional or buried it (followability, to a Clive-gated
  rewording). Scriptification is already lens 6; do not duplicate it here.

### 5. Classify and route every finding (dispose, don't assess)

For each finding, **classify it** (the lens) and commit to an **action**, never
a bare observation (ARCH "dispose, don't assess"). Act on the routing yourself;
do not hand the user a list to dispatch:

**Classify by lens (the type).** Note which of the six lenses surfaced the
finding: method discipline, lock discipline, correctness/tests, tooling,
git/state hygiene, or performance/reliability. The run-level efficiency
observations from step 4 carry their own epic targets: scriptification to the
Oppy epic (Item #323), subagent to Item #422, reuse to the efficiency epic
(Item #1122), followability to a Clive-gated rewording.

**Route by action (the disposition).** Send every finding through `fixnow`
(`tests-local/method-fixnow.md`), the canonical local-finding router and the
"dispose, don't assess" fork, and record its outcome as the finding's
resolution. The shared action vocabulary is `fixnow`'s outcomes: **apply-now**,
**update-doc**, **file-meta**, **defer**, and **nothing-matched**. The one
finding class `fixnow` does not own is a user-facing app or tooling bug: route
that to a board ticket via `ticket`, not `fixnow` (which is local-only).

Separate a **positives** list — naming what worked stops the audit reading as a
hunt and tells the fleet what to keep doing.

### 6. Report, then close the loop (Fred)

Lead with **positives**, then findings **as recommended actions** (verb +
reason + bucket), then the routing actually taken. Keep agent-blame out; keep
the system-fix in.

**End with Fred (the loop-close).** Before declaring the audit done, confirm
every finding carries a committed action — fixed, filed, or explicitly declined
with a reason — and that nothing was left as a bare observation. An audit, like
any analysis that produces findings, ends with Fred; an unrouted finding is the
exact failure "dispose, don't assess" exists to prevent.

**No findings is a valid result.** If the run was clean, say so plainly and name
the positives; do not manufacture findings to look thorough. A thin findings
list on a sound run is the honest outcome, not a failure.

## Output format

When reporting completion, end with a compact line:

```text
Audit <agent> <target> complete. Findings: N routed. Positives: P. Notable: <one-line>.
```

## Notes for the auditor

- **Read-only means read-only in the audited tree.** Never `git checkout` or
  edit in the audited agent's worktree; it is another agent's tree. Branch/log
  reads from the shared bare repo are safe from your own worktree.
- **Tool false positives.** Keyword-based scanners (`session_audit.py`) flag
  successes containing "error" and conflate agents in a window; trust exit
  codes and `is_error`, and scope to the one session.
- **The self-report is an audit input, not the audit.** Grade it; do not adopt
  it.
- **Hand off systemic findings.** If a run's failure looks systemic in a method
  file (the method, not this run, is the cause), call `scrutinise` on that file:
  audit grades the run, scrutinise audits the file.
