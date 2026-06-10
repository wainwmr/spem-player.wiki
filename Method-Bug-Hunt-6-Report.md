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
into the report. No exceptions.

For each investigation item:

a. **Dedup check.** Run `python scripts/workbench.py list --type Spem` and
   scan for an existing item covering this specific finding — same evidence
   gap, same proposed action. A related item on a neighbouring topic does
   not count; create a new item unless the match is exact.

b. **If not already tracked:** create with:

   ```console
   python scripts/workbench.py add "<title>" --type Spem --source "bug hunt: <target-filename>"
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

1. Create or update `wiki/refactor-<filename>.md`. Use LF line endings.

   **Naming collision guard:** `<filename>` is the bare filename, not the full
   path. If two files in different directories share the same name, use a
   path-stem form instead: `<dir>-<filename>` (e.g.
   `refactor-build-postprocessSvg.mjs.md`). The `Scope:` field in the header
   always records the full path regardless.

2. Header block (required fields):

   ```text
   Generated: <YYYY-MM-DD HH:MM>
   Updated: <YYYY-MM-DD HH:MM>
   Commit: <short hash>
   Scope: <target file path>
   Target file hash: <sha256 of target file>
   ```

   Set both `Generated` and `Updated` to the current timestamp (`YYYY-MM-DD HH:MM`)
   on every bug hunt run. On non-bug-hunt edits (post-work updates, re-specs),
   change `Updated` only.

3. Required sections (write "None identified." if a section has no content):

   a. File-level summary (purpose, role, consumption path)
   b. Code character (style, complexity, emotional indicators)
   c. Markers and attack vectors
   d. Test coverage (percentages, untested branches, Must/Should/Skip).
      Note: for tooling files (`build/*.mjs`, `build/*.py`), custom-element
      analysis items (DOM lifecycle, `attributeChangedCallback`, etc.) do not
      apply.
   e. Call frequency (how often invoked, hot paths)
   f. Static analysis findings
   g. Refactor items
   h. Investigation items — must back-link every item to its Workbench
      item or board ticket using the linked format:
      `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN) — <title>`.
      Do not write plain-text `Workbench #NNN` — that form is legacy and
      invisible to `apply_board_status.py`.
   i. Already tracked (ticket links with board status)

#### Group branch

1. Create or update `wiki/refactor-<groupname>.md`. Use LF line endings.

2. Header block:

   ```text
   Generated: <YYYY-MM-DD HH:MM>
   Updated: <YYYY-MM-DD HH:MM>
   Commit: <short hash>
   Scope: <list of files covered>
   ```

   Set both `Generated` and `Updated` to the current timestamp on every bug hunt
   run. On non-bug-hunt edits, change `Updated` only.

   No target file hash (group reports are exempt from this field).

3. Required sections (write "None identified." if a section has no content):

   a. Group-level summary (what the files are, how they relate)
   b. File inventory (one block per file: path, purpose, encoding,
      consumption path, last modified)
   c. Static errors (syntax, encoding, parse failures)
   d. Cross-file inconsistencies (variant drift, edition divergence,
      desync between source and generated artefacts)
   e. Type-specific section — see the relevant architecture sub-page for scope
   f. Refactor items
   g. Investigation items — must back-link every item to its Workbench
      item or board ticket using the linked format:
      `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN) — <title>`.
      Do not write plain-text `Workbench #NNN` — that form is legacy and
      invisible to `apply_board_status.py`.
   h. Already tracked

   Note: group report type is auto-detected from the header (absence of
   "Target file hash"). The type-specific section (whose name varies by
   group type) is not enforced by the validator — only the seven named
   sections are checked.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-6-report --from-step "1 Workbench items" --to-step "2 Write report"
```

### 3. Write `## Summary` block

After all sections are written, insert a `## Summary` block immediately after
the header bullet list (before section 1). Count numbered items in the Refactor
items and Investigation items sections, then write:

```markdown
## Summary

- Refactor items: N
- Investigation items: N
- Bugs filed: TBD
- Audited: YYYY-MM-DD
```

`Bugs filed: TBD` is a placeholder. `method-bug-hunt-7-tidy.md` step 5 replaces
it with the real count from the HANDOVER Findings block.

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

```console
cd wiki && git add -A && git commit -m "bug-hunt: update refactor-<name>.md" && git push
```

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
