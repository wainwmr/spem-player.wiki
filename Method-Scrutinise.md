# Method: Scrutinise

Audit a single method file or script (and its ecosystem) for bugs,
inconsistencies, gaps, tone drift, stale documentation, and subagent-offload
opportunities (a main-window big-read or fan-out that could move to a haiku
subagent, the `AGENTS-LOCAL.md` § Using subagents shape; the fuller lens is
tracked as Item #428). Fix immediate issues; file the rest.

## Invocation

```text
scrutinise <target>
scrutinise next
```

`<target>` is a method file (`tests-local/method-*.md`,
`~/.local/bin/method-*.md`) or a script (`scripts/*.py`,
`~/.local/bin/*.py`).

`scrutinise next` resolves `<target>` to the stalest tracked target
(method file or script; the scrutinise-list tracks both, Item #1236), via
`python scripts/op.py scrutinise next` (never-scrutinised first, then
oldest), then proceeds as if that target had been named.

The target is a steer, not a scope limit. After cluster discovery in step 2,
the same level of scrutiny is applied to every member of the cluster.

## When to Use

- Periodically against ecosystems that have grown by accretion.
- After a sequence of related changes (multiple PRs touching the same area).
- Before consolidating, restructuring, or documenting an ecosystem.
- When something in the area surprises an agent (a quiet symptom of drift).

## Workspace

Read-mostly. Claim the workspace lock only around Apply-now writes in step 8.
Between findings the lock is free.

**T18 checkpoints (#1350).** Record a checkpoint at
the end of every numbered step, including the last, in the lockless form
(`--method scrutinise` is required; the lock is only ever held around step-8
writes):

```console
python ~/.local/bin/lock.py update <AGENT> --method scrutinise --from-step "<n-1 label>" --to-step "<n label>"
```

Open with the re-init form on step 1 (`--step "1 Pre-flight"`, no
`--from-step`). A step whose condition does not hold still completes and still
records its checkpoint; a step that fails records nothing (fix or report it,
never checkpoint past a failure).

**Enforced.** T18 gating is `lock.py`'s default for any method whose steps
parse (the rollout-era allow-list `t18-methods.json` was retired 2026-07-21),
so a skipped or out-of-order step here is refused, not merely unrecorded.

One carve-out an agent cannot infer from "every numbered step": **step 4 is a
container**. Checkpoint `4a` and `4b`, never a bare `4`, because the parser
drops a numeric heading once a letter-suffixed child exists (ARCH § Step
checkpoints, #1080). `scripts/test/test_t18_conformance.py` guards the class:
every checkpoint-instructing method must parse cleanly and keep its declared
transitions adjacent.

**Load ARCH (system-touching method).** Boot no longer loads `tests-local/ARCH.md`; the system-touching methods load it themselves. You do not need the whole file up front: step 2's cluster helper matches its section headings and step 3 pulls the matched sections. Read *Design Principles* now (the drift checks in step 4 lean on it); load the cluster sections as steps 2 and 3 select them.

## Steps

### 1. Pre-flight

Probe context-usage capability and surface the figure if available:

```console
python ~/.local/bin/capability.py <AGENT> can-see-context-usage
```

Exit 0: run `python ~/.local/bin/context.py` and report the figure. Exit
non-zero: skip silently.

Note the git state (branch, dirty or clean). Do not wait on a dirty tree.
The lock-claim in step 8 will detect unexpected state if an Apply-now needs it.

### 2. Cluster discovery

Discover the ecosystem around the target through evidence, not registry.
Run the cluster helper; its output is the **starting cluster**:

```console
python scripts/scrutinise_cluster.py <target>
```

- The JSON carries the cluster members (with roles and a why per member),
  the matched `ARCH.md` headings, a `dropped` field (members beyond the
  cap -- glance at it; the cap is never silent), the grep `scope` it
  searched (so any remaining blindness is named on the face of the
  output), and an `estimates` block.

- The output is a **floor, not a ceiling**: extend the cluster with any
  member your own judgement adds, recording a one-line justification. Do
  not read the helper's list as a scope limit -- clusters overlap, and
  that is normal.

- Surface `estimates.estimated_tokens` beside the step-1 context figure.
  If the estimate exceeds the remaining budget, do **not** degrade the
  work: surface the mismatch and offer to split the target, run a
  subagent-assisted pass, or file a meta-item for a longer-runway agent.
  The estimate is a guard, not a throttle.

Before reading, claim the target with
`python scripts/op.py --agent <AGENT> scrutinise claim <target>`. Use its
recorded cluster as the starting set and extend it by judgement as above.
If a peer's claim conflicts, choose another target or report the collision;
do not read the conflicted cluster. State the cluster (in your running
commentary, or the hand-back for a dispatched run) and proceed to reading; do not stop for
confirmation. Scope is bounded by the dispatch, or by your own judgement
when self-directed: if discovery balloons past those bounds, scrutinise the
bounded core and propose the expansion in one line in the hand-back. Ask
the user to confirm scope only when the dispatch explicitly requests it.

### 3. Read everything

Read the target and every cluster member end to end -- the step-2 cluster
(helper members plus your justified extensions), not the whole
neighbourhood. In addition:

- The `tests-local/ARCH.md` sections the helper's `arch_headings` named,
  plus any your own reading shows relevant.
- The `AGENTS-LOCAL.md` sections from the cluster's `operations` entry
  (typically `§ Commands` and `§ Scripts`), the target's entry in the
  generated catalogue `tests-local/scripts.md`, and any section whose
  subject matches the cluster.

- Relevant `doc/` pages: `doc/CONTRIBUTING.md`, `doc/TESTING.md`,
  `doc/BUILD.md`, `doc/CI.md` (those that touch the cluster's area). Note
  that `AGENTS.md` is not in this repo any more; check the local `AGENTS.md`
  only if one exists.

### 4. Scrutinise the cluster

Two parts, each with its own checkpoint: **4a** applies the checklist and the
four lenses to every cluster member, and **4b** checks what the cluster says
against what it does. Checkpoint the children, not a bare `4`.

### 4a. The cluster checklist

Run the mechanical pre-checks first and read their report; it guides where
the deep-reading budget goes (it replaces none of the judgement below):

```console
python scripts/op.py --agent <AGENT> scrutinise precheck <target>
```

Apply the same checklist to each cluster member, not only to the target.

For each member, look for (for example, not exhaustive):

- Bugs, dead code, unhandled paths, swallowed errors.
- TODO / HACK / FIXME / XXX markers older than the cluster's last
  substantive change.

- Stale references: pointers to renamed files, deleted scripts, removed
  commands, dead links. When a doc and the code disagree over whether an
  artifact is kept or live (a KEEP-list entry, a step naming a file or
  command), do not assume the doc is right: grep the artifact's producers
  or consumers to see which side is stale, then fix toward reality. If
  nothing writes or reads it, the artifact is retired and the doc is the
  stale side, not the code.

- Comment rot: comments that contradict the code, or describe an older
  version.

- Capability assumptions: does the method or script assume an agent can do
  something the capability matrix says it cannot
  (`~/.local/bin/capability.py`)? An instruction that silently requires a
  capability some agents lack is a finding (mirrors `audit`'s
  capability-boundary check).

- Tone drift: agent-specific language (`CLAUDE` / `KIMI` / `COPILOT` / `VERA` / `TELE` / `ZIMI`
  hardcoded) that should be agent-agnostic; voice inconsistencies.

- Step-numbering and structural drift (method-file targets): parallel
  methods that adopted different numbering styles, different sub-method
  conventions, different lock-discipline patterns.

- Script-native drift (script targets): `--help`/argparse text that
  disagrees with the code; exit-code conventions stated and honoured;
  CLI-flag consistency across subcommands (for example, which operations
  resolve `--agent`); explicit `encoding=` on every text subprocess or
  file call; and CLI-surface fidelity — a script driven through `op.py`
  must not grow a divergent direct CLI (the ARCH § Design Principles
  wrapper-fidelity rule).

- Drift from ARCH.md principles: "Verify reality, not paperwork", "Claim
  late, release early, hold briefly", "One step, one topic", "Handover is
  never load-bearing state", "State lives in the world".

- Parallel-but-divergent patterns across cluster members (one method does
  X, another does X' for no recorded reason).

- Repo-doc review wiring (when a cluster member is `method-work.md`,
  `method-redo-pr.md`, or `method-publish.md`): `work` step 11 and `redo-pr`
  6d call `method-sub-doc-review.md` in **update** mode, `publish` step 5
  calls it in **verify** mode, and the file→doc mapping in
  `method-sub-doc-review.md` step 1 is current against the actual `doc/` set
  and source tree.

- Testing adequacy: is the test suite proportional to the risk and surface
  area of the code? Flag both **underspecification** (untested branches,
  missing edge cases, no negative tests) and **overkill** (tests that
  duplicate each other, mock so heavily they assert nothing, or specify
  internals so tightly that any refactor breaks them). Flag **long tests**
  — a test that needs more than a screen to read is usually doing too
  much and should be split.

- Lock discipline (for methods or scripts that hold the workspace lock):
  - Reference `AGENTS-LOCAL.md` § Workspace coordination for canonical
    syntax rather than duplicating claim-and-release explanations
    inline.

  - Pair every claim with a matching release.
  - **Release before any user-input wait** and reclaim before the next
    write. Holding across an idle user-wait blocks peers on idle time.

  - Call `lock.py update <AGENT> --step "<n Title>"` at the start of
    each step inside long lock windows. The live `step` field is what
    peers read to gauge the wait; it does not yield (peers wait for your
    release, or you `pause-work` to hand over).

  - Structure work as **MUOWs** (Meaningful Units of Work — defined in
    `ARCH.md` § Design Principles) between claim/release pairs, not one
    long unbreakable hold. A claim that spans more than a handful of
    small writes is a candidate for splitting.

  - Surface queue pressure (the `pressure_line` output from
    `lock.py status` / `update`) so the user can see when to yield.

  - For helpers consumed by other methods that may already hold the
    workspace lock, follow `update_wiki.py`'s pattern: call
    `lock.auto_release_if_same_agent(agent, path, new_method=..., new_step=...)`
    then `lock.claim(...)`. This matches the unified-claim semantics
    the CLI exposes as exit 5 + caller retry; in-process callers do the
    retry inline by calling `claim()` next.

### Four additional lenses

Beyond the checklist above, also look for four recurring opportunities. The
first two feed the Oppy epic (Item [#323](https://github.com/wainwright1000/spem-tools/issues/323))
and the subagent epic (Item [#422](https://github.com/wainwright1000/spem-tools/issues/422)); the last two route to a
Clive-gated rewording and the efficiency epic (Item [#1122](https://github.com/wainwright1000/spem-tools/issues/1122)).

#### Scriptification lens: would this step be better as a gadget

A "yes" is a signal, not a verdict. For a script target, read this lens at
subcommand granularity — should this subcommand exist, merge with a
sibling, or split — rather than "should it become a gadget" (it already is
one).

1. Does the same command sequence appear in two or more methods or scripts?
2. Does it contain shell pitfalls the project already tracks (pagination,
   `--jq` paths, BOM/encoding, GraphQL quoting, credential-fill heredocs)?

3. Does it require the agent to transcribe an exact format (header, timestamp,
   cycle counter, section order)?

4. Does the agent copy counts, hashes, or IDs from tool output into another
   file by hand?

5. Has this command class produced repeated session errors?
6. Would every competent agent produce the same output from the same world
   state?

#### Subagent lens: would this step be better in a cheaper subagent window

A "yes" is a signal, not a verdict.

1. Does it read a large artifact but return a small structured summary?
2. Can it run without the parent agent's current task state, handover, or
   work-stack?

3. Is most of the work mechanical search, count, grep, or validation?
4. Is it a natural fan-out over files, reviewers, or search terms?
5. Does the method warn this step is large, perishable, or compaction-risky?
6. Does a subagent wrapper already exist for this task but go unused?

#### Followability lens: is a correct instruction one an agent will actually obey

A "yes" is a signal, not a verdict.

1. Is a load-bearing instruction phrased as optional ("you can", "the
   wrapper exists", "if useful") rather than as a requirement?

2. Does the default path read as a fallback, while the cheaper-looking
   direct path is left un-named as the anti-pattern?

3. Is a gate buried in prose rather than given its own step or a "do not
   proceed until X"?

#### Reuse lens: should this work happen at all

Distinct from scriptify (automate *how*) and subagent (offload *where*):
this asks whether the step redoes work already in hand. A "yes" is a
signal, not a verdict.

1. Does it re-read or re-parse a file or log already read this run?
2. Does it recompute a value an existing index, cache, flag, or field
   already holds (the FTS index, a schema-version flag, a StatusUpdate
   figure, a model already resolved in the driver)?

3. Does it read a whole large artifact for a small, targeted need?
4. Does a hot-path step re-open a connection or re-shell a subprocess when
   the result is already in hand?

Route scriptification signals to the Oppy epic, subagent signals to the
subagent epic, followability signals to a Clive-gated rewording (make the
instruction obligatory and name the anti-pattern -- the #458/#459/#460 fix
shape), and reuse signals to the efficiency epic (Item #1122).

Run the `spem-comment-analyzer` **subagent** (not a script) on every code
member of the cluster as a default step. Resolve the spawn with the recipe
helper and spawn exactly what it prints (any family; the persona file
resolves the registered type):

```console
python scripts/op.py spawn-recipe --need review --persona tests-local/reviewers/vendored/comment-analyzer.md
```

A named recipe carries its pointer fallback in `on_spawn_failure`; on a
spawn error, retry once with it.

Brief it for scrutinise rather than PR review: full file content, look for
comments that contradict code, docstrings that overstate or misrepresent
behaviour, stale references, and markers older than the surrounding code's
last change. Skip style nits. The first scrutinise trial (lock.py,
2026-05-26) confirmed it surfaces real findings that manual reading misses.

### 4b. Verify against reality (the headline check)

Documentation describes intent; reality is what the code or method actually
does. Check the two against each other. Drift between them is itself a finding,
and often the most valuable one.

- **For a script:** run `--help`, a `--dry-run`, or a representative invocation
  and compare the observed behaviour to its docstring and to the method that
  drives it. A flag that does not exist, output that does not match the help, or
  a docstring that overstates what runs is a finding.

- **For a method file:** two instruments, each doing what it can actually
  see. Who invoked or discussed the target, and its command output:

  ```console
  python ~/.local/bin/search_index.py query "<target>" --scope all --order recency --limit 10
  ```

  Name `--scope all` explicitly: the default scope is conversation-only, so
  it sees what agents SAID, not what they RAN (`tool_call` is never
  ingested; only echoed command output is searchable). The header's
  uncapped total says how much lies beyond the snippet window. Whether
  agents follow the prescribed steps is the T18 step-log's question, not
  FTS -- checkpoints print nothing on success:

  ```console
  python ~/.local/bin/session_audit.py --check-checkpoints <method-name>
  ```

  When snippets are inconclusive, fall back to a bounded
  `recover_extract.py --search` sample (it scans the tool-call detail the
  index cannot). A step routinely skipped, reordered, or worked around in
  practice is method-to-practice drift: treat it as a finding, not an
  agent fault (the method, or its followability, is the cause).

This is a required check, not an optional one: a clean read of the prose proves
nothing about the behaviour.

### 5. Audit documentation

For every cluster member, check it is correctly documented in:

- `AGENTS-LOCAL.md § Commands` if user-invocable.
- `tests-local/scripts.md` if a helper script (generated from the
  docstring: fix the docstring, then regenerate), plus
  `AGENTS-LOCAL.md § Scripts` if it carries routing or trap prose.
- `tests-local/ARCH.md` in the relevant cluster section.
- The cluster's spec or plan page (`tests-local/spec-*.md`,
  `tests-local/plan-*.md`) if one exists — for a script this is often the
  richest surface. (A spec that has retired into its script's docstring
  counts through that docstring: ws.py is the worked example.)
- Wiki page if one exists (`wiki/Method-*.md`, `wiki/Architecture-*.md`).

Documentation can itself be the bug. ARCH.md is in the dialogue, not above
it. Updating `ARCH.md`, `AGENTS-LOCAL.md`, or `doc/` is a valid fix.

### 6. Consult Bob, Clive, and Fred

Bring all three in early enough to shape the response, not just to rubber-stamp
fixes. **Timing:** consult after the cluster read and documentation audit
(steps 3 to 5) and before the Pass A presentation (step 7), not as a late
rubber-stamp on fixes already chosen.

- **Bob** on scope and methodology: are the Apply-now candidates correctly
  sized? Are tests required for any of them? Is anything being deferred
  that should not be?

- **Clive** on agent-followability: do the proposed wording changes
  improve clarity for the next agent who reads them? Any ambiguity
  introduced or unresolved?

- **Fred** on closed-loop and recurrence: is any candidate a recurring class
  rather than a one-off? Will anything being *filed* actually reach a tracked
  action, or risk falling through? Is each fix verified before it is called done?

Surface all three consultations explicitly to the user — topics, options,
recommendation, handback. Do not collapse them to inline conclusions.

### 7. Present and classify findings

Classify by **action**, using the same vocabulary `audit` uses: `fixnow`'s
outcome set (do not import bug-hunt's "Refactor" / "Investigation" / "False
positive" here). Force every finding into one of:

- **apply-now** — small, safe, self-contained; obvious correctness, no design
  call. A stale, incomplete or contradictory method, `ARCH.md`,
  `AGENTS-LOCAL.md`, or a wiki page is an apply too.

- **file** — needs design, larger scope, or a cross-cutting change; becomes
  a Workbench Local item (or a board ticket via `ticket` if it is a user-visible
  app or tooling bug). A judgement call the user should weigh in on is filed
  `--undecided`, and the user can override the classification in Pass B.

Always present a **positives** list alongside the findings: what the cluster
gets right, so the report is not purely critical (mirrors `audit`). **No findings
is a valid result**: if the cluster is sound, say so and name the positives
rather than manufacturing findings to look thorough.

The default is **apply-and-report**: do not stop for finding-by-finding
confirmation. Classify every finding, carry the apply-now class straight into
step 8, and present the full labelled list (title, file:line reference,
classification, one-line rationale, and resolution) in the hand-back or
your running commentary. A finding you genuinely cannot classify is a
deferred-decision item to file, not a reason to stop. Run the interactive
two-pass review below only when the user or the dispatch explicitly asks
to review findings before they are applied.

**Pass A — the labelled list.** Surface every finding in one batch. Each
entry: a short title, file:line reference, proposed classification, and a
one-line rationale. End Pass A with one prompt: "Accept all, or name the
ones you want to look at first." Naming a finding is not a rejection — it
just opens Pass B for that one item, where the user can decide after
seeing context.

**Pass B — context iteration.** For each finding the user selected, walk
through:

1. **Context.** Quote the relevant code, docstring, or paragraph.
2. **Finding.** State what is wrong or suspicious.
3. **Recommendation.** Propose a specific action and classification.
4. **Wait** for user acceptance, modification, or rejection.
5. **Move on** to the next picked finding.

Findings the user did not select keep their proposed classification and
proceed to step 8 (Apply) unchanged. The two-pass shape trades a small
amount of duplication for the user's ability to skim the full list before
spending attention on specific items.

### 8. Apply

For each finding, call `fixnow` (`tests-local/method-fixnow.md`) with the
target file, summary, and evidence pointer. the caller chooses Apply-now or File. `fixnow` may instead return
Nothing-matched when an existing item or canonical document disposes of the
finding. Record that outcome line as the finding's Resolution.

If `fixnow` returns Apply-now for a shared file, follow `fixnow`'s
`op.py apply-shared` route: draft exact anchors lock-free, then let that
call take and release the short hold. Commit tracked branch source separately
after the edit. Claim manually only for a non-file mutation that
`apply-shared` cannot cover, and release before waiting for input.

A live tool is a shared file: anything other agents run while you work
(`~/.local/bin`, Spem `scripts/`, Attenuate `scripts/`) is edited only
through `op.py apply-shared`, never by a direct write, and each edited
Python file is parse-checked (`python -m py_compile <file>`) straight
after the write. On 4 October 2026 a scrutinise wrote `roster_store.py`
in place and left it unparseable for about a minute, which broke
`op.py`, the wake hook and the context readers fleet-wide.

If `fixnow` returns `file`, the Workbench item has already been filed, whether
it was filed outright or `--undecided`. No further action needed.

The user may override `fixnow`'s classification during Pass B. If the user
converts a finding to a different classification mid-flow, call `fixnow`
again with the revised context.

### 9. Tidy

- Record the pass in the scrutinise-list: for the target and every cluster
  member that received the full step-4 checklist (a method file merely read
  for context does not count), run
  `python scripts/op.py --agent <AGENT> scrutinise done <target>`. Method
  files and scripts are both tracked, distinguished by the `kind` field
  (`method` or `script`) in `tests-local/scrutinise-list.json` (Item #1158).
  Do not hand-edit the list. A peer-owned running marker must not be
  cleared; wait for that agent or report the collision.

- If any synced source was edited (`tests-local/method-*.md`,
  `~/.local/bin/method-*.md`, ARCH-like pages), run
  `python scripts/update_wiki.py --agent <AGENT> --called-from scrutinise`
  and report its result.

- If `AGENTS-LOCAL.md` or `~/.kimi/skills/` changed, the change is picked
  up by `sync_tools.py` at `bye`.

- Release a manually claimed non-file workspace lock if still held.

## Output Format

When reporting completion, say:

```text
Scrutinise <target> complete.
Cluster: <N> members (<list>).
Findings: F apply-now applied, I items filed, D deferred.
Positives: P (what the cluster gets right).
Notable: <one-line headline for anything material, or "nothing material".>
```

## Notes

- The first few runs are expected to be interactive: the cluster will not
  be obvious; the checklist will surface things the method does not yet
  describe; the right level of strictness will need calibration.

- Scrutinise has no per-run report artifact. Findings live in commits,
  filed items, and the chat transcript. If this turns out to be wrong, add
  a report step.

- Scrutinise overlaps with `bug-hunt` (different lens, similar machinery)
  and with `investigate` (different scope, similar evidence-gathering
  discipline). The boundary: bug-hunt targets a source file for
  user-visible bugs; investigate resolves a single suspicion; scrutinise
  audits a method file or helper for drift across its ecosystem.

- **Saturation is a valid stop.** Scrutiny need not be exhaustive: when two
  consecutive passes over the cluster surface nothing new, stop. Further passes
  on a quiet cluster are waste, not thoroughness.

- **Hand off to `audit`.** If a method file turns out to be repeatedly
  mis-executed in practice (the verify-against-reality check in 4a keeps
  surfacing the same drift), call `audit` on a recent run of it: scrutinise
  audits the file, audit grades the run.
