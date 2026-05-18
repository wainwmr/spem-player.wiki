# Method: Handover

```text
handover
```

When this method is called, assume context compaction is imminent. Do not
investigate further, do not verify details, and do not second-guess whether
the report is complete. Record what you know now in the briefest form that
will make sense to a fresh context, then stop. A rough handover that survives
compaction is better than a perfect one that does not.

**Lint exception:** Do not run markdownlint on the handover file or any file
edited solely to support the handover. Speed is the priority. The handover
file is transient and never committed to the main repo.

## Agent handover files

Each agent writes to its own handover file in `temp/`:

- Kimi → `temp/HANDOVER-KIMI.md`
- Claude Code → `temp/HANDOVER-CLAUDE.md`
- Copilot → `temp/HANDOVER-COPILOT.md`

Create `temp/` if it does not exist.

The handover file is a compaction-safe jotting pad. Append to it throughout
the session whenever something important must survive compaction. At session
end, the file is left in place for the next session to read and delete at boot.

## Steps

1. If this agent holds the workspace lock, release it now — before writing the
   handover. A handover written while holding the lock leaves a stale lock for
   the next session to find.

   ```console
   python scripts/workspace.py status
   ```

   - If `HELD` by **this agent**: run `python scripts/workspace.py release`.
   - If `FREE` or `HELD` by a different agent: no action.

2. If your agent's handover file does not exist, create it with a header
   including the date and time (e.g. `# Handover Notes — 2026-05-18 14:32`).
   Get the time from the system; do not use cached or assumed times.
3. Append what you know now under the most relevant of these headings. Skip
   any you cannot fill without looking anything up.
   - What we are currently doing (the active task)
   - What the next step is
   - Any open questions, blockers, or decisions pending
   - Any files currently being edited or created
   - Any git state that matters (uncommitted changes, active branches, open PRs)
   - The starting branch, if the user was mid-work or mid-rework
   - Any process or skill changes made during the session
   - Active plans and their status
4. Always include this standard item at the end:
   > At next session start: read `AGENTS.md` and `AGENTS-LOCAL.md`.
5. Report to the user that the handover file has been updated and summarise
   what was added.

6. Commit the handover file to spem-tools.

   Copy your handover file to its mirror location, then commit:

   - `cp temp/HANDOVER-<AGENT>.md ~/spem-tools/spem/temp/HANDOVER-<AGENT>.md`
   - `cd ~/spem-tools && git add spem/temp/HANDOVER-<AGENT>.md && git commit -m "handover: HANDOVER-<AGENT>.md"`

   Substitute your agent name: `CLAUDE`, `KIMI`, or `COPILOT`. If git reports
   nothing to commit, skip.

## If you are Claude Code

After writing `temp/HANDOVER-CLAUDE.md`, also update persistent memory:

1. Review the session for any project state changes that should survive beyond
   this conversation (decisions made, plans written, tasks completed, new items
   on the Workbench). Update or create the relevant memory file(s) in
   `C:\Users\Andrew\.claude\projects\c--Users-Andrew-Spem\memory\`.
2. If a plan was written or significantly revised this session, update the
   project memory file that tracks it.
3. Confirm to the user: "Memory updated: `<filename>` — `<one line>`."

Note: Claude Code has no wire.jsonl session transcript. `temp/HANDOVER-CLAUDE.md`
and memory files are the only recovery mechanisms. Prefer being thorough here.
