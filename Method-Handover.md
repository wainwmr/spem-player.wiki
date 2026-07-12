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

Context usage is discoverable per capability. Try
`python ~/.local/bin/context.py --agent <AGENT>` first; if it prints a line,
use that figure. If it prints nothing (no discoverable session log for the
running agent), fall back to asking the user. Record whichever you obtained
in the handover file's session-end state so the next session has it.

The user will let you know if this is an emergency handover, but if in doubt,
ask them.

Assume normal mode unless the user says otherwise (e.g. "compact now!"), or
the context usage reading is 98% or higher.

## Agent handover files

Each agent writes to its own handover file in `temp/` (create if absent):

- KIMI     → `temp/HANDOVER-KIMI.md`
- CLAUDE   → `temp/HANDOVER-CLAUDE.md`
- COPILOT  → `temp/HANDOVER-COPILOT.md`
- VERA     → `temp/HANDOVER-VERA.md`
- TELE     → `temp/HANDOVER-TELE.md`
- ZIMI     → `temp/HANDOVER-ZIMI.md`

The handover file is a compaction-safe jotting pad. Append to it throughout
the session whenever something important must survive compaction. At session
end, the file is left in place for the next session to read and delete at boot.

**Persistent handover (opt-in).** An agent whose thread must survive
across restarts, not just one boot, appends the keep-marker `BOOT-KEEP` on
its own line. Boot step 11 then preserves the file instead of deleting it,
and the agent overwrites it with current state next session. Keep it
current and dated: a kept handover that is not refreshed goes stale
silently. TELE uses this for cross-restart continuity; other agents may
opt in the same way.

Backup to spem-tools is handled by `sync_tools` (run at `bye`, or standalone),
which copies each worktree's handover to `spem/handovers/` in the backup repo
and pushes. This method does not commit the handover itself.

## Steps

1. **Spem only** — skip if generic project. Skip in emergency mode.

   If this agent holds the workspace lock, release it now — before writing the
   handover. A handover written while holding the lock leaves a stale lock for
   the next session to find.

   ```console
   python ~/.local/bin/lock.py status
   ```

   - If `HELD` by **this agent**: run `python ~/.local/bin/lock.py release`.
   - If `FREE` or `HELD` by a different agent: no action.

2. Skip this step in emergency mode.

   Get the current time from the system; do not use cached or assumed times.

3. Append to the handover file. Start with a header including the date and
   time (e.g. `# Handover Notes — 2026-05-18 14:32`). Add "(assumed)" if you
   have not refreshed your time as above.

   Run Andrea's six questions against the finished notes before saving.

   Working only from memory, provide the following information in as much
   detail as needed to ensure that your future context-cleared self will be
   able to regain important and necessary information:

   - What we are currently doing (the active task)
   - What we were doing before that, particularly if those tasks were not fully
     completed. *Spem:* the **work-stack** (`temp/work-stack.json`) holds
     this LIFO chain — confirm it is current rather than re-describing it at
     length; add prose only for nuance the frames cannot carry. *Generic:*
     describe the task stack in prose here.

   - What the next steps are
   - Which files (methods, scripts, documentation, etc.) have to be loaded
     into memory for the current task to be completed post-compaction at as
     high a level of quality as possible

   - Any changes agreed or in progress but not yet saved, committed, or applied
     (these will be actioned in step 6)

   - Open questions, blockers, or decisions pending

   - **What we left dangling.** From memory, ask: did we promise to file a ticket or Workbench item, apply a fix, or follow up on something, and not do it? Resolve each now if the cost is small (file it, do it, or record it explicitly here). If it cannot be resolved now, write it into this handover so it survives compaction.

   - Any files currently being edited or created
   - Any git state that matters (uncommitted changes, active branches, open PRs)
   - The starting branch, if the user was mid-work or mid-rework
   - Any process or skill changes made during the session
   - Active plans and their status
   - **The current TodoWrite list.**
     - *Generic project:* preserve it verbatim — every item with its status
       (`pending` / `in_progress` / `completed`) and its `activeForm` string —
       for the next session to recreate via TodoWrite before anything else.

     - *Spem project:* do **not** replicate it. The list lives on the Workbench
       (`list`-labelled items) and the resumption breadcrumb in
       `temp/work-stack.json`; boot reads both. Just ensure the
       work-stack file is current and note any list curation (promotions,
       relegations, `bl:` blocks) you have not yet applied on the Workbench.

   Be thorough. Do not hurry or rush this step. There is no safety to be
   gained by doing it quickly.

4. Always include these standard items at the end of the handover file:

   - **Spem project:** `> At next session start: read AGENTS.md and AGENTS-LOCAL.md.`
   - **Generic project:** `> At next session start: read AGENTS.md.`
   - **Spem project:** `> At session start the list lives on the Workbench (list-labelled items) and the resumption breadcrumb is in the work-stack file; boot reads both. Do not recreate a verbatim TodoWrite list from this handover.`
   - **Generic project:** `> Carry forward the TodoWrite list recorded in this handover. At session start, recreate it via the TodoWrite tool before doing anything else, preserving every item's status and activeForm.`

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

   **Spem only — session lock-discipline (#417).** Append this session's
   imposed-wait aggregate to the handover, so the cost your holds put on peers
   is on the record. Run it verbatim; it is computed for you, with no judgement
   about whether to include it:

   ```console
   python ~/.local/bin/lock.py telemetry --agent <AGENT> --since "$(python ~/.local/bin/boot_marker.py read <AGENT>)"
   ```

   The line reports peer-queued-while-held (the discipline metric) and max hold
   (a secondary stall signal). Total hold time is deliberately not reported.

   **Spem only - checkpoint audit (if a T18 method was mid-flight).** If this
   session was running a T18-gated method (metawork, branch-tidy, a bug-hunt
   child, ...) when the handover fell, record which steps actually checkpointed,
   so the next session resumes from the truth rather than memory:

   ```console
   python ~/.local/bin/session_audit.py --check-checkpoints <method> --session <path>
   ```

   Note any uncheckpointed steps in the handover. Skip when no T18 method was in
   flight.

   Always report to the user at the end of this step — a compaction event may
   cut the session without warning. Use your judgement:

   - Something was saved or gathered: "Additional info saved: [brief summary]."
   - Nothing to save or gather: "No additional info to save."

7. **Persistent memory update.** Applies when `<AGENT>` has user-memories.

   ```console
   python ~/.local/bin/capability.py <AGENT> has-user-memories
   ```

   Exit 0: continue with the sub-steps below.

   Exit non-zero: skip step 7 silently. Exit 2 means the matrix file
   is missing — also skip silently in that case (bootstrap path on a
   fresh setup that has not yet populated the matrix).

   Capable agents already know their own memory directory and write
   conventions; the method file does not specify either.

   1. Review the session for any project state changes that should
      survive beyond this conversation (decisions made, plans written,
      tasks completed). Update or create the relevant memory file(s).

   2. If a plan was written or significantly revised this session,
      update the memory file that tracks it.

   3. Confirm to the user: "Memory updated: `<filename>` (`<one line>`)."

8. If this is emergency mode, go back and do the steps you omitted (2 and 6;
   and step 1 if in the Spem project).

   Append the current time if different from what you previously recorded.

   Report to the user "Full handover completed."
