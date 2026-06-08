# Method: Bye

```text
bye
```

Run logoff checks before ending the session.

1. Run the `handover` command to summarise the current state and pending items.
   If this agent holds the workspace lock, `handover` releases it (step 1 of
   that method) before writing the notes.
2. Back up local tooling: run `python C:/Users/Andrew/Spem/spem-tools/sync_tools.py --auto-commit --agent <AGENT_NAME> --called-from bye`
   where `<AGENT_NAME>` is CLAUDE, KIMI, COPILOT, VERA, TELE, or ZIMI depending on which agent you are.
   If it exits non-zero (another agent is running it concurrently), report this and skip.
3. Update all project documentation: `AGENTS.md`, `AGENTS-LOCAL.md`, and any active plans.
   Then sync the wiki: `python scripts/update_wiki.py --agent <AGENT_NAME> --called-from bye`
   where `<AGENT_NAME>` is CLAUDE, KIMI, COPILOT, VERA, TELE, or ZIMI depending on which agent you are.
4. Check for plans. For each plan, state which project or folder it belongs to (from its content or path context). Report the project, plan title, and status. Look for loose ends, stale items, or new reminders that need setting. Ask the user about anything unclear.
5. Read `AGENTS-LOCAL.md` and report any upcoming reminders (future `Ask on or after` dates). Also check for a `## Logoff` section (or similar project-specific logoff instructions) and run any tasks listed there.

6. Offer session error review. Ask the user: 'Shall I run review-session-errors to capture any tooling bugs or process gaps from this session?' If yes, run `tests-local/method-review-session-errors.md`. If no, skip.
