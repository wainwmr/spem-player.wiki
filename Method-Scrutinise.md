# Method: Scrutinise

Audit a single method file or script (and its ecosystem) for bugs,
inconsistencies, gaps, tone drift, and stale documentation. Fix immediate
issues; file the rest.

## Invocation

```text
scrutinise <target>
```

`<target>` is a method file (`tests-local/method-*.md`,
`~/.local/bin/method-*.md`) or a script (`scripts/*.py`,
`~/.local/bin/*.py`).

The target is a steer, not a scope limit. After cluster discovery in step 2,
the same level of scrutiny is applied to every member of the cluster.

## When to Use

- Periodically against ecosystems that have grown by accretion.
- After a sequence of related changes (multiple PRs touching the same area).
- Before consolidating, restructuring, or documenting an ecosystem.
- When something in the area surprises an agent (a quiet symptom of drift).

## Workspace

Read-mostly. Claim the workspace lock only around Fix-now writes in step 8.
Between findings the lock is free.

## Steps

### 1. Pre-flight

Probe context-usage capability and surface the figure if available:

```console
python scripts/capability.py <AGENT> can-see-context-usage
```

Exit 0: run `python ~/.local/bin/context.py` and report the figure. Exit
non-zero: skip silently.

Note the git state (branch, dirty or clean). Do not block on a dirty tree.
The lock-claim in step 8 will detect unexpected state if a Fix-now needs it.

### 2. Cluster discovery

Discover the ecosystem around the target through evidence, not registry.

- Grep for cross-references in both directions: who calls, imports, or
  mentions the target; who the target calls, imports, or mentions.
- Scan `tests-local/ARCH.md` section headings. Each heading is a candidate
  cluster (Locking Mechanism, GitHub CLI Subsystem, Workflow Methods,
  Bug Hunt System, Reading Session Logs, Compaction Control, Wiki,
  Spem-tools Repository, Local Python Testing, and so on). Pull the section
  bodies relevant to the target.
- List the cluster: typically 3 to 10 files. Clusters overlap; that is
  normal. ARCH.md headings are a hint, not a prescription.

Present the cluster to the user before reading. The user may add, remove,
or split it. The first few invocations of `scrutinise` are expected to run
in interactive mode.

### 3. Read everything

Read the target and every cluster member end to end. In addition:

- Relevant `tests-local/ARCH.md` sections.
- Relevant `AGENTS-LOCAL.md` sections: `§ Commands`, `§ Scripts`, and any
  section whose subject matches the cluster.
- Relevant `doc/` pages: `doc/CONTRIBUTING.md`, `doc/TESTING.md`,
  `doc/BUILD.md`, `doc/CI.md` (those that touch the cluster's area). Note
  that `AGENTS.md` is not in this repo any more; check the local `AGENTS.md`
  only if one exists.

### 4. Scrutinise the cluster

Apply the same checklist to each cluster member, not only to the target.

For each member, look for (for example, not exhaustive):

- Bugs, dead code, unhandled paths, swallowed errors.
- TODO / HACK / FIXME / XXX markers older than the cluster's last
  substantive change.
- Stale references: pointers to renamed files, deleted scripts, removed
  commands, dead links.
- Comment rot: comments that contradict the code, or describe an older
  version.
- Tone drift: agent-specific language (`CLAUDE` / `KIMI` / `COPILOT`
  hardcoded) that should be agent-agnostic; voice inconsistencies.
- Step-numbering and structural drift: parallel methods that adopted
  different numbering styles, different sub-method conventions, different
  lock-discipline patterns.
- Drift from ARCH.md principles: "Verify reality, not paperwork", "Claim
  late, release early, hold briefly", "One step, one topic", "Handover is
  never load-bearing state", "State lives in the world".
- Parallel-but-divergent patterns across cluster members (one method does
  X, another does X' for no recorded reason).

Try `comment-analyzer` (from `pr-review-toolkit`) experimentally on each
member. Method files are prose-with-pseudo-code, so the "does the prose
match what would actually be done" question applies. Keep using it across
runs only if it produces signal.

### 5. Audit documentation

For every cluster member, check it is correctly documented in:

- `AGENTS-LOCAL.md § Commands` if user-invocable.
- `AGENTS-LOCAL.md § Scripts` if a helper script.
- `tests-local/ARCH.md` in the relevant cluster section.
- Wiki page if one exists (`wiki/Method-*.md`, `wiki/Architecture-*.md`).

Documentation can itself be the bug. ARCH.md is in the dialogue, not above
it. Updating `ARCH.md`, `AGENTS-LOCAL.md`, or `doc/` is a valid fix.

### 6. Consult Bob and Clive

Bring both in early enough to shape the response, not just to rubber-stamp
fixes.

- **Bob** on scope and methodology: are the Fix-now candidates correctly
  sized? Are tests required for any of them? Is anything being deferred
  that should not be?
- **Clive** on agent-followability: do the proposed wording changes
  improve clarity for the next agent who reads them? Any ambiguity
  introduced or unresolved?

Surface both consultations explicitly to the user — topics, options,
recommendation, handback. Do not collapse them to inline conclusions.

### 7. Classify findings

Three buckets:

- **Fix-now** — small, safe, self-contained. Single-file edit, obvious
  correctness, no design call required.
- **File** — needs design, larger scope, or cross-cutting change. Becomes
  a Workbench Meta item, or a board ticket if it is a user-visible bug in
  the application.
- **Defer-with-note** — judgment call where the user should weigh in.
  Surface in chat; do not silently drop.

### 8. Apply

For each Fix-now: one commit. Where the edit touches tracked source on a
feature branch, claim the lock around the write:

```console
python scripts/lock.py claim <AGENT> <branch> --method scrutinise --step "8 Fix-now <slug>"
```

Edit, commit, release. For changes to excluded paths (`tests-local/`,
`scripts/`, `AGENTS-LOCAL.md`, `~/.kimi/skills/`), no source-tree commit
is needed, but still claim the lock if `update_wiki.py` or `sync_tools.py`
will pick the change up.

For File items:

```console
python scripts/workbench.py add "<title>" --type Meta --source method-scrutinise --body <body>
```

See `tests-local/method-item.md` for the full procedure.

For Defer-with-note: surface in chat. The user may convert to a Fix-now or
File mid-flow.

### 9. Tidy

- If any synced source was edited (`tests-local/method-*.md`,
  `~/.local/bin/method-*.md`, ARCH-like pages), run `update_wiki.py`.
- If `AGENTS-LOCAL.md` or `~/.kimi/skills/` changed, the change is picked
  up by `sync_tools.py` at `bye`.
- Release the workspace lock if still held.

## Output Format

When reporting completion, say:

```text
Scrutinise <target> complete.
Cluster: <N> members (<list>).
Findings: F fix-now applied, I items filed, D deferred.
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
