# Method: Bug Hunt — 6 Report

Refactor report creation or update, investigation file management, wiki sync,
and architecture update check.

## Steps

These steps apply to **both** treatments (`per-file` and `group-*`); step 2
branches by treatment. This method is **T18-gated**: at the **end of every
step**, record the transition under this method's own name (the bug-hunt phase
is in the method name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Workbench items"`, no
`--from-step`). Only step 7 (the wiki commit) claims the workspace lock.

### 1. Workbench items for investigation findings — MANDATORY GATE

Do not write or update any section of the refactor report until this
step is complete. Every investigation item identified during
Analyse/Classify must have a tracking number before it is written
into the report. No exceptions. The investigation items are the findings in
`temp/findings-<AGENT>.md` whose classify outcome is Investigation — read them
from there, not from memory, so this survives a compaction.

For each investigation item:

a. **Dedup check.** Run `python scripts/workbench.py list --type Spem` and
   scan for an existing item covering this specific finding — same evidence
   gap, same proposed action. A related item on a neighbouring topic does
   not count; create a new item unless the match is exact.

b. **If not already tracked:** create with:

   ```console
   python scripts/workbench.py add "<title>" --type Spem --subtype investigate --source "bug hunt: <target-filename>"
   ```

   Reference any related existing items in the body, but do not substitute
   them for a new item.

c. **If already tracked and now resolved:** close it.

d. **Record the item number.** You will need it for step 2.

After processing all investigation items, tell the user which Workbench
items were created and which were closed, by title and item number.

