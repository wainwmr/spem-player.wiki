# Method: Bug Hunt v4 — 3 Analyse (Prototype)

Standalone replacement for `method-bug-hunt-3-analyse.md` step 3 only.
All other bug hunt steps (1, 2, 4, 5) reference the existing v3 files
unchanged. Once this prototype is validated via walkthrough, refactor the
full suite as v4.

Changes from v3: three pr-review-toolkit agents inserted before the
existing static analysis. Steps 3a and 3b replace the former comment-density
heuristic and manual error-handling scan. Step 3c (static analysis) is
unchanged except that error-handling patterns are skipped (step 3b covers
them). Step 3d synthesises findings from all three steps.

## Inputs

- `$target` — path to the target file (set in method-bug-hunt-1-start.md)
- `$test_file` — path to the associated test file (set in start)
- Architecture sub-page already loaded (step 2 of the enclosing method)

## Step 3a — Toolkit: comment and test-coverage scan

Read both files:

```console
cat "$target"
cat "$test_file"
```

Launch the following two agents **in parallel**. Pass the full file content
directly in the prompt — these are not PR reviews; there is no diff.

**Agent A: comment-analyzer**

```text
Context: this is a bug hunt, not a PR review. There is no diff.
Target file: <$target>
Content: <full content of $target>
Task: identify attack vectors — places where bugs are likely to hide.
Focus on:
  - comments that contradict the code (the code has changed since the comment
    was written)
  - HAKs, TODOs, and hedges ("hope this works", "not sure why this is needed")
  - comments asserting invariants that the code does not enforce
  - comments describing behaviour that the surrounding code cannot produce
Do NOT comment on style, formatting, or completeness of comment coverage.
Report only critical and important findings. Use the format:
  Severity: critical | important
  File: <file>:<line>
  Description: <what the comment claims vs what the code does>
```

**Agent B: pr-test-analyzer**

```text
Context: this is a bug hunt, not a PR review. There is no diff.
Target file: <$target>
Test file: <$test_file>
Source content: <full content of $target>
Test content: <full content of $test_file>
Task: identify behaviours in the source file that have no test coverage.
Focus on:
  - branches and edge cases with no corresponding test
  - error paths that are untested
  - state combinations the tests do not exercise
These untested paths are prime hunting ground for defects.
Do NOT comment on test style or completeness for its own sake.
Report only critical and important findings. Use the format:
  Severity: critical | important
  File: <file>:<line>
  Description: <what behaviour is untested and why it is risky>
```

Wait for both agents to complete.

Collect findings. Filter to critical and important only; discard suggestions.
Label sequentially: AV-01, AV-02, … Present the list to the user.

Update HANDOVER: `Current step: 3a complete. N findings (A: x, B: y).`

## Step 3b — Toolkit: silent-failure scan

Launch one agent:

**Agent C: silent-failure-hunter**

```text
Context: this is a bug hunt, not a PR review. There is no diff.
Target file: <$target>
Content: <full content of $target>
Task: identify silent failures and swallowed errors — places where a defect
would produce wrong output or silent corruption rather than a visible error.
Focus on:
  - catch blocks that discard or log-without-rethrow the error
  - optional-chain expressions (?.) that produce undefined/null defaults
    silently
  - early returns with no logging or caller notification
  - Promise chains with no rejection handler
  - assignments that could fail silently (parseInt on non-numeric input,
    array access out of bounds, etc.)
Do NOT comment on style, formatting, or non-bug quality issues.
Report only critical and important findings. Use the format:
  Severity: critical | important
  File: <file>:<line>
  Description: <what fails silently and under what condition>
```

Wait for the agent to complete.

Collect findings. Filter to critical and important only. Label continuing
from step 3a (AV-NN where NN follows the last 3a label). Present to user.

Update HANDOVER: `Current step: 3b complete. N additional findings (C: n).`

## Step 3c — Static analysis

Read the target file end to end if not already in context.

Use the architecture sub-page (loaded in the enclosing method step 2) to
scope the analysis:

- What invariants must hold?
- What are the known fragile areas?
- What cross-file interactions exist?

Search for boundary conditions, off-by-one errors, type confusion, range
errors, and incorrect assumptions. **Skip error-handling patterns — step 3b
covers those.**

For each new finding (not already captured in 3a or 3b), add to the list
(AV-NN continuing the sequence). Present any new entries to the user.

This step may produce zero new findings if 3a and 3b were thorough.

Update HANDOVER: `Current step: 3c complete. N additional findings.`

## Step 3d — Synthesise attack vectors

Review the full AV-NN list from steps 3a, 3b, and 3c.

1. Deduplicate. Agents may report the same location or issue from different
   angles. Merge duplicates; retain the most specific description; note
   which agents flagged it.

2. Rank by likelihood and impact. Consider:
   - Is this path exercised in normal use?
   - Would a failure be visible to the user or silent?
   - Is the failure condition easy to trigger?

3. Produce a final numbered attack-vector list. This list is the input to
   step 4 (probe-writing) in the enclosing method.

Update HANDOVER: Findings block with final AV list, source agents, and
severities. Submethod timings: Analyse timestamp.

## Notes for the walkthrough

Watch for:

- Do the agents produce useful output when given whole-file content vs a diff?
- How much overlap is there between the three agents' findings?
- Does step 3c still find things the agents missed?
- Is the output volume manageable, or do the severity filters need tightening?
- Time cost vs quality gain: note rough wall-clock time for 3a and 3b.
