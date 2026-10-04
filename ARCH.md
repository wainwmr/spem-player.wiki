# Spem Local Tooling Architecture

> Scope: the local multi-agent tooling; the repository's own build/test/CI tooling is in [`tests-local/architecture-tooling.md`](tests-local/architecture-tooling.md).
>
> Deep storage: the rationale and history behind settled choices live in
> [`ARCH-ATTIC.md`](ARCH-ATTIC.md), fetched by pointer on demand, never
> bulk-loaded.

This document is the canonical reference for how the local tooling around the Spem Player project is organised. It captures cross-cutting system descriptions — the kind of information you would otherwise have to reverse-engineer by reading a dozen method files and guessing at the intent. The design principles below frame everything that follows.

## Design Principles

### When something goes wrong: fix the system first

When something fails, breaks, or surprises an agent during work, the
priority order is:

1. Fix the system — stop the failure from recurring. Cause first,
   symptom second.

2. Restore content — repair the data loss or bad state that the
   failure produced.

3. Resume workflow — pick up the original task.

This is the same thinking as the explicit "stop the line" invocation,
applied as a default rather than only when the user halts work. The
command-phrase is reserved for the moments when an agent has
misunderstood; the priority order operates the same way during routine
work.

Filing a Workbench item is a fallback, not a default. The goal is
zero open items. File an item only when context is tight, the fix
needs to be more general than the immediate symptom suggests, or the
decision requires more consideration than the moment allows. Once the
system is fixed, address the postponed items before opening new ones.

Consequences:

- Stopping a failure from recurring takes precedence over patching the
  data loss it caused. Do both, but the order matters — the patch is
  local, the prevention is durable.

- When something is suspicious or unexplained, work it out until it
  resolves into (a) completed fixes, (b) board tickets, or
  (c) Workbench items. Don't leave unknowns floating.

### Date-window flags default to inclusive

A date-window `--until`, or any upper day-bound, defaults to inclusive of the
whole final UTC day, the semantics `archaeo_extract` already uses (it adds 86400
to the day epoch). Align a new or divergent windowed tool to that default unless a
specific reason overrules it, so a rate whose numerator and denominator share a
window covers the same days on both sides. It stays a default: a tool with a real
need for an exclusive bound states the reason and names a distinct flag for it
(`--before`, `--until-exclusive`). Recorded after #1402, where `archaeo_denom`
read `--until` as exclusive while `archaeo_extract` read it as inclusive.

### Dispose, don't assess

