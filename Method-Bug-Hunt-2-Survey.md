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

   f. Cross-file pattern check (all treatments).

      After reading the target file(s), identify distinctive patterns:
      - Shared setup blocks (mocks, fixtures, DOM construction)
      - Copied functions or logic
      - Common imports that suggest coupling
      - Test files importing the same module(s)

      Run `grep -rn` for each distinctive pattern across the relevant source tree:
      - For test files: `src/test/`
      - For source files: `src/ts/`
      - For build scripts: `build/`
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