**Checkpoint:** read the investigation list aloud and confirm each item
has a number. Only proceed to step 2 once confirmed.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --step "1 Workbench items"
```

### 2. Write or update the refactor report

#### Per-file branch

1. If `bug-hunt-1-start` step 7 resolved an existing report, update that file
   in place, even if its name is a legacy path-stem; do not create a second
   report under a different name. Only when no report was found, create
   `wiki/refactor-<filename>.md`. Use LF line endings.

   **Naming collision guard (new reports only):** `<filename>` is the bare
   filename, not the full path. If two files in different directories share the
   same name, use a path-stem form instead: `<dir>-<filename>` (e.g.
   `refactor-build-postprocessSvg.mjs.md`). The `Scope:` field in the header
   always records the full path regardless.

2. Header block (required fields):

   ```text
   - **Generated:** <YYYY-MM-DD HH:MM UTC>
   - **Updated:** <YYYY-MM-DD HH:MM UTC>
   - **Commit:** <short hash>
   - **Scope:** <target file path>
   - **Target file hash:** <output of `python scripts/check_rr_freshness.py --hash <target>`> (EOL-normalised; do not hand-roll the sha256 — the checker and this field must share one implementation, Item #1194)
   - **Reviewers:** <spawned|hand-applied|SKIPPED (<reason>)>: <comma-separated names>
   ```

   **The `Reviewers` field is the insurance record** (`ARCH.md` § Defect-detection
   insurance). It states whether the step-9 toolkit reviewers ran, and how, so a
   zero-defect result can be trusted from the report alone rather than by reading
   the hunter's session. `spawned` means launched as subagents in their own fresh
   context — any family: Claude by registry name, Kimi by registry name where
   the session carries the agent-spec registration, or by pointer-prompt via a
   builtin subagent (still a fresh-context spawn; the mechanism is
   `tests-local/reviewers/README.md`). `hand-applied` means the hunting agent
   read the definitions and applied their prompts as lenses in its own window —
   a weaker, self-anchored review, so say so plainly; since the 2026-07-16
   registration fix no family is forced into it. Anything not run is `SKIPPED`
   with its reason, exactly as the group track records.
   Examples:

   ```text
   - **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter
   - **Reviewers:** hand-applied: code-reviewer, type-design-analyzer, silent-failure-hunter, spem-domain
   - **Reviewers:** SKIPPED (group target: universal cross-file lens only)
   ```

   The bold-bullet form is load-bearing: `validate_refactor_report.py` keys on
   `- **Generated:**` / `- **Commit:**` exactly. Two further validator rules the
   section list does not state: the Markers section must contain list items
   (bullet the "none found" statement), and the Call frequency section must name
   call sites or entry points (a word like "invoked", "imported", "call").

   Set both `Generated` and `Updated` to the current timestamp (`YYYY-MM-DD HH:MM UTC`)
   on every bug hunt run. On non-bug-hunt edits (post-work updates, re-specs),
   change `Updated` only.

3. Required sections (write "None identified." if a section has no content).
   Sections a–f are the analysis narrative (reality, carried over unchanged);
   g–l are the classification sections (the buckets of *What is a Bug*).

   a. File-level summary (purpose, role, consumption path)
   b. Code character (style, complexity, emotional indicators)
   c. Markers and attack vectors
   d. Test coverage (percentages, untested branches, Must/Should/Skip).
      Note: for tooling files (`build/*.mjs`, `build/*.py`), custom-element
      analysis items (DOM lifecycle, `attributeChangedCallback`, etc.) do not
      apply.
   e. Call frequency (how often invoked, hot paths)
   f. Static analysis findings
   g. Defects — real, broken findings (see *What is a Bug*, Q1 and Q2). Each
      entry's first line carries an axis tag (`user-facing` or `internal`); a
      ticketed finding also carries its linked ticket ref `[#NNN](url)`, which
      `apply_board_status` annotates with board status.
   h. Tech Debt — real but not broken (merely imperfect). Renamed from
      "Refactor items".
   i. Investigations — transient holding pen for findings that need another
      pass; near-empty at rest is normal, not a failure. Renamed from
      "Investigation items". Back-link every item to its Workbench item using
      the linked format
      `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN) — <title>`
      (never plain-text `Workbench #NNN`, which is legacy and invisible to
      `apply_board_status.py`). Placement is the state: an active entry is open;
      move it to the Resolved tail when closed.
   j. False Positives — real-looking but not real (see *What is a Bug*).
   k. Known / Yeah-We-Know — a hand-written bucket: real, broken defects we
      ship because the fix is not worth it and they clear the harm-floor (see
      *What is a Bug*, Q3 and Q8 to Q10). Write the finding here directly, with
      its classification (Bug or Tooling Bug) still visible. Not a generated
      index.
   l. Resolved — history tail of fully-resolved entries, rolled here by the
      housekeeper. Do not hand-edit; write "None identified." on a fresh report.

   "Already tracked" is gone; a ticketed finding carries its linked ticket ref inline on its
   Defect entry, which `apply_board_status` annotates.

#### Group branch

1. Create or update `wiki/refactor-<groupname>.md`. Use LF line endings.

2. Header block:

   ```text
   - **Generated:** <YYYY-MM-DD HH:MM UTC>
   - **Updated:** <YYYY-MM-DD HH:MM UTC>
   - **Commit:** <short hash>
   - **Scope:** <list of files covered>
   ```

   Set both `Generated` and `Updated` to the current timestamp on every bug hunt
   run. On non-bug-hunt edits, change `Updated` only.

   No target file hash (group reports are exempt from this field).

3. Required sections (write "None identified." if a section has no content).
   Sections a–e are the analysis narrative (carried over unchanged); f–k are
   the classification sections (the buckets of *What is a Bug*).

   a. Group-level summary (what the files are, how they relate)
   b. File inventory (one block per file: path, purpose, encoding,
      consumption path, last modified)
   c. Static errors (syntax, encoding, parse failures)
   d. Cross-file inconsistencies (variant drift, edition divergence,
      desync between source and generated artefacts)
   e. Type-specific section — see the relevant architecture sub-page for scope
   f. Defects — real, broken findings (see *What is a Bug*). Each entry carries
      an axis tag (`user-facing` or `internal`); a ticketed finding also
      carries its linked ticket ref `[#NNN](url)`, which `apply_board_status`
      annotates.
   g. Tech Debt — real but not broken. Renamed from "Refactor items".
   h. Investigations — transient holding pen; near-empty at rest is normal.
      Renamed from "Investigation items". Back-link every item to its Workbench
      item using the linked format
      `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN) — <title>`
      (never plain-text `Workbench #NNN`). Placement is the state: an active entry
      is open; move it to the Resolved tail when closed.
   i. False Positives — real-looking but not real (see *What is a Bug*).
   j. Known / Yeah-We-Know — a hand-written bucket: real, broken defects we ship
      (not worth fixing, clears the harm-floor; see *What is a Bug*). Write the
      finding here directly. Not a generated index.
   k. Resolved — history tail, rolled here by the housekeeper. Do not hand-edit.

   "Already tracked" is gone; a ticketed finding carries its linked ticket ref inline on its
   Defect entry, which `apply_board_status` annotates.

   Note: group report type is auto-detected from the header (absence of
   "Target file hash"). The type-specific section (whose name varies by
   group type) is not enforced by the validator.

#### Disposition (read, not stored)

Do not tag entries. A finding's disposition is read from where it lives, not
stored on the line:

- A **ticketed** finding (Bug, Tooling Bug, or ticketed Tech Debt) carries its
  linked ticket ref `[#NNN](url)` on the marker line; `apply_board_status`
  annotates it with the live board status.
- An **rr-only** finding (rr Tech Debt, Known / Yeah-We-Know, False Positive)
  shows its state by section placement: in an active section it is live; rolled
  to the Resolved tail it is resolved.
- An **Investigation** is tracked by its Workbench item.

When recording a resolution in the `## Resolved` tail or in place (for example,
"Resolved: fixed in PR #N" or "re-applied in PR #N"), cite the `main`-evidence
that proves the change is live. If the PR is not merged, the work is
designed-not-merged: record the true state, do not claim "fixed".

Do not add the old `open` / `fixed` / `accepted:` / `resolved` tags to a new
entry; they are retired (see `tests-local/what-is-a-bug.md`).

**Converting a legacy report (strangler-fig).** When you update an existing
report, convert the entries you touch: strip any legacy
`open` / `fixed` / `accepted:` / `resolved` tag, replace a bare `#NNN` with the
linked `[#NNN](url)` form, and if the report still carries a generated Known
index, rewrite that section as the hand-written bucket. Convert only what you
touch; the full sweep of every report is the fruit bush (#524), not this hunt.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "1 Workbench items" --to-step "2 Write report"
```

### 3. Write `## Summary` block

After all sections are written, insert a `## Summary` block immediately after
the header bullet list (before section 1). Count entries per classification
section, then write:

```markdown
## Summary

- Defects: N (user-facing: N, internal: N)
- Tech Debt: N
- Investigations: N
- False Positives: N
- Known / Yeah-We-Know: N
- Bugs filed: TBD
- Tech debt filed: TBD
- Audited: YYYY-MM-DD
```

`Bugs filed: TBD` is a placeholder for the count of bug/tooling-bug tickets
actually filed this hunt; `Tech debt filed: TBD` is the placeholder for
ticketable tech-debt tickets filed. `method-bug-hunt-7-tidy.md` step 5 replaces
both with the real counts from the findings file. The Resolved tail is not
counted here; the housekeeper (`method-audit-refactor-reports.md`) maintains it.

If `## Summary` already exists (re-run on same report), update the counts and
`Audited` date in place.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "2 Write report" --to-step "3 Summary block"
```

### 4. Architecture doc update check

Before committing the report, review findings for cross-cutting knowledge.
**Mandatory trigger:** if the Survey block lists any cross-file patterns,
you must evaluate them for architecture documentation.

Consider these as candidate categories:

- Environmental constraints affecting multiple files (runtime, OS,
  test harness, browser quirks)
- Conventions or patterns shared across multiple files
- Discrepancies between documented or tested behaviour and actual behaviour
- Hot-path code paths with thin or indirect coverage across the codebase

For any finding that matches a category, apply the three-question gate in
`method-sub-update-architecture.md`. If the finding is cross-cutting, run
that method now and adjust the report draft before committing, so the
report references the architecture page rather than duplicating its content.

**Default:** update the architecture page unless you can justify why the
finding is strictly file-specific. "I did not see it in other files" is not
sufficient justification if the Survey step found 2+ occurrences.

Record in HANDOVER: Architecture update needed (yes | no).

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "3 Summary block" --to-step "4 Arch update check"
```

### 5. Validate (per-file only until `--group` flag ships)

```console
python scripts/validate_refactor_report.py wiki/refactor-<name>.md
```

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "4 Arch update check" --to-step "5 Validate"
```

### 6. Update `wiki/Home.md` if the report is not already listed

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "5 Validate" --to-step "6 Update Home"
```

### 7. Commit and push to wiki

Claim the workspace lock to prevent conflict with a concurrent `update_wiki.py` run.

First, check and report current state:

```console
python ~/.local/bin/lock.py status
```

Then claim:

```console
python ~/.local/bin/lock.py claim <AGENT> wiki --method bug-hunt-6-report --step "7 Commit to wiki" --interval 1 --timeout 290
```

Replace `<AGENT>` with your agent name (CLAUDE, KIMI, COPILOT, VERA, TELE, or ZIMI).
If the lock is held by another agent, wait — do not work around it. Run the claim
synchronously and wait until it is free (default timeout ~5 minutes, 290s). Before
waiting, note the holder's `method` and `step` fields to gauge the likely wait. If
the timeout expires, ask the user.

Stage only what this hunt changed — the refactor report, plus `Home.md` if step 6
updated it — never `git add -A`. The wiki repo is shared, so `-A` sweeps in any
other unstaged change (a prior session's edit, another agent's in-flight page).
Then run the commit guard before committing.

```console
cd wiki
git add refactor-<name>.md          # plus Home.md if step 6 updated it
git diff --cached --name-only        # commit guard: ONLY the files you intended?
git commit -m "bug-hunt: update refactor-<name>.md"
git push
```

If `git diff --cached --name-only` lists anything beyond the files you staged,
stop and investigate the unexpected change rather than committing it.

```console
python ~/.local/bin/lock.py release
```

End-of-step checkpoint (lockless, after release):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "6 Update Home" --to-step "7 Commit to wiki"
```

### 8. Update HANDOVER

In the Report block, fill in:

- Path (wiki/refactor-<name>.md)
- Validation (passed | failed <reason>)
- Architecture update needed (yes | no)

Update Submethod timings: Report timestamp.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "7 Commit to wiki" --to-step "8 Update HANDOVER"
```
