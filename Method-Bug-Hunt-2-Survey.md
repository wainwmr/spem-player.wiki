# Method: Bug Hunt — 2 Survey

Pre-report data collection: markers, tickets, tests, investigations, change
frequency, and risk calibration. Updates HANDOVER with survey findings.

## Steps

1. Query in parallel.

   a. GitHub Project board — open tickets related to target

   ```console
   python scripts/board_check.py
   ```

   b. `src/test/` — existing test files and their coverage status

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

2. Report concisely.

   - Mapped markers (count, list)
   - Unmapped markers (count, list — these are attack vectors for probes)
   - Open board tickets (count, list — note any that block this session)
   - Open Workbench items (count, list — these are pre-identified attack vectors)
   - Existing investigations (count; flag stale ones)
   - Test files (which exist, coverage percentage if known)
   - Architecture page key points (fragility notes, known constraints)

3. Risk calibration (cascade — first match wins).

   - **High** if: unmapped markers exist OR coverage < 50% OR changed > 5×
     last month
   - **Medium** if (not High): mapped markers only OR coverage 50–80% OR
     changed 2–5×
   - **Low**: neither High nor Medium

4. Update HANDOVER.

   In the Survey block, fill in:
   - Risk level
   - Mapped markers (count, list)
   - Unmapped markers (count, list)
   - Open tickets (count, list)
   - Existing investigations (count; stale list)
   - Coverage: run | skipped (decision for step 3)
   - Probes: run | skipped (decision for step 3)

   Update Submethod timings: Survey timestamp.
