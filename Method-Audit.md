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
and lean harder on world-state evidence (step 3) than on recollection.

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

**Load ARCH (system-touching method).** Boot no longer loads `tests-local/ARCH.md`; the system-touching methods load it themselves. Read it in full before the steps below.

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

Walk the timeline against the six lenses. Two specific checks:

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
- **Disposition-bias spot-check (Item #1011).** The standing detector of under-filing (agents parking #484-qualifying Q5/Q6/Q7 wins in refactor reports instead of filing them) is now the **fill-rate metric** (`bt_reclassify` / `boot_data`, surfaced at project startup), not this audit. Your role is a **spot-check on it**: when a run touched a refactor report or declined to file a qualifying finding, sanity-check that filed-vs-parked call against the metric and flag any divergence. `audit` is not the primary measure of the bias.

### 5. Classify and route every finding (dispose, don't assess)

For each finding, give it a **bucket** and a **committed action** — never a bare
observation (ARCH "dispose, don't assess"). Act on the routing yourself; do not
hand the user a list to dispatch:

- **Method gap** -> `fixnow` (method edit) or a Meta item.
- **Process gap** (cross-agent handoff, missing queue/signal) -> Meta item.
- **Discipline failure** -> if the method/tooling could have prevented it, treat
  as a method/tooling finding; only a genuinely free choice is a discipline
  note.
- **Tooling error / fragility** -> `fixnow` or a tooling-bug ticket.
- **Scriptification opportunity** -> Meta item (the reusable helper/gadget).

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

## Notes for the auditor

- **Read-only means read-only in the audited tree.** Never `git checkout` or
  edit in the audited agent's worktree; it is another agent's tree. Branch/log
  reads from the shared bare repo are safe from your own worktree.
- **Tool false positives.** Keyword-based scanners (`session_audit.py`) flag
  successes containing "error" and conflate agents in a window; trust exit
  codes and `is_error`, and scope to the one session.
- **The self-report is an audit input, not the audit.** Grade it; do not adopt
  it.