A judgment method pre-wires every verdict to a committed action ("dispose, don't
assess"), so no finding can dangle. An open-ended "assess whether X is a bug" is satisfiable by producing
the assessment — a noun — and stopping; the action is then a separate,
un-pressured step that gets dropped. Make the *action* the deliverable per
verdict (reachable → file the ticket, cite the trail; unreachable → record the
dead thread in the refactor report) and the assessment becomes only the means:
the agent cannot stop until it has acted.

**A recorded dead-thread verdict is an action.** "Leave it open" is the named
wrong outcome, not a neutral third option; closure is the demanded state,
whether by a fix, a ticket, a filed item, or a reasoned decision not to act.

**The fuzzy-finding caveat.** Where a verdict is not cleanly decidable, the
"unclear → gather evidence" prong must itself terminate in a committed action
(file the investigation item, or ask) — never an escape hatch, or the dangle
relocates to the soft bucket.

The judgment methods (`isitabug`, `fixnow`, `bug-hunt-4-classify`) encode this
per bucket; the coordinator applies it when authoring a dispatch
(`~/.local/bin/method-coordinate.md`). This is the structural form of "don't leave unknowns
floating" above, and of `AGENTS-LOCAL.md` § Close the Loop.

### Qualify per finding; one tracker per coherent unit

Whether a finding clears the tech-debt bar (`doc/CONTRIBUTING.md § Principles`, #484)
is judged per finding. What you open to track it is per coherent unit of work:
several qualifying findings in one area that share a root cause and fix shape
become a single ticket or item, not one each. De-duplicate against open tickets
and Workbench items before opening one. See `method-isitabug.md` step 8.2 and
`method-bug-hunt-5-ticket.md` step 1.

### State lives in the world, not in agent memory

Agents re-derive their position from durable facts — git, the ticket, the PR,
the lock file — rather than trusting remembered state across compaction. The
lock claim doubles as the git-state checkpoint, and the prior state it
compares against is recorded in the lock file, not in any agent's memory.

### Handover is never load-bearing state

The handover file is compaction memory — a jotting pad. No method may gate its
progress on the handover's contents. A method that needs its position
re-derives it from git, the ticket, and the PR, not from a remembered step
log.

### Verify reality, not paperwork

A check that confirms a previous step wrote a summary verifies paperwork and
is worthless — the summary can be written without the work, or the reverse.
Verify reality instead: the branch exists, the tests are green, the working
tree is clean, the label is set. Reality checks are stateless and catch
genuine skips.

### A completion claim carries its evidence

Recording a finding as Resolved/Fixed/done, or closing an item as completed,
requires citing what you checked against `main` (a grep, a `file:line`, a
merged PR), not just the outcome. If you cannot cite evidence the change is
live, you have not verified it: record the true state (designed-not-merged,
half-done) instead of claiming done. The evidence is the deliverable, as the
action is under "Dispose, don't assess". This is "Verify reality, not
paperwork" applied at record-time.

### Get reviews of specs and plans

Strongly consider multiple reviews for any spec or plan whose execution would
be expensive to unwind. Choose whether to provide framing to deepen the
question or to ask for a cold pass with `sharpen-then-run`. Both have their
place and rarely disappoint. (Andrew's wording, 2026-07-16.)

### Authoring briefs: prompts and dispatches

The quality of any delegated work — a dispatch from a coordinator or a prompt
from a user — is bounded by the quality of its brief. A vague prompt yields
shallow, error-prone output because the executor optimises what it was told, not
what was meant.

A complete brief carries, in order:

1. **Mission** in one line.
2. **Anchor** — a single worked example, fixed end to end, showing the shape
   every other case follows.

3. **Map** — old-to-new translation, what is in scope, what is explicitly out,
   and what is already done so it is not redone. The map is load-bearing; its
   absence is the usual cause of a sweep that drifts.

4. **Concrete commands**, not prose — exact greps, filters, runnable checks.
5. **Disposition fork** — a decision test with every verdict pre-wired to an
   action (see Dispose, don't assess).

6. **Method gates** that apply and the **hand-back shape** expected.

The author of a brief is blind to its own gaps. The executor reading it cold is
the fresh pair of eyes, so append the token `sharpen-then-run` to ask the
receiver to improve the brief before executing it: tighten commands, add the
missing map, fence the scope, then run the improved version (`AGENTS-LOCAL.md`
§ Method Routing).

**Verify, don't assert.** State beliefs as beliefs (`"I believe X — verify"`);
never present state as fact in a brief. Check a hand-back with your own commands
(run the test, grep the edit, read the board) and against the agent's actual
words. Read the whole response you act on — the operative caveat sits in the
tail.

### Locks: claim late, release early, hold briefly

Claim the workspace lock immediately before mutating; release immediately
after. No method holds the lock across a stop, a yield, a handoff, or a
user-input wait. **Between methods the lock is free and the workspace is
detached at `origin/main`** — every method ends in that state, boot repoints it,
and every method claims fresh. The queue, `pause-work`, lock-FREE-at-rest-between-methods, and
the unified-claim auto-release on same-agent re-claim make this
discipline cheap and recoverable; they do not replace it.

### Meaningful Units of Work (MUOWs)

A MUOW is the smallest unit of work that, if interrupted partway, would lose
meaningful context on resume — the end of a TDD red-green cycle, after a test
run, between commits. Arbitrary time intervals are not MUOW boundaries, and nor
is the middle of a unit (halfway through writing a file).

The consequence is structural, not behavioural: **split a long method step so
that each step is roughly one MUOW.** An agent holding the lock calls
`update --step` at each step boundary as routine, so peers see fine-grained
progress and any interruption (a `pause-work` handover, or a compaction) lands
on a safe seam by construction: the holder is between commits or test runs,
never mid-file. `method-work`'s 10a/10b/10c split (tight-loop, unit, and CI test runs) is the model: each sub-step is a genuine seam where an interruption would lose a real test run.

Followability test: a workflow-only agent never needs the term; it runs the
well-split steps and resumes cleanly if interrupted. MUOW is a concept for
whoever *authors* methods, which is why it lives here and not in
`AGENTS-LOCAL.md`; the operational pressure-response an agent reads at runtime
is in `AGENTS-LOCAL.md` § Queue pressure.

### Wording changes to agent-instruction files require Clive

Before proposing a wording change to a method file, `AGENTS-LOCAL.md`,
`AGENTS.md`, a skill file, or `copilot-instructions.md`, consult Clive.
Surface Clive's read alongside the proposal; do not show a draft that
has not been through Clive. Exempt: typo fixes, lint repairs, link
fixes, pure renumbering. When in doubt, consult — the consultation is
cheap.

### One step, one topic

Every step of a method covers a single topic and carries a short title. The
title is the test: a step that resists one is doing too much and should be
split. The lock's `step` field quotes the title.

### Method files describe procedure; architecture goes in ARCH

A method file describes how to do the work, succinctly and DRY. Concepts,
lifecycle, evolution, and rationale belong in ARCH.md, not in method intros.
The test is: if a piece of content is needed by an agent running through
the method, it goes in the method; otherwise it is documentation and lives
elsewhere. A method intro is at most a one-line scope statement and any
procedural preconditions. Longer intros are unsourced architecture that
should be migrated.

### Reports and architecture docs describe `main`

Refactor reports and architecture pages describe the merged state of the code.
They are updated to reflect a change only after it merges. The update is
prepared while the implementing context is warm and applied post-merge, so it
is neither premature nor lost.

**Mechanism:** `publish` step 5 writes the intended update into a Workbench
`Spem/doc` item (`Post-merge: update docs for #NNN`). `method-sub-update-architecture.md`
is for current-system updates discovered during specification or bug-hunt; it
does not handle post-merge updates. The project-startup Workbench review applies
the item to the wiki once the ticket closes.

### Repo docs vs archidocs

Two documentation tiers, updated on different clocks because they live in
different repositories.

- **Repo docs** (`doc/*.md`) are version-controlled beside the code they
  describe, so they merge atomically with it: they are updated **on the
  branch, in the same PR**. The repo-doc review (`method-sub-doc-review.md`)
  enforces this — `work` step 11 and `redo-pr` 6d run it in update mode,
  `publish` step 5 in verify mode. The file-to-doc mapping lives in
  `method-sub-doc-review.md` step 1, beside its only consumer.

- **Archidocs** (refactor reports, architecture pages) live in the separate
  `wiki/` repository and cannot merge atomically with code; they describe the
  released state and are updated **post-merge** via the Workbench `Spem/doc`
  item, per the principle above.

The test is the repository, not the content: same repo as the code means it
travels in the PR; separate repo means post-merge.

### A plan is not long-term documentation

A plan describes work in progress; it is not the permanent home for a fact about
the running system. When a plan's work goes live, migrate its enduring facts to
the permanent doc that owns them — ARCH for architecture, AGENTS-LOCAL for
operating rules, the method for procedure — and let the plan shrink to the work
that remains. A live thing described only in its plan turns that plan into stale
pseudo-documentation that no one maintains. The test: if it is true of the
running system, it belongs in a permanent doc; if it is work still to do, it
belongs in the plan.

### Fields over visible signatures

Where possible, use metadata fields rather than visible signatures to distinguish between agents. When a process systematically produces output (bug hunt reports, ticket creation, automated comments), record the agent in a structured field — for example a GitHub project field, a JSON property in a data file, or a handover block — rather than appending a human-visible `- Kimi` / `- Claude` signature to the content.

Visible signatures are appropriate only when no field mechanism exists and authorship would otherwise be ambiguous to a human reader.

### Git commit timestamps are not stable

Rebasing rewrites commit timestamps, so no logic may key on them. To decide
whether maintainer feedback has been addressed, compare GitHub timeline order
— the maintainer's latest review or comment against the agent's latest reply —
not commit dates.

### Oppify recurring fragile operations

When the same multi-step operation recurs across agents or methods — especially
ones prone to pagination or timeout hazards, MSYS2 path-conversion traps, or
shell pitfalls in PowerShell contexts — route it through an Oppy gadget (`op.py`)
that owns the interface. Fix the hazard once at the boundary, not at every call
site: one paginated `board` query kills the incomplete-first-page class
(Item #118); one `perseus` gateway normalises every GitHub read; one
`op.py board-move` verb kills the hand-assembled-GraphQL-ID class for the
board Status move (Item #624), and one `op.py board-reorder` verb the
matching position-reorder class (Item #638). Oppify when the
operation is deterministic, recurring, and fails as a repeated class, not a
one-off. Never oppify `git` (the escape valve).

**Wrapper fidelity.** An `op.py` subcommand that wraps a script which also has its own CLI must delegate to that script's canonical entry (call its `main`, or subprocess it), never re-assemble the script's internals; otherwise the wrapper and the direct CLI silently drift. The `bughunt validate` wrapper missed `arch_groups` that way (#432) and is now pinned by a wrapper-vs-direct contract test. Sweep 2026-06-13 found it the only offender: `perseus` and `apply_shared` have no CLI (op.py is the sole interface), `rerank` is subprocessed, and `boot_data` calls its own `main`, so no class remains. (`sub-issue-link`, added 2026-06-23, reuses the shared `ticket_helper.link_sub_issue` primitive rather than duplicating a CLI, so it composes batch and idempotency on top with no direct CLI to drift from.)

### Capabilities live behind a Driver Contract

A capability that must work across agent formats (Claude, Kimi, Copilot) is built
as **one Agent-Agnostic Surface** backed by **one Driver per format**, each
conforming to a shared **Driver Contract** (a Protocol) that a **Conformance
Test** enforces. This is ports and adapters: the agent-agnostic call is the
*port*, each per-format Driver is an *adapter*, the Conformance Test is the
enforced boundary. Consumers call the Surface and never branch on format; all
format knowledge lives in the Drivers. The **Substrate** (#1086) is the first
instance, the session-log data layer, and the model generalises: applying it to a
new capability is **contracting** that capability (session-log reading is
contracted, #44; wake is contracted, #1110). The two contracted capabilities are catalogued in **the contract registry** below.

Its purpose is not elegance, it is **erosion resistance**. A rebooting agent has
lost the thread of the design and, under pressure, reaches for the local patch: an
`if fmt == "copilot"` branch in a consumer, a second parallel reader, a per-format
special case. Each is individually defensible and collectively fatal, the clean
module silting up into format-branching kludges that no one owns. The Contract is
the guard rail. A new format is a new Driver the Conformance Test refuses until it
satisfies the Surface; a consumer that branches on format is visibly reaching
around the Surface instead of through it. The Test makes erosion fail loudly rather
than accrete silently.

The reflex for an agent at the keyboard: **when you are about to add a per-format
branch outside a Driver, stop** and extend the adapter or the Contract instead.
That reflex is the principle; the Capitalised vocabulary (the Substrate, a Driver,
the Driver Contract, the Conformance Test, the Agent-Agnostic Surface) exists so a
cold-booted agent can name the parts and find where format knowledge is meant to
live, rather than re-deriving a fuzzier answer under pressure.

**A contract's consumers are code; a prose consumer binds differently.** The
Surface is imported and called, so a consumer must be *code* (a script, a driver,
the conformance test). A prose method an agent runs (e.g. `method-boot` step 16's
wake-arm) is not a code consumer: it cannot import the Surface, only shell out to
fetch-and-eval it at runtime, which puts a code-fetch on a critical path where a
broken import fails *silently* (no wake, no error), the exact failure the Contract
exists to prevent, inverted. So a prose consumer binds to the contract by a
**test** (an anti-drift check pinning the method's literal command to the
adapter's) or by **build-time generation** (the adapter is the source; a sync step
writes the literal command into the method), never by runtime sourcing. The
command stays literal and readable in the method (`method files describe
procedure`); only its origin is the adapter. Item #1129 is the worked case: the
`acp` launcher (code) sources from `acp_adapter`; boot step 16 (prose) stays
test-bound.

**The contract registry.** Two capabilities are contracted today; the pattern
above is their shared shape.

- **Driver Contract (read side, #1086)** -- agent-agnostic session-log reading.
  Protocol `Driver` and typed `FormatCaps` in `~/.local/bin/drivers/base.py`
  (`@runtime_checkable`); `drivers/__init__.py` registers `claude`, `kimi` (historical Kimi CLI),
  `kimi-code`, `copilot` and `codex` (the desktop app's `rollout-*.jsonl`, added 2026-08-12);
  conformance `~/.local/bin/test_driver_contract.py`, parametrised over
  every registered format. **Reading a format is not the same as hosting an
  agent in it**: roster and capability-matrix onboarding remain separate from
  registering the Driver. IRIS is rostered as a Codex panel and wakes through `codex-cdp`;
  NORA and ELSA use the same mechanism in their own workspaces.
  Covers reading a log, not live wake -- the "read, not
  react" boundary.

- **Wake-consumer Contract (react side, #1110)** -- being woken to act on a
  dispatched job. Protocol `WakeAdapter` and typed `WakeCaps` in
  `~/.local/bin/wake_adapters/base.py`; `wake_adapters/__init__.py` registers
  `monitor`, `acp`, `butler`, `claude-cdp`, `codex-cdp`, `doorbell`,
  `kimi-code-cdp`, `none`; conformance `~/.local/bin/test_wake_contract.py`.
  Covers being woken, not reading -- the sibling boundary; detailed under
  § Background components -> Wake-consumer contract.

To contract a new capability: define the agent-agnostic Surface; write the
Protocol plus a typed per-format capability; one adapter per format in a central
registry; a parametrised conformance test over every format (required members and
declared-versus-reality, including the failure mode the contract prevents); then
record the instance here and add any new capability keys to the agent matrix.

This registry is **local agent-infrastructure** (`~/.local/bin/` code, versioned
in spem-tools), so it lives here in ARCH, not in the app-archidoc namespace
(`tests-local/architecture-*.md`, which is spem-player app architecture verified
against `origin/main`). `archidoc_freshness` now fails a page whose Related files
are all outside the repo, so the same misfiling cannot recur silently.

### Spawn subagents through the recipe helper; tier by task, not cost

Every subagent spawn resolves through one family-agnostic surface,
`op.py spawn-recipe` (backed by `scripts/spawn_helper.py`, Item #1379): a method
names a *need* (verify / review / review-with-probes / search / code) and spawns
exactly what the recipe prints, so no method branches on agent family. Builtin
names, the named-registration probe, the pointer fallback, and the per-family
cheap model all live in the helper alone. Same reflex as the Driver Contract
above: when about to hard-code `model="haiku"` or a family-specific
`subagent_type`, name the need instead.

**Tier by task, not by cost.** The tier a need takes is fixed by what the task
is, not by a wish to spend less. Detection work (the `review` need: the
vera-gate, scrutinise, and bug-hunt reviewers) runs at the **frontier** tier:
Item #1382 trial A measured four cheap tiers (haiku, sonnet, K2.7 Coding,
Highspeed) on defect review and none re-detected more than ~67% of the frontier
findings, so a cheap reviewer silently drops findings. Verdict work on a single
finding (`verify`), plus search and summarise, run **cheap** (the per-family
`cheap` model in `~/.local/share/agents/model-tiers.json`), where the task is
narrow enough that the cheap tier holds. The tier lives once, in the helper's
need-to-tier map; a measured re-tiering is one edit there. Operational detail:
`AGENTS-LOCAL.md` § Using subagents.

### Context is the scarce resource

An agent full of *relevant* context is at its most capable; an agent near its
context *ceiling* is at its least useful. Every scheduling choice optimises that
balance: maximise relevant context, stay clear of the ceiling. Context, not
time, is the binding constraint, and the principles below follow from it.

### Warm up before context-heavy work

A tricky, context-heavy task begun cold produces shallow, error-prone output.
Prime the context first with a small related action (an investigation, a
scrutinise, reading the plan, filing the ticket), then do the hard part.

### Choose the next task by fit, not rank

On finishing a task, the best next item is rarely the top of the list. It is the
one near the top that also matches the now-warm context and can complete within
the remaining budget. Selection is priority times context-relevance times
budget-fit, not priority alone.

### Urgency is a property of context, not the clock

The genuinely urgent work is what only the current agent can do well, because the
context that makes it doable dies at the next compaction. The response is to
externalise it now (spec it), converting perishable, agent-bound work into
fungible work any agent can run; what cannot be fully specced must be done this
session. This is the corollary of "state lives in the world": what is in the
world is fungible, what lives only in one agent's context is perishable.

(These four are the generalisable half of the todo/handover redesign; the
shipped machinery — the shortlist and work-stack — is described in § Work
tracking below; the dashboard is built and in daily use, its remaining
work tracked in `tests-local/plan-dashboard.md`.)

### Three costs to minimise: agent tokens, local CPU, and the reader's attention

Every design choice is weighed against three real costs, each measured per unit of
work done: the **runtime agent cost** (the tokens a task spends), the **local
CPU load** it imposes on the machine, and the **reader's attention** (the time and
effort a report or interaction costs Andrew to read and act on). Keep all three
low. Build and CI time are a lower priority than any. These are local costs; the
Spem app's own operational budgets (GitHub query points, Netlify build minutes)
are a separate cost restriction, not part of this principle.

This is the cost complement of "Context is the scarce resource" above, which
governs context *quality*: use the runway freely for quality, but do not spend
tokens or CPU wastefully per unit of work. The reflexes are to prefer a cached
read over a recompute, an on-change file-watch over a blind poll, one long-lived
process over a per-refresh spawn, and a narrow subagent fan-out over a broad one.
Do not excuse a steady local loop with "it is only a few percent": a few percent
times every open window is real load.

### Origin carries live PRs; parked branches live on fork

A feature branch triggers builds only while it has an open PR. CI runs on
`push` to `main` and on `pull_request` to `main`, so a push to any other branch
with no open PR builds nothing. Build-safety is a property of the PR, not of
the remote the branch sits on.

That licenses a legibility convention: keep `origin` feature heads to active PRs
only, and push parked or preserved branches to `fork` (and keep them local),
never `origin`. The `origin` branch list then reads as a census of work *in review*:
every head is `main` or an open PR. A parked branch is not off the work; it
waits in the review queue (preserved on fork, tracked by a Workbench item,
unparked into a PR when a slot frees). Parking a branch for any reason means close
(or never open) the PR, push the branch to `fork`, drop the `origin` head, and
keep it local. See § PR parking lifecycle.

## Ecosystems

The local tooling has two organising axes. **Functional groups** (vertical) follow the stages of work: Session, Ticket Workflow, Inspection, Tooling. **Ecosystems** (horizontal) are cross-cutting concerns that several methods and scripts consume. The functional groups appear as sections below (Startup, Workflow Methods, Bug Hunt System). The horizontal ecosystems are listed here and detailed in the sections that follow. A piece of code is typically interested in one vertical group and one or more horizontal ecosystems; the mapping is thematic, not strict.

- **Agents** — the roster of automated workers that operate this repo.
  Resolve the active Spem team with `python ~/.local/bin/roster_store.py
  team spem`. The roster records each agent's family, kind, worktree,
  allocation and coordinator. At this check the team is COPILOT, JACKIE,
  SAURON and ZIMI; JACKIE and ZIMI use Kimi Code. YASMIN and OTIS are
  retired. An agent may be allocated to another project, so consult the
  roster before assigning work. SAURON is Spem's coordinator. Spem
  worktrees rest detached at `origin/main` between methods; the workspace
  lock coordinates their edits. TELE runs the Telegram channel from
  `spem-tele` outside VS Code. TELE's blackout detection uses the
  `UserPromptSubmit` hook `~/.local/bin/tele-track-last-seen.py` to
  record the latest inbound Telegram `ts` and wall-clock time in
  `~/.claude/channels/telegram/last_seen.json`; boot read-back is not
  yet wired.

- **Locking** — `lock.py`, `spem-lock.json`, `spem-lock.json.filelock`. Lock-discipline rules surface in nearly every mutating method. See § Locking Mechanism.
- **GitHub CLI** — `_gh_runner.py`, `gh_project_helper.py`, `gh_safe_post.py`, `perseus.py`, `gh_queue.py`. Consumed by ticket, specify, work, publish, redo-pr, item, mark, ticket-status, branch-tidy, board_stats. See § GitHub CLI Subsystem.
- **Session continuity** — handover, bye, recover, recover-search; `recover_extract.py`, `session_parse.py`, `session_summary.py`, `boot_marker.py`, `context.py`, `compaction_check.py`; `HANDOVER-<AGENT>.md`; lock-claim-as-checkpoint. See § Session continuity.
- **Wiki sync** — `wiki/` repo, `update_wiki.py`, `apply_board_status.py`; source-vs-mirror rules; wiki-native pages (Home, Sidebar, Footer, refactor-*). See § Wiki.
- **Spem-tools backup** — `~/Spem/spem-tools` repo, `sync_tools.py`, `.git/info/exclude` as effective manifest, `agent_lock` guarding concurrent sync. See § Spem-tools Repository.
- **Local Python testing** — `scripts/test/`, `~/.local/bin/` test files, `conftest.py`, `test-new-script.md` checklist, `check_encoding.py`. See § Local Python Testing.
- **Architecture documentation** — `tests-local/ARCH.md`, `tests-local/architecture-*.md`, `wiki/Architecture-*.md`, `sub-update-architecture` and `restructure-architecture` methods. The "ARCH is in the dialogue, not above it" stance governs all updates. See § Architecture Documentation.
- **Capability probing** — `~/.local/share/agents/capabilities.json`, `~/.local/bin/capability.py`, the capability-gated probe pattern in boot, handover, publish, and scrutinise. Small but distinct; survives renames and new agents. Both script and matrix moved out of Spem-local locations into `~/.local/` (2026-05-27) because capabilities are agent-level, not per-repo. See § Capability Probing.

Use cases — work a ticket, recover after compaction, file and triage a finding, scrutinise an ecosystem, etc. — cut across both axes. The next iteration of this document maps use cases to the union of vertical and horizontal sections they touch.

### Kimi-family context assembly (probed 2026-07-07)

What a Kimi CLI session actually carries at start, established by live probes
(ZIMI system-prompt introspection; KIMI one-shot trials, wire-audited) plus the
kimi_cli 1.48 source — recorded because agents kept re-deriving it wrongly:

- **System prompt:** the standard prompt plus a **skills index** — each skill as
  name / path / description only. Skill **bodies are never prompt-injected**;
  `merge_all_available_skills` merges the brand skill *directories*
  (kimi/claude/codex) for discovery, nothing more.

- **AGENTS.md is the preload channel:** `.kimi/AGENTS.md` and `AGENTS.md`
  (project root down to work_dir) are merged **verbatim** into the system
  prompt (marker-proven in a fresh one-shot). Arbitrary always-present content
  goes here; nothing subtler exists.

- **Skill bodies enter context two ways:** an explicit Read of the indexed path
  (the normal trigger; also boot's doc reads), or a `/skill:<name>` prefix on a
  prompt, which injects the body as an extra user-role message — confirmed to
  work headless and in one-shot mode, though the literal prefix is not stripped
  from the input. The `/afk` state arrives as a system-reminder, not a slash.

- **One-shot mode exists:** `kimi --print --afk --prompt "..."` runs a single
  headless turn (a scratch cwd gets no AGENTS.md and no boot).

Extended by live experiment (Andrew-run panel drill plus worker arms,
2026-07-11):

- **`/clear` restores the session-start snapshot.** Skills are discovered and
  the index rendered once at agent load (`soul/agent.py` 237-240) into a plain
  string the `/clear` handler re-writes as-is (`soul/slash.py` 84-85); no
  re-discovery. Empirically confirmed: a cleared four-day-old panel listed the
  7 July skill set, missing two skills installed since. A skill added
  mid-session is invisible until a NEW session (panel New-chat / restart).

- **Description-triggering fires on a LEXICAL match only.** A fresh-index
  panel asked a question containing the description's noun read the skill
  unprompted and answered from it. The same-day counter-case: a fresh-index
  worker whose task WAS a skill's situational condition (composing output for
  Andrew, Andrea's description) never read it, and a third agent walked past
  an explicit prose reference mid-search. Rule: index-only delivery works for
  noun-keyed reference skills; a situational discipline ("before composing",
  "whenever X happens") must be boot-loaded, because agents do not recognise
  their own moment as matching a description.

- **The description field is itself an ambient delivery channel.** The index
  line is always in context, so a description that carries its rule's headline
  delivers that headline for free: a cleared panel with the user skill's body
  unread still cited its style rules verbatim from the description alone.
  Write skill descriptions deliberately; they are the one line every Kimi
  always holds.

- **Subagent inheritance is family-opposite** (T2 probes, 2026-07-11). A Kimi
  subagent holds ONLY the static system layer: the live skills index, the
  AGENTS.md preload, the environment block -- no user-skill body, no boot
  doctrine, no parent history. A Claude subagent inherits the parent's whole
  ambient context: the full CLAUDE.md import (user skill included), the
  memory index, and the parent's session-start skills snapshot. **"Ambient" is
  narrower than it sounds: it EXCLUDES the documents the parent read at boot
  (AGENTS-LOCAL, ARCH, CONTRIBUTING, what-is-a-bug) and the whole conversation,
  which live in the parent's session, not in its ambient context.** Consequences:
  BOTH families' fan-out prompts must carry every rule and fact the subagent
  needs, a Kimi's because it holds almost nothing, a Claude's because what it
  holds excludes everything the parent has read or learned; and a Claude fan-out
  additionally pays the full ambient token tax per spawn, so estate-diet savings
  multiply across Claude subagent launches.

- **Claude-family contrast (retired 2026-08-02):** the user skill AND Andrea
  used to arrive verbatim via a `~/.claude/CLAUDE.md` `@import`. That file is
  deleted: it served one family, so a Claude session got both free while every
  Kimi read them by hand. Both families now read them at `method-boot` step 2,
  whose skip-if-present clause survives for the headless-Kimi `/skill:user`
  injection alone, and is still written as a property of the delivery channel
  rather than of either file, so a third
  imported skill is covered without a third copy of the rule (Kimi boots must
  still read them).

## Startup

The startup sequence has two layers: **boot** (cross-project) and **project startup** (Spem-specific).

**Boot** (`~/.local/bin/method-boot.md`) is the 17-step cross-project
procedure. It selects the local instruction file, reads the current
project's roster-defined boot documents, gathers environment and session
history, reconciles a handover if present, performs maintenance, then
checks fresh and running jobs. Follow the method's gates and step order;
this architecture note is an overview.

**Project startup** (`tests-local/method-project-startup.md`):

1. Gather: `python scripts/op.py boot-data` writes
   `temp/startup-data.json` with the read-only data sources
   (lock_status, project_startup_marker, workbench, mark_activity,
   ticket_status, branch_tidy, bug_hunt_next, windows_test_tripwire,
   consequences_check, number_boundary; `boot_data._GATHERS`
   is the authoritative registry). The default gather is read-only;
   opt-in flags run mutating pre-steps before it — `--sync`,
   `--update-status` (apply_board_status), `--rerank` — and `--pytest`
   runs both test suites and merges results into the artifact (steps 3
   and 6 then become no-ops). Step 1a runs the marker-based changelog
   check (`changelog-check` v2, `method-changelog-check.md`): for each shared
   per-source marker (Claude/Kimi/VS Code) with news, a haiku subagent tailors the
   full changelog against `tool-usage-brief.md`, and one categorised report is
   surfaced in the briefing. Markers advance only on Andrew's engagement (no
   auto-bump); the report re-shows until then. Runnable by any agent; offline or
   fetch failures never block startup.
   Step 1b classifies the issue/PR number boundary (`gather_number_boundary`):
   it reads the live counter (highest issue or PR number) in each repo and,
   against the thousands-parity scheme (items in odd thousands on spem-tools,
   tickets in even thousands on spem-player; Item #1000), warns once a counter
   is 900 into its in-band thousand and shouts at 950 -- so a parity burn is
   flagged before the counter crosses into the wrong-parity thousand. Stateless
   and fail-open (no daemon; it rides startup), it surfaces a loud line in the
   briefing. See AGENTS-LOCAL § Ticket and item references.

   Step 1c runs the post-merge Windows test tripwire
   (`scripts/windows_test_tripwire.py`); see § Post-merge Windows test
   tripwire below and `tests-local/method-project-startup.md`.

The agent phase then runs:

1. Read project documentation (`doc/CONTRIBUTING.md`, `doc/TESTING.md`,
   `doc/BUILD.md`).

2. Start pytest script tests in background (two suites).
3. Workbench triage: do-and-close `pr`-subtype items; list `doc`-subtype
   items oldest-first; list `investigate`-subtype items oldest-first and
   pick one if time allows; triage Local items with no subtype.

4. Synthesise briefing for user (priority order: lock state →
   actions required → upstream → PR status → tickets → branch tidy →
   fix items → Mark activity → bug-hunt list → unset items).

5. Wait for script test results and report.

Startup is the user's first interaction with the project in a session. It ensures the workspace is clean, the board is current, and the agent has full context before doing work.

### Post-merge Windows test tripwire

CI runs macOS/Linux only; our dev platform is Windows. Platform-divergent
defects (drive-letter paths, case sensitivity, line endings) merge green on CI
and surface locally a week later. The tripwire closes the detection gap by
comparing the current `origin/main` HEAD to the marker in
`scripts/.last_windows_test` at every project startup. When `origin/main` has
advanced **and the advance touches a path a Windows-divergent defect could
live in** (2026-07-21, job #91: it used to fire on the commit identifier
alone, so the daily `monitor-series.json` data append owed a full suite run
every day), the agent runs the full Vitest suite on Windows, surfaces any red
files as ACTION REQUIRED in the startup briefing, and updates the marker. The
non-source list is a small exact-match set inside the script; anything not on
it fires, and an unreadable diff fires. A quiet week produces no output; a
Mark merge fires it once.

---

## Work management

Four related concepts; the shipped shortlist and stack are detailed in § Work
tracking below; the dashboard is built and in daily use (remaining work in
`tests-local/plan-dashboard.md`).

- **Backlog** — all open Workbench items (Local and Spem).
- **Shortlist ("the list")** — promoted subset (`label:listed`). Curated,
  doc-backed, no history. The answer to "what's on the list?"

- **Dashboard** — awareness view over self-refreshing queues (board, PR-parked,
  Vera, redo-pr). Primarily spem BAU.

- **Stack** — LIFO breadcrumb of suspended work. See AGENTS-LOCAL `stack`
  command.

Spem BAU lives on Mark's board. Local work lives on the Workbench; promoted
items are the shortlist.

---

## Session continuity

Context compaction is the primary failure mode for long sessions. A compacted
agent has lost continuity; a fresh-booted agent never had it. The tooling has
six defences against compaction loss and a shared set of session-log reading
tools, all governed by one principle.

**Decisions made cold are worse.** An agent reasoning without the relevant
context produces shallower, more error-prone work. The defences below exist to
restore context, not to excuse working without it — prefer preserving context
(smaller sessions, subagents for fan-out work) over recovering it.

### Handover files

Each agent writes to `temp/HANDOVER-<AGENT>.md` (one file per agent). The
handover is **compaction memory, not load-bearing state** — a free-form
jotting pad for what must survive compaction. No method gates its progress on
the handover's contents; an agent resuming work re-derives its position from
git and the ticket, not from a step log.

Handover backup is handled by `sync_tools.py`, which copies each worktree's
`temp/HANDOVER-*.md` to `spem/handovers/` in the backup repo and pushes.
`method-handover` does not commit the handover itself.

**Persistent handover (opt-in).** An agent whose continuity must survive a
restart, not just a single boot, appends the marker `BOOT-KEEP` on its own
line. Boot step 11 then preserves the file instead of deleting it, and the
agent overwrites it with current state next session. TELE and SAURON use this for
cross-restart continuity; the staleness risk (a kept handover left
unrefreshed) is the writer's to manage by keeping it dated. See
`method-boot.md` step 11 and `method-handover.md`.

### Re-deriving git state — the lock claim as checkpoint

An agent can lose continuity without realising it: it yields the workspace,
another agent acts, and it resumes against a changed tree. The workspace can
only change while an agent does not hold the lock, so the lock claim is the
natural checkpoint. `lock.py release` records the git state into two slots:
a global `last_release` (most recent across all agents) and
`releases_by_agent[<AGENT>]` (this agent's own resume-point reference).
`lock.py claim` reads both back and reports two factual deltas: the global
delta (nothing should change while no agent holds the lock — the invariant)
and the agent's personal delta (did anything change since I was last here).
The claiming agent is told what changed; it need not remember. This is
immune to compaction, crash, and restart, because the agent supplies none of
the prior state.

Every method states the git state it expects at its entry points; on a
mismatch the agent reports it and asks the user rather than guessing.

### Recover method

`tests-local/method-recover.md` is the post-compaction audit procedure:

1. Locate the current session file (Kimi: `~/.kimi/sessions/*/wire.jsonl`).
2. Detect the compaction marker (Kimi: `CompactionEnd`; Claude: `compact_boundary`; Copilot: `command == "compact"` in a request's response-result metadata in the rich `chatSessions` log; the thin-transcript `turnId`-reset heuristic is unreliable, see § Copilot session format).
3. Reconstruct the interrupted operation from pre-compaction tool calls.
4. Scan post-compaction activity for mutating tool calls.
5. Audit for errors (abandoned tasks, corrupted files, skipped instructions, stale plans).
6. Fix immediate problems; capture process gaps as Workbench items.
7. Report completion.
8. Offer retry or back-out for abandoned tasks.

### Boot handover check

Boot step 9 reads the agent's own handover file if it exists. If the previous
session ended cleanly, the handover is already there and resumption is
immediate.

### Boot session-history watermark

Boot step 10 orients the agent on cross-agent activity *since its own last
boot*, not a fixed rolling window. `~/.local/bin/boot_marker.py` holds a
per-agent watermark: one file per identity (`<AGENT>.json`) under
`~/.local/share/agents/last-boot/`. The directory and case-insensitive
identity convention are reused from `agent_capabilities`, so the watermark
tracks `$XDG_DATA_HOME` and stays co-located with the capability matrix. One
file per identity (not a shared keyed file) so concurrent boots never race on
a read-modify-write.

At boot, `python ~/.local/bin/session_summary.py --boot <AGENT> --readable`
reads the effective watermark and renders the project window. It advances the
marker in the same process only if every configured session source was readable
and each in-window log has resolved project attribution. The effective start is
floored at 05:00 the previous day. A failed render, unreadable source or
unresolved project attribution leaves the marker unchanged, so the window is
shown again. Any visible lines are marked partial; only complete coverage can
report no activity.

**The index is half of step 10; the other half is the agent's own last session**
(Item #1451). The window above was always deliberate: an index gives awareness
of past topics without detailed memory of them, which is what a cross-agent
summary should do. The half never built was the detail, and KIMI's `/clear`
boundary work made it possible by making a session mechanically detectable. Step
10 now follows the index with
`recover_extract.py --previous-session --agent <AGENT>`, printing that agent's
previous session in full. It is unconditional by decision: a trigger would
depend on an agent judging its own ignorance, which is the thing that fails.
Measured cost across six agents, 2026-08-03: 3k to 38k tokens, with the
coordinator's longest sessions the outlier.

The *window* and *coverage* are separate concerns (Workbench Item #341).
`session_parse.py` defines the project family from the root and registered
`spem-*` worktrees, and maps identity to format through the matrix's
`actual-agent` field (VERA/TELE → claude). `session_summary.py` attempts
Claude logs across those slugs, Kimi logs by recorded cwd or roster identity,
and Copilot logs across the family's workspaces (from each `workspace.json`).
A missing source is named and prevents the boot watermark from advancing.
A Kimi log with unresolved project attribution stays out of a filtered project
window; unresolved agent ownership is labelled as such. Identity-targeted
lookups (`--agent vera`) narrow back to that worktree's own slug. See
§ Session log tooling.

### Boot channel-read and search index (#1002)

`scripts/channel_read.py` (Component A) and `scripts/channel_search.py`
(Component B), over the core library `scripts/channel_log.py`, give a
restarting agent the recent Telegram *channel* context that step 10's
session-log summary does not cover. Component A reads the in-window slice of
`~/.claude/channels/telegram/logs/messages.jsonl` (window
`min(boot_marker watermark, now - 48h)`, read before step 10's bump) and
folds a "Recent channel context" block into the boot recent-activity report;
it is TELE-gated (`owns-telegram-channel`) in `method-boot.md` step 10.
Component B builds an in-memory keyword/structured index over the full log:
`#NNN` IDs are first-class (matched with or without the `#`, never from a
digit inside a word like `wainwright1000`), identifiers stay whole
(`sweep_publish.py`), sender derives from `dir` (outbound is always TELE),
edits resolve to the latest text per `message_id`, and fuzzy matching is
restricted to inbound human messages so a typo never surfaces TELE's own
outbound. It complements step 10 (session logs vs the channel) and the #569
blackout check (timestamps only; cannot recover queue-flushed messages). The
index is rebuilt in memory on each run, never persisted.

### Context-usage introspection

`~/.local/bin/context.py` reads the running agent's session log directly and
reports current token usage as both an absolute count and a percentage of the
assumed auto-compact window. Wired into `method-boot.md` (surfaced on every
boot) and `~/.local/bin/method-handover.md` (captured in the session-end
state). Capability-probed via `~/.local/share/agents/capabilities.json` — fails
silently for agents whose session log is not discoverable.

#### Probe paths

- Claude Code: `~/.claude/projects/<project-slug>/<session-uuid>.jsonl` with
  per-turn `message.usage.{input_tokens, output_tokens, cache_read_input_tokens,
  cache_creation_input_tokens}`. Default window: the session's REAL auto-compact window, resolved per session by `drivers/base.resolve_claude_window` (#1155): env `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, then the session cwd's settings env block, then the model-default table with family floors (1,000,000 for Fable 5 and Opus 4.8; an unknown fable/opus id never falls below its family floor; 200,000 otherwise). The denominator and its source are printed on the face.

- Kimi CLI: `~/.kimi/sessions/<hash>/<uuid>/context.jsonl` with
  per-turn `{"role": "_usage", "token_count": N}`. Default window: the full
  `max_context_size` read from `~/.kimi/config.toml` (falls back to 1,048,576
  if config is missing) — matching Kimi's own UI, which reports against the
  full window with no reserved-margin subtraction.

- Codex: the latest rollout `token_count` supplies
  `last_token_usage.total_tokens` and `model_context_window`, reproducing the
  panel's indicator. The Driver correlates retained `logs_2.sqlite` telemetry
  by thread id, producer target and time to expose the separate internal usage
  and `auto_compact_scope_limit`. Consumers receive both values through
  `ContextReading`; they do not branch on `codex`. On the measured default
  session these are a 258,400 indicator denominator and a 244,800 automatic
  compaction trigger. The model catalogue's 272,000 default and 872,000
  selectable maximum are distinct values and are not substituted for either.
  With `model_context_window = 872000`, the runtime applies its 95 per cent
  effective-window allowance and reports 828,400 in `/status`; an observed
  explicit `/compact` reduced 67,162 live tokens to a 6,640-token summary.

The script prefers the session under the running agent's own working-directory
project slug, so each agent reads its own session even when several
Claude-family agents (a VS Code RUFUS and a terminal TELE/VERA) are active. It
falls back to the most-recently-modified session only when the cwd has none.

**A name is known if EITHER the roster or the capability matrix knows it**
(2026-08-12). The roster is authoritative for identity and, mid-migration,
carries agents the matrix does not (RUFUS, OTIS); trusting the matrix alone
discarded those names and silently dropped them to the most-recent-session
fallback, which is the wrong agent's log rather than an error. The union is
taken, and an unreadable roster degrades to the matrix alone. The Claude arm of
`verify_session_identity` accepts the roster-recorded worktree slug for the
same reason.
`--agent <name>` forces a specific agent's session, resolved to its log format
via the matrix's `actual-agent` field. Current Kimi Code sessions use each agent's roster-recorded
`kimi_code_home` and native `session_key`. Legacy Kimi CLI sessions use a hash
directory. For agents sharing a cwd, pass the roster identity and launch
`--kind` to `recover_extract.py` when the method requires it; cwd or mtime
alone can select a sibling (§ Session file locations, #1102).

**Canonical window in the substrate (#1086 D4).** The per-format window logic
lives in `drivers/base` (`claude_window_for_model`, `kimi_window`) -- the one
source the drivers' `context_level`, `context.py` and `agent_context_poll` all
consume, so the Claude model map and the Kimi `max_context_size` read are no
longer duplicated or able to diverge. `context.py`'s probes read the canonical
tokens+window from the driver's `context_level`; `_claude_window_for_model` and
`_kimi_effective_window` remain as thin re-exports. The map living *below* the
driver removes the old `claude_driver -> context` import cycle. The `at=` lookup
is per-format: Claude honours it (at-or-before a line), Kimi ignores it (returns
the latest), Copilot returns None.

The point is to give the agent an answer to "how much room do I have
before compaction?" that does not depend on the user looking at the UI
widget and pasting a percentage. The other defences exist to restore or
preserve context; this defence lets the agent decide *when* to invoke them.

### Hand-back extraction

`~/.local/bin/handback.py` prints an agent's complete last hand-back: its
final spoken response(s) in full, bounded by one hand-back rather than the
whole session. It exists because the coordinator truncates hand-backs to save
context and so loses the operative tail (a verdict, a closing question); this
reads one response uncapped but stays cheap. It reuses the same session stores
and format detection as `recover_extract.py` and `context.py`, the third
member of that read-only session-log trio, and lives in `~/.local/bin/`
because the stores are cross-project. The operational flags are in its
`--help`; the catalogue entry is in `tests-local/scripts.md`.

**Substrate-backed, per-turn (#1086).** Selection runs through the substrate
(`session_store.gather_last_responses`) by default, joining response blocks per
`group_id` so `--last 1` returns a whole turn, not a fragment (D3). The legacy per-format
parser was retired (#1101): the store is the sole reader. A genuine store
read error fails loudly rather than being masked, and an honestly-empty
result is reported as-is. Copilot is store-only.

### Agent context telemetry (the coordinator's peer view)

`~/.local/bin/agent_context_poll.py` ("Matt") extends the per-agent probe above
to *every* agent, giving the coordinator the live view of others' context that
`context.py` (self-only) cannot. It reuses `context.py`'s probe and identity
resolution and writes a snapshot the coordinator reads cheaply (Item #440).

- **Modes:** `--once` (one sample, write, exit); `--burst N` (N samples at
  `--interval` spacing under a runtime `--budget` — the scheduled task's
  15s cadence); `--interval N` (the daemon —
  poll every N s, default 60); `--report` / `--show` (print the latest
  per-agent block).

- **Snapshot:** `~/.local/share/agents/context-telemetry.json` — a UTC
  `last_change` plus `agents[<NAME>]`, a **newest-first** history per agent capped
  at `MAX_HISTORY` (20). Each sample carries `tokens`, `window`, `free`,
  `trigger`, `headroom`, `near_trigger`, `delta_tokens`, and `timestamp`
  (UTC ISO).

- **Headroom-to-trigger:** Matt reads tokens, window and any compaction
  trigger from the session-format driver. When a trigger is available it
  derives headroom and the NEAR flag from that value. A missing trigger
  is unmeasured; report it instead of inferring a family-wide threshold.
  Copilot remains unprobed while its context capability is off.

- **Reading it (the trap):** newest is `agents[<NAME>][0]`; its time field is
  `timestamp`; `last_change` is UTC (a legacy `last_poll` key may linger in old
  files -- ignore it). Reading `[-1]`, the wrong field, or comparing
  the UTC stamp against local time all make live data *look* frozen — a read
  error, not a stalled daemon.

- **A 0 (or `<synthetic>`) reading can be a rate-limited, frozen agent,** not only a
  session with no usage yet: a rate-limit trip (e.g. Fable) stops the agent
  advancing, so its context reads 0.

- **Below the reboot floor a Kimi is un-doctrined, and a Kimi can *stop* at a
  would-pause-for-user point** (no new thinking, flat context) rather than crash.
  Read low context as mid-boot or freshly compacted (AGENTS-LOCAL not loaded), not
  as runway; revive a stopped worker with a doorbell poke (`wake.py bump`), keeping
  a restart for a genuine wedge. The headless workers now boot in **afk mode** (the
  `kimi acp` adapter injects `/afk`) so the runtime frames 'no user present', which
  reduces the stop. The coordinator routine is `~/.local/bin/method-coordinate.md`
  § Kimi-family context.

- **Run model:** launched as a background task and **not** self-managed — it
  survives a compaction, so it must be stopped explicitly at session end. The
  probe shares `context.py`'s identity resolution, so the Item #453 hardening
  applies here too.

- **Phase B (unbuilt):** tell an intended restart from an unintended compaction
  by watching for a context drop, via a human notify protocol (Item #440).

### Reading session logs

Two use cases require reading agent session files: **session log search** (finding
past decisions, agreements, or events) and **compaction audit** (checking for
mistakes made in the turn immediately after a context compaction).

Method files handle both:

- **Session log search** — `tests-local/method-recover-search.md`. Spawns an
  Explore subagent to run keyword searches inside its own context window. The
  parent receives only a compact structured summary (~10 lines). Iteration cost
  stays out of the main window.

- **Compaction audit** — `tests-local/method-recover.md`. Full post-compaction
  check: locate the session file, detect the compaction marker, reconstruct
  the interrupted operation, audit post-compaction tool calls for errors, fix
  or capture findings.

### Session log tooling

Both methods are built on two shared scripts:

- `~/.local/bin/recover_extract.py` — single-pass streaming extractor. Never
  loads the full session file into context. Modes:

  - Default (compaction audit): finds the last compaction boundary, reports
    user prompts and mutating tool calls in the surrounding window, detects
    handover writes.

  - `--search KEYWORD`: index-backed by default (FTS5, prompt+response
    text; `--scope tools|all` adds tool_result output). The index is
    refreshed only at boot, so on a live session the result is stale:
    recent turns are missing silently and a non-empty result may be
    hours old. `--deep` full-parses instead: prompts, tool-call detail
    (path / command), tool-call content bodies (Write/Edit text,
    TodoWrite items — Phase 1), and tool_result output bodies (Bash
    stdout, Read results, etc. — Phase 2), each match with a
    surrounding-context snippet; use it on the running session. Match
    types are labelled in the report: `PROMPT`, `TOOL`, `TOOL-CONTENT`,
    `TOOL-RESULT`.

  - `--tail N`: shows the last N prompts, mutating tool calls, and agent
    responses, interleaved, regardless of compaction. This is the default for
    "what is X doing, and what did they conclude?" queries; a response after a
    tool call is no longer hidden.

  - `--responses N`: shows the last N agent text responses on their own
    (conclusions, findings, decisions), uncapped per response, for when you want
    only the spoken conclusions without the surrounding tool calls.

  - `--thinking N`: shows the last N private-reasoning entries. Kimi logs
    carry full text; a Claude session carries summaries only if it requested
    them at start (`showThinkingSummaries` setting, or the hidden
    `--thinking-display summarized` flag, which also covers subagents), and
    the report names present-but-empty (omitted) blocks rather than printing
    a bare zero.

  - `--previous-session`: prints every prompt and response of the previous
    session in full, the read `method-boot.md` step 10 runs after the index
    (Item #1451). The unit is Andrew's: one boundary to the next, where a
    boundary is a `/clear`, a compaction, or a restart into a fresh log file,
    so a session **file** commonly holds several **sessions**. Two behaviours
    are load-bearing and were both found by running it against real logs rather
    than fixtures. It resolves against the **live** session list, boot stubs
    included, because the current session must be identifiable before the one
    behind it can be; and `skip_live` steps over the newest session only on a
    self-read, since nothing of a peer's is live and their newest session is the
    answer. Harness-authored `user` records (the local-command caveat and
    stdout, slash-command plumbing) are excluded as not being prompts;
    `task-notification` is kept, being real input the agent acted on.

  - `--list-sessions`: enumerates recent session files with full paths,
    start/end times, and durations. A bare run lists the whole project
    family; an explicit `--agent X` scopes the list to X's own worktree
    (#341).

  - `--current-session`: prints only the full path of the most recent session
    and exits — useful for passing directly to `--session` without fishing
    through the list output.

  - `--live`: makes `--current-session` / `--tail` / `--responses` resolve to
    the newest session regardless of substance (a fresh boot stub included),
    rather than skipping stubs to the last work session. Without it, those
    modes skip a just-booted stub and print a one-line stderr notice naming
    the work session shown, so a post-reboot read does not look stale (#341).

  - `--agent <identity>` selects the agent identity or session format; identity names (`kimi`, `zimi`, `claude`, `vera`, `tele`, `sauron`, `copilot`) are resolved to their format via the capability matrix's `actual-agent` field (default: `claude`).
  - Report headers show the full session path (not just the filename) so the
    path can be copied directly for follow-up commands.

  **Substrate-backed, agent-agnostic (#1086 B1).** ``recover_extract`` routes
  every format through the session-log substrate
  (``session_store.entries_for_session`` / ``compactions``) instead of its own
  per-format parsers: one uniform walk builds the record stream for Claude, Kimi
  and Copilot (Copilot via the rich ``chatSessions`` driver, not the thin
  transcript), with no per-format parsing left in the consumer. The legacy
  per-format streamers were retired (#1101): the store is the sole reader. A
  genuine store read error propagates loudly rather than falling back or
  silently mis-reading. A Kimi compaction logs a
  ``CompactionBegin``/``CompactionEnd`` pair, so recover counts one boundary
  per compaction (End) -- matching the retired parser -- rather than
  double-counting. The active path is reported on stderr.

- `~/.local/bin/session_parse.py` — lower-level library used by
  `recover_extract.py` and directly by method files when fine-grained access
  is needed. Handles format detection, prompt extraction, and session/identity
  resolution for Claude Code, Kimi, and Copilot; compaction-marker detection
  and tool-call pairing now live in the substrate store and drivers.

### Session file locations

- Claude Code: `~/.claude/projects/<slug>/<uuid>.jsonl`. The slug is the
  working directory path with non-alphanumeric characters replaced by dashes
  (e.g. `C:\Users\Andrew\Spem` → `C--Users-Andrew-Spem`).

- Kimi Code: sessions live under each roster-recorded `kimi_code_home`
  at `sessions/wd_*/session_*/agents/main/wire.jsonl`, with native
  `session_key` values.

- Legacy Kimi CLI: `~/.kimi/sessions/<hash>/<uuid>/wire.jsonl`. The
  roster's `legacy_kimi_session_key` keeps old sessions attributable
  after a cutover. ZIMI's 28 September 2026 Code cutover retains his
  old CLI hash `4369bb451425ac27ac313b883bd72523` as history. For
  agents sharing one cwd, identify by roster identity and launch kind.

- Codex: `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`, one rollout per thread;
  resuming a thread appends to the same file. Resolution walks the date tree by
  rollout mtime rather than trusting the index. The rollout is the canonical
  conversation source. `~/.codex/logs_2.sqlite` is a global diagnostic sidecar:
  the Codex Driver joins only rows with the rollout's native thread id and known
  producer targets, within a bounded timestamp interval. It supplies the
  automatic-compaction reason and phase, the 244,800-token trigger observed on
  a 258,400-token effective window, and the internal usage compared with that
  trigger. Explicit command compaction is identified separately by the native
  `codex_core::session::handlers` `op: Compact` submission on the same thread;
  the top-level rollout `compacted` record alone is trigger-agnostic. Missing
  or expired SQLite telemetry degrades to rollout-only data;
  it never replaces or contributes conversation entries. The target/thread
  filters are load-bearing because the database records tool calls and SQL text
  about itself (extended 2026-08-17).

- Copilot: `%APPDATA%\Code\User\workspaceStorage\<workspace-hash>\` holds four
  Copilot directories, not one:

  - `chatSessions\<uuid>.jsonl`: the **rich** session log (snapshot-replay, a
    kind-0 full snapshot then kind-1/2 incremental patches; one request per
    prompt with its response parts and tool invocations). **The substrate's
    Copilot driver reads this one.** The shared `session_parse` identity
    resolvers also return this rich log for Copilot (#1104), so store-backed
    helpers (handback) read the same source the substrate does.

  - `GitHub.copilot-chat\transcripts\<uuid>.jsonl`: the **thin** flat
    event-stream log (`session_parse` / `recover_extract` historically read
    this; it omits tool-result bodies).

  - `GitHub.copilot-chat\chat-session-resources\<sessionId>\<callId>__vscode-<ts>\content.txt`:
    tool-output sidecars (the result bodies the thin transcript drops; the
    rich driver joins them back in).

  - `chatEditingSessions\<id>\`: edit-apply checkpoint state, **not** a
    conversation log (see § Copilot session format).

  For the `spem-copilot` worktree the hash is `82d121a7285a832a3e25fa22306ef28b`
  (the pre-restructure multi-root `Spem.code-workspace` was
  `df4023500fa3f75a28701365415513ec`, where older Copilot sessions still live).
  Compaction does not create a new file; the same logs continue after the
  compaction pause. Old sessions accessed via VS Code history are read-only;
  the history feature is display-only, not a new session.

### Mutating tool sets

`recover_extract.py` tracks only tools that mutate state:

- Claude: `Bash`, `Edit`, `Write`, `Agent`
- Kimi: `Shell`, `WriteFile`, `StrReplaceFile`, `Agent`
- Copilot: `run_in_terminal`, `replace_string_in_file`, `create_file`, `insert_edit_into_file`

Codex rollout tool calls are parsed by the Codex driver, but
`recover_extract.py` does not yet classify nested Codex tool operations
as mutating. For a Codex recovery, inspect the relevant rollout
tool-call stream directly through the substrate until the extractor
has a tested Codex mutation classifier. A `--tail` output with no
tool calls does not establish that none occurred.

Handover write detection is restricted to file-write tools with `HANDOVER` in
the path, to avoid false positives from shell commands that reference handover
files. The full set: `Edit`, `Write`, `WriteFile`, `StrReplaceFile`,
`replace_string_in_file`, `create_file`, `insert_edit_into_file`.

### Copilot session format

Copilot keeps two logs (see § Session file locations): the **rich** `chatSessions` snapshot-replay (the substrate's source) and the **thin** transcript described here. The thin transcript uses a flat event stream, every line `{type, data, id, parentId, timestamp}`.
Seven event types: `session.start`, `user.message`, `assistant.turn_start`,
`assistant.turn_end`, `assistant.message`, `tool.execution_start`,
`tool.execution_complete`.

**Compaction detection:** the reliable marker lives in the **rich**
`chatSessions` log, not the thin transcript: a request whose response-result
metadata carries `command == "compact"` (alongside
`agentId: "github.copilot.editsAgent"`) is a compaction (ground-truth
confirmed, 12/248 sessions). The thin-transcript `turnId`-reset heuristic
(`assistant.turn_start` with `turnId: 0`) is **not reliable** and must not be
used: `turnId` does not track compaction. It was observed both incrementing
monotonically through a session that did compact (missing it) and resetting
per prompt (firing spuriously). The logs freeze during compaction (no events
written) and resume in the same file.

`tool.execution_start.data` carries `{toolCallId, toolName, arguments}` where
`arguments` is already a parsed JSON object (not a string). `tool.execution_complete.data`
carries only `{toolCallId, success}`; the result body lives in the
`chat-session-resources` sidecar (see § Session file locations).

**`chatEditingSessions\` is not a session log.** Each `<id>\` holds a
`state.json` (`version`, `initialFileContents`, a `timeline` of `checkpoints`
keyed by `requestId`/epoch with `fileBaselines` and `operations`, and a
`recentSnapshot`) plus a `contents\` directory of file-version snapshot
blobs: the accept/reject/undo checkpoint state for AI-applied file edits. It
references `requestId`s into `chatSessions` but holds no prompt/response/tool
content, so it is **not** a candidate substrate adapter (the substrate models
conversational entries).

### Why a subagent for search

A naive keyword search loads raw JSONL into the main context window. A 55 MB
session file can produce tens of KB of output per query. The subagent wrapper
in `method-recover-search.md` isolates this cost: the subagent runs
`recover_extract.py --search` iteratively, reasons about keyword selection, and
returns only a structured summary. The main window sees no intermediate output.

---

## Usage monitoring

The usage widget reports subscription quota — distinct from `context.py`
(§ Session continuity), which reports conversation-token room before compaction. It is also distinct from the build-resource **Monitor** (`packages/monitor/`, `doc/MONITOR.md`), which tracks Netlify and GitHub build-minute quota and drives the publish throttle (#646); that monitor is repo code, not this widget.
Both are glance-introspection tools; this one answers "how much quota is left",
not "how much room before compaction". Two artifacts plus tests:

- `~/.local/bin/usage_limits.py` — the fetcher. Reads Claude, Kimi and Codex usage through their CLI credentials and renders each rolling window the provider offers. Ordinary 5-hour and weekly windows, and Kimi's separately cached monthly figure, appear where available. A window the plan does not offer is distinct from an unreadable reading. `--json` feeds the extension; `--text` is for debugging. Tests: `~/.local/bin/test_usage_limits.py`.

- `~/.local/share/spem-usage-widget/` — a thin VS Code extension
  (`spem-usage-widget`, activation `onStartupFinished`) that polls
  `usage_limits.py --json` every `spemUsage.refreshSeconds` (default 120, floor
  30) and paints one status-bar item per segment. Settings:
  `spemUsage.pythonCommand`, `spemUsage.scriptPath`, `spemUsage.refreshSeconds`.

Design decisions:

- **All presentation lives in Python.** Status-bar text, colours, needle glyphs,
  severity, and tooltip are computed in `usage_limits.py`; the extension renders
  the segments it is handed. A look change is a Python edit, with no extension
  reinstall.

- **Token handling is read-only; the widget rides on CLI refresh.** Tokens are
  re-read every poll. The widget never writes the shared credential files; it
  relies on the Claude and Kimi CLIs refreshing them in place as they run, and
  renders a 401 as a stale (muted) window rather than an error. Known, accepted
  limitation (2026-06-04): an idle-but-running Kimi does not refresh its
  15-minute token, so Kimi reads muted until its next request. Chosen
  deliberately over having the widget self-refresh, which risked rotating the
  refresh token out from under the CLI.

---

## Work tracking: the list, the work-stack, and plan-session

Work is tracked and resumed through three small artifacts and one method, built
2026-05-31. The dashboard is built and in daily use; its remaining work is
tracked in `tests-local/plan-dashboard.md`.
They are the data half of the context doctrine in the Design Principles above.

- **The list** — a curated view over the one shared Workbench store: items
  labelled `listed` are the promoted current work; everything else is backstage.
  "List it" promotes; relegate removes. Because there is one store, there is no
  copy to drift (the failure the redesign set out to kill). Spem work is BAU on
  the board; the list is mostly the meta side.

- **The work-stack** — a per-agent LIFO of suspended task-frames in
  `temp/work-stack.json`: the "where am I" breadcrumb and pop-reminder,
  persisted across compaction. It generalises `pause-work` from one branch level
  to any task at any depth. See `tests-local/method-stack.md`.

- **plan-session** — the fit-function made runnable: given the user's stated
  intentions, curate and fit-sort the list, surface urgent items, and call the
  context budget (finish by fit, not by rank). See
  `tests-local/method-plan-session.md`.

The **dashboard** (a glance-view of queue depths) is built and in daily
use, though not yet finished (remaining work in
`tests-local/plan-dashboard.md`). The **handover** still carries the richer
end-of-session context, but should no longer replicate the work list or the
resumption point — those now live in the Workbench and the work-stack file.
Integration into `method-boot.md`, `method-handover.md`, `method-resume.md`,
and `method-bye.md` is done; any remaining refinement lives in those method
files.

## Coordinator tooling

The instruments a `coordinate` session runs on. Most are shared with other
roles and documented in the sections cross-referenced below; this section is the
coordinator's index to them, plus the few that are coordinator-specific. See
`~/.local/bin/method-coordinate.md` for the shared coordinator rules and
`tests-local/method-workbench.md` for SAURON's Spem allocation routine.

- **SAURON, the coordinator agent** — SAURON runs from its own worktree
  (`spem-sauron`) and claims the workspace lock as itself, queuing against a
  live RUFUS rather than evicting it. (The former COORD lock-identity hack is
  retired, #430.) See § Locking Mechanism and § Ecosystems.

- **Dispatch channel** — the **jobs table** (`jobs_store.py`, § Jobs table
  (View B)) is the dispatch channel. The former `temp/dispatches.md` markdown
  ledger, kept as a dual-write backup during cutover, was retired once the
  cutover settled (#1164); the jobs DB (snapshotted by Attenuate's `register_offsite_backup.py fleet-state` to a verified Proton archive at the 07:00 briefing) is the sole
  dispatch record. The send-side drill is `AGENTS-LOCAL.md` § Dispatching a job.

- **Peer read instruments** — `recover_extract.py` (tail a peer's session),
  `handback.py` (a peer's full last hand-back, uncapped, substrate-backed and
  per-turn) and `context.py` (a
  peer's context headroom). See § Session continuity.

- **Context telemetry** — `agent_context_poll.py` ("Matt") snapshots every
  agent's context headroom for the coordinator. See § Session continuity.

- **bughunt_check.py** — an on-demand digest of Kimi/Zimi bug-hunt outputs
  the coordinator has not yet triaged, with a last-checked state file so
  several completed hunts can be processed in one pass without waiting.
  See its docstring and `tests-local/scripts.md` for usage.

- **Coordinator dashboard (`~/.local/bin/dashboard_data.py`,
  `scripts/dashboard_dom_check.py`)** — the `spem-agent-dashboard` webview's
  fleet view and render check. Since the Spem product hold (27 September 2026),
  the aggregator assembles agents and live short-lived runs, coordination
  (lock, jobs, usage), a stale Matt alert, and the pending layer3 queue.
  It reads sources without changing the jobs database or contacting
  GitHub; an unavailable source has an error or unknown reading while other
  fields remain available. The board, pull-request and Workbench panels were
  removed. The DOM check renders the webview media in headless Chromium and
  measures painted geometry and hover zones.

- **Context web page (`~/.local/bin/context_web_widget.py`, port 8471)** —
  the Dashboard's agents strip as a plain web page (QUINOA's jobs 49, 54 and
  70), so Andrew reads the fleet from a phone or any browser. It re-runs the
  same aggregator blob per render (`dashboard_data.py --json`) and reshapes
  it (the Dashboard's order, family colours, busy cog, job badges, a
  live-job column), updating in place on a 15-second cycle with a
  `<noscript>` meta-refresh fallback. Served on 127.0.0.1, 192.168.1.206
  and the tailnet (`https://della.taileb64e7.ts.net` through `tailscale
  serve`); it binds named addresses only and refuses a wildcard bind.

## Jobs table (View B)

The coordinator's dispatch/handback queue as a SQLite store: `jobs_store.py`
(`~/.local/bin/`), View B of the #1086 substrate and #444's queue given a store.
It is the durable successor to the `temp/dispatches.md` ledger (§ Coordinator
tooling) and, post-cutover, the **live dispatch channel**: A records a job (which rings the
executor's **wake doorbell**; § Background components -> Wake channel), the
executor pulls it, and both ends drive the lifecycle. Three pieces: the store
(here), the executor drill (`AGENTS-LOCAL.md` § Working a dispatched job), and
the send-side drill (`AGENTS-LOCAL.md` § Dispatching a job). The former
`temp/dispatches.md` dual-write was retired once cutover settled (#1164); the
jobs DB is the sole dispatch record.

### Storage split: a transient queue with a durable stats tail

The jobs themselves are a **transient dispatch medium**, not a permanent record:
ids recycle (`job reset`, below) so they stay small and clear of live ticket /
item numbers, and a processed job is wiped at the next reset. What persists is the
`job_stats` table -- one durable calibration row per processed dispatched job (§ Shape). A coordination `update` is born `returned` with `skip_stats`, so processing it adds no cost row. Both tables live in `~/.local/share/agents/jobs.db`. Attenuate's `register_offsite_backup.py fleet-state` snapshots that DB with SQLite's backup API and verifies the Proton archive at the 07:00 briefing; it is outside `sync_tools`' reviewed agents-file allowlist. The snapshot covers in-flight jobs (whose prompt and hand-back live only here) and the durable `job_stats`. This is the deliberate inverse of the
session
sidecars (`~/.cache/spem-session-store/`, disposable, never backed up because
they re-parse from the vendor logs; § Session continuity). One rule sets the
home: rebuildable -> cache; irreplaceable -> the backed-up agents dir.

### Concurrency: lock-free (D5)

The jobs table takes **no workspace lock**. The workspace lock guards file edits,
which have no transactional substrate; a SQLite DB has one natively (§ Locking
Mechanism). The model is **per-row ownership**:

- the **coordinator creates** a job FOR an agent (one row, `to_agent`);
- that **agent updates only its own row** (status, hand-back);
- the **coordinator reads** (lists statuses).

Different rows never contend. A genuine same-row clash is settled by an **atomic
guarded write**: `UPDATE jobs SET status=? ... WHERE id=? AND status IN (...)` (the target's allowed prior states). SQLite
serialises writers, so exactly one wins (one row changed) and the loser matches
zero rows and learns it lost -- no lock, no lost update. The DB runs **WAL +
`busy_timeout`** so concurrent owner-writes queue rather than error.

### Lifecycle (A and B own the transitions)

Normal path `fresh -> running -> returned -> processed`, with abnormal terminals
`cancelled` / `rejected` / `failed`. Two owners: the dispatcher **A** writes
`fresh` (on create), `cancelled` (from `fresh`, or `running` via `--force` for orphaned-job recovery) and `processed` (the close,
from `returned`); the executor **B** writes `running` (from `fresh`), `returned`
(from `running`), `rejected` (from `fresh`) and `failed` (could-not-run, from
`fresh` or `running`). Each target status's allowed prior state(s) are the single
source of the guard (`_ALLOWED_PRIOR` in `jobs_store.py`), so a move wins only
from a legitimate prior and a terminal row is immutable. `returned` is B's
hand-off; `processed` is A's close -- a job awaiting `processed` is at rest, not
stalled. `reject` and `cancel` carry a **reason** (stored in `response`);
`running` also captures B's session position (`b_session` / `b_lineno`); reaching
`processed` writes the durable `job_stats` row (§ Shape). The states are canonical
in #1086 (comment 4804881847 + addendum); the executor drill is `AGENTS-LOCAL.md`
§ Working a dispatched job.

### Shape

- `jobs` -- the **immutable head** (`from_agent`, `to_agent`, `label`, `title`,
  `prompt` verbatim, origin `(session, lineno)`, `created`) plus the mutable,
  atomic-guarded `status` and the owner-filled `started` / `returned_at` /
  `processed_at` / `response` / `ctx_before` / `ctx_after` / `b_session` /
  `b_lineno` (B's execution session and its line at pick-up). Creation also carries `expected` and an optional `item` link; B may attach an `artefact` path on return. The internal `skip_stats` flag marks coordination updates. `id` is the monotonic sequence, recycled by `job reset` (below).

- `job_stats` -- the **durable analytics**, one row per processed **dispatched** job, written
  at `processed` and **never wiped by the reset**; processing a coordination `update` adds none: `from`/`to_agent`, `label`,
  `title`, the four lifecycle timestamps, `ctx_before` / `ctx_after`, and B's
  `session` / `lineno`. Its own autoincrement `stat_id` is independent of the
  recycling job `id`. Derived on read: cost = `ctx_after - ctx_before`, duration,
  and process delay = `processed_at - returned_at`. This is the calibration data
  for a future "will this job fit agent X's runway?" judgement (expected vs
  actual cost). (The old `job_events` append-log is retired: jobs are a transient
  medium, not an audit record.)

The `op.py job` CLI is the surface: A runs `record` / `update` (an after-the-fact
report, born `returned`) / `handbacks` (its `returned` jobs) / `processed` /
`cancel --reason` / `refresh` (a soft /compact for a worker) / `stop` (cancel a
worker's in-flight turn via ACP `session/cancel`, #1237) / `reset`; B runs
`check` (its oldest `fresh`) or `claim` (check + running atomically) / `running` /
`returned --response` / `reject --reason` / `fail`; plus `show` / `list`.
(`jobs_store.py` is the library underneath: `create` / `create_update` /
`update_status` / `handback` / `reject` / `cancel` / `claim` / `reset_jobs` /
`request_refresh` / `take_refresh` / `request_cancel` / `take_cancel` /
`live_job_for_item` / `stats` / `get` /
`list` / `check`.) `ctx_before` / `ctx_after` are live -- B's context as
the **UI-visible percentage** (e.g. 71.5, from `context.py`'s `percent`), captured
at `running` and `returned`, not tokens; alongside them `running` records B's
session position so a costly job can be traced to the point in B's trace that
explains it.

**`job reset` (the recycle).** Job ids climb; `op.py job reset` wipes the `jobs`
table and restarts ids at 1 (keeping them small and clear of live ticket / item
numbers). It **refuses while any job is in flight** (`fresh` / `running` /
`returned`) and leaves `job_stats` untouched, so the recycle loses nothing
analytic. Run it at a quiet point; there is no deadline. The coordinator-facing
note is `AGENTS-LOCAL.md` § Dispatching a job.

## Search index (View C)

The cross-session full-text index (#1086 View C): an SQLite **FTS5** index over
the substrate store's **prompt, response and tool_result** entries, so a rebooted
agent can find anything the team ever did across every session. `search_index.py`
(`~/.local/bin/`) consumes the store read-only (`entries_for_session`) at ingest
and never parses a log itself -- agent-agnostic, one ingest path for Claude,
Kimi, Copilot and Codex. It is View C of the #1086 substrate (the store is the model; handback,
recover_extract, the jobs table and this index are the views).

- **A record with a verified second-drive snapshot.** The live DB is
  `~/.cache/spem-session-index/session-index.db`. Measured 2026-09-20: 517 of its 1,649 indexed sessions had no surviving source log, leaving 162,910 entries held only here. A re-ingest cannot restore those passages, and `IndexHoldsOnlyCopy` refuses a rebuild that would erase them. `register_offsite_backup.py index` snapshots the DB to `E:/spem-index-backup/daily/` through SQLite's backup API, checks integrity, entry counts and retained passages, and keeps fourteen dated copies. This second physical drive protects against C: loss and accidental deletion. It is on the same machine, so it is not an off-site copy. A read never converts an index of another version.

- **#NNN is first-class.** The FTS tokenizer adds `#` to the token set
  (`tokenchars '#'`), so `#1234` is its own token and `wainwright1000` stays
  whole; the query layer expands an id term to `("#1234" OR 1234)`, so a search
  matches the reference with or without the `#`, but never a digit run inside a
  word (the Telegram index's id rule, realised in FTS5).

- **Incremental at session granularity.** A per-session cursor (size + mtime)
  skips unchanged sessions, so a re-ingest is a near-no-op; a changed session is
  deleted and re-inserted whole (correct for append-only Claude/Kimi and Copilot
  snapshot-replay alike, mirroring the store's full-reparse-on-growth). Two
  tables -- `entry_meta` (retrievable columns, indexed by session) and a
  **contentless** `entry_fts` keyed by the same rowid -- keep delete-by-session
  fast. Contentless since job 93: FTS5 keeps the inverted index and not the
  text, which took the file from 2.48 GiB to 0.89 GiB. `entry_meta.text`
  retains only what re-reading cannot produce (every prompt, and every entry
  whose log has gone); everything else is read back from the log at display
  time, one parse per session, bounded by the query's limit.

- **API and cost.** `ingest_sessions` / `ingest_all` / `search`; the CLI is
  `search_index.py ingest|query|refresh|boot-refresh|stats`. The one-time initial
  ingest measured ~30s for 445 sessions / 67k entries / ~80MB; incremental
  re-ingest ~0.3s. **A broad query now costs 0.5-2.5s, not ~60ms**, because the
  text is read back from the logs: measured 2026-09-20 over the same four
  queries before and after job 93, `--limit 50` went from 56-73ms to
  548-2,548ms, the cost being one session parse per distinct session in the
  result set (38 parses, 53,542 entries, to serve 50 rows). A caller that wants
  only the `(session, lineno)` shortlist passes `with_text=False` and pays
  nothing, as `archaeo_extract.py` does.

- **Refresh: at boot, serialised (built; #1086 B2 boot-only).** The
  `method-boot` step runs `search_index.py boot-refresh` -- a fail-open
  incremental `refresh()` -- so the index is current at session start; `search` /
  `query` is a pure read. Boot-only is the chosen design (Andrew's call,
  reversing the earlier on-search choice): the index serves what happened
  *before* a boot, an agent's own post-boot work is already in its context, and
  the index is shared, so every agent's boot keeps it current across the team
  without a mid-session path -- the on-search refresh added almost nothing and
  was removed for one clean path. Concurrent boots are serialised by a
  per-session `BEGIN IMMEDIATE` + an in-transaction cursor re-check, wrapped in
  `_retry_locked` for the same-process WAL/lock contention SQLite's
  `busy_timeout` deliberately does not cover. The every-boot cost once flagged
  does not apply: the index already exists, so a boot does the sub-second
  incremental, not the ~30s build (`boot-refresh` skips a never-built index; a
  one-off `search_index.py ingest` builds it).

## Wiki

The wiki is a separate git repository at `wiki/`, cloned from `wainwright1000/spem-player.wiki`. It is not a subdirectory of the main repo; it is a sibling directory that happens to live inside the project tree.

### Contents

- `Architecture.md` and `Architecture-*.md` — cross-cutting architectural knowledge.
- `refactor-*.md` — per-file or per-group refactor reports from bug hunts.
- Method files synced from `tests-local/` and `~/.local/bin/` via `scripts/update_wiki.py`.

**Canonical sources:** `tests-local/architecture-*.md` files are canonical for architecture pages. `update_wiki.py` overwrites wiki copies from these sources. Edits made directly in `wiki/` are silently lost on the next sync.

**Refactor reports** are written directly to `wiki/` during bug hunt tidy steps. They are not synced from `tests-local/`.

**Sync script:** `scripts/update_wiki.py` discovers method files automatically, copies changed files, runs lint, commits, and pushes. Use `--dry-run` to preview.

---

## Architecture Documentation

`tests-local/ARCH.md` is the canonical source. `tests-local/architecture-*.md` files scope analysis for bug hunts and specifications. `wiki/Architecture-*.md` mirrors the canonical sources via `update_wiki.py`; do not edit wiki copies by hand. The "ARCH is in the dialogue, not above it" stance means updates are prepared while context is warm and applied after merge.

### Archidoc freshness contract

Each `tests-local/architecture-*.md` page carries a freshness-contract block at the top: **Area(s)**, **Related files** (globs), and **Verified against** `origin/main@<sha>`. `scripts/archidoc_freshness.py` parses, validates, indexes, and drift-checks the contracts; it reports any later commit on a cited path since the verified SHA. The verified SHA is a decided value set only at genuine reconciliation, not copied from unrelated edits. Drift is consumed by `method-consequences` at report time, `method-restructure-architecture` as a gate, and `method-project-startup` in the read-only sweep. It replaces the wiki-diff-only gate that missed #474.

---

## Spem-tools Repository

`~/Spem/spem-tools` is a private backup repository for local tooling, configuration, and scripts that live outside the Spem repo. Default branch is **`core`** (not `main`).

### What is backed up

- From `~/Spem/`: everything listed in `.git/info/exclude` — `scripts/`, `tests-local/`, `AGENTS-LOCAL.md`, `pyproject.toml`, `.kimi/`
- From the Windows user profile: the external paths are hardcoded in `sync_tools.py` and named in its module docstring. Read them there. A copy here drifts: this one had already fallen two paths behind (2026-08-02).

**Sync script:** `~/Spem/spem-tools/sync_tools.py`

- Copies sources into `~/Spem/spem-tools`
- Detects conflicts via SHA-256 checksums in `.sync-state.json`
- `--dry-run` to preview; `--auto-commit` to commit if changes detected; `--agent <AGENT>` to record who ran it
- Conflicts require `--force` to resolve (e.g. handover files that were committed directly to spem-tools)

---

## Locking Mechanism

The workspace lock prevents concurrent agents from corrupting shared state.

The lock protects **shared** state: origin refs (force-pushes), the
board, shared backups (`spem-tools`). **Local work in your isolated
worktree** — checkout, rebase, squash, commit, local files — needs **no
lock**. The line is **shared vs isolated**, not git vs not-git. Claim at
the moment you mutate shared state and release immediately after. Never
hold the lock across local work.

**Script:** `~/.local/bin/lock.py`

- `lock.py claim <AGENT> <branch> --method <m> --step "<n Title>"` — unified
  claim entry point. Three outcomes: lock free → claim, exit 0; held by
  another agent → enrol in the queue and poll; held by the same agent
  (any method/step) → emit a WARNING to stderr naming both prior and
  proposed claim, release the prior, exit 5. The caller retries to
  proceed (normal at a method-method boundary) or investigates if the
  prior step is unexpected. On a successful claim, reports two deltas:
  the global delta since the last release across all agents, and the
  personal delta since this agent's own last release. The default
  `--timeout` is 290s, kept short by design (Bob: a claim that cannot complete
  in ~5 min is a stalled holder) and sitting well under the tightest agent
  shell cap (Claude's 600s; Kimi/Zimi run 24h since the 1.47 migration).

- `lock.py update <AGENT> --step "<n Title>" [--method <m>] [--from-step "<n-1 Title>"]`
  — updates the held lock's `step` (and optionally `method`). Only the
  holder may rewrite the lock record; a non-holder call with `--method` is
  the lockless T18 checkpoint (step-log only — see **Lockless checkpoints**
  below), and without `--method` it exits 1. With `--from-step`, also asserts that the lock's
  current step has the same step-number-token (the leading `<n>`) as the
  supplied string before transitioning; mismatch is fatal (see
  § Step-transition assertions below). The
  argument is optional for backwards compatibility; methods adopt the
  gate one at a time. The update is always an **in-place rewrite** of
  the step/method fields; it does **not** yield. A queued peer waits for
  the holder's natural release, not for an `update --step`. Methods call
  this at the start of each step inside long lock windows so the
  live-step display reflects the holder's position and the step gate
  records the transition. To hand the workspace over mid-method the
  holder runs `pause-work` (commit work-in-progress, repoint to detached
  `origin/main`, release), which is the explicit, safe yield.

- `lock.py release` — idempotent release. Records the git state (branch,
  HEAD, position vs `origin/main`) into both `last_release` (most recent
  across all agents) and `releases_by_agent[<AGENT>]` (per-agent
  resume-point reference). The queue is not touched — queued peers
  detect the free lock on their next poll.

- `lock.py status` — reports FREE or HELD with agent, method, step, and
  branch, plus the queue (each waiter's agent, method, and step).

### Python helper API

For Python scripts (`update_wiki.py`, `sync_tools.py`, future siblings)
that may be invoked from inside a method already holding the workspace
lock, the unified-claim contract applies the same way it does for the
CLI: the new claim auto-releases the caller's prior same-agent lock and
proceeds under a fresh claim. The caller method must reclaim afterward
if it needs the workspace again.

- `lock.auto_release_if_same_agent(agent, path, new_method=None, new_step=None)`
  — returns `True` if a same-agent prior claim was found and released
  (the caller should then call `claim()` for the fresh claim); `False`
  if no action was taken. Emits the WARNING to stderr in the release
  case. Used by both the CLI `claim` handler and Python callers that
  want a clean "auto-release then claim" pattern.

The CLI behaviour and the Python behaviour are deliberately
symmetric — there is one model, not two.

### Exit codes

`lock.py` distinguishes five outcomes via exit code:

- **0** — claim succeeded (or queued-and-granted, or `update` succeeded).
- **1** — not the holder, or timeout.
- **3** — step assertion failed (`--from-step` mismatch or
  `--to-step` sequence not adjacent).

- **4** — step drift: a step token used with `--to-step` is not in the
  method's `## Steps` list.

- **5** — same-agent auto-release on `claim`: the prior lock has been
  released; retry the claim to proceed (or investigate if the prior
  state was unexpected).

### Queue-pressure surfacing

`scripts/queue_check.py` is a small companion module agent-facing
helpers call at startup. It reads the lock state and queue, and prints
a one-line stderr nudge when a peer is queued behind the current
holder. Silent otherwise. Informational only — never blocks, never
refuses. Retrofit points:

- `scripts/update_wiki.py` and `~/Spem/spem-tools/sync_tools.py` — both
  take `--agent`, so the nudge uses "you are on step '<X>'" framing.

- `scripts/workbench.py` and `~/.local/bin/gh_project_helper.py` —
  neither takes `--agent`, so the nudge names the lock holder
  explicitly instead.

The pattern is deterministic by design: agents do not have to
remember to check queue pressure; the helpers they already use for
common operations check on their behalf. Adding `queue_check.warn()`
at the top of a new helper is the right reflex.

### Lock-discipline telemetry

Every `claim` writes a `grant` event and every `release` writes a `release`
event to the per-agent event store (`~/.local/share/agents/lock-events/`).
The release event records the hold duration and the **imposed-wait** placed on
peers still queued when the lock was released. `lock.py release` surfaces a
one-line summary (for example, `lock held 2m40s; KIMI queued 1m05s of it`);
when a peer waited, the line also nudges the holder toward `op.py apply-shared`,
which keeps shared-file edits under a sub-second lock hold.

### Step-transition assertions

`update --step "<n>" --from-step "<n-1>"` asserts that the lock's
currently-recorded step shares the step-number-token of `<n-1>` before
transitioning (the number, not the label: a step may pulse mid-step
detail such as a filename into its label without breaking the next
step's gate). The check
is the step-level analogue of `claim`'s same-agent auto-release: both
catch a missed entry point in the workflow at the earliest moment;
both name the expected and actual state in the error. `claim` recovers
by releasing the prior and exiting 5 for the caller to retry; the
step-transition check refuses without releasing because the holder
has not legitimately advanced.

**Method-scoped.** The "currently-recorded step" is read *per-method*: the
agent's last checkpoint for the method on this `update` call (from the per-agent
step-log, with a same-method backfill from the lock record when no log line
exists yet). At a method boundary — the lock's recorded method differs from the
`--method` on the call — there is no prior step in the new method's frame, so the
gate auto-reinits (treats it as a fresh entry) rather than refusing the new
method's from-step against the old method's step. Same-method adjacency is
unchanged. This is what stops a step left by a prior method (e.g. a `walkthrough`
straddling `boot`/`repodocs`) from tripping the next method's first gated update.
A stale step from a prior *session of the same method*, by contrast, is **not**
auto-cleared — it comes straight through the method-filtered read — so a resumed
run's first checkpoint must use the re-init form (`--step`, no `--from-step`),
which reseeds the baseline without an adjacency check (see `AGENTS-LOCAL.md`
§ Step checkpoints (T18)).

The mismatch behaviour:

- Exit code 3 (distinct from 0 success, 1 not-holder/no-lock, 4 step
  drift, 5 same-agent auto-release on claim).

- FATAL message to stderr with expected previous step, actual current
  step, and two recovery options (complete the missed step then retry,
  or reconcile via `lock.py status`).

- Lock state unchanged; queued peers continue to wait (correct: the
  holder has not legitimately advanced).

- Python callers: `update()` raises `StepTransitionRefused`; the CLI
  catches it.

**Trust model.** The check verifies the *lock state*, not the *work*.
An agent who recorded step n-1 (via a prior `update --step`) and then
calls `update --step "n+1" --from-step "n"` without having done step
n's work still passes the check. Trade-off accepted: agents do not
currently fake the bell — the friction of the assertion is enough to
interrupt the autopilot pattern that produces missed steps. If
artifact-level verification ever becomes necessary, an opt-in
`--verify <artifact>` extension on `update` is the next iteration.

**Backwards compatibility.** Omitting `--from-step` keeps the
pre-existing `update` behaviour with no transition check, so methods
adopt the gate one at a time. On the first update after `claim`,
`--from-step` matches the step label `claim` recorded (so the gate
is active from the first transition onwards).

The holder check fires first: a non-holder call returns False (exit 1
from the CLI) without ever reaching the from-step check, so an agent
calling `update` on a lock they do not hold gets the existing "not the
holder" error rather than a misleading transition-refused message.

**Lockless checkpoints (the T18 decouple).** The holder-gated form above is
the lock-holding path only. `update` also runs **without** the lock when
called with `--method <method>`: it appends to the caller's per-agent
step-log and runs the same from-step/to-step gates against that log, never
touching the lock record. This is the end-of-step checkpoint form the
lockless methods use (`work`, `publish`'s mainline, `metawork`, the Vera
gate, `boot`) and the form any method uses after its lock is released; only
a holder's `update` additionally rewrites the lock's live `step` field for
peers. The calling convention is `AGENTS-LOCAL.md` § Step checkpoints (T18).

**Step-drift refusal (T18 phase 2).** Once `--to-step` is on a call,
`lock.py` also checks both number-tokens (the lock's current step and
the proposed step) against `method_steps` — the ordered list parsed
from the method file's `## Steps` section at claim time. If
`method_steps` is populated and either token is absent from it, the
update refuses with exit code 4 and raises `StepDriftRefused` in the
Python API. The most common trigger is a sub-method update (e.g. the
Vera gate's `5a Red` / `5b Green` labels) issued while the lock is
still recorded under the parent method's name. The fix is one of:
pass `--method <sub-method-name>` on the same `update` call so
`lock.py` re-parses the sub-method's step list; re-claim under the
sub-method's name (the new `claim` will auto-release the current
claim with a WARNING and exit 5 — retry to take the fresh claim, which
re-parses as a side effect); or fix the method file's `## Steps`
headings if the token genuinely belongs to the current method but
parsing missed it. The narrower fail-open
condition (only when `method_steps` is empty — genuine bootstrap or
method file unavailable) is preserved as the no-protection-possible
case.

### Contention model

When `claim` finds the lock held, it enrols the caller in the `queue`
(`agent`, `method`, `step`, `since`) and polls every `--interval`
seconds. A claim is granted when (a) the holder field is empty AND (b)
the caller is at the head of the queue (FIFO). Duplicate enrolment is
idempotent: a same-agent re-claim leaves the existing queue entry in
its existing position. On timeout, the claim removes its own queue
entry rather than leaving a ghost.

The holder does not yield to queued peers mid-method; `update --step`
is an in-place label update, not a handover. A queued peer waits for the
holder's natural release (between methods the lock is always free, and
holds are short). To hand over before a method ends, the holder runs
`pause-work` (commit WIP, repoint to detached `origin/main`, release); the peer at the
head of the queue then claims on its next poll. Long phases (`pnpm run
ci`, the Vera toolkit run, a slow `git push`) therefore hold the lock
for their full duration, which is why holds are kept short and the
timeout sits at 290s.

### What a handover preserves, and what it does not

There is no auto-yield. A mid-method handover is `pause-work`, which
**commits** the holder's tracked work to its feature branch before
repointing to detached `origin/main` and releasing, so tracked source survives as a
commit, not a stash. Several things still differ between agents even with
separate worktrees, and a handover does not reconcile them:

- **Shared tooling is not carried on a feature branch.** `git` ignores the
  local tooling dirs (`tests-local/`, `scripts/`, `probes/`, `wiki/`) and
  `temp/`. The tooling dirs are a *single shared copy* symlinked (dir
  junctions) into every worktree, and the root files (`AGENTS-LOCAL.md` and
  `AGENTS.md`) are canonical-only at `~/Spem`, read by absolute
  path — so all agents see the same file either way: editing it is shared
  state and lock-guarded, not something a handover transfers. `temp/` is the
  opposite, a real per-worktree directory, so one agent's scratch never
  reaches another. The lock file is global
  (`~/.local/share/agents/spem-lock.json`), not in any tree. See
  § Multi-agent VS Code runtime.

- **Long-running processes** (`pnpm dev`, `--watch` flags,
  Playwright UI) keep running across a handover. The lock has no way to
  detect or terminate them.

- **Build artifacts and dependencies** (`dist/`, `node_modules/`,
  `coverage/`, `.vitest-cache/`) are not committed. After a handover the
  agent taking over may find these out of sync with the source.

Everything outside a feature-branch commit is the agent's shared blind
spot, which is why the operational practices in `AGENTS-LOCAL.md` work
as they do.

The discipline that makes a handover safe in practice (where to put
scratch, which commands to avoid, what state to rebuild on takeover)
lives in `AGENTS-LOCAL.md` under "Yield-safe working practices". Keep
that section authoritative; the paragraphs above name the mechanics the
rules depend on.

### Atomicity

All read-modify-write operations on `spem-lock.json` are serialised
through an OS-level exclusive lock on a sibling `<path>.filelock` file
(stdlib `msvcrt` on Windows, `fcntl` on Unix). The filelock is held only
around each individual transaction; polling between transactions does
not hold it. This makes concurrent `claim` attempts safe even under
sub-second polling overlap.

### spem-lock.json schema

- `agent_lock` — active lock record (`agent`, `branch`, `method`, `step`,
  `method_steps` — the parsed `## Steps` list cached for the T18 gate) while
  held; absent when free. It carries no timestamp or PID, so a holder that
  ends without `release()` leaves no staleness signal (Item #343). The
  holder's own next boot detects a self-held lock via `lock.py status`
  and releases it before proceeding; this is the recovery path for a
  lock carried across compaction or crash.

- `queue` — array of waiters, FIFO order (head at index 0). Each entry
  has `agent`, `method`, `step`, and `since` (ISO timestamp). Empty or
  absent when no peers are waiting.

- `last_release` — most recent release across all agents. Drives the
  invariant check at the next claim (nothing should have changed in the
  free window).

- `releases_by_agent[<AGENT>]` — this agent's own resume-point reference.
  Drives the personal-delta check at the agent's next claim ("did
  anyone disturb the workspace since I was last here?").

The lock claim doubles as the workspace state checkpoint (see Compaction
Control).

### Lock-hold discipline

- **Claim late, release early, hold briefly.** A method claims the lock
  immediately before a workspace mutation and releases immediately after.
  No method holds the lock across a yield, a user-input wait, or a
  handoff to another method.

- **Run claims in the foreground.** The blocking wait *is* the lock's
  safety: a background claim returns immediately, so the agent can march
  on without actually holding the lock (onto the detached rest point, or a peer's branch).
  A foreground claim holds the agent until the lock is genuinely granted.
  Keep `--timeout` at the 290s default; it is uniform across agents and
  sits well under the tightest shell cap (Claude's 600s; Kimi/Zimi run
  24h since the 1.47 migration). A claim that would need longer is a
  signal to investigate, not to widen the window.

- **Update the step as you progress.** Inside a long lock window, call
  `lock.py update` at the start of each step so the lock's `step` field
  reflects the live position. Peer agents can read it and judge wait
  time, which discourages bypass-the-lock thinking. Adopted by
  no remaining methods.
  (`method-work.md` was this pattern's first user but is now fully lockless
  with end-of-step checkpoints — see `AGENTS-LOCAL.md` § Step checkpoints (T18).)

- **Yield between interactive rounds.** Methods with user-driven loops
  (create-copilot per section, revise-user-skill per section) release the
  lock immediately before pausing for user input and reclaim before the next
  round. The reclaim costs a few seconds; the alternative would block peers for
  the full duration of the walkthrough.

### Rules enforced by convention (not code)

- Do not file a ticket for a file that has an active bug hunt
  (`status` non-empty in the list).

- Do not run `create-copilot` on two agents simultaneously.
- Do not run `revise-user-skill` on two agents simultaneously.

**Agent locks:** `~/.local/share/agents/spem-lock.json` records which agent holds
which resource lock. `sync_tools.py` claims the `agent_lock` before
running and releases it on exit.

---

## GitHub CLI Subsystem

The GitHub CLI subsystem is a layered stack of helpers that addresses four problems in sequence: Windows encoding corruption, safe free-text posting, Workbench item caching, and GraphQL rate-limit management. Scripts in `scripts/` never call `subprocess.run(["gh", ...])` directly; they go through one of these helpers.

### Components

**`scripts/_gh_runner.py`** — the lowest-level subprocess wrapper used by all scripts in `scripts/`. Provides three functions:

- `run(cmd, encoding, check, cwd)` — runs any command and returns stdout as a string. Defaults to `utf-8` encoding and raises `RuntimeError` on non-zero exit. It also strips a leading slash from a `gh api` endpoint before spawn, killing the MSYS path-conversion silent-no-op class at the one boundary every gh call crosses (Item #1091); an already-mangled drive-letter endpoint is refused loudly.
- `run_gh_project(args)` — wraps `gh project` with `utf-8-sig` encoding. This is defensive BOM-tolerant decoding: `utf-8-sig` strips a leading BOM if present and is otherwise a harmless superset of `utf-8`. A BOM was historically seen on `gh project` output via PowerShell *redirection* (`> file` / `Out-File` transcodes to UTF-16-LE with BOM), not from `gh` itself — `gh` does not prepend a BOM to stdout (verified 2026-06-07 via subprocess capture).
- `run_gh_api(args)` — wraps `gh api` with `utf-8` encoding.

The encoding split (`utf-8-sig` for `gh project`, `utf-8` for everything else) is the single source of truth for this project-wide rule. Scripts must not inline `subprocess.run` with `encoding="utf-8-sig"` themselves.

**`~/.local/bin/gh_project_helper.py`** — higher-level board item and field fetch, on PATH for interactive use. Provides `get_project_items()`, `get_project_fields()`, and `inspect_option_keys()`. Also has a CLI (`python gh_project_helper.py fields --project 3 --owner wainwright1000`). Uses `utf-8-sig` internally (the defensive superset above, not a response to any real `gh` BOM). Use this rather than raw `gh project` one-liners for schema-shape safety.

**`~/.local/bin/gh_safe_post.py`** — mandatory wrapper for all free-text posts to GitHub (issue comments, PR bodies). Never passes `--body` inline; always writes content to a temp file and posts with `--body-file`. Before posting, validates the file for common PowerShell escape corruption: UTF-16/UTF-32 transcodes (the Out-File default, detected by BOM or NUL bytes), backtick-n patterns, backslash escape leakage, and suspicious backtick counts at line starts. Aborts with a clear error naming the line or the encoding problem. A gh exit 0 with empty stdout prints a verify-before-retry advisory (the post may have landed; a blind retry double-posts).

Use this whenever the body text contains markdown, newlines, or user-generated content. Plain single-word arguments (titles, labels) can go inline.

**`scripts/perseus.py`** — the single normalised gateway for GitHub reads. GraphQL project scopes (`board_items()` — project 2/wainwmr; `workbench_items()` — project 3/wainwright1000) and REST scopes (`issues()`, `prs()`, `issue()`, plus `pr_files()`/`pr_file_paths()` for one PR's touched paths, head-SHA-keyed for exact freshness), all paginated internally so no `--limit` cap can truncate a census. Output is camelCase-normalised: titles under `content.title`; `status`/`type`/`area`/`difficulty`/`embargoDate` top-level; `assignees`/`labels` coerced to `list[str]`; `stateReason` preserved on issues (the closed-reason string; added 2026-07-09 for apply_board_status); PR `state` lowercase with `merged` derived from `mergedAt`. Per-scope atomic file cache in `tests-local/perseus-cache-*.json` (board 15 min, workbench 4 h, REST 10 min, branches 5 min) with free rate-limit checks before fetches. `board_items(with_state=True)` enriches each item with PR and branch state, additively and opt-in (off by default, so a plain board read stays one cached GraphQL fetch and needs no git remote): `linkedPRs` (`[{number, state, merged}]`, joined from the cached `prs` scope by the `NNN` in the PR head branch), `branches` (`{origin, fork}` presence, from one cached `git ls-remote` per remote), and `content.updatedAt`. The cost is fixed at one PR fetch plus two ls-remotes regardless of item count, never per-item, and fail-soft on a rate-limit or an unreadable remote (#9).

**Reading a ticket's board state.** Judge an In-Progress ticket from its `parked` label and its `linkedPRs` state, never from branch presence alone. Most In-Progress tickets are parked (branch on `fork`, tracked by a Workbench item), so no `origin` branch is normal, not anomalous. A lingering `origin` branch usually marks a cancelled PR — closed without merging, branch left behind — also not active work. Genuine work-in-progress has an open PR or an active branch you can name.

- `invalidate(scope)` — drops one scope's cache. `scopes_for_mutation(cmd)` maps a `gh project` mutation to the scope(s) it stales and `invalidate_for_mutation(cmd)` clears them; `_gh_runner.run` calls the latter after any successful `gh project` command, so a mutation self-clears its cache at the write boundary and no caller invalidates by hand (#436). A REST issue write (`gh issue close`) is outside the net and invalidates explicitly.
- CLI: `op.py --agent <A> perseus board-items|workbench-items|issues|prs|issue|pr-files`.
- `gh_project_helper.get_project_items()` delegates the known Spem scopes to it; its raw `item-list` path remains only for non-Spem projects.
- Replaced the per-script `gh pr list --limit` / `item-list` reads and the dedicated `workbench_cache.py` module (retired 2026-06-11).

**`~/.local/bin/gh_queue.py`** — persistent, rate-limited command queue for bulk operations. Queue stored at `~/.config/gh_queue.json`. Reads the remaining GraphQL points before each command and adjusts delay adaptively (1–5 s, or pauses until reset when below 100 points). Supports `add`, `add-batch`, `run`, `status`, `pause`, `resume`, `clear`, and `retry`. Use for large batches (e.g. closing 30 Workbench items) where executing them immediately would exhaust the hourly limit.

### API Limits

GitHub has two independent rate limits:

- **GraphQL** — 5,000 points/hour. All `gh project` operations (item-list, item-edit, field-list) use GraphQL only. Expensive at startup due to Workbench reads and board stats queries.
- **REST** — 5,000 requests/hour. `gh issue create/list/view`, `gh pr list/view`, and `gh pr create` use REST. Unaffected by GraphQL exhaustion.

Check current GraphQL usage:

```console
gh api graphql -f query='{ rateLimit { limit remaining resetAt used } }'
```

### Fallback When GraphQL Is Exhausted

When `gh project` calls fail with "API rate limit exceeded", see
`AGENTS-LOCAL.md § GitHub API Rate Limits` for the fallback procedure.

### Usage Rules

- All scripts in `scripts/` import from `_gh_runner`, never from `subprocess` directly for `gh` calls.
- Free-text bodies go through `gh_safe_post.py`, not inline `--body`.
- Board and Workbench reads go through `perseus` (`board_items()` / `workbench_items()`), and PR/issue lists through `perseus.prs()` / `issues()` — never raw `gh project item-list` or `gh pr list --limit`.
- Bulk mutations (many `gh project item-edit` calls) go through `gh_queue.py run`.
- Cache invalidation is automatic: every `gh project` mutation self-clears the affected scope at the `_gh_runner.run` boundary (#436), so no script or hand-run `gh project item-edit` need call `perseus.invalidate()`. Only a REST issue write outside `gh project` (e.g. `gh issue close`) requires an explicit `invalidate()`.

### perseus coverage boundary

`perseus` is the gateway for reads that **recur and paginate**, not every `gh`
call. The dividing rule (settled in #637):

- **GraphQL** for GitHub-computed or GraphQL-only fields: ProjectsV2 board /
  Workbench items, sub-issue summaries, and PR review state. `perseus.prs()`
  reads `repository.pullRequests`, so its normalised shape carries
  `reviewDecision` and `updatedAt`, which REST `/pulls` does not expose.

- **REST** for plain resource lists: issue bodies **and comments**
  (`issue()` attaches the issue's `comments`; `issues()` lists bodies) and
  PR touched-paths (`pr_files()`).

  `issue()` falls back to **GraphQL on a 5xx only** (2026-07-20: the REST
  single-issue endpoint returned 503 for authenticated requests while GraphQL
  served the same content). A 404 still raises, so an absent issue is never
  reported as a transport fault, and the GraphQL node is adapted back into the
  REST shape so `normalise_issue` stays the one normaliser. The comments call is
  deliberately not covered: it stayed healthy throughout, and an untested
  fallback is worse than none.

Some reads **stay raw `gh` by design** (perseus has no equivalent; do not build
one reflexively):

- Single-PR review / comment detail (`gh pr view <n> --json reviews,comments`):
  one call beats a perseus-plus-gh round-trip.

- Arbitrary `--search` date filters (`gh pr/issue list --search "updated:>DATE"`):
  perseus has no server-side search passthrough, and replicating it client-side
  means fetching the whole list.

The `prs` scope is GraphQL but is not cleared by a `gh project` mutation hook
(PRs are not `gh project`), so it relies on its 10-minute TTL.

---

## Capability Probing

`~/.local/bin/capability.py` reads `~/.local/share/agents/capabilities.json` and exits `0` (true), `1` (false), or `2` (matrix missing). Used to gate agent-specific features — for example, `can-see-context-usage`, `has-vera`, and `owns-telegram-channel`. The matrix also carries an `actual-agent` field mapping each identity to its session-log format (VERA and TELE → CLAUDE), consumed by `context.py` and `op.py` so an identity name resolves to a probe format. The matrix is agent-level, not per-repo; it moved to `~/.local/` in 2026-05-27. Path resolution and parsing are shared through `~/.local/bin/agent_capabilities.py` (`load` / `agents` / `get`), imported by `capability.py`, `context.py`, `op.py`, and `dashboard_data.py`.

The key vocabulary is pinned by `~/.local/bin/test_capability_matrix.py` (Item #1399): each key is declared there with the consumer that reads it, so an inert key cannot accrete ahead of a consumer again (eleven had by 2026-07, forward-markers and provisioning metadata, pruned then). `is-coordinator` is the sole optional key (coordinator-only); every other key appears on every agent, so absence-means-false is reserved for that one, not an accidental omission.

---

## Workflow Methods

The main agent workflow covers the full lifecycle of a board ticket. Methods are
defined in `tests-local/method-*.md`. The full command reference is in
`AGENTS-LOCAL.md § Commands`.

### Ticket lifecycle

```text
ticket → specify → [bug-hunt] → work → publish
                                          ↑
                              redo-pr ────┘   (after Mark requests changes)
```

`pause work` suspends an active session; `resume NNN` returns to it and routes
to `work`, `redo-pr`, or `publish`. Either can happen at any point on a
feature branch.

### Method summaries

**Ticket** (`method-ticket.md`) — creates a GitHub issue on Mark's board and
sets Status to Todo. Leaves Type, Area, and Difficulty for specification (a
separate step); it does not infer them at creation.

**Specify** (`method-specify.md`) — reads the ticket and relevant codebase
context (refactor reports, architecture pages), writes a full specification
to the issue body, and consults Bob on testing approach and scope. Leaves the
ticket in Todo with the `.WS1` spine label plus the Vera and UI trust labels.

**Bug Hunt** (`method-bug-hunt.md`) — see [Bug Hunt System](#bug-hunt-system)
below.

**Work** (`method-work.md`) — moves the ticket from Todo to In Progress and
implements it test-first: write failing tests, write the code, commit. It
**holds no workspace lock** — branch creation writes a uniquely-named ref, the
board move is item-scoped, and the edits, tests, and commit are local, so work
touches nothing that needs locking; the one lock-requiring mutation (the push)
lives in publish, and each step ends with a lockless T18 checkpoint. It has no
Vera step — the Vera decision is made at `specify`, the gate runs in publish. Work ends with a
bug-hunt-opportunity assessment, then hands to publish.

**Publish** (`method-publish.md`) — the keystone of the workflow. Seven
mainline steps plus a 2a likelihood gate (work mode, Item #1354): detect mode
(an open PR for the branch means redo-pr mode, none means work mode); verify
entry state; the Vera gate (decision at `specify`, with a capability hand-off
when the agent lacks `has-vera`); UI sign-off; prepare documentation updates;
finalise the branch; the conflict gate (five park triggers, cheapest-first:
throttle, blocked-by, WIP limit, expensive, then the trial merge), routing to
`method-publish-merge.md` (open/update the PR, board to Review) or
`method-publish-park.md` (push to fork, park). The child methods own the push,
the PR, the board move, and the retrospective. Publish owns the Vera-gate
decision-read and hand-off; its mainline is lockless (the T18 decouple),
claiming only around the step-3 hand-off mutations.

**Redo PR** (`method-redo-pr.md`) — reworks a PR after Mark requests changes,
signalled by a `CHANGES_REQUESTED` review or a comment. Seven steps, the sixth
split into sub-steps 6a-6g: pre-flight, gather PR state and feedback, evaluate
each point (valid / debatable / wrong), consult Bob, prepare the branch,
implement, then hand to publish. It is lockless throughout (the T18
decouple).

**Pause / Resume** (`method-pause-work.md`, `method-resume.md`) — `pause work`
suspends a session: commit any WIP, repoint to detached `origin/main`, release the lock.
`resume NNN` returns: claim the lock, check out the branch for `NNN`, and
report whether to continue `work`, run `redo-pr`, or run `publish`.

**Cancel PR** (`method-cancel-pr.md`) — takes a PR out of Review by closing its
open PR and returning the ticket to In Progress, so the branch waits parked
rather than burning CI and Netlify previews on every push. Five T18 steps with
an open-only guard (refuses on a closed/merged PR); the branch is kept locally,
only the origin head and the PR go. Hands off to `specify` / `work` / `publish`.

**Bh-reclassify** (`method-bh-reclassify.md`) — re-buckets the findings in one
refactor report under the ratified BH v5 classification rules (`tests-local/what-is-a-bug.md`;
`doc/CONTRIBUTING.md § Principles`). The per-target runner of the "fruit bush"
(Item [#524](https://github.com/wainwright1000/spem-tools/issues/524), the
corpus-wide re-judgement sweep): the sweep is many runs of this method, fanned
out across agents. `scripts/bh_reclassify_helper.py` owns the deterministic
scaffolding — target→report resolution, swept-detection and stamping, ranked
next-target selection, and a manual `underfiled` pass that surfaces
Tech Debt rated #484-qualifying but lacking a board ticket (run by hand only;
its automated consumers were retired by Item #1425, and the script's own
docstring records the defects to fix before rewiring it) — while the method
owns the judgement of re-classifying each finding. Lockless until its wiki
commit.

### Epic autoclose

`scripts/epic_autoclose.py` (driven by `op.py epic-autoclose`) scans both
repositories for open epic parents whose sub-issues are all complete and closes
them with a signed comment. It is dry-run by default; `plan-session` step 3
claims the workspace lock and passes `--close`.

### Vera gate

Vera is the in-housed pr-review-toolkit reviewer set used as a pre-publish
quality gate. Five specialist agents run in parallel against the branch diff:

- `spem-code-reviewer`
- `spem-pr-test-analyzer`
- `spem-silent-failure-hunter`
- `spem-type-design-analyzer`
- `spem-comment-analyzer`

**Sources and updates (in-housed, Item #1060).** The reviewer definitions are
vendored **verbatim** from the upstream plugin (system prompts byte-identical;
only the frontmatter `name:` gains the `spem-` prefix) into
`tests-local/reviewers/vendored/`, registered by a `.claude/agents` junction to
that directory in each Claude-family worktree (a new worktree needs the
junction created once). Kimi-family agents use the **pointer route only**: a builtin subagent pointed at the vendored file. The named agent-file machinery (emission, seeding, `--agent-file`) was dismantled 2026-07-21 (Item #1394, closing Andrew's 2026-07-17 removal decision; the named spawn never worked on the headless path). The upstream plugin
is unversioned (`anthropics/claude-plugins-official` reports
`version: unknown`), so `tests-local/reviewers/README.md` carries per-file
content fingerprints, superseding the history on closed Item #195. The same
directory also carries our own adopted additions — currently
`spem-performance` (adopted 2026-07-04 under the adoption rule; no upstream,
so no fingerprint) — flagged as ours in the file; the gate adds it as an
optional sixth reviewer on performance-sensitive diffs. Updates and
any prompt change go through the **adoption rule** in that README: no delta is
adopted without a measured comparison against the current baseline; framing
belongs in the invocation prompt, never in the vendored definitions.

**Decision and trust label.** The Vera decision is made at `specify`, not
publish: it sets `vera...` (a gate is owed) or `vera skip` (deliberately not
gated) from the change indicators (Area UI/Canvas/Controls/Audio; Difficulty;
new user-facing behaviour; async or error-handling code). `publish` step 3
reads the trust label and obeys (gate on `vera...`, skip otherwise); it never
re-decides. The gate flips `vera...` -> `vera done` on a clean pass, and
`rework!` resets `vera done` -> `vera...` so a reworked diff is re-gated.
Nothing about the label is permanent.

**Session state:** `VERA-NNN.md` on the feature branch is transient. Present =
gate in progress; absent = gate passed (or never invoked). Committed to the
branch to survive context compaction; deleted via `git rm` when clean.

**Gate loop** (`method-sub-vera-gate.md`): for each critical/important finding,
evaluate (valid/debatable/not-applicable), consult Bob, RGR per valid finding,
commit status update to `VERA-NNN.md`. Re-run all five agents once all findings
are resolved or deferred. Repeat until clean. The gate claims the lock around
its own commits.

### PR parking lifecycle

Mark's review has two costs, and parking addresses both without surfacing the
parked work to him. **Textual conflict:** two PRs that conflict waste his time
resolving them — the conflict gate (`publish` step 7) detects this per candidate.
**Queue depth:** Mark merges PRs singly, and while the first is CI-green and just
approved, every later PR must be rebased and re-run through CI before it merges —
slow, tolerable at two in Review, too slow at three or more, so a soft Review WIP
limit caps the queue. A third, non-review concern also parks: **CI rebuild cost**
— an `expensive` PR (one that busts the SVG cache, forcing a full LilyPond
re-render of every score) is held to one in Review at a time so expensive merges
never stack. A further concern is **external spend**: when Netlify/GitHub build usage is
throttled (the monitor's `overallStatus`, Item #646), only `high`-priority work
enters Review and the rest parks: value-based rationing, the complement of
`expensive`'s cost-based batching. The series behind the monitor's `overallStatus` refreshes intra-day (at merge as well as the daily run), so the throttle gate reacts within the day rather than lagging up to a day; the monitor itself and its workflows are repo code in `packages/monitor/`, documented in `doc/MONITOR.md` and `doc/CI.md` (#646/#699). Park on any of five triggers: a blocked-by
open dependency (the ticket has an open blocker), a conflict, a Review queue
already at its limit, an `expensive` candidate when an `expensive` PR is already
in Review, or a **usage throttle** (a non-`high` candidate while usage is
throttled). The WIP, expensive, and throttle triggers are work mode only.

The blocked-by relationship is read **and** write. `perseus.open_blockers` reads
the OPEN slice the gate consumes (#633); `op.py block <dep> --by <blocker>` and
`unblock` (perseus `add_blocked_by` / `remove_blocked_by`, #1217) set and clear it
over REST, so the sequencing the gate enforces can be established by tooling
rather than a hand-rolled `gh api` call. The executable hold path lives in
`scripts/publish_hold_actions.py` (the `hold` subcommand), driven by
`method-publish.md` and the autonomous sweep. The write keys on the blocker's
numeric database id (resolved from its issue number); the read helpers are live
GraphQL queries (uncached), so a write needs no cache invalidation.

#### Evolution

The numeric ceiling on the Review column (once 3-5) was removed **as a
merge-difficulty proxy**: it could let two conflict-prone PRs overwhelm Mark
while five clean ones cleared in one sitting. The per-candidate trial merge (the
conflict gate) replaced it for that purpose and now owns merge-difficulty
routing. A ceiling has since **returned for a different reason** — Mark's
single-merge CI cost (above), not merge difficulty — so the two now **coexist**:
park on a conflict (the gate), or when the Review queue is already at its soft
WIP limit (work mode only).

The limit's source of truth is `board_baseline.json["limits"]["Review"]`,
captured from Mark's live column pill by `board_maintenance.py`'s Playwright
`fetch_limits`. **Gap:** `fetch_limits` is not auto-run at startup, so the
captured limit can lag Mark's live pill until someone runs
`board_maintenance.py --update-baseline`; with no `Review` entry there is no WIP
trigger.

#### Routing mechanism

`publish` step 7 runs `git merge-tree --write-tree --merge-base origin/main`
between the candidate branch and each open Review PR. The step-7 gates run cheapest-first — the usage throttle, then WIP-limit, then `expensive`, then this conflict gate — routing to one of:

- **Conflict.** `publish-park` continues: push to **fork only** (not
  origin, so Mark never sees the branch), set the `parked` label on the
  ticket, file a Workbench item (subtype=pr, title
  `PR ready: <branch> (#NNN) — conflict with PR #<R_num>`), leave the
  ticket in In Progress.

- **No conflict, Review at the soft WIP limit (work mode only).**
  `publish-park` continues the same way, with the park item titled
  `PR ready: <branch> (#NNN) — Review WIP limit reached (<count> >= <limit>)`.

- **`expensive`, with an `expensive` PR already in Review (work mode only).**
  `publish-park` continues, the park item titled
  `PR ready: <branch> (#NNN) — expensive batching: an expensive PR is already in Review`.

- **Usage throttled, candidate not `high` (work mode only).** `publish-park`
  continues, the park item titled
  `PR ready: <branch> (#NNN) — throttle: usage <overallStatus>, only High publishes`.

- **No conflict, below the limit (or no limit).** `publish-merge` continues:
  push to origin, open or update the PR, move the ticket to Review.

Three signals capture the parked state:

- The `parked` ticket label — board-visible.
- The Workbench item — durable park record naming the blocking PR.
- Fork-only branch — work preserved without exposing to Mark.

#### Unparking cue

Parking is not on a timer, and unparking has two modes. **Automatic** when the park-sweep is
enabled (`~/.tele-sweep-on`; see § Background components and Item #444):
Argus detects Review dropping below the WIP limit and TELE unparks one
candidate at a time until the queue is full, choosing the first `high`
candidate in board order regardless of throttle (Item #1135, "high means
high"), else the first **non-expensive** candidate in board sticky order
(Mark's manual board POSITION arrangement; falling back to the first
`expensive` one only when no non-expensive parked work remains). While usage is throttled the sweep unparks only `high` candidates;
when the throttle clears, Argus bumps the sweep-trigger on the throttle->OFF edge
(a non-merge wake) so TELE resumes the parked Low work; without it, Low parked
under a throttle with no `high` in Review would never be woken (Item #646 [C]).

##### Manual

otherwise (and the default when the sweep is off): Mark
merging PRs in the Review queue is a **cue**, not a trigger: project-startup's
`boot-data` gather reports new merges to main since the agent was last here,
and when the park is non-empty and recent merges show, that is the cue for the
human to run `rebase-parked` and then re-`publish` the affected branches. A
growing park is expected — the human sees the cue and actions it.

`rebase-parked` rebases each parked branch onto current `origin/main`. If
the conflicting upstream PR has merged, the rebase pulls its changes into
`main` and surfaces the conflict for local resolution. After resolution
(or after a clean rebase when no conflict materialised), rerun `publish`
on the branch — the trial merge now passes, and `publish-merge` carries
the ticket from In Progress to Review.

In current practice Mark processes most or all of the Review queue in a
single sitting (because the parking mechanism keeps the queue clean), so
a single `rebase-parked` invocation typically clears most of the park.

#### Pre-dependabot suppression window

dependabot's npm bump fires weekly (Monday 09:00 UTC, up to 5 grouped PRs) and
ignores the Review WIP limit, so our agents filling the queue just before it leave
Mark facing our work stacked on the burst. A weekly time window holds our agents
off. `scripts/suppression_window.py` defines it once (`in_window()` and
`effective_review_limit()`), with the window in `scripts/suppression_window.json`
(UTC, to match dependabot's own schedule; default Sunday 18:00 to Monday 12:00
UTC, covering the Monday 09:00 fire plus lag). Three guards consult it:

- **Argus** (`sweep_detect.py`) forces `due=false` in-window, so there is no
  unpark and no Monitor wake.

- **`publish`** reads `effective_review_limit()` (0 in-window) for its work-mode
  WIP check, so new work parks; `None` still means no limit (distinct from 0).

- **`board_maintenance.py`** refuses (exit 0) in-window, so it cannot re-scrape
  Mark's column pill or churn the baseline mid-window.

The limit is computed live, never written to `board_baseline.json`, so there is no
scheduled write/restore to fail. The manual override is a flag file,
`~/.tele-suppress-off` (the `~/.tele-` family): present means the window is off,
checked inside `in_window()` so one switch stands all three guards down.

The usage throttle (Item #646) is the softer sibling of this window: the
suppression window parks **everything** (its `effective_review_limit` is 0, so
even `high` parks on the WIP gate), whereas the throttle parks only non-`high`.
When both are active the suppression window dominates; it is the harder stop.
Ticket #641 pins the monthly github-actions bump to the same weekly slot so this
one window covers both; and it works regardless of #641. Built under Item #579.

### Sub-methods

- `method-sub-vera-gate.md` — Vera gate loop (called from publish step 3)
- `method-sub-update-architecture.md` — architecture-doc capture (called from
  specify and bug-hunt report). Post-merge updates are handled by `publish`
  step 5 via Workbench items.

- `method-ensure-board-fields.md` — set and verify Type/Area/Difficulty on a ticket
- `method-isitabug.md` — in-line triage for repo-tracked findings (called from
  vera-gate, bug-hunt, work, redo-pr, investigate)

- `method-fixnow.md` — in-line triage for local-only process gaps (called
  from scrutinise, work, redo-pr, vera-gate, recover)

---

## Potentially controversial decisions (PCD self-report)

Agents surface their own material judgement calls (PCDs) in the handback of
nine decision-rich methods: `work`, `metawork`, `redo-pr`, `publish` (via
`publish-merge` / `publish-park`), `specify`, `bug-hunt-4-classify`,
`investigate`, `bh-reclassify`, and `cancel-pr`. (`audit` and
`review-session-errors` READ PCDs rather than producing them.) The canonical definition, the scope-to-own-method and
anti-padding rules, and the reading norm live in `AGENTS-LOCAL.md §
Potentially controversial decisions`.

Two deliberate design choices shape it:

- **No enforced consumer.** The report is not gated on anything reading it; the
  safety net is the *reading norm* — a thin or empty PCD block on substantial
  work is a skip-signal, not an all-clear. `method-audit.md` is the
  opportunistic consumer: it grades a run's PCDs against what it independently
  finds, which is what keeps the self-report honest rather than ritual.

- **Bounded by intent.** Scope is held at the nine; session-level reflection
  stays in `review-session-errors`; a calibration bar is deliberately omitted
  unless agents miscalibrate (flagging everything, or nothing) — added then, not
  pre-emptively.

---

## Bug Hunt System

### Goal

Systematic, repeatable logic-error hunts across the Spem Player codebase. Every
source file (or homogeneous file group) is periodically deep-scanned for bugs,
tooling breakages, refactoring opportunities, and suspicious patterns requiring
investigation. Findings are classified into the six terminal buckets of
`tests-local/what-is-a-bug.md` (Bug, Tooling Bug, Ticketable Tech Debt, RR Tech
Debt, YeahWeKnow, False Positive); Investigation is the classification-pending
state that resolves into one of them, not a bucket itself. A finding is classified by the two-question test in
`tests-local/what-is-a-bug.md` (canonical; **defects and tech debt only, features are
approved rather than classified, the note on Workbench item #1295**): real + broken + user-facing -> Bug;
real + broken + not user-facing -> Tooling bug (both board tickets); real but not
broken -> Tech debt / Refactor (not a defect). Tickets
are created for bugs and tooling bugs; Workbench
items (type=Spem) are created for investigations and later resolved via
`method-investigate.md`. Refactor items and false positives are recorded in
per-file refactor reports only.

Refactor reports describe reality (what the code does, what is wrong with it).
Architecture pages describe intent (how the system should work). Both are
required reading before specifying or working on a ticket in the relevant area.

### bughunt-list.json and the reranking method

This is the canonical list of all targets, with priorities and tracking metadata. Its purpose is to ensure bug hunts are directed at the target most in need of attention.
All list mutations go through `scripts/bughunt_list.py` (the gadget behind
`op.py bughunt`), which provides atomic file I/O and a fine-grained file lock.

**Reranking is layered (#445).** The deterministic gadget (`scripts/rerank_bughunt.py`, reachable as `op.py bughunt rerank`) does the cheap scoring and owns every write to the list; it runs at project startup via the `--rerank` flag on the boot-data gather (step 1), and can be run manually any time. Each run rewrites the priority and reason fields of every available (empty-`status`) target; active hunts keep their place. `method-bughunt-rerank.md` layers LLM judgment on that baseline when invoked (`rerank list`), applying its order through `op.py bughunt set-order`.

#### Scoring signals

- **Never hunted** — maximum score (1000 points)
- **Days since last hunt** — 10 points per day
- **Stats risk** — refactor items (+5), investigations (+10), bugs filed (+20),
  ticketable tech-debt tickets filed (+15)

- **Open Workbench items** mentioning the target — +15 per match
- **Open board items** mentioning the target — +20 per match
- **Open PRs** mentioning the target — +25 per match
- **Git commits on main** — +8 per commit in last 30 days
- **Git commits on other branches** — +12 per commit (work-in-progress bonus)

Higher score = higher priority = lower priority number. After sorting, the script assigns contiguous priorities 1..N.

### Intended Use Pattern

Ad-hoc: user says bug hunt and specifies a target file, or file group.

Priority handling: user says bug hunt next — the agent resolves the target from `bughunt-list.json` (the one with the lowest priority).

Maximising context value: at the end of each hunt the tidy step assesses context temperature and recommends up to three candidates for the next hunt, based on what was discovered — cross-file patterns, architectural coupling, investigation threads pointing at adjacent files. The user then runs `bug-hunt <target>` directly on the recommended target while context is still live.

1. **Project startup** runs `scripts/rerank_bughunt.py` to recalculate priorities. Reports the next three targets.

The bug hunt method has seven submethods which run sequentially:

#### start → survey → analyse → classify → ticket → report → tidy

- **Start** — claims the target in the list (`status: running`), reads the
  architecture sub-page for the target area, loads the refactor report if one
  exists, and writes the initial HANDOVER block.

- **Survey** — high-level scan: file size, dependency count, entry points,
  comment density, test file existence and rough coverage. Sets `risk` (low /
  medium / high) which gates the coverage run and probe writing in step 3. The
  mechanical half (treatment, report freshness, markers, churn, open refs, a
  cost estimate) is gathered by `scripts/bughunt_preflight.py`.

- **Analyse (v3)** — the main investigation. Reads the file end to end, uses
  the architecture sub-page to identify invariants and fragile areas, then:

  - Improvement-lens sweep (Performance, Simplify, Maintainability, Reuse) plus
    the design lens, with evidence gathered at hunt time, and a `has-vera`-gated
    toolkit-reviewer step when available.

  - Manual static analysis: boundary conditions, off-by-one, type confusion,
    range errors, error-handling patterns, and comment-density heuristics.

  - Consumption-path verification: traces how the file is invoked and flags
    unverified paths as investigation items.

  - Coverage run (per-file and risk >= medium): `scripts/bughunt_coverage.py`
    (one-JSON summary of the targeted vitest coverage run). Categorises gaps as
    Must / Should / Skip.

  - Probe writing (per-file and risk = high): one `.cjs` probe per attack
    vector in `probes/`; forces extremes (null, empty, maximum, concurrent).

- **Classify** — sorts findings into the six terminal buckets of
  `tests-local/what-is-a-bug.md`: Bug, Tooling Bug, Ticketable and RR Tech Debt,
  YeahWeKnow, False Positive (Investigation is the classification-pending state,
  not a bucket). A finding is a **Bug** (real + broken +
  user-facing) or a **Tooling bug** (real + broken + not user-facing, Area
  `Tooling`) per `tests-local/what-is-a-bug.md`; real but not broken is
  **Refactor / tech debt**, not a defect. Bob consulted on borderline cases.

- **Ticket** — creates GitHub issues for confirmed bugs (Type `bug`),
  tooling bugs (Type `tooling bug`, Area `Tooling`), and ticketable tech-debt
  findings (Type `tech debt`). (Investigation Workbench items are filed at
  Classify via `isitabug` defer, backstopped by the Report step-1 gate, and
  later resolved via `method-investigate.md` into a terminal bucket.)

- **Report** — writes or updates the per-file refactor report in `wiki/`.
- **Tidy** — updates `bughunt-list.json` (`last_run`, clears `status`,
  normalises priorities to contiguous 1..N via `op.py bughunt done <target>`),
  writes `bughunt-stats.json`, assesses context temperature and recommends up
  to three next targets.

#### Defect-detection insurance (has-vera)

The reviewer step is the defect-detection insurance, and it is **per-file only**: it requires both `has-vera` and a `per-file` target. Therefore: (a) defect-finding hunts run on has-vera agents, and the every-target loop is has-vera-only. (b) A non-has-vera hunt that returns zero findings has NOT cleared the target — record it un-insured and re-hunt on a has-vera agent before trusting the zero. (c) `group-*` targets run no reviewers by design (`method-bug-hunt-3-analyse.md` step 9); they are hunted by the universal cross-file lens alone and are a **recorded group-track result**. A group hunt that finds nothing has NOT been reviewer-insured, so it must not be banked as an insured clean; treat it as the same status as a non-has-vera zero. This is an accepted design, not a gap: the cross-file consistency lens is the right tool for a homogeneous group. Do not add reviewers for group targets — the code-oriented toolkit reviewers do not map to `.ly`/`.svg`/`.json` sources. No special scores or musical-correctness track is in scope. **The insurance is now auditable from the report itself (Item #1261):** `validate_refactor_report.py` fails a per-file report whose `- **Reviewers:**` header is missing or malformed, and hunts predating the field carry `unrecorded (...)` rather than a blank, so a hunt that never recorded its reviewers is distinguishable from one that deliberately skipped them.

#### `wiki/Architecture.md`

- Table maps files → architecture pages → bug hunt treatment (`per-file`, `group-*`).
  - `per-file` — deep analysis: probes allowed, coverage assessed, architecture sub-page read
  - `group-*` — shallow analysis of a homogeneous file group: cross-file consistency checks, no coverage
- Looked up in Step 1 (start) of the bug hunt method **only as a fallback**. The primary source for treatment is the `treatment` field on the list entry itself.
- Architecture sub-pages (e.g. `Architecture-Scores.md`) scope the analysis in Step 3 (analyse).

#### `tests-local/bughunt-list.json`

- Array of targets with `target`, `priority`, `reason`, `status`, `last_run`, `treatment`.
- `status` is set to `"running: <agent>"` during a hunt, cleared at tidy.
- `priority` is an integer; lower = more urgent. The `op.py bughunt done <target>` gadget re-sorts completed targets and assigns contiguous priorities 1..N.
- `last_run` is the date of the most recent completed hunt.
- `treatment` is `per-file`, `group-*`, or `N/A`. Set when the entry is created or updated.

#### `tests-local/bughunt-stats.json`

- Dict keyed by target name. Each entry has:
  - `refactor_items`, `investigation_items`, `bugs_filed`,
    `ticketable_tech_debt` (counts)

  - `last_audited`, `last_hunt` (dates)
  - `report_type` (`per-file` or `group`)
  - `reviewer_coverage` (`spawned`, `hand-applied`, `skipped`, `unrecorded`;
    absent only on entries written before Item #1301)
  - `schema` (integer): the BH method version in force **when that hunt ran**,
    never the version at read time, so an old entry stays historically honest as
    the number climbs. The version-to-date table is
    `tests-local/bughunt-schema.json`, and the writer stamps the highest version
    in it, so landing a new version is one row there and no code change. An
    **absent** `schema` means the hunt ran before stamping began (2026-07-22):
    there is no backfill, by decision (Item #1416), and the table's dates come
    from daily backup syncs with overlapping ranges, so they cannot support a
    date-to-version lookup anyway.
- Written at tidy time; count fields refreshed by the housekeeper
  (`method-audit-refactor-reports.md` step 6) and reconstructible by
  `scripts/backfill_bughunt_stats.py`. Used by rerank for reason hygiene.

#### `temp/HANDOVER-<AGENT>.md`

- Compaction-memory jottings only (Target, Survey, Tickets, Report, Tidy,
  post-mortem, timings), per § Design Principles "Handover is never load-bearing
  state". No method gates its progress on it; position lives in the T18 step-log,
  and the work product (findings) lives in the findings file below (Item #367).

#### `temp/findings-<AGENT>.md`

- The bug hunt's work product: one `### F<N>` finding record per finding (the
  Finding record format, `method-bug-hunt-3-analyse.md`) plus the category totals.
  Written by analyse and classify; read by classify (validated via
  `scripts/validate_findings.py`), ticket, report, and tidy. An empty file means
  the hunt found nothing (a clean-hunt pass, not a failure).

#### `temp/bughunt-runs/<target>-<date>.md`

- Per-target/per-run archive of the findings file. Tidy moves
  `findings-<AGENT>.md` here at end of hunt (retained, not deleted), so each run's
  findings are kept.

### The JSON Files

#### `bughunt-list.json`

```json
{
  "targets": [
    {
      "target": "MusicCanvas.ts",
      "priority": 6,
      "reason": "Scanned 2026-05-19. 0 bugs, 8 refactor, 4 investigations.",
      "status": "",
      "last_run": "2026-05-19",
      "treatment": "per-file"
    }
  ]
}
```

##### List rules

- `status` non-empty = an agent is currently hunting this target. Skip it when resolving `next`.
- `priority` is reassigned at tidy time by `op.py bughunt done <target>`: the
  finished target moves to the back and the whole list renumbers contiguous
  1..N, so completed hunts sink to the bottom with no gaps.

- `reason` is regenerated at tidy time from canonical `tests-local/bughunt-stats.json` counts via `python scripts/op.py --agent <AGENT> bughunt refresh-reason <target>`, and again at project startup by `rerank_bughunt.py`.
- `last_run` is the date the hunt finished (tidy step), not when it started.
- `treatment` is written at creation time (or when the list is regenerated). It should match the Architecture.md row for the target.
- `repass` (optional) marks a bounded re-pass (e.g. a new reviewer's coverage
  backfill, Item #1060): rerank boosts a pending repass above never-hunted and
  prefixes the reason `REPASS due (...)`; the hunt runs only what the field
  names (see `method-bug-hunt.md` § Resolving `next`); `bughunt done` clears it.

#### `bughunt-stats.json`

```json
{
  "MusicCanvas.ts": {
    "refactor_items": 8,
    "investigation_items": 4,
    "bugs_filed": 0,
    "ticketable_tech_debt": 0,
    "last_audited": "2026-05-19",
    "last_hunt": "2026-05-19",
    "report_type": "per-file",
    "reviewer_coverage": "spawned"
  }
}
```

##### Stats rules

- Every target that has been bug-hunted must have an entry here.
- Used by `method-bughunt-rerank.md` for reason hygiene (step 2).
- If a target has `last_run` in the list but no entry here, the list is lying.

##### Validation and backfill tools

- `scripts/validate_bughunt_list.py` — checks list/stats integrity, validates `treatment` fields, and flags Architecture.md mapping gaps.
- `scripts/backfill_bughunt_stats.py` — reconstructs missing stats entries from existing refactor reports.
- `scripts/validate_refactor_report.py` — validates one report against the required section template (header fields, sections, pipe-table and lint guards). Run by bug-hunt report step 5 and by the staleness backstop below.
- `scripts/refactor_audit_staleness.py` — boot-time staleness backstop (Item #518): hashes each `wiki/refactor-*.md` against `tests-local/refactor-report-hashes.json` and re-validates only reports whose content changed, refreshing a baseline hash only on a pass. Run by `method-project-startup.md` step 1b. The heavier periodic pass is the housekeeper, `method-audit-refactor-reports.md` (Summary reconcile, roll-to-Resolved, stats refresh).

### Project Startup Check

`method-project-startup.md` synthesis (step 5, sub-item 9):

1. The artifact's `bug_hunt_next` field already lists the top three
   targets (read of `bughunt-list.json`).

2. Run `scripts/rerank_bughunt.py` if priorities look stale, or pass
   `--rerank` to the boot-data gather. It is mutating (rewrites
   priorities + reasons in the list file), so it runs inside
   `boot-data` only via that opt-in flag; the default gather stays
   read-only.

The script rewrites all priorities and reasons from canonical sources every time it runs. There is no conditional skip — the cost of running the script is negligible compared to the context cost of reasoning about whether the list is stale.

### Reranking Mechanism

The deterministic script `scripts/rerank_bughunt.py` is the baseline and the only
writer (weighted heuristic: age + risk + topical signals;
contiguous priorities). `method-bughunt-rerank.md` adds LLM judgment on top when
invoked (`rerank list`), applying its order through `op.py bughunt set-order`
(the #445 compose design). Use the script alone when context is tight or a quick
deterministic sort is enough.

1. Reads `bughunt-list.json` and `bughunt-stats.json`.
2. Fetches open Workbench items, open board items, and open PRs (once each, cached).
3. For every target with empty `status`, computes a score from age + risk + topical signals.
4. Sorts by score descending, assigns contiguous priorities 1..N.
5. Generates canonical reason strings from stats or refactor reports.
6. Preserves active hunts (non-empty `status`) at their current priority.
7. Writes the list back.

The tidy step (`method-bug-hunt-7-tidy.md`) marks the target done via `op.py bughunt done <target>`, which re-sorts and assigns contiguous priorities 1..N. The next startup rerank will properly reintegrate it into the sorted list.

---

## Scrutinise-list

The scrutinise analogue of `bughunt-list.json` (Item #1158):
`tests-local/scrutinise-list.json` holds every method file and script
(`tests-local/method-*.md`, `~/.local/bin/method-*.md`, `scripts/*.py` and
`~/.local/bin/*.py`) with the date it was
last scrutinised (`last_run`, null = never). **No ranking**: selection goes off
dates alone, so entries carry no priority or reason fields. A **soft claim**
marker (`status: "running: <AGENT>"`, `cluster: [<files>]`) guards parallel
passes (Item #1360): `op.py scrutinise next` skips running targets and members
of their clusters, and (Item #1393) also skips a candidate whose OWN cluster
intersects a running one, which membership alone missed. Each intersection test
costs one `scrutinise_cluster.py` subprocess, so probes are capped
(`DEFAULT_MAX_PROBES`) and `ARCH.md` and `AGENTS-LOCAL.md` are exempt
(`CLUSTER_EXEMPT`): they sit in nearly every cluster and are safe to share
because `apply-shared` re-reads under the lock, so counting them would serialise
the sweep to one worker. Claims are cleared at `done` or by `clear-stale`.

`scripts/scrutinise_list.py` is the gadget behind `op.py scrutinise`, reusing
`bughunt_list`'s file lock and atomic writes: `sync` scans the two method dirs
and reconciles the entry set (bootstraps a missing list); `done <target>`
records a completed pass (syncs first, so a brand-new method upserts; accepts a
basename or bare name); `next` prints just the stalest target (the
`scrutinise next` resolver); `stale [--limit N] [--json]` lists methods
never-scrutinised first, then oldest, the read surface for the coordinator
dashboard's code-needing-scrutiny panel (Item #8). `method-scrutinise.md`
step 9 records the pass at tidy time, mirroring bug-hunt tidy's `bughunt done`.

The context diet (Item #1357) adds two runtime gadgets beside the list:
`scripts/scrutinise_cluster.py` (on-demand cluster discovery with a bytes/4
context estimate; a floor not a ceiling, no silent caps -- dropped members
and the grep scope are printed) and `scripts/scrutinise_precheck.py`
(`op.py scrutinise precheck`, kind-dispatched mechanical pre-checks whose
JSON report guides the deep-read budget). `search_index.py query` grew an
uncapped-total header for the method's step-4a reality check. The method
file is the consumer; `tests-local/scripts.md` carries the entries.

---

## Local Python Testing

Every Python script that mutates state, performs I/O, or is non-trivial must have
pytest coverage. `temp/` is not an exemption — it is a staging area for scripts
that may be promoted. Tests live in one of two locations depending on where the
script under test lives.

### `scripts/test/`

Tests for scripts in `scripts/`, `build/`, and cross-project helpers imported
from `~/.local/bin/`. The pytest config at `scripts/pytest.ini` points here.

- Run from the worktree root: `python -m pytest scripts/test -q`. (Collection from inside `scripts/` also works: the import-time worktree guards that once aborted it were made lazy, Item #1477.)
- Also launched at project startup (step 3, or via the `--pytest` flag on step 1's gather) as a background task.
- `scripts/test/conftest.py` adds `scripts/`, `~/.local/bin/`, `temp/`, and
  `build/` to `sys.path` so tests can import any of these without relative
  path gymnastics.

- Shared fixtures in `conftest.py`: `repo_root`, `scripts_dir`,
  `sample_board_items` (a representative board item list covering all status
  values and assignee shapes).

### `~/.local/bin/`

Tests for cross-project scripts that live outside the Spem repo. Test files
sit alongside the scripts they test (e.g. `test_recover_extract.py` next to
`recover_extract.py`). Imports of the modules under test resolve because
pytest's prepend import mode puts the test file's own directory on `sys.path`;
some test files also add `~/.local/bin/` explicitly via `sys.path.insert`.

- Run with an explicit path: `python -m pytest "C:/Users/Andrew/.local/bin/test_<name>.py"`
- Also launched at project startup (step 3, or via the `--pytest` flag on step 1's gather) as a background task:
  `python -m pytest "C:/Users/Andrew/.local/bin/" -q`

- A shared `~/.local/bin/conftest.py` provides the session-log **substrate**
  test fixtures (synthetic Claude/Kimi/Copilot logs: `claude_log`, `kimi_log`,
  `copilot_log`, and the like) and prepends `~/.local/bin` to `sys.path`
  (redundant with pytest's prepend import mode for these tests; kept as
  insurance).

### Before writing the first test for a new script

Consult `tests-local/method-test-new-script.md`. It documents the recurring
pytest patterns that have caused false test failures in this codebase.

### Encoding self-test

`~/.local/bin/check_encoding.py` scans `~/.local/bin/*.py` for
`subprocess.run(..., text=True)` calls missing an explicit `encoding=`
parameter. The old `scripts/check_encoding.py` CLI scans
`scripts/*.py` through its compatibility wrapper. Run it after adding a new script
or before publishing a PR that modifies scripts. Exit code 1 if any are found.
`check_file_opens` extends the scan to text-mode file opens (`open()`,
`Path.read_text`/`write_text`); the standalone gate includes it only with
`--opens` (opt-in so the estate migrates deliberately), while
`scrutinise_precheck.py` calls both checks directly (Item #1357).

---

## Multi-agent VS Code runtime

How the agent ecosystem physically runs inside VS Code after the worktree
restructure. The agents share one container (`~/Spem`, a bare repo); a VS Code
window is opened on one worktree, and that window's *workspace folder* decides
which agent gets a native panel. The rest run as terminals or via patched
extensions pointed at their own worktrees. (The earlier "three agents share
one working tree, serialised by the lock" framing in § Ecosystems and § Locking
has been reconciled to this worktree model — Item
[#346](https://github.com/wainwright1000/spem-tools/issues/346).)

### Shared tooling vs per-worktree scratch

The worktrees do not each carry their own copy of the local tooling. The bare
repo holds one copy of `tests-local/`, `scripts/`, `probes/`, and `wiki/` at the
container root, **symlinked** (dir junctions) into every worktree. So
`spem-vera/tests-local/ARCH.md` and `spem-claude/tests-local/ARCH.md` are the
same file on disk: an edit in any worktree is seen at once by every agent. They
are shared state, so claim the lock before editing them (the file-edit
discipline in the persona docs and § Locking).

The full `AGENTS-LOCAL.md` is canonical at `~/Spem`. Each worktree has a one-line `AGENTS.md` boot redirect; it is not a separate copy of the full rules. Boot reads the canonical local rules by absolute path. The markdownlint configs are an `extends`-stub plus a symlink. The old
hardlinks were removed after they silently diverged. There is no `~/Spem/CLAUDE.md`, and since 2026-08-02 no user-level
`~/.claude/CLAUDE.md` either: it was deleted as a Claude-only surface that had
grown from a 10-line stub to 110 lines. Every agent of every family now gets its
rules the same way, by being told to run `boot`, the single loader for project
docs. Archived copy: `tests-local/archive-claude-md-2026-08-02.md`.

**Editor caveat:** VS Code's file-watcher often misses edits made *through* a
junction, so a tab opened in one worktree can show a stale buffer after another
worktree (or a tool) edits the shared file. Use **Revert File** to refresh.

`temp/` is per-worktree scratch, and each worktree has its own tracked checkout. Local configuration also lives per worktree, including `.claude/settings.json` for Claude-family worktrees and `.worktree-offset` where ports need it. Junctioned tooling directories are shared and need the lock for edits.

### Where each agent runs

Andrew's five kinds are defined in `~/.local/bin/method-coordinate.md` §
"Kinds of agent". Their run locations and lifetimes are:

1. **Terminal:** one session in a terminal window (TELE).
2. **Panel:** one session in a VS Code panel (DEBBIE, IRIS and the others).
3. **Persistent headless:** a warm session kept between jobs (the Kimis over
   ACP).
4. **Subagent:** a session spun up by another agent for a bounded task.
5. **Short-lived:** `kind5_watcher.py` starts one session per job, named
   `<project>-<family>-<job>` (for example, `a-x-457`). It receives jobs and
   never sends them; the process ends after that job.

For the Codex address `codex`, `spem-launch.ps1` starts
`kind5_watcher.py --agent codex` at login only after build 6 creates
`~/.local/share/agents/kind5-enabled`. The watcher claims one PID, registers
with `bgtask.py`, reads `wake/CODEX`, and scans the job inbox at startup.
A child that exits while its job remains `running` gets one retry by default
(`--max-retries 1`). When the cap is exhausted, the last run record carries
`retry_exhausted` and `retry_reason`, and the watcher closes the job itself
(rejecting a fresh one, failing a claimed one) and rings its dispatcher.
The login switch is enabled after the live acceptance proof.
The watcher samples each Codex run's child process tree while its recorded
parent PID and OS start time still match. After a job returns or otherwise
closes, it waits five seconds for the handback command to finish, then
stops tracked children whose own PID and start time still match. A peer
run's children are outside that tree. This closes tool processes left
running after a short-lived run hands back (job 242, 2026-10-04).

- **Copilot** — a chat panel bound to the window's workspace folder, so the
  window is opened on `spem-copilot`. No CLI; cannot be pointed elsewhere.

- **Claude and Vera panels** — `claudeCode.workDirOverride` and `veraCode.workDirOverride` point them at `spem-claude` and `spem-vera`. JACKIE uses the stock Kimi Code panel in the Spem window with runtime cwd `spem-copilot`; her product source is in `spem-jackie`. KALI and FERN use stock Kimi Code panels in their allocated projects. ZIMI runs a headless Kimi Code ACP worker in `spem-zimi`. OTIS and YASMIN are retired; their worktrees remain as historical files.

- **Terminal agents** (any extra Claude/Kimi) — a terminal whose cwd *is* the
  worktree; the CLI uses process cwd directly, no patch needed.

- **Two instances of one agent.** Avoid this for the Claude family: a second
  instance shares the first's session slug and the one shared memory pool, and a
  closed window leaves the process running but unreachable (a zombie). The safe
  pattern is one executor per worktree under a read-only coordinator; two VERAs in
  the single `spem-vera` tree are tolerable that way, two RUFUSes are not. COPILOT
  is emergency-only (shallow Spem depth).

- **TELE** — runs outside VS Code entirely; see Telegram channel below.

### Second instances via renamed clones (Vera; legacy Kimi CLI panels)

A window gives one native panel per extension, so a second Claude panel (Vera,
in spem-vera) needs a second *extension identity*. Vera is a renamed clone of the
Claude Code extension (`clone_vera_extension.py`): the install is copied and its
identity surface renamed to `Vera.vera-code` — `veraCode.*` config,
`vera-vscode.*` commands, `veraVSCode*`/`vera-sidebar*` views, and the global
`registerFileSystemProvider` schemes (`_claude_fs_*`, `_claude_vscode_fs_*` →
`_vera_*`). The clone inherits Claude's cwd-patch, which the rename turns into a
read of `veraCode.workDirOverride`; the window settings point that at spem-vera.
The clone must then be listed in `~/.vscode/extensions/extensions.json`
(`register_vera.py`) — VS Code ignores unregistered folders.

The rename is surgical, not global — told apart by string form:

- **Rename** (extension-only, never in URLs/API): `claudeCode` (config
  namespace), `claude-vscode.` (dotted manifest ids), `claudeVSCode` (view/panel
  ids), and the **global fs-provider schemes** `claude_vscode`/`claude_fs`. A
  shared scheme makes the clone fail to activate ("a provider for the scheme …
  is already registered").

- **Preserve** (runtime/protocol/external identity — renaming breaks auth, the
  CLI protocol, or links): **bare** `claude-vscode` (`CLAUDE_CODE_ENTRYPOINT`,
  telemetry, MCP names); the `_claude_*` IPC message types; the `claude_code_*`
  API fields; **bare** `claude-code` (`anthropics/claude-code`, the SDK); model
  names; `.claude*` paths; `api.anthropic.com`; `code.claude.com`.

**The Kimi CLI clones** used the same second-identity move as Vera, built with `clone_kimi_extension.py --target/--display` and `register_clone.py` (override `<name>.workDirOverride`). YASMIN's `spem-yasmin` 0.5.10 clone is retired. JACKIE used a clone in `spem-jackie` before her 29 September 2026 cutover to stock Kimi Code; her clone folder is retained for rollback but is no longer registered or refreshed by the Spem launcher. Zimi was the first such clone, retired by the #1121 roster split and dropped from the launcher (#1181). OTIS is retired; ZIMI now runs a headless Kimi Code ACP worker. No active Kimi CLI panel clone remains. The Zimi-specific wrapper scripts (`clone_zimi_extension.py`, `register_zimi.py`) have been deleted.

Two architectural differences from Vera. Kimi registers **no**
`registerFileSystemProvider` schemes, so there is no scheme-collision class. And
the bare brand `kimi` is **overloaded** — it is the config section *and* the CLI
binary/protocol name, and also appears in filenames (`kimi.json`/`exe`/`bat`),
URLs (`kimi.com`) and entrypoint identity (`kimi-vscode`) — so the rename is an
**explicit allow-list of VS Code ids** guarded by a preserve-landmine
count-assert, not Vera's broad string-form families. One operational quirk:
Kimi's bundled-CLI extractor shells `tar`, which under VS Code's PATH resolves to
Git's MSYS tar and misparses the `c:` drive-letter, so first launch fails to
extract the CLI; the panel clones sidestep it (as Kimi does) by spawning the
uv-installed PATH CLI via `<name>.executablePath`.

**The extraction failure, and the trap.** Three things the recurring
re-diagnosis keeps missing (it has been re-derived on 2026-07-03, 07-06 and
07-18). The extension falls back to PowerShell only when `tar` is *entirely
absent* from PATH, so any GNU tar ahead of System32's (Git Bash, GAMS) takes the
failing branch; the launching shell is irrelevant, and this was twice
mis-diagnosed as a PATH or shortcut problem. The extension **wipes `bin/kimi`
before every extraction attempt**, so hand-placing a binary there looks like it
works and is silently deleted at the next launch. And each brand reads its own
key (`kimi.executablePath`, `jackie.executablePath`, `yasmin.executablePath`),
which the clone engine renames **without carrying the value across**, so a
freshly cloned panel starts unset and fails until the key is set (in the Default
profile, plus any per-profile copy). Known-good CLI: `~/.local/bin/kimi.exe` at
1.49.0; the `archive.zip` bundled in 0.5.10 is 1.43.0, so pinning the path also
escapes the stale bundle. **Kimi extension 0.6.0 removes `kimi.executablePath`
outright** (`KIMI_CODE_HOME` is the stated successor). Upgrading YASMIN's
0.5.10 CLI clone source to 0.6+ without a cutover would break her panel;
treat that as the Item #350 migration, not a version bump.

**Legacy Kimi CLI unstick.** `killfix.py` matches a `kimi.exe` process by
its `--work-dir spem-<name>` leaf. This applied to OTIS and to ZIMI before
ZIMI's Kimi Code cutover on 28 September 2026. ZIMI now has a Node ACP
child and a `kimi_acp_adapter.py` parent; at an idle boundary, use
`kimi_wake_launcher.py restart --agents ZIMI` for a clean new session.
The CLI extension's process respawn and `killfix.py` remain the legacy
route. See their docstrings and `AGENTS-LOCAL.md` § Scripts.

A renamed clone is frozen at its build version. The Spem launcher conditionally re-patches, re-clones and registers Vera when its source extension changes, through `method-clone-vera.md` and `register_vera.py`. No active Kimi Code panel clone is refreshed; `method-clone-kimi.md` and its scripts remain as historical rollback material. (This supersedes the earlier note that a second same-agent panel was impossible.)

`register_clone` derives the source folder from the registered
`anthropic.claude-code` *entry*, not the newest folder on disk. A stuck update
can leave a newer, unregistered source folder present; keying off it repointed
the clone at the base folder and orphaned the real clone, which VS Code then
deleted on the next clean boot (the 2026-07-23 Vera-vanished incident).

### Extension patches, and why they need re-asserting

The cwd overrides are not stock features; they are small in-place patches to the
installed extensions / CLI, re-applied by idempotent, version-agnostic scripts
in `~/.local/bin` (each keeps a `.orig` backup):

- `patch_kimi_cwd.py` — Kimi's `workspaceRoot` honours `kimi.workDirOverride`
  (derives the bundle's vscode alias locally from the getter — the bundle uses
  several aliases — and aborts on a shape change).

- `patch_claude_cwd.py` — Claude honours `claudeCode.workDirOverride` at two
  injection sites (both derived from the bundle, abort-on-shape-change): the
  launch dispatch, and the three panel-cwd constructions (session list,
  setupPanel, sidebar resolve). Both are load-bearing: launch-only made an
  override panel write sessions under the override slug while listing and
  resuming against the window-folder slug, so `/resume` showed the wrong
  sessions and the auto-resume pointer was never persisted (fixed 2026-07-07;
  Vera's clone inherits both via re-clone).

- `patch_kimi_timeout.py` — raises Kimi CLI's hard-coded foreground
  shell-timeout cap from 300s to 24h in the live uv tools install. It checks
  any retained UV cache copies second; `--check` reports without writing.

- `patch_kimi_resume.py`: injects a newest-session lookup into the Kimi panel
  Session constructor's id fallback, so a panel can resume its latest session
  instead of generating a fresh id. Its reach is narrower than it looks; see
  Item #381.
- `patch_kimi_midturn_queue.py`: keeps a prompt delivered through the Kimi CLI
  panel's host bridge during an active turn queued for that turn to finish.
  The launcher runs it before the doorbell patch; reversing that order can
  restore a silent prompt loss.

- `patch_kimi_doorbell.py`: injects a namespaced `submitPrompt` command
  (`kimi.submitPrompt`, `jackie.submitPrompt`, `yasmin.submitPrompt`) into each
  Kimi CLI 0.5.x panel bundle's command handlers, so tooling can deliver a
  prompt by command instead of driving its UI (Item #1294). The butler
  (`spem.spem-butler`) is the caller; its allowlist admits the three namespaces
  by prefix.

- `patch_diagnostics_noshow.py`: neutralises the unconditional
  `outputChannel.show()` in the diagnostics-mcp extension's `activate()`, which
  otherwise force-opens the VS Code bottom panel at every window start.

The panel patches live in the Kimi CLI 0.5.x VS Code extension directories;
the timeout patch targets the live uv tools install (cache copies second).
**Extension and Kimi CLI updates can replace these files**, so re-run the
patches after an update. Kimi Code 0.6+ bundles are outside the CLI patch globs.
These five Kimi CLI patch scripts offer `--check` for a read-only status report.
The `Spem` launcher (`~/.local/bin/spem-launch.ps1`) re-asserts the patch scripts before
opening the window, repoints the PATH Claude CLI (`claude.exe`) to the newest
`claude update` download (`repoint_claude_cli.py`, Item #1174; `claude update`
never repoints the static PATH copy itself, and the target must be
`claude.exe`, since a bare `claude` is invisible to PowerShell's PATHEXT
resolution), shows a component-version table, and conditionally refreshes the
renamed Vera clone only; Kimi CLI clone refresh is retired.
The patch *technique* is durable; the patched files are disposable.

**A write to one of these scripts is the go-live.** The launcher re-asserts them
every run, so a patch script in `~/.local/bin` reaches the live bundles at the
next launch with no further decision. Stage patch work in `temp/`, and treat a
write to any launcher-re-asserted patch script, new file or edit, as the go-live
act, named in the handback. Note the two objects a brief can conflate: "temp
copies only" usually means the **bundles being patched**, and does not stage the
**patch script** itself. Nothing enforces this mechanically; it buys only that
going live is explicit rather than a side effect of the next launch (Item #1384,
after an edit to `patch_kimi_resume.py` auto-applied on 2026-07-17 and took both
Kimi panels down).

### cwd is reliable; the environment is not

The patches inject the agent's **cwd** (its worktree), not its environment. An
agent's tool-spawned shells therefore sit in the right worktree, but do **not**
reliably inherit per-worktree environment variables: a non-interactive shell may
not source a profile, and nothing in the launch exports them. The consequence
for any per-worktree configuration is a rule: **key it off the worktree's
location on disk** (cwd, or a file resolved relative to a module via
`import.meta.url`), never off an environment variable a launch step was assumed
to have set. The dev/preview port offset is the worked example: `worktree-ports.ts` prefers
`SPEM_PORT_OFFSET`, but because that variable is not reliably delivered to
programmatically-spawned processes it falls back to a gitignored
`.worktree-offset` file found by walking up from the module's own location
(`import.meta.url`), not `process.cwd()`, to the worktree root (the directory
holding `.git`, a directory in the main checkout or a file in a linked
worktree), with a filesystem-root backstop giving offset 0 for any checkout
that is not a git tree. This is
[#620](https://github.com/wainwmr/spem-player/issues/620), superseding the
module-relative single-file read of
[#456](https://github.com/wainwmr/spem-player/issues/456).

**Keying off the location is not the same as reading a name out of it**
(Item #1465). The busy-flag hook derived the agent from its folder
(`spem-claude` -> `CLAUDE`), which is correct only while a worktree's name
still spells its occupant's; it stopped being correct when CLAUDE became
RUFUS and KIMI became OTIS, and the folders were deliberately not renamed.
The location stays the key, and a generated map does the translating:
`roster_store.write_map` writes `~/.local/share/agents/agent-dirs.map`, one
`<lower-cased basename>|<NAME>` line per directory, rewritten on every
`upsert_agent` and `retire` so it is derived rather than maintained, with a
`roster_store.py write-map` verb and a launcher call as belt and braces.
`busy_flag_hook.sh` reads it with shell builtins, keeping the fork-free
property #1157 exists for.

Two things a reader would otherwise re-derive wrongly. **The key is the
basename, not the full path**, because Git Bash reports `$PWD` as
`/c/Users/...` where the roster records `C:/Users/...`, and converting
between them is not something a hook on every tool call can afford. And **a
directory two or more agents share is deliberately absent from the map** (the
four Attenuate agents), so the fork-free path answers only where the answer is
unique; anything else falls through to `busy_flag.py`, which has the hook
payload's session identifiers to tell them apart. That omission is
`find_by_path`'s fail-on-ambiguity rule, materialised for a reader that cannot
call it. Since 2026-08-21 the map also carries **family-qualified rows**
(`<family>:<basename>|<NAME>`) wherever one family holds exactly one agent in
a directory, shared or not: a family-aware reader (`turn_heartbeat_hook.sh`
with its `$1`, `codex_turn_heartbeat.py`) resolves through them, while an
exact-match reader (`busy_flag_hook.sh`) never sees them, a basename being
unable to contain a colon. Plain-row omission for shared directories is
unchanged.

### Per-worktree Claude config (auto-memory, plugins, permissions)

Each Claude-family worktree carries its own `.claude/settings.json` (git-ignored,
local-only). All set `autoMemoryDirectory` to the one shared pool
(`~/.claude/projects/c--Users-Andrew-Spem/memory`), so Claude's auto-memory
**converges** there rather than fragmenting across the per-cwd session slugs each
worktree would otherwise generate. `spem-tele` additionally enables the Telegram
plugin and `bypassPermissions` (see § Telegram channel).

These files are local-only but **are** backed up: `sync_tools` copies each
worktree's `settings.json` to `windows/claude-settings/<worktree>.json` in
spem-tools (only `settings.json`, not the rest of `.claude/`), so a lost worktree
config is restored from there.

The `env` block supplies Claude Code and its tool-spawned shells. On
2.1.266, edits also reach subprocesses of an already-running session, as
measured below. When an internal harness feature reads its variable is a
separate question; live subprocess delivery does not establish that timing. Two are load-bearing, so a new environment must replicate them:

- `BASH_DEFAULT_TIMEOUT_MS=300000` (global, so RUFUS/VERA/SAURON inherit it)
  makes the >=300s `lock.py`-claim floor automatic; the harness default is
  120000 (2 min).

- `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` (global, also repeated in `spem-tele`) forces
  the full 1M auto-compact window, overriding a sticky server-side experiment
  that otherwise pins a session to ~500k (it hit TELE around 30 Jun 2026). It
  is the top-priority window source, so it wins; set it wherever the ~500k cap
  appears. (context.py reports against the session's real auto-compact
  window, resolved env, then settings, then model default, naming the
  denominator and its source on the face; #1155.)

**`env` blocks MERGE across scopes on Claude 2.1.266.** Measured
2026-09-09: a throwaway variable added to the GLOBAL block only, while
`spem-tele` held its own `env` block without it, appeared in that session's Bash
subprocess at once (the probe was then removed). The same session carries
`CLAUDE_CODE_ENABLE_TODO_TOOLS`, which is global-only and in neither the project
block, `settings.local.json`, the Windows environment, nor the launcher. So a
global variable does reach a worktree that has its own block.

This section previously said the opposite, audited 2026-07-01 (Item #1154): that
a per-worktree block shadows the global one entirely, so `spem-tele` repeats
`BASH_DEFAULT_TIMEOUT_MS` for that reason. That repetition is now harmless
duplication rather than a load-bearing workaround.

IRIS's job-402 settings audit on 2026-09-09 found `env` blocks in
`~/.claude/settings.json` and `~/Spem/spem-tele/.claude/settings.json` only
within the audited user/project/roster scope. This identifies the relevant
files; TELE's probe establishes their merge behaviour. A global-only setting
therefore reaches TELE as well. No repeat of the settled 2.1.266 probe is
needed; reassess if a later version or contrary observation warrants it.
The July replacement claim is superseded, not proof of when behaviour changed.

### Reading diagnostics (the Problems tab)

Copilot reads VS Code diagnostics in process. Claude Code receives diagnostics through its extension. The Spem window runs `diagnostics-mcp-server` on port 3846; a second window needs another port. The former Kimi CLI read diagnostics through MCP. Check the current Kimi Code panel's diagnostics route before documenting it as equivalent.

### Telegram channel (TELE)

The Telegram bot allows exactly **one `getUpdates` consumer per token**; the
plugin enforces it by having each new poller evict the previous one. To keep
ownership stable the plugin is enabled **only** in
`spem-tele/.claude/settings.json` (not at user level), so only a session
launched there spawns the poller. TELE is that session: a Claude run outside VS
Code from the `spem-tele` worktree, started by `~/.local/bin/start-tele.ps1` — a
supervisor that restarts on crash but stops on a clean `/exit` or a
`~/.tele-stop` flag. Owning the channel needs both plugin enablement (spawns the
poller) and the `--channels` launch flag (binds inbound messages as prompts).

Operating procedure — launching, the worktree→agent map, re-applying patches
after updates — lives with the `Spem` launcher and the script headers; the
operating rules belong in AGENTS-LOCAL (Aggie's pending pass). Per-script detail
stays in the scripts.

**Inbound signal surface (#382).** The plugin `server.ts` is durably patched by
`~/.local/bin/reinject_telegram_replyto.py` (re-applied each launch, since the
plugin cache is wiped on update) to surface what the stock plugin drops:
quote-replies, edits, message entities, reactions (`message_reaction`), forwards
(`forward_origin`), albums (`media_group_id`), `via_bot`/`author_signature`,
membership changes (`my_chat_member`, `chat_member`), aggregate reaction counts
(`message_reaction_count`), and the otherwise-dropped message types (location,
contact, poll, venue, dice, animation). `test_reinject_telegram_replyto.py`
guards the patch chain. Two TELE-side companions extend it. **Voice
transcription** (`~/.local/bin/transcribe.py`, faster-whisper, local and offline)
turns inbound voice notes into text. The **session-join sidecar**
(`~/.local/bin/telegram_sidecar.py`, run by a per-worktree Stop hook) stamps each
logged message `(chat_id, message_id)` with TELE's session uuid, turn, and
context-% into the channel's `logs/session-sidecar.jsonl`.

---

## Background components: control & lifecycle

Long-running or always-on components, with the one thing the detailed sections
above tend to omit: how to turn it on and off, and what happens at startup and
shutdown. Each entry is the control surface only; the mechanism lives in the
linked section.

### Background-task registry + reaper

The lifecycle layer over the components below. Agent-launched processes with stable handles register in `~/.local/share/agents/bgtasks.json` through `bgtask.py` and are reaped at boot when orphaned or over their limits. Harness Monitors appear in the inventory for discovery but remain harness-owned. OS-scheduled components such as Matt and Argus are controlled through Task Scheduler and sit outside the registry. The reaper also checks known unregistered strays by specific command signature; it does not own their normal lifecycle.

The load-bearing reaper rule: **the pattern backstop never kills a registered
pid** -- it culls only unregistered strays by specific command-line signature, or
it would kill live tasks whose own loops resemble one. A signature may set
`orphan_only`, which ANDs a fourth condition onto the cull: the stray's parent
must be dead. Age cannot judge a process that is long-lived by design, because a
working agent's MCP tool server looks exactly like an abandoned one; orphanhood
can, because a dead parent means a dead stdio pipe and nobody left to serve. The
test fails safe -- an absent or recycled parent pid reads as alive, sparing the
process -- so its errors cost a surviving stray, never a killed server. Added
after 204 leaked MCP servers exhausted the Windows commit charge and broke a boot
mid-step (2026-07-08). **Harness Monitors are OUT**
(like Argus and any OS-scheduled task): a harness Monitor has no stable handle --
its `<AGENT>.monitor.pid` is ephemeral and even recycles (measured dead, then
alive), and the Claude Code harness owns its lifecycle via a task id bgtask cannot
invoke. bgtask therefore covers only stable-handle tasks (ACP `.session`+pid,
pollers, `run` loops). The Monitor singleton is instead a content **generation
token** (the Argus pattern; #463 follow-on, replacing the unreliable kill-by-pid
`<AGENT>.monitor.pid` guard), and `bgtask ls` folds the per-agent monitor gen-files
in read-only so the inventory stays unified without bgtask managing what it cannot
reap. Verbs and the agent-facing rules are in `AGENTS-LOCAL.md` § Background-task
registry; the build is Item #463, adoption (ACP worker, poller) rolling out
incrementally.

### HWiNFO temp feed (`hwinfo_poll.py` + `hwinfo_watch.py`)

- **What:** the CPU package temperature and thermal-throttling readout
  behind the `spem-temp-widget` status bar. `hwinfo_poll.py` samples
  HWiNFO64's shared-memory section and publishes
  `~/.local/share/agents/hwinfo-temps.json` (15s rolling max, colour
  bands from `hwinfo-temp-bands.json`; a cannot-measure state is a muted
  dash with a `why`, never a zero).

- **On:** three scheduled tasks: the vendor's `HWiNFO` logon task (starts
  the sensor elevated), `spem-hwinfo-poll` (the sampler, every minute),
  and `spem-hwinfo-watch` (the watchdog, every minute, gated on the
  sentinel `~/.hwinfo-watch-on`, fail-safe off). The watchdog restarts a
  dead HWiNFO64 via the vendor task, and cycles the free version's 12h
  shared-memory expiry kill-first via `spem-hwinfo-kill` (a
  highest-privileges task created once, elevated): HWiNFO is
  single-instance, so a start without a kill does nothing against a live
  process.

- **Off / lifecycle:** delete `~/.hwinfo-watch-on` (restart supervision
  stops; the sensor keeps running). Liveness: `hwinfo-watch.json` and the
  poll snapshot are rewritten each firing. If the kill task is ever lost,
  recreate it elevated, or restarts degrade to the single-instance no-op.

### Matt: context telemetry poller (`agent_context_poll.py`)

- **Codex panel busy cache:** the first tick of each `spem-matt-poll`
  invocation runs `codex_panel_busy.py` with a 12s cap. It reads each registered
  Codex panel's owned webview with `codex_cdp_wake.inspect` and writes
  `~/.local/share/agents/busy/<AGENT>.panel.json` atomically. The record holds
  busy, idle or cannot-measure, the observation time, the webview target ID,
  and a session ID when the screen exposes one. The current screen exposes no
  stable session ID. Inspection treats the Stop control and the Queue or Steer
  follow-up control as busy, since composer text replaces Stop while a turn runs.
  `is_busy.py` accepts a measured record for under 180s;
  missing, stale and failed records return `panel-unmeasured`. The Dashboard
  reads only the cache; its cog shows `?` for an unmeasured panel.
- **What:** the coordinator's view of every agent's context headroom
  (see § Session continuity).

- **On:** a Windows Scheduled Task (`spem-matt-poll`) fires every 60s via a
  windowless `wscript` launcher (`~/.local/bin/matt_launch.vbs`) calling
  `~/.local/bin/matt_tick.cmd`, which invokes `scripts/matt_run.py` to supervise
  `python ~/.local/bin/agent_context_poll.py --burst 4 --interval 15`.
  The poller spaces samples from their start times and cooperatively stops at
  its 55s budget; the supervisor starts bounded process-tree cleanup when
  a poller exceeds 54s (2026-10-04, job 197). Later minute firings resume
  after cleanup; the adjacent firing can be skipped. The hidden `wscript`
  launcher waits for the supervisor to exit.

- **Off / lifecycle:** disable or delete the scheduled task. Each invocation is
  short-lived: it polls every agent, writes the telemetry snapshot only when a
  reading moves (write-on-change, #1136), stamps
  `~/.local/share/agents/matt.heartbeat`, and exits. The VS Code
  agent-context widget is read-only: it renders the snapshot and watches the
  heartbeat, but no longer starts or stops Matt. Snapshot and heartbeat
  writes use unique temporary files and retry transient Windows replacement
  locks; a failed write leaves the old complete snapshot and heartbeat, which
  age into a visible stale warning. A failed per-agent probe preserves its
  history but the Dashboard shows `?` for that agent instead of presenting
  the retained percentage as a fresh reading.

  **The widget is project-scoped, resolved once** (2026-08-12): `collect()`
  derives the project from `project_for_cwd(os.getcwd())` against the roster's
  projects table, casefolded (VS Code may hand over `c:\...` where the roster
  records `C:/...`), and passes it to both bar and tooltip. The Spem display
  remains an explicit legacy list whose JACKIE and ZIMI family labels now
  match their `kimi-code` roster rows; other projects take their display set
  from the roster. `agent_context_widget.load_bands` maps `kimi-code` to the
  one live-editable `kimi` band table (red below 8, dark green 8–18, green
  18–80, yellow 80–90, red from 90), shared by the widget and dashboard.
  The dashboard also maps the Kimi Code agent-name shade to Kimi. A family
  with no band stays muted; an agent with no measured context shows `--`.
  COPILOT has no context probe, while Codex agents have live readings.
  Because the task is OS-managed, Matt stays out of the bgtask registry.
  Boot's `matt_check.py` warns when the heartbeat is older than 180s.

### kimi_watch: coordinator runway/stall watch (`kimi_watch.py`)

- **What:** the coordinator's trouble-only watch over Kimi-family agents that
  hold a running job. It reads Matt's snapshot and `op.py job list` and emits
  only `DEAD` / `RUNWAY` / `STALL` / `WATCH BLIND` (precedence and thresholds in
  the script docstring); silence means healthy. A `RUNWAY` is second-sourced by
  a live `context.py` re-read, so the post-restart mtime flip-flop (a dead
  session read as the newest file) cannot false-warn a healthy agent.

- **On:** the coordinator arms it via the `Monitor` tool as a persistent watch;
  it is not OS-scheduled and not a boot step. It reads the jobs table by running
  `scripts/op.py` from its cwd, so a wrong cwd (or unset `KIMI_WATCH_JOBS_CWD`)
  makes it emit `WATCH BLIND` rather than watch nothing in silence.

- **Off / lifecycle:** stop the Monitor. A harness Monitor is not in the bgtask
  registry (the harness owns its lifecycle), like the other harness watches.

### Turn heartbeat (`is_busy.py` + `busy/<AGENT>.heartbeat`)

- **What:** an event-sourced "in a turn right now" signal beside the
  turn-boundary busy flag (#1157), the Codex extension working-indicator
  lesson (Andrew, 2026-08-21). A fresh heartbeat (within
  `HEARTBEAT_FRESH_S`, 120s) alone reports busy with source `heartbeat`,
  and on the hook-flag path it outranks the stall verdict: an old busy flag
  with a fresh heartbeat is a long live turn, proven rather than inferred.
  Stale or absent never downgrades anything; every `is_busy()` result
  carries a `heartbeat` field (fresh / stale / none).
- **Writers:** `kimi_acp_adapter.py` stamps on every ACP `session/update`,
  throttled to one write per 2s (headless Kimi workers);
  `turn_heartbeat_hook.sh` on PostToolUse for both CLI-panel families (Kimi
  via `~/.kimi/config.toml`; Claude via `~/.claude/settings.json`, matcher
  `*`, `bash .../turn_heartbeat_hook.sh claude`, timeout 5, added
  2026-08-21), fork-free on the common path;
  `codex_turn_heartbeat.py` for Codex panels (`~/.codex/hooks.json`),
  map-first with a roster-subprocess fallback. A directory absent from
  `agent-dirs.map` is a silent no-op, and a shared directory now carries a
  family-qualified row (`claude:attenuate|DEBBIE`) wherever one family
  holds exactly one agent there: the hook takes the family as `$1`,
  prefers that row and falls back to the plain one, so a sole family
  occupant of a shared directory heartbeats where it used to get nothing.
  A session-start ACP push can stamp once outside a turn; bounded to under
  120s of false-fresh at startup, never a streaming false signal.
- **Sibling fix (2026-08-21):** `~/.kimi/config.toml` now registers
  StopFailure -> `busy_flag_hook.sh idle`; before it, a failed turn could
  leave the busy flag set forever.
- **Watch item:** no `needsAttention` analogue exists in the Kimi or Claude
  drivers; look for one when either driver is next updated.
- **Lifecycle:** no scheduler; the files appear with the writers. A running
  panel picks up the PostToolUse registration at its next session start, not
  mid-session.

### Usage widget (`spem-usage-widget` VS Code extension)

- **What:** the status-bar quota display polling `usage_limits.py` (see § Usage
  monitoring).

- **On / off:** VS Code extension enable/disable; `spemUsage.*` settings.
- **Lifecycle:** activates `onStartupFinished`, dies with the window. Read-only,
  no shared state.

### The pulse (RUN-state reading, `run_pulse.py` + `pulse_wake.py`)

THE PULSE is a **calculated wake, not a ticker** (Andrew, 2026-09-03).
`run_pulse.py` reads the RUN PLAN's step statuses, the jobs table's fresh and
running rows, every CLI family's burn through `burn_gate.family_report`, each
Claude's live model, and how long TELE has gone without messaging Andrew, and
prints one directive line. TELE runs it when the wake fires, and acts on the
line.

`pulse_wake.py` owns when that is. `arm` computes the due time, four hours after
TELE's last message to Andrew or, with `--reset <family>`, at that family's
5-hour reset, and persists it to `~/.local/share/agents/tele-pulse-due.json`, so
a reboot re-arms from the file rather than losing the appointment. `status` says
what is armed and whether the moment has passed. The wake itself is a one-shot
sleep run under a `Monitor` (`method-boot` step 14): the Bash tool caps any call
at ten minutes, so a four-hour sleep in it is killed before it fires. Since Claude
Code 2.1.271 a Monitor ends at its deadline, thirty minutes at most, so the wake
is armed at that maximum and armed again on each expiry notice until the due time
arrives. Every message TELE sends Andrew re-arms it, which is the whole mechanism.

Kill switch: `~/.tele-pulse-off` (present means stop), the opposite polarity to
Argus's `~/.tele-sweep-on` because the pulse only reads and reports.

**Retired, 2026-09-03:** the five-minute ticker `spem-pulse`
(`pulse_launch.vbs` -> `pulse_tick.cmd` -> `run_pulse.py --tick`), its
edge-counter `~/.local/share/agents/pulse-trigger` and its reading file
`~/.local/share/agents/pulse-due.json`. The scheduled task is disabled and the
files are kept for the record, so a counter that has not moved since
3 September is expected, not a fault. Do not arm a watch on it.

`burn_gate.py` is the same reading asked about one agent, and
`dispatch_jobs.record_dispatch` calls it at the record seam. The weekly margin
is the pace line minus usage. PREFER (at least +10 points), ALLOW and AVOID
(a family over its line while another runnable family is under) all exit zero;
AVOID names a better-margin alternative but does not refuse the record. A spent
window or Kimi month is PAUSE, an unreadable required window is BLIND, and a
five-hour throttle is THROTTLE; these still refuse. The first twelve hours of
a week have no weekly preference score. Every line ends with all families
ranked by weekly margin, marking an unmeasured family rather than using zero.
`run_pulse.py` uses that ranking in its directive line. The JSON form carries
per-family window margins, hours left, projection, and the flat-out-rate state.
`usage_limits.py` also records successful weekly and five-hour samples in
`~/.local/share/agents/NORA-burn-gate-job198-usage-history.jsonl`, no more
than once per five minutes per family and window. It retains four weeks plus
five hours, pruning older samples and bounding the row count. Failed, stale
and last-known cached rows do not enter the file. The burn gate reads the
largest rise in weekly used percentage over a complete five-hour span inside
one reset, divided by five points per hour; a reset, decline or gap longer
than fifteen minutes splits a span. It requires at least 21 samples across a
five-hour span. [KE]'s surplus notice starts when hours left are at most twice
the hours needed at that measured rate and reports points that would expire
even flat out. Until enough history accrues, the line names the unmeasured
rate and falls back to a notice at 24 hours left.

**Codex is the exception while a usage-reset card is in hand** (Andrew, 2026-09-09):
`codex_reset_cards.py refresh` writes `~/.local/share/agents/codex-reset-cards.json`
(the count from the usage endpoint, each card's expiry from the ChatGPT Usage settings
page through the 9221 Chrome, every read dumped beside it), and with `available_count > 0`
the gate holds Codex to its weekly ceiling only while the card applies; the line
names the count and the oldest expiry, and `run_pulse.py` names a card within seven days
of expiring. Playing a card moves the week's end (verified 2026-09-10). `--force` overrides,
logging the verdict. This closes the 2026-09-03 failure, where Kimi refused
every call from 04:16 on its weekly limit and jobs kept being recorded into it
for six hours because the usage reader rendered an expired access token and a
real refusal identically (`--` / `stale`). `usage_limits.py` now refreshes
Kimi's token with the CLI's own grant and reports a dead login as `unreadable`.

### Render lag and generation rate (`render_lag.py`, `genrate.py`, `spem-rate-widget`)

- **What:** how far each panel's DISPLAY trails the agent feeding it, plus how fast
  the agents are generating (Item #1304, out of #500). A panel's webview does work
  proportional to the whole transcript already on screen for every chunk it
  receives, so a long session falls behind: measured at ~2s in a fresh chat and
  163s in a 19-hour one, still drawing nearly three minutes after the agent had
  gone idle. So a stalled-looking panel is weak evidence about the agent behind it:
  it is usually a finished agent and a slow renderer. Judge liveness from the
  agent's own log (`recover_extract.py --thinking`), not from the display. The
  `killfix.py` entry in `AGENTS-LOCAL` makes the neighbouring point, that a
  hung-looking Kimi may instead be mid-think.

  The claim is deliberately narrow: **display stillness is not evidence of agent
  stillness.** The panel is not off limits, and this tool reads it. This makes that
  lag a number instead of a feeling.

- **The pieces:** `render_lag.py` reads each panel's rendered text over the Chrome
  DevTools protocol (VS Code is Electron, and `spem-launch.ps1` opens it with
  `--remote-debugging-port=9222`). **The flag takes effect on a cold start only**:
  with any VS Code process already running, the `code` shim forwards to it and a
  process-level Chromium flag is dropped without error. That silence read as a
  platform regression for four days (Item #1349 concluded a VS Code update had
  disabled remote debugging; it had not), so the launcher now warns on a warm
  start and reports whether the port actually bound. Attaching to a webview also
  needs the client's `Origin` header suppressed, or Chromium refuses the
  WebSocket handshake with a 403. It publishes
  `~/.local/share/agents/render-lag.json`. The generation-rate colour bands live in
  `~/.local/share/agents/agent-rate-bands.json` (hand-maintained config; nothing
  publishes it). `agent_rate_widget.py`
  presents both, and the `spem-rate-widget` VS Code extension paints them in the
  status bar.

- **On:** a Windows Scheduled Task (`spem-render-lag-poll`) fires every 60s via a
  windowless `wscript` launcher (`~/.local/bin/render_lag_launch.vbs`) calling
  `~/.local/bin/render_lag_tick.cmd`, which invokes
  `python ~/.local/bin/render_lag.py --burst 6 --interval 10` once per firing (no
  `--loop`): a six-sample burst, ten seconds apart, short-lived and OS-scheduled
  like Matt (2026-07-13; the burst added 2026-07-14, Item #1304). The burst sleep
  is **cadence-based** (the interval minus the sample's own cost, as in Matt's
  daemon loop), not a fixed sleep: a live sample costs about 2.5s, so a fixed 10s
  sleep stretches six samples to about 62s and the 55s budget guard clips the
  sixth.

- **The snapshot** (`~/.local/share/agents/render-lag.json`) carries the newest
  reading in the flat `claude` / `kimi` keys, plus `history` (samples
  `{at, claude, kimi}`, pruned to the 180s window, capped at 100 entries, and
  persisted **across** invocations, since one burst spans only ~50s of a 3-minute
  window) and `max_3m` (`{claude, kimi}`: the maximum over the **measurable**
  samples in that window). **The widget paints `max_3m`, not the newest reading.**
  The lag spikes and drains within seconds, so a once-a-minute instantaneous
  sample lands in the troughs and reads 0.0 while the display is genuinely half a
  minute behind (proved live on VERA's panel, 2026-07-13: her messages surfaced 3s,
  30s and 7s after she wrote them while the widget read 0.0 throughout). A null
  maximum means CANNOT MEASURE and renders as a dash; it is never 0.

- **Off / lifecycle:** disable or delete the scheduled task. Because it is
  OS-managed it survives a reboot and stays out of the bgtask registry (like Matt
  and Argus); the resident bgtask (`sauron-render-lag-poller-1304`) was retired
  2026-07-13 once the task was proven writing unattended (Item #1304, job #72),
  so the reboot gap this entry recorded is CLOSED. Liveness is the freshness of
  the snapshot's `at` (rewritten every firing, like Argus's sweep-due.json);
  unlike Matt there is no boot heartbeat check on it yet.

- **Reading it honestly:** a shut DevTools port, and an open port with no matching
  webview target, are different failures and are not the same as a zero. Both are
  "cannot measure"; the snapshot's `why` field says which. A code change takes
  effect on the next 60s firing, since each invocation is a fresh process.

### CPU temperature feed (hwinfo_poll.py + spem-temp-widget)

- **What:** a status-bar CPU Package temperature readout (15s rolling max)
  with a thermal-throttling override, fed from the HWiNFO64 shared-memory
  interface (SM2). `hwinfo_poll.py` samples SM2, keeps the rolling window in
  `~/.local/share/agents/hwinfo-temps.json`, and computes all presentation
  (text, colour, tooltip) there; thresholds live in
  `~/.local/share/agents/hwinfo-temp-bands.json` (same shape as
  agent-rate-bands.json; red is a throttle override, not a band). The
  `spem-temp-widget` extension re-reads the file every 15s and paints one
  LEFT segment (priority 990, right of the rate widget's tail).
- **On:** the scheduled task `spem-hwinfo-poll` fires every 60s via
  `hwinfo_poll_launch.vbs` -> `hwinfo_poll_tick.cmd`, a burst of 18 samples
  at 3s spacing (HWiNFO's own poll is 2s, so faster buys nothing; one
  python spawn per minute). Requires HWiNFO64 running with SensorsSM=1; the
  free version expires the share 12h after each start.
- **Off / lifecycle:** disable or delete the task. Cannot-measure (no
  HWiNFO, expired share, stale window) renders a muted dash with a `why`,
  never a green zero. Short-lived per firing, so it stays out of the bgtask
  registry (like Matt and Argus).

### HWiNFO watchdog (hwinfo_watch.py)

- **What:** keeps the sensor feed alive so the temp readout needs no manual
  restarts. Each firing: HWiNFO64.EXE missing -> restart via the vendor's
  elevated logon task (`schtasks /run /tn HWiNFO`, no UAC); SM2 absent for
  three consecutive checks (the 12h expiry) -> the same restart. State and
  heartbeat: `~/.local/share/agents/hwinfo-watch.json`.
- **On/off:** the sentinel `~/.hwinfo-watch-on` (fail-safe off), the
  set-once switch: it is a file and the task is machine-registered, so both
  states survive reboots. The tick wrapper gates on it (no python spawn when
  off); the script re-checks it.
- **Lifecycle:** the scheduled task `spem-hwinfo-watch` fires every 60s
  (windowless launcher, same as Matt). Deleting the sentinel makes a manual
  HWiNFO stop stick.

### The butler (`spem.spem-butler`)

- **What:** a small installed VS Code extension that executes allowlisted
  commands on behalf of local tooling, so an agent outside a window can drive a
  panel inside one. Agents append JSONL lines to
  `~/.local/share/agents/butler/<windowKey>.jsonl`
  (`{"token":"...","command":"...","args":[]}`); it polls, runs each new line via
  `vscode.commands.executeCommand`, and appends the outcome to
  `<windowKey>.results.jsonl`. `windowKey` is the basename of the window's first
  workspace folder. Built under Item #1294 as the panel-restart channel; the
  The butler was built for panel restart and previously delivered the Kimi CLI `<ns>.submitPrompt` wake to YASMIN. That panel wake route retired with YASMIN; current Kimi Code panels use CDP. See § Wake channel, Panel push.

- **A result is NOT delivery.** `executeCommand` resolving means the command
  function returned, nothing more. Confirm at the destination (the target's own
  log). See `AGENTS-LOCAL.md` § Driving a panel through the butler.

- **The butler reaches the HOST; it cannot drive the webview.** The extension
  broadcasts only `focusInput`, `insertMention`, `newConversation` and
  `rollbackInput`, so anything the webview owns (session selection above all) is
  out of reach. A prompt can therefore land in the host's session while the panel
  on screen shows an empty conversation: delivered and invisible, which for a
  wake channel is barely better than not delivered (measured 2026-07-21).

- **The other half is CDP.** `~/.local/bin/panel_drive.py` attaches to a panel's
  webview and drives its DOM (open History, select a session), which is the only
  route to the parts the host cannot reach. `~/.local/bin/butler.py` is the queue
  client, and `panel_drive.deliver_and_show` composes the two: butler delivers,
  CDP makes the display follow. CDP requires the debug port, so the cold-start
  rule under § Render lag applies.

- **On:** installed as an extension, activation `onStartupFinished`; it writes
  `<windowKey>.hello.json` (windowKey, pid, since) on activate. **The live copy
  is `~/.vscode/extensions/spem.spem-butler-0.1.0/`.**
  `~/.local/share/spem-butler/` is the source, and the launcher now deploys it:
  `deploy_butler.py` sits in `spem-launch.ps1`'s patch loop and copies each
  runtime file (test files excluded) whose bytes differ into the installed
  extension, so a source edit goes live at the next launch, exactly like the
  patch scripts (Item #1426, closed; the gap cost #1417 a hand-copy on 2026-07-22). Liveness is that
  pid, checked with `tasklist`, since Git Bash `ps` cannot see Windows processes.
  Allowlist: `spemButler.allowPrefixes`, matched by prefix, defaulting to the
  Claude/Vera/Kimi-family namespaces plus `spem` and
  `workbench.action.reloadWindow`.

- **Off / lifecycle:** disable the extension, or empty the allowlist. The
  consumed byte `offset` persists in `<windowKey>.state.json`, so a reload does
  not re-run old lines. Dies with its window; nothing restarts it.

- **Queue protocol (Item #1417, decision 1A).** Correlation is a
  writer-generated `token`, and the butler tracks its own position as a byte
  `offset`, reading only the unread tail. Ids used to be allocated by writers
  from a shared `lastId`, which two writers could pick at once, so the loser's
  command was dropped silently; a token needs no allocation, so nothing races.
  A legacy `{"id":N}` record is still honoured.

  Two things a reader would otherwise re-derive wrongly. The offset is
  committed **before** the command runs, alongside an `inFlight` marker, so an
  interrupted command is reported rather than repeated: persisting after the
  call instead would make `workbench.action.reloadWindow`, which is in the
  default allowlist, re-execute itself on every restart forever. And the queue
  is **not truncated**, deliberately: the offset makes growth cost disk alone
  (~115 KB/day), while a reclamation scheme has to race an appending writer
  unless every writer coordinates through a lock, which is a cost that saving
  does not justify today.

  One queue still serves every panel in a window (there is no per-panel hello
  file). The loop is an injectable core tested under `node --test`
  (`extension.test.js`, 15 cases, plus mutation controls).

### TELE and its supervisor (`start-tele.ps1`)

- **What:** the always-on agent owning the Telegram channel, run by a restart
  supervisor (see § Telegram channel).

- **On:** run `start-tele.ps1` (or its Startup-folder shortcut).
- **Off:** `/exit` inside TELE, or create `~/.tele-stop` and let it exit; either
  stops the supervisor. A crash auto-restarts after 3s.

- **Auto-boot on restart:** each (re)start seeds the boot prompt as the
  session's first turn (the `-- "Welcome back. Load method-boot ..."`
  argument on the `claude.exe` launch), so an unattended restart (a crash, or
  a self-kill of the `claude.exe` PID) re-boots itself rather than sitting
  idle until a message arrives. The supervisor is a separate `pwsh` process
  that survives the kill and relaunches; a clean `/exit` or `~/.tele-stop`
  stops it instead.

- **Lifecycle:** `~/.tele-stop` is the deliberate full stop. A `/loop` TELE runs
  is session-bound and does **not** survive a restart.

### Wake channel (`wake.py`, #1086 D1)

The per-consumer doorbell that closes the jobs cutover's manual-detection gap:
a producer rings, a consumer's always-on Monitor wakes it to check its sources.

- **What:** a content-counter doorbell file per consumer at
  `~/.local/share/agents/wake/<AGENT>` (a decimal integer incremented on each
  ring). `wake.py bump <agent>` is the producer API; the first producer hook is
  `op.py job record` (recording a job for B rings B's doorbell). Doorbell-only:
  the counter is the whole payload, job detail stays in the jobs row, and rings
  coalesce. The path + integer format is the shared contract every consumer
  adapter watches; only the watch primitive differs per family (consumers whose
  `wake-via-monitor` says so arm the `Monitor` tool -- TELE today; Kimi via the
  `kimi acp` adapter, #1099), and the panels on the CDP pushes below do not
  watch at all.

- **On (the boot-arm):** a consumer arms an always-on Monitor on its own doorbell
  (its content, not mtime; the Argus pattern, #562 / #602) with handler
  `op.py job check <self>`, re-armed every boot because a Monitor is
  session-bound -- exactly TELE's sweep-Monitor pattern. **`method-boot` step 16
  arms it** for every consumer whose `wake-via-monitor` capability says so
  (TELE; Claude panels no longer, woken by the typed push below, [OX],
  3 October 2026; Item #1102); a headless Kimi consumer is armed externally by
  the #1099 `kimi acp` launcher. The executor drill (`AGENTS-LOCAL.md` § Working a dispatched
  job) carries the same, with a manual `op.py job check` fallback.

- **Claude panel push (`claude-cdp`, [OX], 3 October 2026).** DEBBIE, MAURA,
  PIP, RUFUS, SAURON and VERA are typed the standard wake line over the VS Code debugging
  port at ring, with no idle gate. `claude_cdp_wake.py` resolves the
  roster-owned window by its parent workspace and selects the sole
  `extensionId=Anthropic.claude-code` webview, requires the `Message input`
  composer and an empty or self-recorded box, and measures OS focus around the
  send (a change fails it). An idle panel raises a normal user message; a busy
  panel absorbs the line into its running turn (`queued_command` removed
  `absorbed_mid_turn`) and acts on it as the turn concludes, so a very long
  turn holds the wake until then. Proved on PIP (job 24): idle, busy and ring
  paths, no focus theft.

- **Historical Kimi CLI panel push (`butler`, #1410).** YASMIN's former panel used `wake-mechanism: butler`. It had no process watching its doorbell, so `wake_adapters.deliver_wake` appended `yasmin.submitPrompt` to the butler queue at ring. A shut panel window did not fail the ring; the v5 busy gate refused a busy panel, and boot step 17 caught a dropped push. This route was verified on JACKIE and YASMIN while both used CLI clones (2026-07-23). YASMIN is retired; current Kimi Code panels use the CDP route below.

- **Kimi Code panel push (`kimi-code-cdp`, #350).** KALI, FERN and JACKIE
  use stock 0.8.1 panels with no `submitPrompt` command. At ring,
  `wake_adapters.deliver_wake` calls `kimi_code_cdp_wake.py`, which resolves
  each panel's roster-owned window by its parent workspace and selects the
  sole `extensionId=moonshot-ai.kimi-code` webview there. It requires a visible
  agent fingerprint, an empty composer, and agreement between the native
  wire's turn boundary and that agent's busy hook before typing. JACKIE's
  runtime cwd is the Spem window folder `spem-copilot`; her product worktree
  remains `spem-jackie`. The shared `kali_code_panel_hook.py` binds Code panel
  sessions by native workspace, despite its original filename. A busy,
  temporarily unreadable or loading panel gets one replaceable `bgtask` waiter
  (two-second polls, ten-minute limit); a later ring replaces the earlier
  waiter and the next wake checks the durable inbox. Refusals print a reason
  to stderr or the task log. The target is resolved again after a window
  reload; a blank or wrongly bound panel fails the fingerprint guard and its
  fresh jobs remain for boot step 17. KALI's idle and busy retry paths were
  proved by jobs 14 and 15 on 28 September 2026; JACKIE's by jobs 143 and
  144 on 29 September, with no manual poke after any job was recorded.

- **Singleton + cold-inbox (the monitor mechanism, #1125 follow-on; TELE today).** The Monitor
  survives a `/clear` (which resets context, not background tasks), so a naive
  re-arm would stack duplicates. The watch command is **singleton-safe** via a
  content **generation token** (the Argus pattern, #1137 -- the same mechanism
  as `method-boot` step 16 -- retiring the unreliable kill-by-pid
  `<doorbell>.monitor.pid` guard): on arm it bumps `<doorbell>.monitor.gen`, and
  each loop carries the generation it armed with and exits the moment it reads a
  newer one. A fresh re-arm bumps the token and the older survivor
  self-terminates -- no kill-by-pid; `bgtask ls` folds the gen-file in read-only
  as the discoverable handle. Boot also runs the handler
  once, as its own **ungated step 17** (every agent, whatever its wake mechanism),
  because a ring with no live watcher is lost -- so a job rung while the agent was
  down (crash/panel-kill/between sessions) is caught, not lost. It sat inside the
  Monitor-arm step until 2026-07-14, gated on `wake-via-monitor`, so the agents that
  skipped it were exactly those with no wake mechanism to fall back on (the
  interactive Kimi panels, and Copilot) -- the ones for which it was load-bearing.

- **Resume/liveness re-arm (Claude-family Monitor consumers, #1169; TELE today).** A `/clear` keeps the Monitor alive (the gen token above dedups the re-arm), but a **process teardown** (reload / restart / dormancy) kills it and a resume does not re-run boot, so it stays dead and a job rung meanwhile is missed (#1159). Three triggers re-arm + drain: the harness `stopped` task-notification (primary, behavioural -- `AGENTS-LOCAL.md` § Working a dispatched job), a `SessionStart(resume)` hook, and a `UserPromptSubmit` liveness backstop. A shell hook cannot arm the harness Monitor (that is an agent tool-call), so the two hooks (`wake_rearm_hook.py`) only drain the inbox and inject an `additionalContext` telling the agent to re-arm. The `UserPromptSubmit` one gates on a **heartbeat** the watch loop stamps each tick (`<doorbell>.monitor.heartbeat`) and no-ops while it is fresh (a fork-free shell pre-check, `wake_rearm_precheck.sh`, does the freshness compare so the common per-prompt path spawns no Python, invoking `wake_rearm_hook.py` only when the heartbeat is stale; the #1169 trigger-3 cost fix) -- the gen token cannot signal liveness (a dead loop never changes it). Registered `SessionStart` globally, `UserPromptSubmit` per Claude-monitor worktree; Claude hooks merge additively across scopes, so a project block never drops the global one.

- **Kimi worker control (#1102).** The headless `kimi acp` worker is a separate
  process from the VS Code panel sharing one session hash dir. The adapter
  publishes its session uuid to a marker (`<AGENT>.session`, beside the doorbell;
  stale when its `.pid` is dead); session resolution prefers the live marker so
  `context.py`/Matt track the worker, not the panel, across restarts
  (`wake_marker.py`; see Session file locations). Two refresh levers: **soft** --
  `op.py job refresh <AGENT>` (or launcher `refresh`) queues a `/compact` the live
  adapter injects on its next wake (recover runway in place, same uuid; bounded,
  it drifts back toward the boot floor, near 8% for a Kimi on k3; the authority
  is `~/.local/share/agents/agent-context-bands.json`, not a figure quoted in
  prose); **hard** -- launcher `restart`
  (fresh session/uuid, a true reset; boots itself, A1). Delivery is
  **turn-synchronous**: the adapter blocks on each prompt's RESULT before
  delivering the next wake, so a wake never lands mid-turn (bumps coalesce and
  deliver when the worker is idle); a worker silent past the inactivity backstop
  (default 30 min, reset on any ACP output) is treated as hung -> loud log +
  reconnect. The doorbell watcher acknowledges a changed counter only after
  a completed wake. A reconnect failure before any ACP send leaves that ring
  pending for retry; a send with uncertain outcome is logged and held without
  automatic duplicate delivery. An unreadable counter is unmeasured, never
  zero. The soft control rides the jobs substrate (a refresh flag the adapter
  consumes on wake), not a bespoke channel. Built + reviewed (VERA + KIMI).

- **Off / lifecycle:** an unarmed consumer falls back to the manual check; the
  doorbell is durable but inert, so a ring with no live watcher is a no-op the
  next check absorbs. Out of scope so far: Argus / Telegram as producers, the
  Copilot consumer.

#### Wake-consumer contract (`wake_adapters/`, #1110)

The mechanisms above are unified behind an agent-agnostic **wake-consumer
contract** -- the *react* sibling of the session-log **Driver Contract**. The
Driver covers *reading* a log (its P4 is "read, not react"); this covers being
*woken to act* on it, so the two never overlap. A `WakeAdapter` Protocol plus a
`WakeCaps` typed capability (`~/.local/bin/wake_adapters/`), one adapter per
mechanism (`monitor`/`acp`/`butler`/`claude-cdp`/`codex-cdp`/`kimi-code-cdp`/`doorbell`/`none`), is enforced by
`test_wake_contract.py`, the wake analogue of the driver conformance test. The
capability is `wake-mechanism` (`monitor` | `acp` | `butler` | `claude-cdp` |
`codex-cdp` | `kimi-code-cdp` | `doorbell` | `none`; `sidecar` deliberately out), with the legacy
`wake-via-monitor` boolean
kept as a mapped alias (true == monitor) during migration.

`codex-cdp` is the Codex panel's hybrid path (measured 2026-08-17). At ring time
`codex_cdp_wake.py` selects exactly one webview whose URL names
`extensionId=openai.chatgpt`. It submits only when the measured `aria="Stop"`
busy signal is absent, the content-editable composer is present and its text is
empty. Zero or several targets, a busy panel, a dirty composer, an absent
composer, insertion mismatch, or failed input commands refuse delivery;
the durable doorbell and jobs row remain. After exact insertion readback, the
wake sends one Enter press through `panel_drive.press_enter`, the same
keyDown/char/keyUp sequence the panel poke uses (job 428, 2026-09-09).
A visible Stop, Queue or Steer control plus a new user-message anchor with
the exact wake text confirm submission within a bounded window (jobs 168,
170 and 185, 2026-10-04). An empty ProseMirror editor reports a newline in `innerText`; only its
sole marked empty paragraph with no text content counts as empty. Typed
whitespace still blocks a wake. If a confirmed wake remains in the
composer, the sender checks exact text and deletes it in one synchronous
DOM operation. If that fails, the keyboard fallback requires ten seconds
without Windows input, the exact sent line, and a matching VS Code
window. It focuses that window, clicks the composer, selects the line,
checks the selection belongs to the editor, deletes, then takes a
screenshot and reads the editor back. A failed guard leaves it untouched.
The sender checks busy again immediately before insertion. If it cannot
confirm a turn, it logs the failed check and measured busy state, checks for
a new matching user-message anchor, and clears only its exact wake draft
with the atomic editor guard when no anchor appeared. A later ring can
clear an exact prior wake before sending; any changed text remains dirty.
A second key sequence is tried only while the same draft remains and no
turn has started. The aria-Send click is removed. Session-list refusals tell
the operator to open an existing chat; no new session is created by the wake.
The CDP target resolver accepts only a rostered Codex panel identity, so the
short-lived `codex` address sharing IRIS's Attenuate cwd cannot select her
webview. At a normal turn boundary the project-local Codex Stop hook
(`codex_wake_stop_hook.py`) checks the jobs store and creates one continuation
prompt when work is pending. `stop_hook_active` prevents continuation loops.
The hook resolves a rostered Codex panel by native session key first, then by
a unique panel cwd; the short-lived address is excluded. A stopped panel
drains the jobs store at boot. The
project-local hook requires explicit trust through Codex `/hooks` before this
busy-turn path is live.

The load-bearing case the conformance test adds is a `monitor` watcher that is
alive but never surfaces a ring (the 2026-06-28 Bash-loop bug): it fails the
executable probe instead of leaving its agent unwoken. Built: the contract, the
conformance gate, the matrix key, and (#1129) the `acp` path sourced from the
adapter. `acp_adapter.ring`/`detect_ring` is the single ring decision both the
live `DoorbellWatcher` and the conformance test use. A `_BlindAcp` guard mirrors
`_BlindMonitor`. Boot step 16 stays test-bound to
`monitor_adapter.boot_watch_command`, deliberately not runtime-sourced: it is a
prose method, and runtime-sourcing its command would put a silent-failure code
fetch on every Claude agent's critical wake path. The contract also carries a
resume/liveness member: each adapter declares `rearms_on_resume` plus a
`resume_rearm` note, and the conformance test requires a live watcher to say how
it survives resume or teardown (monitor via the hook, ACP via its launcher).

### Report discipline (Judy RETIRED 2026-07-11; Andrea + Pru live)

**Judy is retired** (Andrew's ruling, 2026-07-11): both toggles removed, so
the hooks below are dormant at zero cost; her verdict log
(`judge-verdicts.jsonl`) stays as archive (it exposed the 54%-overflag
finding that led here). Quality now runs at COMPOSITION time: every agent
boot-reads **Andrea** (`~/.kimi/skills/andrea/SKILL.md`, the reader-model
of Andrew, Item #1273) and runs her reading test before composing any
human-read artefact. **Pru** (`dispose_check_hook.py`, the deterministic
Stop-hook scan: bare-finding phrases, em-dash, ellipsis) remains live and
blocking, independent of Judy's toggles. Judy's dormant machinery, kept
for reference or revival:

Every agent's finished message was judged against four report rules (b
SENTENCES incl. brevity, d LABELS, e DISPOSE, f DESIGN -- all blocking since
2026-07-08) by a Kimi-API judge at turn-end, via a Stop hook registered once per
family (Claude family: user-scope `settings.json`; Kimi family:
`~/.kimi/config.toml`). Two modes, two toggles:

- **Warn-only** (`~/.spem-judge-on` present): the hook enqueues the message in
  a file spool (`~/.local/share/agents/judge-queue/`), a spawn-on-demand
  singleton drainer judges it asynchronously, and the verdict lands in
  `~/.local/share/agents/judge-verdicts.jsonl`. Nothing can stall a turn.

- **Mandatory** (`~/.spem-judge-block` also present, phase 2, live
  2026-07-04): the hook judges inline via `report_judge_gate.py` (20s budget,
  under the tightest hook-runner timeout) and blocks a non-conforming message
  once -- exit 2 with a per-rule rewrite brief on stderr, the blocking
  contract both families' hook runners honour -- then allows the retry
  regardless (the one-rewrite cap). Outcomes (`passed` / `blocked` /
  `retry-passed` / `allowed-after-retry` / `passed-inconsistent` /
  `failed-open`) append to `~/.local/share/agents/judge-blocks.jsonl`;
  `allowed-after-retry` counts the cap firing. Every judge error or timeout
  fails open, so a dead judge can never freeze a turn.

Each judgement carries the turn's `trigger` (`human` / `automated` /
`unknown`, classified from the turn opener) and a context block (the turn
opener plus the agent's previous message), so rule a accepts references that
resolve in the recent conversation. The gate is the family-agnostic core and
the hook is the per-family adapter (the job-5 research shape). Files:
`report_judge_{hook,queue,client,drainer,log,gate}.py` in `~/.local/bin/`
with matching tests, plus the `judge_digest.py` relay. Full history: Item
[#1167](https://github.com/wainwright1000/spem-tools/issues/1167).

### Autonomous park-sweep (Argus + TELE)

Paused as of 2 October 2026: `spem-argus-sweep` is disabled and `~/.tele-sweep-on` is absent. The following paragraphs describe the implemented sweep design and its controls for an approved resumption. Argus (`scripts/sweep_detect.py`) writes a flag when enabled (merge-queue
depth -- open PRs to `main`, dependabot's included -- and whether a sweep is due:
depth below the WIP limit with a parked candidate). On **any confirmed PR-merge**
it bumps a counter in a trigger file; TELE wakes on that counter via an
**always-on Monitor** (file-write-wakes-agent, not a poll; #562) and, with the flag
on, (a) runs `scripts/rebase_all_parked.py` to re-freshen every parked branch's
local copy (so the unpark is a near-no-op -- this is what makes the sweep fast),
then (b) sweeps if due (unpark one ticket, publish, notify Mark), filling the queue
to the limit one PR at a time. The Monitor is always-on; the flag gates whether a
wake ACTS, not whether the Monitor lives (one flag = on/off plus the rebase-parked
pause, and the "flag on but no Monitor" split-state cannot occur).

- **Pieces:** the scheduled task `spem-argus-sweep` is configured for a one-minute interval when enabled, via a
  windowless launcher (`scripts/argus_launch.vbs`, run by `wscript`, so no
  console flashes) calling the sentinel-gated wrapper
  (`scripts/argus_tick.cmd`). Flag: `~/.local/share/agents/sweep-due.json`;
  trigger (a monotonic counter bumped on any confirmed PR-merge, watched by TELE's
  always-on Monitor on its content, not mtime, #602):
  `~/.local/share/agents/sweep-trigger`; edge-diagnostic log (last 50 edges, for
  diagnosing a false wake): `~/.local/share/agents/sweep-edge-log.json`. The task is
  "Interactive only" (it needs the logged-on user's PATH for `gh`). The freshening
  half is `scripts/rebase_all_parked.py` -- a lock-free, local-only mechanical
  rebase of all parked branches (`conflict`-flags conflicts; reports `now_clean`
  branches whose `conflict` has resolved and auto-clears their machine-set
  `conflict` label); the full `rebase-parked` method keeps the judgment work (conflict
  resolution, squashing, fork push).

- **Scripted publish (clean-case fast path):** `scripts/sweep_publish.py` is
  the publish half (parallel to the freshening half above), built to replace
  the manual `publish` in step (b). A pure `assess_candidate` decides
  merge-vs-bail against every park gate (open PR, epic,
  blocked/`stop!`/`conflict`, review limit, expensive-in-review);
  `execute_merge` then runs the full clean publish (version bump, locked
  force-push, `gh pr create`, board-move, `ws set`, label/park-item cleanup,
  `sweep_switch`, group-notify) and rests the worktree at detached
  `origin/main`. It defaults to `--dry-run`; `--execute` is gated and
  live-tested on a real sweep before wiring into the Monitor wake, so the sweep
  still calls the manual `publish` until then (Item #1004).

- **On / off:** the single switch is the presence of `~/.tele-sweep-on`
  (fail-safe off). The wrapper runs the detector only if it exists; TELE's
  always-on Monitor stays alive but its wakes stop acting when it is removed;
  nothing sweeps without it. The switch is
  **self-managing**: `publish-park` arms it (a `touch`) whenever it parks a
  branch, and `publish-merge` disarms it (via `scripts/sweep_switch.py`) on the
  unpark that clears the **last** parked ticket, so it is on exactly while parked
  work exists. A `stop!`-held or `conflict`-flagged parked ticket still counts as
  parked, so it stays on for those. Manual `touch`/`rm` is the override.

- **Suppression window:** Argus self-suppresses during the weekly
  pre-dependabot window (`~/.tele-suppress-off` overrides). See § PR parking
  lifecycle -> Pre-dependabot suppression window.

- **Throttle wake (the signal is the repo Monitor's, not Argus's):** besides PR-merge edges, Argus bumps the sweep-trigger on the throttle->OFF edge so parked Low-priority work resumes when usage recovers (see § publish park-gate). The throttle state is *decided* by the repo build-resource Monitor (`overallStatus`, `packages/monitor/`, `doc/MONITOR.md`); Argus and the sweep only *react* to it.
- **Lifecycle:** the sentinel persists across restarts. While it is present,
  TELE's boot-arm re-arms the Monitor and runs the review-PR rebase, the unblock
  scan and a catch-up rebase+sweep on every boot (#562), so no manual re-arming
  is needed. While it is absent, the boot-arm does nothing. Argus's
  liveness is the freshness of sweep-due.json, which it rewrites every tick: while
  the switch is on, a sweep-due.json older than ~2 minutes means Argus has stopped.

### Spine-on-close GitHub Action (`reset-spine-on-close.yml`, #674)

- **What:** a repo-side GitHub Action triggered on `issues: closed` that paints the
  terminal `.WSx` spine at close time -- `COMPLETED -> .WS4`, any other close reason
  `-> .WS9`. The first repo-side (GitHub-hosted) automation of the spine, distinct
  from the agent-side `ws set` and complementing the retroactive `ws audit
  --fix-computed`: it closes the terminal transition at the moment of close rather
  than leaving it to drift until the next audit runs.

- **On / off:** lives in `.github/workflows/reset-spine-on-close.yml`; disable by
  removing or disabling the workflow. No local state; see `doc/CI.md` for the entry.

## Eric — the instruction estate (Epic #1245)

The when-needed store for agent instructions (boot / method / symptom
tiers), replacing organic AGENTS-LOCAL accretion by staged migration. The
ratified design, tiers, annunciators, intake and migration phases live in
`tests-local/spec-eric.md`. Eric's store, annunciators and boot-tier loader are implemented. Boot step 4 loads boot-tagged nuggets alongside the existing document read; Phase 4's replacement of AGENTS-LOCAL has not happened. The store began with Phase 1.1 (Item #1246):
`eric_store.py` (SQLite at `~/.local/share/agents/eric.db`, version-gated
schema, `eric_tags` + `eric_history` written atomically with every
mutation) and the `op.py eric` verb surface (`add`/`edit`/`retire`/`tag`
print their history row ids; `load`/`grep`/`log`/`print`/`dump`/`audit`).
Phase 1.3 (Item #1248) added the Claude-family annunciator
(`eric_annunciate.py`): hooks on `PostToolUse` AND `PostToolUseFailure`
(the failure event exists and steers — probed 2.1.202, 2026-07-08; the
error text rides the payload's `error` field), fire log + heartbeat at
`~/.local/share/agents/`, fail-open, signature set mtime-cached. Phase 1.4
(Item #1249) added the Kimi-family relay (`eric_relay.py`): because
(`PostToolUse` is fire-and-forget in kimi_cli (1.48 and 1.49 alike), `--post` (subscribing both `PostToolUse` and `PostToolUseFailure`, Item #1269) appends hits
to a per-session queue (`eric-relay-queue.db`) and `--pre` drains it,
blocking the next tool call with the steer text. Per-agent gating enabled
the original Kimi CLI headless pair (`OTIS`/`ZIMI`) and panel canary
`JACKIE` (`YASMIN` stayed off as the control), before ZIMI and JACKIE moved
to Kimi Code. ZIMI's Code home now has
lifecycle and Eric relay hooks. Code payload fixtures passed the queue and
drain contract, and a live job completed with those hooks installed. Both
annunciators share
the same fire log and heartbeat convention. Fires begin when #1250
populates symptom rows; until then every call is the ~150ms no-op fast
path. Quotation hardening (2026-07-08): success-path scans are Bash-only
(settings matcher + in-script guard), a signature already present in the
command is self-induced and suppressed, Eric's own artifacts are
path-exempt, and suppressions are fire-logged with `delivered: false` and
a reason; the failure event stays unconditional.
`eric_rules.suppression_reason` is the shared one-copy rule both
annunciators import (#1249). The full AGENTS-LOCAL cutover remains pending; the permanent parallel Eric boot load is live. The current schema version is `eric_store.SCHEMA_VERSION`.

The audience field + two-axis tracking (job #84, 2026-07-10) add the test-harness
mechanism (schema v3, backward-safe `ALTER`). A nugget's `audience`
(`all` | `canaries` | `all_but_canaries`) lets the migration test withhold a rule
from canaries without a second copy of the shared file or DB; the annunciators
filter on it at delivery via `eric_rules.audience_allows`, the shared one-copy
rule both import, keyed on the new `is-canary` capability (OTIS/ZIMI/JACKIE/RUFUS
true) and failing toward delivery so the fleet never loses a rule. The same
filter now also governs the **boot-tier** load (Item #1266):
`eric_store.load(agent=...)` filters by `audience_allows`, and `method-boot`
step 4 runs `op.py eric load --boot`, a permanent delivery path beside the
AGENTS-LOCAL read. A second, orthogonal filter, **domain** (Item #1267), keys on
the caller's cwd via the shared `eric_rules.domain_allows`: a `spem` nugget fires
only under `~/Spem`, a `cross` one everywhere, wired through the same annunciators
and loads and composed with audience (a row must pass both). `op.py eric add/edit
--domain` set it; the audit reports domain counts. Method-tier loads filter too
when an agent/cwd is passed. Per-nugget `power_state` /
`result_state` / `no_red_cause` columns record where each rule is in the
green->remove->red->restore->green cycle, set by `op.py eric track`; `op.py eric
audience` sets the audience. Both write an `eric_history` row like every other
mutation. The migration-test *spec* that drives this is TELE's
`spec-eric-migration-test.md`.

## Maintaining this document

**What belongs here:** system-level descriptions of local tools, workflows, data formats, and coordination mechanisms. If a concept spans multiple method files or scripts, it gets a section here.

**What does not belong here:** per-file specifics (those live in refactor reports), ticket-level details (board or Workbench), or transient session notes (handover files).

**Benefits:** agents can read one section instead of hunting across method files; design intent is explicit rather than implicit; gaps and inconsistencies become visible.

**Guidance for agents updating this doc:** keep sections concise and summary-level. Link to canonical method files rather than duplicating their steps. Update a section when you change the underlying mechanism it describes.
