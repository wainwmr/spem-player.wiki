# Submethod: Survey

Internal submethod. Called by `method-bug-hunt.md` only.

## Purpose

Gather existing knowledge about the target before reading code. Risk calibration
drives how deeply the analysis and probe steps run.

## Steps

1. Query in parallel — all of these simultaneously:

   a. `scripts/marker_registry.json` — markers mapped or unmapped for target file(s)

   b. GitHub Project board — open tickets related to target file(s) by filename
      or function name

   c. `src/test/` — existing test files covering the target; note coverage
      percentage if available from a recent coverage run

   d. `scripts/investigations/` — existing investigation files for the target;
      flag any with status `open` that may now be resolved or stale

   e. `git log --follow --oneline -20 <file>` — change frequency and last modifier

   f. File size and encoding:

      ```text
      wc -l <file>
      file <file>
      ```

2. Report concisely. One block:

   ```text
   Target: <file>
   Markers: <N mapped> (<list>); <N unmapped> (<list — these are probe attack vectors>)
   Open tickets: <N> (<list>)
   Investigations: <N existing> (<stale: list if any>)
   Tests: <file or "none">; coverage <N%> or "unknown"
   Change frequency: <N commits last month>, last by <author>
   ```

3. Risk calibration. Assign one level:

   - **High** — any of: unmapped markers exist; coverage < 50%; changed > 5×
     last month
   - **Medium** — mapped markers only; coverage 50–80%; changed 2–5× last month
   - **Low** — no markers; coverage > 80%; file stable (< 2 changes last month)

   State the level and the reason(s).

4. Decide depth:

   | Risk | Coverage run | Probes |
   | --- | --- | --- |
   | High | Yes (per-file only) | Yes (per-file only) |
   | Medium | Yes (per-file only) | No |
   | Low | No | No |

   Group targets: never run coverage or probes regardless of risk.

5. Update agent handover document.

   Append to the HANDOVER file:

   ```markdown
   ## Survey
   - Risk level: <high | medium | low>
   - Reason: <brief>
   - Mapped markers: <count> (<list>)
   - Unmapped markers: <count> (<list — attack vectors>)
   - Open tickets: <count> (<list>)
   - Investigations: <count> (<stale: list>)
   - Tests: <file or "none">; coverage <N%> or "unknown"
   - Coverage run: yes | no
   - Probes: yes | no
   ```
