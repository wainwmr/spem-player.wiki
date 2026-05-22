# Method: Boot

```text
boot
```

This method handles the bootstrap process.

## Steps

1. Read the following **in full, not as a reference**.

   - `AGENTS.md`
   - `AGENTS-LOCAL.md`

2. Read skills in full.

   - `~/.kimi/skills/user/SKILL.md`
   - `~/.kimi/skills/dev-coach/SKILL.md` (Bob)
   - `~/.kimi/skills/ai-coach/SKILL.md` (Clive)

3. Check for configured MCP servers, plug-ins and agents

   - Report which are installed and available.
   - Give a one-line summary of what each does.

4. Check stored credentials for external services.

   - On Windows: query the Windows Credential Manager via `git credential fill`.
   - Report what tokens are available (e.g. GitHub PAT for which user).

5. Check whether the workspace is a git repo.

   - Report repo name, current branch, and origin.

6. Report briefly.

   - Summarise findings in one or two sentences per check.
   - Expand only if something requires attention.

7. Read your handover file. By default read only your own; you may read
   another agent's deliberately, for a handoff or recovery, but never assume
   another agent's file describes your state. Your files:

   - CLAUDE   → `temp/HANDOVER-CLAUDE.md`
   - KIMI     → `temp/HANDOVER-KIMI.md`
   - COPILOT  → `temp/HANDOVER-COPILOT.md`

   - If it does not exist: check for a committed version of your file.
     If a commit is found, read it and check the timestamp from the file
     header. If it is more than 2 days old, note: "Handover is X days
     old — context may be stale."
     Do not delete (it lives in git, not as a local file).

   - If no committed version exists either, proceed to step 9.

8. If a handover was found: read it, then reconcile against the session log.

   Run `recover_extract.py` in default compaction audit mode to find the
   last compaction boundary, verify what was actually in progress,
   and get a better idea of the what needs to happen next.

   ```console
   python ~/.local/bin/recover_extract.py
   python ~/.local/bin/recover_extract.py --responses 5
   ```

   Compare the reported user prompts, mutating tool calls, and agent
   responses against the handover document.

   - **No discrepancy:** note this briefly in the boot report.
   - **Discrepancy found:** flag it explicitly to the user. Do not accept
     claims in the handover that the session log contradicts.

   If the handover was in `temp/`: delete it now. The new session will create
   a fresh one. Do not delete spem-tools copies.

   Summarise the handover to the user: what was in progress, the proposed
   next action, and any flags. Do not begin execution of any of the tasks
   mentioned until the user has given explicit instruction to proceed.

9. Check for a stale workspace lock.

   Run `python scripts/lock.py status` from the Spem project root.

   - If the script does not exist: skip.
   - If `FREE`: no action needed.
   - If `HELD`: report who holds it, on which branch, and since when. Do **not**
     auto-release. Tell the user: "Workspace held by `<AGENT>` (`<op>` on
     `<branch>`) since `<timestamp>`. If no agent is actively working, run
     `release workspace` to clear it."
