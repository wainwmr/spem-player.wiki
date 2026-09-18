# Sub-method: `fixnow` — apply a local finding now, or file it

```text
fixnow <target>
```

Called inline by any finding-producing method (scrutinise, work, redo-pr,
vera-gate, recover). Disposes of a single finding about local-only content:
apply the fix now, or file it. Eliminates the "surface in chat" and "fix small
things now" patterns that lose findings.

**Two dispositions, not five (Andrew, 2026-08-03).** The earlier set folded
into these: a doc edit is an apply (both write through `apply-shared`), a
deferred decision is a file with `--undecided`, and `nothing-matched` was never
chosen, it is what the step 2 and step 3 checks return. `method-sub-vera-gate.md`
keeps a wider set of its own (`comment-existing`, `modify-rr`, `new-ticket` and
the older names) because the gate uses `update-doc` against `apply-now` to decide
whether a finding needs a regression test written in-gate. That distinction is
the gate's, not this method's.

This method is lockless — it performs only read-only evidence gathering and
issue filing. The caller claims the lock around any write the outcome requires.

**Load ARCH (system-touching method).** Boot no longer loads `tests-local/ARCH.md`; the system-touching methods load it themselves. Read it in full before proceeding (fixnow greps ARCH for coverage and can update it).

## Principle — every finding terminates in an action

