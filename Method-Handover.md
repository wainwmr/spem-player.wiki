# Method: Handover

```text
handover
```

Mid-session checkpoint. Write the current state to `temp/HANDOVER.md`.

1. Create `temp/` if it does not exist.
2. Write a structured narrative covering:
   - What we are currently doing (the active task)
   - What the next step is
   - Any open questions, blockers, or decisions pending
   - Any files currently being edited or created
   - Any git state that matters (uncommitted changes, active branches, open PRs)
   - Any process or skill changes made during the session
   - Active plans and their status
3. Check the project's `AGENTS-LOCAL.md` for a `## Handover` section. If present, execute any project-specific handover tasks listed there.
4. Report to the user that the handover file has been written and summarise its contents briefly.
