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
   - If no context-loss marker is found in either session, report: "No compaction or context-loss event detected in the current or previous session. Recovery may not be needed." Stop.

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

6. Report findings.

   - List each issue found with a one-line description and the evidence (tool call or user message).
   - Categorise by severity: `fix now`, `discuss`, or `note for next session`.

7. Fix what you can.

   - For `fix now` items: correct the mistake immediately (revert a bad edit, re-run a skipped check, update a stale reference).
   - For `discuss` items: present the issue to the user and ask how to proceed.

8. Write a recovery summary.

9. Capture learning.

   If the recovery revealed process gaps, tool misuse, or method failures, write a learning document to `scripts/learnings/YYYY-MM-DD-recover-<topic>.md`. Use the template in `tests-local/method-learning.md`. Set status to `unprocessed`. Append one line to `scripts/LEARNINGS.md`.

   Focus on local/process learnings (what went wrong in recovery, how to avoid it). Do not duplicate repo bug findings here.

## Output Format

Report findings like this:

```text
Recover found N issues:

[FIX NOW] <description>
  Evidence: <tool call or message>
  Action: <what you did to fix it>

[DISCUSS] <description>
  Evidence: <tool call or message>
  Question: <what you need from the user>
```

## Limitations

- You cannot recover knowledge that was in the compacted context. You can only detect and fix mistakes caused by its absence
and identify steps needed to refresh needed knowledge.
- If the user had given critical instructions in the compacted portion and you have no record of them, you must ask.
- `wire.jsonl` and `context.jsonl` are read-only. Do not modify them.
