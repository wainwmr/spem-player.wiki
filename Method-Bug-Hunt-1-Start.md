# Method: Bug Hunt — 1 Start

Preflight, Architecture.md lookup, architecture sub-page read, and HANDOVER
initialisation. Called first by `method-bug-hunt.md`.

## Bob context (carry throughout this session)

Bob's user is a non-technical singer using the Spem Player in a browser. Not
a developer. Not familiar with audio APIs, SVG rendering, or LilyPond
internals. User-visible symptoms are auditory or visual; reproduction steps
require no dev tools.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Check tree"`, no
`--from-step`). This method holds **no workspace lock** — it reads and writes
local and shared-tooling files but pushes nothing to origin, so every
checkpoint is the lockless form (`--method` is required so the call records
with no lock held). On a failed step, do not checkpoint — fix and re-run it.

### 1. Check working tree

```console
git status --short; git branch --show-current
```

If dirty: ask the user whether to stash, commit, or abort. Do not proceed
until the tree is clean.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --step "1 Check tree"
```

### 2. Mark target as running in the list

Claim the target through the list gadget. It sets `status` to
`running: <AGENT>` in one atomic, lock-guarded write; `--create` adds the
target first (treatment `per-file`) if the hunt is on a file not yet in the
list:

```console
python scripts/op.py --agent <AGENT> bughunt claim <target> --create
```

The gadget's file lock serialises claim-vs-claim, so two agents cannot both win
the same target — this is what stops a duplicated hunt. Do **not** hand-edit
`bughunt-list.json`. If the command reports a conflict (the target is already
`running:` for another agent), it is being hunted elsewhere: stop and resolve a
different target. Do not record the checkpoint until the claim has succeeded.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "1 Check tree" --to-step "2 Mark running"
```

### 3. Clear leftover probes

```console
ls probes/<AGENT>/ 2>/dev/null
```

Delete any leftover probe files from a prior session, from your own
`probes/<AGENT>/` subdir only. Never delete from the shared `probes/` root or
another agent's subdir: those may be a peer's live probes (Item #1446).

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "2 Mark running" --to-step "3 Clear probes"
```

### 4. Determine treatment

**Run the mechanical preflight first** (Item #1382-B):

```console
python scripts/bughunt_preflight.py <target>
```

It returns one JSON carrying `treatment`, `report` + `freshness`, markers,
churn, size, open board/Workbench refs, test files, a `risk` estimate, and an
`estimated_cost` block (spawn/parent token split, provisional). Keep the JSON
for this hunt: it supplies this step's treatment, step 7's report and freshness,
and the survey step-1 mechanicals, so read those from it rather than re-deriving
them by hand. Use its `treatment` field here; the fallback detail below applies
only when preflight is unavailable or reports the target not in the list.

Read `tests-local/bughunt-list.json`. The entry for the current target
has a `treatment` field. Use that as the primary source.

- If `treatment` is present and not empty: use it. Skip Architecture.md lookup.
- If `treatment` is missing or empty: fall back to `wiki/Architecture.md`.
  Find the row(s) whose Related files column matches the target file(s).

  - If not found: default to `per-file`, tell the user, ask for confirmation
    before proceeding.

  - If multiple rows with conflicting treatments: apply tiebreaker
    (per-file > group-\*). Record the conflict in HANDOVER.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "3 Clear probes" --to-step "4 Determine treatment"
```

### 5. Note treatment and architecture page

Record:

- Treatment: `per-file` | `group-*`
- Architecture page name (or "none")

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "4 Determine treatment" --to-step "5 Note treatment"
```

### 6. Read the architecture sub-page (if it exists)

Note known bugs, fragility notes, DOM lifecycle constraints, coverage gaps,
and cross-cutting implications. If the sub-page is a stub, fall back to the
Architecture.md table row notes and flag the gap to the user.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "5 Note treatment" --to-step "6 Read arch sub-page"
```

### 7. Read the existing refactor report (if one exists)

Resolve the report by its `Scope:` field, not by reconstructing the filename:
filenames lag path moves, so after a restructure a live report can carry an
old-path stem while its Scope still names the target (Item #507). Run the
canonical resolver (the preflight JSON from step 4 already carries this as
`report.path` and `report.freshness`; use those and skip the call unless you
need to re-resolve):

```console
python scripts/bughunt_check.py --find-report "<target>"
```

If it prints a path, read that report in full before proceeding, and treat it
as the report to update in `bug-hunt-6-report` (do not create a second one under
a different name). If it prints nothing, no report exists yet.

Use the report to scope the analyse step:

- Do not write probes for findings that are already confirmed and classified.
- Carry forward any items marked "unprocessed" or "investigation" as active
  attack vectors.
- Focus new analysis on gaps: code paths added since the last audit, findings
  marked as resolved that may have regressed, or areas where the previous
  report noted thin coverage.

Record in HANDOVER whether a prior report was found and whether it altered
the scope of this hunt.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "6 Read arch sub-page" --to-step "7 Read refactor report"
```

### 8. Write HANDOVER

Write HANDOVER to your agent's handover file (`temp/HANDOVER-<AGENT>.md`).
No target suffix. Also create an empty findings file
`temp/findings-<AGENT>.md` — analyse fills it with `### F<N>` records, and an
empty file is the clean-hunt signal (so classify's validator always has a file).

**TELE / BOOT-KEEP guard.** Before writing, check whether you own the Telegram
channel (`python ~/.local/bin/capability.py <AGENT> owns-telegram-channel`). If
the capability is true, `temp/HANDOVER-TELE.md` is the BOOT-KEEP persistent
handover carrying the standing on-boot instruction. Read the existing file,
preserve every line from the `BOOT-KEEP` marker onward (or the whole file if it
contains no hunt header), and append the new hunt handover below the preserved
block. Do not overwrite or truncate the standing instruction.

Use the template below. Fill in all fields in the Target block. Leave
Survey, Tickets, Report, and Tidy blank for now. Get the
timestamp from the system; do not use cached or assumed times.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-1-start --from-step "7 Read refactor report" --to-step "8 Write HANDOVER"
```

## HANDOVER Template

```markdown
# HANDOVER — bug-hunt <target> — <YYYY-MM-DD HH:MM>
<!-- File: temp/HANDOVER-<AGENT>.md (agent-scoped, no target suffix) -->

## Target
- File(s):
- Treatment: per-file | group-*
- Mode: ticket | PR
- Architecture page: <filename or "none">
- Branch:
- Working tree at start: clean | dirty (<description>)

## Survey
- Risk level:
- Mapped markers:
- Unmapped markers:
- Open tickets:
- Existing investigations:
- RR freshness: fresh | stale (<reason>) | N/A (group target)
- Coverage: run | skipped
- Probes: run | skipped
- Cross-file patterns: <count, list, or "none found">

<!-- Findings are NOT in the handover (Item #367). analyse writes the per-finding
     ### F<N> records and classify writes the category totals to the findings
     file temp/findings-<AGENT>.md (see method-bug-hunt-3-analyse.md § Finding
     record format). tidy archives that file to temp/bughunt-runs/<target>-<date>.md. -->

## Tickets
- Created:
- Duplicates found:
- Mode: ticket | PR

## Report
- Path:
- Validation:
- Architecture update needed:

## Tidy
- Probes deleted:
- Session files deleted:
- Working tree clean:
- Workbench items created:

## Post-mortem notes

## Submethod timings
- Start:
- Survey:
- Analyse:
- Classify:
- Ticket:
- Report:
- Tidy:
- End:
```
