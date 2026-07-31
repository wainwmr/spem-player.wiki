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
ls probes/<AGENT>/
rm probes/<AGENT>/<probe-files>
```

Delete from your own `probes/<AGENT>/` subdir only, never the shared
`probes/` root or a peer's subdir (Item #1446). Verify none remain there.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --step "1 Delete probes"
```

### 2. Session file cleanup

Canonical destinations for files this bug hunt created:

- Specifications → ticket body (already uploaded) → delete local copy
- Refactor reports → `wiki/` (already committed) → no local copy remains
- Probe scripts → deleted in step 1
- Scratch notes, coverage dumps → delete from `temp/`
- Reviewer scratch → `temp/bughunt-runs/<target>-<date>/reviewers/` (deleted as
  one unit with the run's archive at step 9)

Do not delete method files, `wiki/` files, `scripts/`, `HANDOVER-*.md` files, the
findings file (`temp/findings-<AGENT>.md` — the count consumers in steps 5 and 8
still read it; it is archived at step 9), or the `temp/bughunt-runs/` archive.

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
backtracking. For each gap, create a Workbench Local item:

```console
python scripts/workbench.py add "<title>" --type Local --source method-bug-hunt-7-tidy
```

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "3 Verify tree" --to-step "4 Process gap review"
```

### 5. Update the bug hunt list, refactor report, and stats

Mark the current target done through the list gadget. It sets `last_run` to
today, clears `status`, and normalises priorities to contiguous 1..N in one
atomic, lock-guarded write:

```console
python scripts/op.py --agent <AGENT> bughunt done <target>
```

Do **not** hand-edit `bughunt-list.json`. The old manual write set
`priority = max+1` without re-sorting, which left the list stored unsorted and
read as corruption (the `1 → 41 → 6` confusion, #445); the gadget's normalise
removes that by construction.

Do not set `reason` here either. The reason string is rebuilt from canonical
stats: `python scripts/op.py --agent <AGENT> bughunt refresh-reason <target>`
regenerates it now at tidy time, and `rerank_bughunt.py` (reachable as
`op.py bughunt rerank`) rebuilds all reasons at project startup. Setting it
manually creates a second source of truth that drifts.

Then update the refactor report and stats file:

a. Open `wiki/refactor-<target>.md`. Locate the `## Summary` block
   (inserted by `method-bug-hunt-6-report.md` step 3).

   If it exists: replace `Bugs filed: TBD` with the bug/tooling-bug ticket
   count from the findings file, replace `Tech debt filed: TBD` with the
   ticketable tech-debt ticket count, and update `Audited:` to today.

   If it does not exist (older report without a Summary block): insert one
   immediately after the header bullet list, before the first `##` section:

   ```text
   ## Summary

   - Defects: N (user-facing: N, internal: N)
   - Tech Debt: N
   - Investigations: N
   - False Positives: N
   - Known / Yeah-We-Know: N
   - Bugs filed: N
   - Tech debt filed: N
   - Audited: YYYY-MM-DD
   ```

   Use counts from the findings file.

b. Claim the workspace lock before committing to the wiki repo:

   ```console
   python ~/.local/bin/lock.py claim <AGENT> wiki --method bug-hunt-7-tidy --step "5 Update list and stats" --interval 1 --timeout 290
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

c. Write `tests-local/bughunt-stats.json` using the dedicated script. Do not
   write this file manually — the script validates the write and fails loudly
   if anything goes wrong.

   ```console
   python scripts/update_bughunt_stats.py <target> \
       --investigation <N> --bugs <N> \
       --ticketable-tech-debt <N> --hunt-date <YYYY-MM-DD> \
       [--reviewers {spawned,hand-applied,skipped,unrecorded}] \
       [--reviewer-yield <registry-name>=<N> ...]
   ```

   Pass the total bug count (bugs + tooling bugs) to `--bugs`. Pass the count of
   ticketable tech-debt tickets filed to `--ticketable-tech-debt`.

   If `--reviewers` is omitted, the script reads the coverage from the report's
   `- **Reviewers:**` header. Group reports and hunts predating the field are
   recorded as `unrecorded`.

   For each reviewer the hunt spawned in step 9, pass one
   `--reviewer-yield <registry-name>=<N>`, where N counts the candidates the
   findings file attributes to that reviewer before cold-gate verdicts (0 is
   valid and worth recording: the reviewer ran and yielded nothing). This is
   the accumulating evidence tier revisions run on (Andrew, 2026-07-17:
   heuristic selection stays; revised occasionally from this data). For a hunt
   with no spawned reviewers omit the flags; the entry then has no
   `reviewer_yield` key, which reads as unrecorded, not zero.

   `refactor_items` records the Summary "Tech Debt:" TOTAL (rr-only plus
   ticketed; the one convention, Item #1192), and the script derives it from
   the report Summary. Do not pass `--refactor` for a target with a report,
   and never hand-write a stats entry with a different number; `--refactor`
   exists only as the fallback for a target with no report Summary.

   The script prints `OK: updated` or `OK: created` on success. If it prints
   `FAIL`, stop. Do not record the step checkpoint until the script succeeds.

d. Verify the stats entry exists and matches what you intended:

   ```console
   python -c "import json; d=json.load(open('tests-local/bughunt-stats.json')); print(json.dumps(d['<target>'], indent=2))"
   ```

   Check that `last_hunt` is today and the counts match the findings file. If they do not match, re-run step 5c before proceeding.

e. Refresh this target's list reason from the stats you just wrote, so the
   list does not lie until the next rerank (#496). The `reason` field is
   otherwise only rebuilt by `rerank_bughunt`; this regenerates it now via
   the same `build_reason` logic:

   ```console
   python scripts/op.py --agent <AGENT> bughunt refresh-reason <target>
   ```

   `validate_bughunt_list`'s coherence check (#498) warns when a reason's
   date or counts disagree with `last_run`/stats, so this keeps it quiet.

End-of-step checkpoint (lockless, after release and verification):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "4 Process gap review" --to-step "5 Update list and stats"
```

### 6. Bob post-mortem

Play developer and Bob in alternating turns.

- **Developer:** "Here is what we found and how the session went."
- **Bob:** "What would have made this faster or more reliable?"

Capture candid observations. Do not filter for politeness. Write key
post-mortem findings to HANDOVER.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "5 Update list and stats" --to-step "6 Bob post-mortem"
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

**Chaining the top pick (sweep sessions only; hunts are atomic by
default).** A hunt normally ends here: one hunt per session, work kept
atomic. Chaining is reserved for a declared sweep (the user or a dispatch
said this session is a sweep of several hunts). Inside a sweep, if the
top pick fits the remaining runway, begin `bug-hunt <target>` in this
same session once the rest of tidy completes, so boot is paid once across
the sweep instead of once per hunt. The check is mechanical:

1. Run `python scripts/bughunt_preflight.py <target>` and read
   `estimated_cost.parent_tokens` for the top pick.
2. Read the remaining runway: `python ~/.local/bin/context.py` (tokens
   used and the window).
3. Chain when the remaining runway comfortably exceeds `parent_tokens`,
   with margin to spare before the compaction trigger. Otherwise
   recommend a restart or a dispatch for that target instead.

Compare against `parent_tokens`, **not** the full-hunt estimate: the
reviewer spawns (`spawn_tokens`) burn their own subagent windows, not the
parent's runway, so only the parent cost gates in-session chaining.

Outside a declared sweep, end the session after tidy and let the
recommendation above feed a fresh session or a dispatch (Andrew,
2026-07-18: hunts stay atomic; chaining is for sweeps). A restart inside
a sweep also stays legitimate whenever context is tired or the next hunt
deserves a cold start (Andrew's "bounded jobs, restarts as required"
ruling, 2026-07-17).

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

- **Actioned this session** — only for process fixes actually applied
  during the hunt. Bugs, tooling bugs, and code refactors are never
  actioned during bug hunt; they are documented for future work.

- **Incidents** — any destructive-op incident from the run (for example, a
  reviewer scratch dir deleted wholesale instead of scoped to the run), with
  the harm and the fix applied.

Example:

```text
Refactor items: 8 (2 new and documented in the refactor report,
5 pre-existing confirmed unchanged, 1 refined with probe evidence)
Bugs: 0
Incidents: none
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

**Archive the findings file (last action, decision B).** Now that the count
consumers (steps 5 and 8) have run, archive it: move `temp/findings-<AGENT>.md`
to `temp/bughunt-runs/<target>-<date>.md` (create `temp/bughunt-runs/` if needed),
using the hunt's target and today's date. Archiving last keeps the counts
readable throughout tidy and leaves no instruction pointing at a moved file.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-7-tidy --from-step "8 Closing report" --to-step "9 Update HANDOVER"
```
