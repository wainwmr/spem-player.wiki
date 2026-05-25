# Method: Boot

```text
boot
```

This method handles the bootstrap process.

## Steps

1. Read the following **in full, not as a reference**.

   If `AGENTS.md` does not exist, bail — this method cannot run without it.

   - `AGENTS.md`
   - `AGENTS-LOCAL.md` (if it exists)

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
   - **Surface the agent's reasoning/effort setting prominently** if
     this agent can read its own effort setting. Gate the probe via
     the capability matrix (the JSON file in the project's
     `tests-local/agent-capabilities.json`, accessed through
     `scripts/capability.py`):

     ```console
     python scripts/capability.py <AGENT> can-see-effort-level
     ```

     Exit 0: probe the candidate config locations the running agent
     knows about (e.g. `~/.claude/settings.json` with field
     `effortLevel` and/or `fastMode`, or any equivalent the agent is
     aware of). Report what you find. The UI indicator is often hidden
     behind a flap and easy to leave in an unintended state, so
     showing it on every boot is valuable.

     Exit non-zero: skip silently. (Also skip silently if
     `scripts/capability.py` does not exist — the boot method runs
     across projects, and the matrix is currently Spem-specific.)

   - **Surface current conversation context usage** if this agent can
     read its own context usage. Gate the probe the same way:

     ```console
     python scripts/capability.py <AGENT> can-see-context-usage
     ```

     Exit 0: invoke `python ~/.local/bin/context.py` and surface its
     output. The agent runs in a finite token window and has no
     intrinsic introspection of where it is in that window, so this is
     useful at boot to know how much room is left before handover or
     compaction.

     Exit non-zero (or no matrix): skip silently.

7. Read your own handover file. Read another agent's only for a deliberate
   handoff or recovery, never as your own state. Your files:

   - CLAUDE   → `temp/HANDOVER-CLAUDE.md`
   - KIMI     → `temp/HANDOVER-KIMI.md`
   - COPILOT  → `temp/HANDOVER-COPILOT.md`

   - Note whether the file exists. Do not skip subsequent steps.

8. Session history recovery.

   Timerange: ending now, starting either two compaction events prior to now,
   or at 05:00 of the previous day, whichever is later. Two compaction events
   with no intervening prompt count as one.

   1. List recent sessions:

      ```console
      python ~/.local/bin/recover_extract.py --list-sessions --agent kimi --lookback 48
      ```

   2. Identify sessions that fall within the timerange. Categorise each by
      project: read the first few prompts and shell commands in the wire.jsonl
      to determine which project it belongs to. Only include sessions for the
      current project in the output.

   3. Extract all prompts and responses from the included sessions. Parse the
      wire.jsonl directly:

      - `message.type == "TurnBegin"` → prompt
      - `message.type == "ContentPart"` with `payload.type == "text"` → response

   4. Present as a grouped summary using these conventions:
      - Prefix each line with a rough time (no date, no precision), taken from
        the session start or the first event in the group.

      - `-->` marks a single user prompt that stands alone.
      - `<--` marks a single agent response that stands alone.
      - `<->` collapses a sequence of related exchanges into one summary line.
        Include a line count and a brief topic summary.

      - Keep each line to roughly 80 characters.
      - Example:

        ```text
        11:14 --> boot and project startup
        11:15 <-> 10 lines: load skills, bug hunt MusicCanvas.ts, investigate #51
        11:20 --> work 317
        11:22 <-> 6 lines: publish #317, fix review queue miscount, patch method
        ```

   5. Report the total: "N grouped lines, down from M raw lines."

9. If a handover was found: reconcile it against the session log.
   Run `recover_extract.py` in default compaction audit mode to find the
   last compaction boundary, go back a few prompts until you get a clear
   idea of what was going on and the goals at the time.
   Verify what was actually in progress,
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

   Delete the handover file from `temp/` now. The new session will create
   a fresh one.

   Summarise the handover to the user: what was in progress, the proposed
   next action, and any flags. Do not begin execution of any of the tasks
   mentioned until the user has given explicit instruction to proceed.

10. Check for a stale workspace lock.

    If `scripts/lock.py` does not exist, skip. Otherwise:

    ```console
    python scripts/lock.py status
    ```

    - If `FREE`: no action needed.
    - If `HELD`: attempt to claim the lock immediately:

      ```console
      python scripts/lock.py claim <AGENT> <branch> --method <m> --step "<n Title>" --interval 1 --timeout 300
      ```

      The script will poll every second and report the holder's current method
      and step. If the holder is making progress (step advancing), note this
      and continue waiting. Do not hand back to the user during the wait.
      Only return to the user if:

      - The lock is granted (proceed with boot), or
      - The 5-minute timeout expires (report: "Lock still held by `<AGENT>`
        after 5 minutes. Run `release workspace` to clear it.").