No finding dangles: each ends in an applied edit or a filed item, and **none
is "leave it open".** Filing a deferred-decision Local item is itself the
committed action, a dead thread closed rather than abandoned. The
outcome line is the deliverable, not the classification: do not stop at a verdict
without executing its outcome. (ARCH § Dispose, don't assess.)

## Inputs

The caller supplies, in prose:

- **Target file path** — the local-only file the finding concerns
  (e.g. `scripts/boot_data.py:45`, `tests-local/method-work.md`,
  `AGENTS-LOCAL.md § Workspace coordination`).

- **Finding summary** — one-paragraph description of the suspected problem
  and proposed fix shape if known.

- **Evidence pointer** — scrutinise audit entry, observation during work,
  recover audit finding, Vera report line.

## Procedure

### Step 1: Identify the target's canonical home

For a method file → the method file itself.
For a script → its own docstring (the catalogue `tests-local/scripts.md`
is generated from it), `AGENTS-LOCAL.md` § Scripts for routing and trap
prose, or `tests-local/ARCH.md`.
For `ARCH.md` / `AGENTS-LOCAL.md` → the file itself.
For a wiki page → the wiki page (source in `tests-local/` or `~/.local/bin/`
if synced; wiki-native if not).

If no canonical home exists, the finding is about a documentation gap. That is
a doc edit, so it takes **Apply-now**.

### Step 2: Match against open Workbench Local items

Scan open Local items:

```console
python scripts/workbench.py list --type Local
```

Look for existing entries that cover the same file, same root cause, and same
fix shape. The bar is **exact match**.

If matched:

- Existing entry is correct → **Nothing-matched**: return its pointer and stop.
- Existing entry needs refinement → **File** (edit the item).
- Existing entry is now resolved → **Apply-now** on the doc; annotate and close
  the item.

### Step 3: Match against canonical docs

Grep method files, `ARCH.md`, and `AGENTS-LOCAL.md` for existing coverage.
The bar is exact match.

If matched and nothing to add → **Nothing-matched**: return its pointer and
stop.
If matched but the doc is stale or incomplete → **Apply-now**.

### Step 4: Choose the disposition

If no existing tracker captures the finding, choose between two:

- **Apply-now** — cheap and contained enough to apply inline without
  derailing: a handful of files, a modest edit, no substantial new tests,
  root cause understood. Kind does not gate it (a small feature qualifies as
  readily as a repair) and a small, settled design call is fine. A stale,
  incomplete or contradictory method file, `ARCH.md`, `AGENTS-LOCAL.md` or wiki
  page is an apply too: the edit goes through `apply-shared` either way.
  **A fixnow-scale feature stays inside fixnow's own smallness test.** The board
  approval gate covers *board-scale* features, which need a ticket and Andrew's
  `approved` label before they can be worked; a fixnow feature has no ticket, so it
  can carry no such label, and the two rules do not conflict. See the note on Workbench item #1295 (D13; the spec is deleted).

- **File** — too costly to do inline: wide blast radius, many files,
  substantial new tests, long to write, or a design decision still open that
  the current agent should not settle alone. A finding you are genuinely
  uncertain about after one pass is filed `--undecided`, with the mandatory
  fields in 5.2.

Step 4 is where the evidence budget bites. If one pass does not yield a
confident choice, file it undecided rather than guess. That is a committed
action in its own right, not a finding left open.

### Step 5: Execute the disposition

Per the sections below. Each has a defined action and a defined return value to
the caller.

## Outcomes

### 5.1 Apply-now

Apply the edit via `op.py apply-shared` — the mandatory path for any shared
file (a method, a script, `ARCH`, `AGENTS-LOCAL`, `~/.local/bin/*.py`): it
claims, re-reads, writes and releases in one sub-second hold. Never hand-roll
a claim/edit/release around a file edit (`AGENTS-LOCAL.md` § Editing shared
files). One apply-shared burst per finding.

A doc fix is this same outcome: a stale or contradictory method file, `ARCH.md`,
`AGENTS-LOCAL.md` or wiki page is edited the same way, through `apply-shared`.
A behaviour-shaping wording change to a method file, skill file, or
agent-instruction file gets the inline Clive consult first (`AGENTS-LOCAL.md`
§ Wording changes to agent-instruction files require Clive), and a change to
`AGENTS-LOCAL` or Eric goes to Aggie first (`tests-local/method-aggie-intake.md`).

Excluded paths (`tests-local/`, `scripts/`, `AGENTS-LOCAL.md`,
`~/.kimi/skills/`) need no source-tree commit; `update_wiki.py` and
`sync_tools.py` pick the change up, each claiming its own short lock. For method
files and architecture pages, edit the source then run `scripts/update_wiki.py`
if the wiki mirror needs refreshing. A non-file shared mutation the outcome
needs (a push, a board move) takes its own short claim-late/release-early.

Return the edited file and section (or the wiki/sync commit hash where one
exists) in the outcome line.

### 5.2 File

File via `python scripts/workbench.py add "<title>" --type Local --source
method-fixnow --body <body>`. See `tests-local/method-item.md` for the full
procedure.

**A finding you cannot settle in one pass is filed `--undecided`** (`--type
Local --undecided`, no subtype) with these mandatory body fields:

```markdown
**Question:** <one-paragraph statement of what needs to be decided>

**Evidence gathered:** <bullet list of what was looked at and what was found>

**Decision needed:** <what input would resolve the question>
```

Refuse the undecided filing if any field is empty. Default back to step 4 and
choose with what's there. An undecided item is resolved later by `investigate`,
which calls `fixnow` again with the additional evidence.

Return the item number in the outcome line.

### 5.3 Nothing-matched

Not a disposition you choose. It is what steps 2 and 3 return when an open
Workbench item or a canonical doc already covers the finding: return the
pointer to that tracker and stop, with no modifications.

Optionally close a stale Workbench item that should have been resolved already.

## Return to caller

End every call with one line:

```text
fixnow(<target>): <outcome> — <pointer to artifact>
```

Examples:

- `fixnow(tests-local/method-work.md): nothing-matched — Local item 147`
- `fixnow(scripts/boot_data.py): apply-now — gather fixed via apply-shared (synced to spem-tools)`
- `fixnow(AGENTS-LOCAL.md): apply-now — updated § Workspace coordination`
- `fixnow(tests-local/ARCH.md): file — filed Local #412`
- `fixnow(scripts/queue_check.py): file — filed Local #413 (undecided)`

The caller records this line as the finding's Resolution.
