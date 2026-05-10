```text
recover
```

Recover from context compaction by auditing the current session for mistakes made post-compaction.

## When to Use

Type `recover` after an unexpected context compaction, once you have reloaded the user skill and completed the standard startup sequence (boot, board check, etc.).

## Timeline

A typical compaction recovery looks like this:

1. **Pre-compact:** Normal work occurs. Context fills up.
2. **Compact:** Kimi compresses context. Knowledge is lost.
3. **Post-compact:** One turn of work happens before the user notices. This is where mistakes occur.
4. **Reload:** User asks you to load user skill and run startup.
5. **Recover:** You now run this method.

The goal is to find errors in step 3 that were caused by lost knowledge from step 2.

## Steps

1. Locate the current session directory.

   - Find the most recent `wire.jsonl` under `~/.kimi/sessions/` by modification time.
   - The directory containing it is the current session.

2. Detect the context-loss event.

   - Read `wire.jsonl` from the session directory. Search for messages with `"type": "CompactionBegin"` or `"type": "CompactionEnd"`.
   - If `context.jsonl` exists, read it and search for `_system_prompt` or `_checkpoint` entries as a fallback.
   - Record the timestamp of the most recent `CompactionEnd` (or `CompactionBegin` if no `CompactionEnd` follows it).
   - If no compaction marker is found in the current session, repeat the search in the next most recent session directory. Compaction may have terminated the previous session.
   - If no context-loss marker is found, do not conclude that recovery is unnecessary. The user invoked `recover`; assume compaction occurred. The marker may have been lost, or compaction may have terminated the previous session. Proceed with step 3, using the start of the most recent session as the boundary. Note in the report that no compaction marker was found.

3. Reconstruct the interrupted operation.

   - In the session containing the compaction, read `wire.jsonl` backwards from the compaction timestamp.
   - Find the most recent user prompt (message type `TurnBegin`) before compaction.
   - Read that prompt and the agent's full response to it.
   - If the response was truncated by compaction, or if the prompt refers to earlier context (for example, "continue", "next", "do it", "finish it"), keep reading backwards through prior prompts and responses until you can state clearly: what task was in progress, what the user's intent was, and what state the task had reached when compaction struck.
   - Record this reconstruction. It will be used in step 5 to check whether post-compaction actions were consistent with the original intent.

4. Scan post-compaction activity.

   - Identify every session that contains activity after the most recent `CompactionEnd`. This may include the session where compaction occurred and all subsequent sessions.
   - Read `wire.jsonl` from each relevant session, starting after the `CompactionEnd` timestamp.
   - Collect all mutating tool calls (WriteFile, StrReplaceFile, Shell, Agent) and all user messages.
   - Cross-reference against the reconstruction from step 3. Flag any post-compaction activity that touches files, commands, or topics related to the interrupted task for priority review in step 5.
   - Do not write a temporary file to hold this data. Read directly from `wire.jsonl`.
   - **Python scripts only:** Use temporary `.py` files for all `wire.jsonl` parsing logic. Do not use `python -c` one-liners in PowerShell. This is a hard rule, not a preference.
   - **Use `session_audit.py` first.** Before writing any temporary script to parse `wire.jsonl`, run `python ~/.local/bin/session_audit.py` (or `python $env:USERPROFILE\.local\bin\session_audit.py` on Windows). It may already provide the information you need. Only write a custom script if `session_audit.py` output is insufficient.
   - **Stuck check.** If you find yourself writing a second temporary script because the first one did not work, stop. Report status to the user and ask for direction. Do not write `recover_audit2.py`, `recover_audit3.py`, etc.

5. Audit for errors.

   Check the post-compaction activity from step 4 against the interrupted task from step 3. Look for:

   - **Abandoned task:** Was the interrupted task resumed, or was it abandoned without acknowledgement? If abandoned and not explicitly cancelled by the user, flag it.
   - **Misinterpretations:** Did you misunderstand a user request because you had lost prior context about their intent?
   - **Skipped instructions:** Did you violate user skill rules?
   - **Method violations:** Did you skip steps in the task you were doing when compacted?
   - **Corrupted files:** Did you write or edit a file with non-ASCII content without verifying bytes? Did you use `Out-File` or `>` and produce UTF-16-LE BOM?
   - **Stale plans:** Did you act on an outdated plan because you had lost the context that it had been superseded?
   - **False assumptions:** Did you assume a file existed, a branch was current, or a ticket was in a particular status without checking?
   - **Git mistakes:** Did you commit, merge, rebase, or push without following the git strategy in `AGENTS-LOCAL.md`?
   - **Lost branch context:** Did `method-work.md` or `method-redo-pr.md` record a starting branch in `temp/HANDOVER.md` that you failed to return to after compaction?

6. Fix or capture.

   For each finding from step 5:

   - **If the finding corrupted a repo file, produced a bad edit, or made an incorrect git mutation:** Revert or fix the mistake immediately.

   Then consult Bob on whether the finding indicates a repeatable process gap or a one-off glitch.

   Bob gives recommendations on:

   - Whether the error was caused by context loss (no learning needed) or a process gap (learning needed).
   - Whether any finding warrants retooling a script, method, or skill.

   **Decision gate:** Create a learning **only** if the session reveals a tool, script, or method that needs retooling. A learning is a todo, not a historical record. The goal is zero open learnings.

   - **One-off glitches or context-loss errors:** Record a brief note in `temp/HANDOVER.md` only; no persistent learning.
   - **Repeatable process gaps where the rule was in context and was still violated:** Write a learning document to `scripts/learnings/YYYY-MM-DD-recover-<topic>.md`. Use the template in `tests-local/method-learning.md`. Set status to `unprocessed`. Append one line to `scripts/LEARNINGS.md`.

7. Report completion.

   Print a brief confirmation of what the recover method has done: which sessions were scanned, whether a compaction was found, how many issues were found, which were fixed immediately, and which were captured as learnings.

8. Decide on the abandoned task.

   If step 5 identified an abandoned task that was not explicitly cancelled by the user, offer two options:

   - **Retry:** Resume the interrupted task from the state recorded in step 3. Explain what remains to be done and which files would be touched.
   - **Back out:** Revert any partial changes made to repo files before compaction struck. Explain which changes would be reverted and what the repo state would be afterwards.

   Ask the user which option they prefer. The method ends here.

## Output Format

Report findings like this:

```text
Recover found N issues:

- <description>
  Evidence: <tool call or message>
```

## Limitations

- You cannot recover knowledge that was in the compacted context. You can only detect and fix mistakes caused by its absence
and identify steps needed to refresh needed knowledge.

- If the user had given critical instructions in the compacted portion and you have no record of them, you must ask.
- `wire.jsonl` and `context.jsonl` are read-only. Do not modify them.
