# Method: Handover

```text
handover
```

When this method is called, context compaction is approaching. Do not
investigate further, do not verify details, and do not second-guess whether
your previous task is complete.

The intention of this method is to preserve important information from one
session to the next.

**Lint exception:** Do not run markdownlint on the handover file or any file
edited solely to support the handover. The priority is to preserve information
without increasing context use and therefore bringing on compaction.

## Project detection

Note your working directory before starting the steps. If it contains `spem`
(case-insensitive), you are in the **Spem project**. Otherwise you are in a
**generic project**. Steps marked "Spem only" are skipped in generic projects.

## Emergency mode

If a compaction event is extremely imminent there are modifications to this
method which you should apply (see below).

Context usage is discoverable per capability. Try `python ~/.local/bin/context.py`
first; if it prints a line, use that figure. If it prints nothing (no
discoverable session log for the running agent), fall back to asking the
user. Record whichever you obtained in the handover file's session-end state
so the next session has it.

The user will let you know if this is an emergency handover, but if in doubt,
ask them.

Assume normal mode unless the user says otherwise (e.g. "compact now!"), or
the context usage reading is 98% or higher.

## Agent handover files

Each agent writes to its own handover file in `temp/` (create if absent):

- Kimi → `temp/HANDOVER-KIMI.md`
- Claude Code → `temp/HANDOVER-CLAUDE.md`
- Copilot → `temp/HANDOVER-COPILOT.md`

The handover file is a compaction-safe jotting pad. Append to it throughout
the session whenever something important must survive compaction. At session
end, the file is left in place for the next session to read and delete at boot.

## Steps

1. **Spem only** — skip if generic project. Skip in emergency mode.

   If this agent holds the workspace lock, release it now — before writing the
   handover. A handover written while holding the lock leaves a stale lock for
   the next session to find.

   ```console
   python scripts/lock.py status
   ```

   - If `HELD` by **this agent**: run `python scripts/lock.py release`.
   - If `FREE` or `HELD` by a different agent: no action.

2. Skip this step in emergency mode.

   Get the current time from the system; do not use cached or assumed times.

3. Append to the handover file. Start with a header including the date and
   time (e.g. `# Handover Notes — 2026-05-18 14:32`). Add "(assumed)" if you
   have not refreshed your time as above.

   Working only from memory, provide the following information in as much
   detail as needed to ensure that your future context-cleared self will be
   able to regain important and necessary information:

   - What we are currently doing (the active task)
   - What we were doing before that, particularly if those tasks were not fully
     completed (there is often a hierarchical stack of tasks leading to
     subtasks, etc., which can result in tasks not being completed)
   - What the next steps are
   - Which files (methods, scripts, documentation, etc.) have to be loaded
     into memory for the current task to be completed post-compaction at as
     high a level of quality as possible
   - Any changes agreed or in progress but not yet saved, committed, or applied
     (these will be actioned in step 6)
   - Open questions, blockers, or decisions pending
   - Any files currently being edited or created
   - Any git state that matters (uncommitted changes, active branches, open PRs)
   - The starting branch, if the user was mid-work or mid-rework
   - Any process or skill changes made during the session
   - Active plans and their status
   - **The current TodoWrite list, preserved verbatim — every item with its
     status (`pending` / `in_progress` / `completed`) and its `activeForm`
     string. This is what the next session recreates via TodoWrite before
     doing anything else.**

   Be thorough. Do not hurry or rush this step. There is no safety to be
   gained by doing it quickly.

4. Always include these standard items at the end of the handover file:

   - **Spem project:** `> At next session start: read AGENTS.md and AGENTS-LOCAL.md.`
   - **Generic project:** `> At next session start: read AGENTS.md.`
   - **All projects:** `> Carry forward the TodoWrite list recorded in this handover. At session start, recreate it via the TodoWrite tool before doing anything else, preserving every item's status and activeForm.`

5. Report to the user that the handover file has been updated and summarise
   what was added.

6. Skip this step in emergency mode.

   **Save in-progress work.** Before gathering additional information, apply
   any agreed-but-unsaved changes. Prioritise saves with the lowest context
   cost first — file edits and writes before commits. Once those are done,
   commit any work in progress.

   Append to the handover file a record of what was saved or committed.

   Then look back at what you have written in step 3 and ask whether there is
   any extra information you can determine now (by reading files, making calls,
   or similar) that will help ensure a more successful handover. If so, read
   those documents, make those calls, and append the information to your
   handover file.

   **Verify unsync'd commits explicitly — do not rely on memory.** Use
   whichever check fits this project:

   - Standard remote (e.g. GitHub): `git log origin/<branch>..HEAD --oneline`
   - Overleaf sync: `git log overleaf-sync..HEAD --oneline`
   - No remote: skip this check.

   If any commits are listed, there is unsync'd work. Update the handover to
   reflect this accurately — do not write "up to date" unless the command
   confirms it.

   Always report to the user at the end of this step — a compaction event may
   cut the session without warning. Use your judgement:

   - Something was saved or gathered: "Additional info saved: [brief summary]."
   - Nothing to save or gather: "No additional info to save."

7. **Spem only** — skip if generic project. Skip in emergency mode.

   Commit the handover file to spem-tools.

   Copy your handover file to its mirror location, then commit:

   - `cp temp/HANDOVER-<AGENT>.md C:/Users/Andrew/spem-tools/spem/temp/HANDOVER-<AGENT>.md`
   - `cd C:/Users/Andrew/spem-tools && git add spem/temp/HANDOVER-<AGENT>.md && git commit -m "handover: HANDOVER-<AGENT>.md"`

   Substitute your agent name: `CLAUDE`, `KIMI`, or `COPILOT`. If git reports
   nothing to commit, skip.

8. **Persistent memory update.** Applies when `<AGENT>` has user-memories.

   ```console
   python ~/.local/bin/capability.py <AGENT> has-user-memories
   ```

   Exit 0: continue with the sub-steps below.

   Exit non-zero: skip step 8 silently. Exit 2 means the matrix file
   is missing — also skip silently in that case (bootstrap path on a
   fresh setup that has not yet populated the matrix).

   Capable agents already know their own memory directory and write
   conventions; the method file does not specify either.

   1. Review the session for any project state changes that should
      survive beyond this conversation (decisions made, plans written,
      tasks completed). Update or create the relevant memory file(s).

   2. If a plan was written or significantly revised this session,
      update the memory file that tracks it.

   3. Confirm to the user: "Memory updated: `<filename>` — `<one line>`."

9. If this is emergency mode, go back and do the steps you omitted (2 and 6;
   and step 1 if in the Spem project).

   Append the current time if different from what you previously recorded.

   Report to the user "Full handover completed."
