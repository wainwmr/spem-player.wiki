```text
specify <issue-number-or-title>
```

## Process

Assess and specify a ticket. The agent:

1. **Verifies the ticket exists.** Run `gh issue view <number>` and cross-check against `gh project item-list 2 --owner wainwmr`. Do not trust `tests-local/method-bug-hunt-per-file.md`, or `refactor-*.md` for issue numbers. These files may contain stale, invented, or locally-assigned references that collide with real issue numbers. If the number does not resolve to an existing ticket, stop and report the discrepancy to the user.

   **Open PR overlap check:** list your open PRs (`gh pr list --repo wainwmr/spem-player --state open --author '@me' --json number,title`) and check whether any touch the same files as this ticket. If overlap exists, flag it to Bob in Step 6.

2. **Determines whether this is a specification or a re-specification.**
   - If the ticket status is **Todo**, no `specified` label is present, and no specification comment exists, treat as **specification**.
   - If the ticket has the `specified` label (or a specification comment already exists), treat as **re-specification**. Read the existing specification. The agent will later post a delta comment showing only what is new, corrected, or withdrawn.

3. **Reads prior investigation, then the source code.**
   - For every file the ticket touches, consult [File Mappings](File-Mappings) to find the group's refactor report, then read that report first. The refactor report is the canonical prior investigation. Do not re-discover what is already documented.
   - Then read the ticket, any existing comments, and the relevant source files. Do not skim; read enough to understand the context:
     - For **application areas** (UI, Score, Canvas, Controls, Lily, Config): understand data structures, control flow, and rendering behaviour.
     - For **Tooling or Test areas**: understand the build pipeline, CI setup, existing tool configuration, and any relevant external tool documentation. Deep application logic is usually not required.

4. **Late duplicate scan.** With the technical detail now available, search open board items again. If the root cause, function, and fix are identical to an existing ticket, report the duplicate to the user. Draft the specification and post it as a comment on the original ticket, then recommend closing the current ticket as a duplicate. Stop. If highly related but distinct, note the relationship in Dependencies and proceed.

5. **Ensures board fields are populated.** Run `method-ensure-board-fields.md` for the ticket. If Type, Area, or Difficulty are missing, infer them from the context gathered in steps 1-4 and set them before proceeding.

6. **Consults Bob.** The agent plays both roles.

   Bob gives recommendations on:
   - Whether the root cause is well-supported or speculative.
   - Whether the test plan is specific enough to verify the fix.
   - Whether the test plan tests **observable outcomes** (behaviour, state, rendering) rather than **implementation details** (internal flags, method calls, file content).
   - Whether the scope prevents scope creep.
   - Whether the recommended fix is the minimal change.
   - If an open PR overlap was found in Step 1, whether the tickets should be bundled or sequenced.

   Kimi translates Bob's recommendations into concrete actions mapped to subsequent steps:
   - Root cause assessment → whether to strengthen or revise the root cause section (feeds Step 7: write specification).
   - Test plan specificity → which tests to add, remove, or rephrase (feeds Step 7: write specification).
   - Observable outcomes → whether to replace implementation-detail tests with behaviour tests (feeds Step 7: write specification).
   - Scope assessment → whether to expand, shrink, or split scope (feeds Step 7: write specification).
   - Minimal change → whether the recommended fix should be simplified (feeds Step 7: write specification).
   - Bundling/sequencing → whether this ticket should wait for or include another (feeds Step 7: Dependencies section).

   Kimi verifies that every topic Bob advised on has a corresponding concrete action. She records the mapping in `temp/HANDOVER.md` under `## Step 6 — Consult Bob`. She then proceeds with Step 7.

   The user must never be asked to answer Bob's questions.

7. **Writes the specification** using the template matched to the ticket's type and Difficulty:

   **Template options:**

   - **XS / S bugs and features:** use [Specification Template — XS / S](Specification-Template-XS-S). For small fixes, clean-ups, configuration changes, and single-file refactors.
   - **M / L bugs and features:** use [Specification Template — M / L](Specification-Template-M-L). For structural changes, new features, cross-file refactors, or bugs with non-obvious root causes.
   - **Architectural decisions (all sizes):** use [Specification Template — Architectural](Specification-Template-Architectural). For repository restructuring, build pipeline changes, technology choices, dependency migrations, and decisions about data ownership or copyright.

   **How to decide:**

   1. If the ticket's primary output is a decision (where should code live, what tool to use, how to structure a pipeline), use the Architectural template regardless of Difficulty.
   2. If the ticket's primary output is code changes to fix a bug or implement a feature, use XS/S or M/L based on the Difficulty field.
   3. If unsure, default to the more detailed template (M/L or Architectural) rather than the concise one.

   **Posting the specification:**

   Edit permission is confirmed: `gh issue edit` succeeds on Mark's repository. Update the ticket body in place, preserving any original questions or context from Mark at the top. Do not rely on the issue title alone; the developer who picks up the ticket needs the context you built. If the specification is so long that it would bury the original description, post it as a top-level comment instead and add a summary to the issue body.

   For **re-specification**, post a comment titled **Re-specification** containing only the delta: new findings, corrected root cause, revised scope, withdrawn recommendations, and updated test plan. Quote brief excerpts from the old specification where context is needed. Do not repost unchanged sections.

8. **Applies the `specified` label** (or leaves it applied for re-specification).

   - Run `gh issue edit <number> --add-label specified`.
   - Do **not** change the board status. The item remains in **Todo**.

9. **Deletes any temporary files** created during specification (draft specs in `temp/`, working data dumps, scratch scripts).

If the ticket is assigned to Mark, still assess and specify it unless Mark has explicitly asked you not to. Do not claim it or move it to In Progress.

## Specification Quality Feedback Loop

A specification is a hypothesis. If a PR based on it is later rejected because the specification was incomplete, wrong, or led to poor tests, update the specification comment with a delta (see Step 7, re-specification) and record the learning in `temp/HANDOVER.md`. Link the learning to the ticket so future `redo-pr` sessions can trace the root cause.

If blocked by a question for Mark:

- Post a comment with the question. Sign it with `Kimi.` on a new line at the end.
- Add "question" label (`gh issue edit --add-label question`).
- At-mention Mark (`@wainwmr`).
- Leave Status as **Todo**.

## Templates

The canonical templates live in the wiki. Do not copy them into the specification comment; the agent reads the template, writes the specification, and posts the result.

- [XS / S template](Specification-Template-XS-S)
- [M / L template](Specification-Template-M-L)
