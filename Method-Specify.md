# Method: Specify

```text
specify <issue-number-or-title>
specify all
```

## Specify Single Ticket

Assess and specify a ticket in **Todo**. The agent:

1. **Verifies the issue exists.** Run `gh issue view <number>` and cross-check against `gh project item-list 2 --owner wainwmr`. Do not trust `tests-local/method-bug-hunt-per-file.md`, or `refactor-*.md` for issue numbers. These files may contain stale, invented, or locally-assigned references that collide with real issue numbers. If the number does not resolve to an existing issue, stop and report the discrepancy to the user.
2. Reads the issue, any existing comments, and the relevant files. Do not skim; read enough to understand the context:
   - For **application areas** (UI, Score, Canvas, Controls, Lily, Config): understand data structures, control flow, and rendering behaviour.
   - For **Tooling or Test areas**: understand the build pipeline, CI setup, existing tool configuration, and any relevant external tool documentation. Deep application logic is usually not required.
   - If a refactor report exists for the target file in `tests-local/`, consult it for prior investigation detail.
3. **Late duplicate scan.** With the technical detail now available, search open board items again. If the root cause, function, and fix are identical to an existing ticket, report the duplicate to the user. Draft the specification and post it as a comment on the original ticket, then recommend closing the current ticket as a duplicate. Stop. If highly related but distinct, note the relationship in Dependencies and proceed.
4. Sets Type, Area, and Difficulty on the board (assessment).
5. Writes a specification. If you have permission to edit the issue body, update it in place, preserving any original questions or context. If you do not have permission (common on Mark's repo), post the full specification as a top-level comment. Do not rely on the issue title alone; the developer who picks up the ticket needs the context you built.
6. Moves Status to **Specified**.
7. Deletes any temporary files created during specification (draft specs in `temp/`, working data dumps, scratch scripts).

If the issue is assigned to Mark, still assess and specify it unless Mark has explicitly asked you not to. Do not claim it or move it to In Progress.

If blocked by a question for Mark:

- Post a comment with the question.
- Add "question" label (`gh issue edit --add-label question`).
- At-mention Mark (`@wainwmr`).
- Leave Status as **Todo**.

## Specify All

Process all tickets currently in **Todo**. Assess and specify each in turn. Report progress.

## Specification Template

When specifying, the ticket body or comment must contain at minimum the following sections. Do not omit sections because they seem obvious; the developer who picks up the ticket may not have the context you built during assessment. Err on the side of verbosity.

1. **Title.** One sentence, twelve words or less. Distinctive, not generic. Say what IS happening, not what is not happening. Put the actual problem at the beginning so it is scannable in a list.

2. **Description** — what the problem is or what feature is requested. Include the user-visible symptom first, in the first paragraph.

3. **Steps to Reproduce** — exact user actions in a numbered list, not test code or function calls. Include prerequisites. The final step must draw attention to the incorrect outcome.

4. **Expected result** — what should happen from the user's perspective.

5. **Actual result** — what actually happens from the user's perspective.

6. **Current state** — what the code or configuration does now. Include exact file names, function names, class names, and line numbers where relevant. For application areas, describe data structures and control flow. For Tooling or Test areas, describe the build pipeline, CI steps, and tool setup instead.

7. **Root cause** — the underlying reason, not just the symptom. If the root cause is uncertain after reasonable investigation, say so and list the hypotheses.

8. **Scope** — what is in scope for this ticket and what is explicitly deferred to a follow-up. Be specific.

9. **Recommended fix** — step by step, with file names and function names. If there are multiple plausible approaches, present them with trade-offs. Include short code snippets (3 to 10 lines) where they clarify the change. Do not summarise away the detail; a developer should be able to start implementing from this section alone.

10. **Test plan** — specific test cases, inputs, and expected outputs. Note which existing test files to extend or which new files to create. If manual visual testing is required, describe exactly what to look for.

    **E2E consideration.** If the bug involves browser rendering, viewport scaling, touch input, CSS behaviour, or audio/video sync, include at least one Playwright test case. Keep unit tests as the primary fast-feedback layer.

11. **Dependencies** — other tickets or refactorings this blocks or is blocked by. Include "None" if there are none.

12. **Open questions** — anything that needs Mark's input before work can start. Include "None" if there are none.

## Preserving Investigation Detail

Information developed during investigation (data structures, call graphs, file relationships, rendering comparisons, tool configurations, dependency graphs, CI step order) must be captured in the specification. Do not discard it because it feels like "too much detail". A specification that is too long can be skimmed; one that is too short forces the developer to re-read source code.

For visual or rendering bugs, include:

- Screenshots or rendered output comparisons if tools are available.
- Exact SVG, CSS, or markup excerpts that show the defect.
- Font names, sizes, and viewBox dimensions where relevant.

For data-processing bugs, include:

- Sample inputs and expected intermediate states.
- The shape of relevant data structures (arrays, dictionaries, objects).
- Algorithm pseudocode if the fix involves non-trivial logic.

For documentation tickets, include:

- A concrete list of missing sections or outdated content.
- Proposed wording for key paragraphs (do not leave the developer to write from scratch).
