# Method: Bug Hunt — 2 Survey

Pre-report data collection: markers, tickets, tests, investigations, change
frequency, and risk calibration. Updates HANDOVER with survey findings.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-2-survey --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Query"`, no
`--from-step`). This method holds **no workspace lock** — it only reads and
writes local files, so every checkpoint is the lockless form (`--method` is
required so the call records with no lock held). On a failed step, do not
checkpoint — fix and re-run it.

### 1. Query in parallel

The bug-hunt preflight (start step 4, `python scripts/bughunt_preflight.py
<target>`) already gathered the mechanical half of this step: open
board/Workbench refs (a, c), test files (b), churn and last modifier (d), size
and encoding (e), and the `risk` inputs. Read them from that JSON; run the
sub-steps below only for what it does not carry (the cross-file pattern grep at
f, and coverage, which needs a run and lands in step 3).

a. GitHub Project board — open tickets related to target

```console
python scripts/board_check.py
```

b. `packages/pwa/src/test/` / `packages/scores/test/` — existing test files and their coverage status

c. Workbench — open Spem items for this target. Treat each as a pre-identified attack vector; carry them forward to the analyse step alongside any unmapped markers.

d. Change frequency and last modifier.

```console
git log --follow --oneline -- <target>
```

e. File size and encoding.

```console
wc -c <target>
file <target>
```

f. Cross-file pattern check (all treatments).

After reading the target file(s), identify distinctive patterns:

- Shared setup blocks (mocks, fixtures, DOM construction)
- Copied functions or logic
- Common imports that suggest coupling
- Test files importing the same module(s)

Run `grep -rn` for each distinctive pattern across the relevant source tree:

- For test files: `packages/pwa/src/test/`, `packages/scores/test/`
- For source files: `packages/pwa/src/`
- For build scripts: `packages/scores/build/`
- For group hunts: the group's file scope

For any pattern found in 2+ files, grep the architecture docs:

```console
grep -rn "<pattern>" tests-local/architecture-*.md
```

If the pattern is NOT in the architecture docs, it is a candidate for
cross-cutting documentation. Record it in the Survey block under
"Cross-file patterns" with file locations.

For group hunts, this step is the core of the survey — use it to identify
cross-file inconsistencies and variant drift.

g. Refactor report freshness (per-file targets only).

The existing refactor report was read in `1 start` step 7. Before relying on
its scope or coverage statements, verify it still describes the current file.

```console
python scripts/check_rr_freshness.py --target <target> --report <report-path>
```

`<report-path>` is the report resolved in `1 start` step 7
(`python scripts/bughunt_check.py --find-report "<target>"`). Do not
reconstruct the filename from the target — filenames lag path moves, so a
reconstructed name misses a live report whose Scope still names the target
(Item #507). The verdict turns on the target's **content**: the script compares the report's
recorded `Target file hash:` against the target's current EOL-normalised
SHA-256.

- If the report is **fresh**: record `RR freshness: fresh` in the HANDOVER
  Survey block and use the report normally.
- A `fresh` verdict may carry a **`commit-stamp lag`** note, meaning the
  report's recorded `Commit:` has fallen behind HEAD while the target file
  itself is unchanged. That is not staleness. The report's statements are
  current, it needs no extra scrutiny, and nothing is owed from you here: the
  report phase re-stamps `Commit:` when it writes the report. Record it as
  `fresh` and carry on (Item #1385).
- If the report is **stale**: the target's content has changed since the
  report was written. Record `RR freshness: stale (<reason>)` and
  treat the report's scope, coverage, and marker statements as historical,
  not current. Do not skip analysis based on a stale report's "no markers"
  or "full coverage" claims.

For group targets, skip this sub-step — group reports do not record a target
file hash.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-2-survey --step "1 Query"
```

### 2. Report concisely

- Mapped markers (count, list)
- Unmapped markers (count, list — these are attack vectors for probes)
- Open board tickets (count, list — note any that block this session)
- Open Workbench items (count, list — these are pre-identified attack vectors)
- Existing investigations (count; flag stale ones)
- Test files (which exist, coverage percentage if known)
- Architecture page key points (fragility notes, known constraints)
- Refactor report freshness: fresh / stale / N/A (group target)

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-2-survey --from-step "1 Query" --to-step "2 Report"
```

### 3. Risk calibration (cascade, first match wins)

- **High** if: unmapped markers exist OR coverage < 50% OR changed > 5×
  last month
- **Medium** if (not High): mapped markers only OR coverage 50–80% OR
  changed 2–5× last month
- **Low**: neither High nor Medium

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-2-survey --from-step "2 Report" --to-step "3 Risk calibration"
```

### 4. Update HANDOVER

In the Survey block, fill in:

- Risk level
- Mapped markers (count, list)
- Unmapped markers (count, list)
- Open tickets (count, list)
- Existing investigations (count; stale list)
- RR freshness: fresh | stale (<reason>) | N/A (group target)
- Coverage: run | skipped (decision for step 3)
- Probes: run | skipped (decision for step 3)

Update Submethod timings: Survey timestamp.

The Survey block (risk level especially) gates coverage and probe work in
analyse. Do not record the checkpoint until it is written to HANDOVER.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-2-survey --from-step "3 Risk calibration" --to-step "4 Update HANDOVER"
```
