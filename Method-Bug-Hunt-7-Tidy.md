# Method: Bug Hunt — 7 Tidy

Probe cleanup, session file cleanup, Workbench gap items, and Bob post-mortem.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Delete probes"`, no
`--from-step`). Only step 5 (the wiki Summary commit) claims the workspace lock.

### 1. Delete all probe files

```console
ls probes/
rm probes/<probe-files>
```

Verify none remain.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --step "1 Delete probes"
```

### 2. Session file cleanup

Canonical destinations for files this bug hunt created:

- Specifications → ticket body (already uploaded) → delete local copy
- Refactor reports → `wiki/` (already committed) → no local copy remains
- Probe scripts → deleted in step 1
- Scratch notes, coverage dumps → delete from `temp/`

Do not delete method files, `wiki/` files, `scripts/`, or `HANDOVER-*.md` files.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "1 Delete probes" --to-step "2 Session cleanup"
```

### 3. Verify working tree

```console
git status --short
```

Check for unexpected changes. Resolve before ending the session.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "2 Session cleanup" --to-step "3 Verify tree"
```

### 4. Process gap review

Review the session for steps that were unclear, missing, or caused
backtracking. For each gap, create a Workbench Meta item:

```console
python scripts/workbench.py add "<title>" --type Meta --source method-bug-hunt-7-tidy
```

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "3 Verify tree" --to-step "4 Process gap review"
```

### 5. Update the bug hunt queue and refactor report stats

Read `tests-local/bughunt-queue.json`. Find the entry for the current target.

- Set `last_run` to today's date (YYYY-MM-DD).
- Clear `status` to `""`.
- Set `priority` to `max(priority across all entries) + 1`.
- Set `reason` to a one-line summary: `"Scanned YYYY-MM-DD. <N> bugs, <N> tooling, <N> refactor, <N> investigations."`. Use the classification counts from the HANDOVER Findings block.
- Write the file back.

Full re-ranking is done at project-startup, not here.

Then update the refactor report and stats file:

a. Open `wiki/refactor-<target>.md`. Locate the `## Summary` block
   (inserted by `method-bug-hunt-6-report.md` step 1).

   If it exists: replace `Bugs filed: TBD` with `Bugs filed: N` (from the
   HANDOVER Findings block bug count) and update `Audited:` to today.

   If it does not exist (older report without a Summary block): insert one
   immediately after the header bullet list, before the first `##` section:

   ```text
   ## Summary

   - Refactor items: N
   - Investigation items: N
   - Bugs filed: N
   - Audited: YYYY-MM-DD
   ```

   Use counts from the HANDOVER Findings block.

b. Claim the workspace lock before committing to the wiki repo:

   ```console
   python ~/.local/bin/lock.py claim <AGENT> wiki --method bug-hunt-7-tidy --step "5 Update queue and stats" --interval 1 --timeout 290
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, COPILOT, VERA, TELE, or ZIMI).
   If the lock is held by another agent, wait — do not work around it. Run the claim
   synchronously and wait until it is free (default timeout ~5 minutes, 290s). Before
   waiting, note the holder's `method` and `step` fields to gauge the likely wait. If
   the timeout expires, ask the user.

   Commit and push:

   ```console
   cd wiki && git add refactor-<target>.md && git commit -m "tidy: update Summary in refactor-<target>.md" && git push
   ```

   Release the lock:

   ```console
   python ~/.local/bin/lock.py release
   ```

c. Write or update `tests-local/bughunt-stats.json` for this target. If the
   file does not exist, create it as an empty JSON object first. Preserve all
   other entries. The entry format:

   ```json
   {
     "refactor_items": N,
     "investigation_items": N,
     "bugs_filed": N,
     "last_audited": "YYYY-MM-DD",
     "last_hunt": "YYYY-MM-DD",
     "report_type": "per-file"
   }
   ```

End-of-step checkpoint (lockless, after release):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "4 Process gap review" --to-step "5 Update queue and stats"
```

### 6. Bob post-mortem

Play developer and Bob in alternating turns.

- **Developer:** "Here is what we found and how the session went."
- **Bob:** "What would have made this faster or more reliable?"

Capture candid observations. Do not filter for politeness. Write key
post-mortem findings to HANDOVER.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "5 Update queue and stats" --to-step "6 Bob post-mortem"
```

### 7. Next hunt recommendation

Assess whether the context built up during this hunt is worth exploiting
immediately — in this session.

Lead with an honest assessment of context temperature. A hunt that found
cross-file patterns, revealed unexpected architectural coupling, or produced
investigation items pointing at adjacent files is hot. A hunt that stayed
entirely within the target and found nothing pointing outward is not. Be
specific: "we traced the bar-scroll coupling into MusicScore.ts and know
exactly where the edge cases are" is a useful signal; "four self-contained
refactor items, no cross-file threads" is not worth exploiting.

Things worth drawing on — not exhaustive:

- Investigation items found: do they name specific adjacent files?
- Cross-file patterns from the Survey block: which other files share them?
- Architecture knowledge built up: what else in the same area would benefit
  while that knowledge is live?
- Files read during the hunt beyond the target itself
- How long since candidate files were last hunted? (Check
  `tests-local/bughunt-stats.json`.)

If context is worth exploiting, suggest up to three targets. For each: the
target, one sentence on why now beats later, and when it was last run.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "6 Bob post-mortem" --to-step "7 Next hunt recommendation"
```

### 8. Closing report to user

When reporting hunt results to the user, state the disposition of every
finding explicitly. Do not use "new findings" without qualification — it
is ambiguous between "I have documented these" and "I have fixed these".

Use this structure:

- **Documented in refactor report** — new findings added to
  `wiki/refactor-<target>.md` for future work. These are not yet actioned.
- **Confirmed pre-existing** — findings that matched an existing refactor
  item or ticket and were verified unchanged.
- **Actioned this session** — only for tooling bugs or process fixes
  actually applied during the hunt. Code refactors and user-facing bugs
  are never actioned during bug hunt; they are documented for future work.

Example:

```text
Refactor items: 8 (2 new and documented in the refactor report,
5 pre-existing confirmed unchanged, 1 refined with probe evidence)
Bugs: 0
```

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "7 Next hunt recommendation" --to-step "8 Closing report"
```

### 9. Update HANDOVER

In the Tidy block, fill in:

- Probes deleted: yes | no
- Session files deleted: yes | no
- Working tree clean: yes | no
- Workbench items created (list)

Add post-mortem notes to the Post-mortem notes section.

Update Submethod timings: Tidy and End timestamps.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "8 Closing report" --to-step "9 Update HANDOVER"
```
