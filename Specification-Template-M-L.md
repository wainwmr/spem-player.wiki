Use this template for tickets with Difficulty **M** or **L**. These are structural changes, new features, cross-file refactors, or bugs with non-obvious root causes that require deep investigation.

**Platform note (GitHub issues):** Use the Title section to update the issue title field (`gh issue edit --title`). If the title was changed during specification, add a `1. Original title` section in the body quoting the original title. If the title is unchanged, omit section 1 entirely and start with section 2.

## Required Sections

1. **Title.** One sentence, twelve words or less. Distinctive, not generic. Say what IS happening, not what is not happening. Put the actual problem at the beginning so it is scannable in a list.

2. **Description** — what the problem is or what feature is requested. Include the user-visible symptom first, in the first paragraph.

3. **Reachability** — for Bug tickets only. State the exact user action that triggers the failure. Confirm this action is possible in the production configuration. For async, race, or DOM-lifecycle issues, trace the execution order and confirm the interleaving actually occurs. If the finding is not user-reachable, downgrade to Refactor and do not file a Bug ticket.

4. **Steps to Reproduce** — exact user actions in a numbered list, not test code or function calls. Include prerequisites. The final step must draw attention to the incorrect outcome.

5. **Expected result** — what should happen from the user's perspective.

6. **Actual result** — what actually happens from the user's perspective.

7. **Current state** — what the code or configuration does now. Include exact file names, function names, class names, and line numbers where relevant. For application areas, describe data structures and control flow. For Tooling or Test areas, describe the build pipeline, CI steps, and tool setup instead.

8. **Root cause** — the underlying reason, not just the symptom. If the root cause is uncertain after reasonable investigation, say so and list the hypotheses.

9. **Scope** — what is in scope for this ticket and what is explicitly deferred to a follow-up. Be specific.

10. **Recommended fix** — step by step, with file names and function names. If there are multiple plausible approaches, present them with trade-offs. Include short code snippets (3 to 10 lines) where they clarify the change. Do not summarise away the detail; a developer should be able to start implementing from this section alone.

11. **Test plan** — specific test cases, inputs, and expected outputs. Note which existing test files to extend or which new files to create. If manual visual testing is required, describe exactly what to look for.

    **Browser verification.** If the ticket involves keyboard shortcuts, focus management, or playback state, describe how the behaviour will be verified in a real browser. jsdom cannot test browser chrome shortcuts, focus persistence during rAF loops, or cross-browser differences. Include at least one Playwright test case for these. Keep unit tests as the primary fast-feedback layer.

12. **Dependencies** — other tickets or refactorings this blocks or is blocked by. Include "None" if there are none.

13. **Open questions** — anything that needs Mark's input before work can start. Include "None" if there are none.

14. **Follow-up items** — List every additional action, risk, or dependency discovered during investigation that is not addressed by the Recommended fix or Test plan. If none, write "None." If any, state the disposition: folded into this ticket, filed as Ticket #NNN, or rejected with reason.

15. **Documentation impact** — repo docs (`doc/*.md`) the change is expected to affect, mapped from the files it will touch (see `AGENTS-LOCAL.md` § Repo-doc mapping). A forecast only: the authoritative check is the area-wide repo-doc review at `work`/`redo-pr` time, not this section. Write "None expected" if none.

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
