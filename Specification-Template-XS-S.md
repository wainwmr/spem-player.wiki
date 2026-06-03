Use this template for tickets with Difficulty **XS** or **S**. These are small fixes, clean-ups, configuration changes, and single-file refactors that a developer can complete in one sitting.

**Platform note (GitHub issues):** Use the Title section to update the issue title field (`gh issue edit --title`). If the title was changed during specification, add a `1. Original title` section in the body quoting the original title. If the title is unchanged, omit section 1 entirely and start with section 2.

## Required Sections

1. **Title.** One sentence, twelve words or less. Distinctive. Say what IS happening.

2. **Description** — the problem or request. User-visible symptom in the first paragraph.

3. **Reachability** — for Bug tickets only. State the exact user action that triggers the failure. Confirm this action is possible in the production configuration. For async, race, or DOM-lifecycle issues, trace the execution order and confirm the interleaving actually occurs. If the finding is not user-reachable, downgrade to Refactor and do not file a Bug ticket.

4. **Current state** — exact file names, function names, and line numbers. What the code does now.

5. **Root cause** — the underlying reason. If uncertain, say so and list hypotheses.

6. **Scope** — what is in scope and what is explicitly deferred.

7. **Recommended fix** — step by step, with file and function names. Include short code snippets where they clarify the change. A developer should be able to start implementing from this section alone.

8. **Test plan** — specific test cases. Note which test files to extend or create.

   **Browser verification (UI/Controls/Audio only):** If the ticket involves keyboard shortcuts, focus management, or playback state, describe how the behaviour will be verified in a real browser. jsdom cannot test browser chrome shortcuts, focus persistence during rAF loops, or cross-browser differences. A Playwright case is required for these.

9. **Dependencies** — other tickets this blocks or is blocked by. Include "None" if there are none.

10. **Open questions** — anything that needs Mark's input before work can start. Include "None" if there are none.

11. **Follow-up items** — List every additional action, risk, or dependency discovered during investigation that is not addressed by the Recommended fix or Test plan. If none, write "None." If any, state the disposition: folded into this ticket, filed as Ticket #NNN, or rejected with reason.

12. **Documentation impact** — repo docs (`doc/*.md`) the fix is expected to affect, mapped from the files it will touch (see `AGENTS-LOCAL.md` § Repo-doc mapping). A forecast only: the authoritative check is the area-wide repo-doc review at `work`/`redo-pr` time, not this section. Write "None expected" if none.

## Omitted Sections

Do not write **Steps to Reproduce**, **Expected result**, or **Actual result** unless the bug is user-facing and non-obvious. For a timer leak or a stale file deletion, the symptom is self-evident from the Description.
