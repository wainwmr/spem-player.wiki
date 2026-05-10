# Method: Handover

```text
handover
```

Mid-session checkpoint. Append the current state to `temp/HANDOVER.md`.

1. If `temp/HANDOVER.md` does not exist, create it with a header including the date.
2. Append a structured narrative covering:
   - What we are currently doing (the active task)
   - What the next step is
   - Any open questions, blockers, or decisions pending
   - Any files currently being edited or created
   - Any git state that matters (uncommitted changes, active branches, open PRs)
   - The starting branch, if the user was mid-work or mid-rework when the handover was written
   - Any process or skill changes made during the session
   - Active plans and their status
3. Report to the user that the handover file has been updated and summarise what was added.

The handover file is a compaction-safe jotting pad. Append to it throughout the session whenever something important must survive compaction. At session end, the file is left in place for the next session to read and delete at boot.
