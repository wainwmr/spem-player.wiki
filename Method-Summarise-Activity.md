# Method: Summarise activity

```text
summarise activity [--hours N]
```

Produce a structured digest of legacy Kimi CLI `wire.jsonl` sessions
in a time window, in a form you can query afterwards rather than a wall of prose.

This file exists because of a measured failure, not for tidiness. On 2026-08-02 a
probe asked an agent for exactly this and it reached for `session_summary.py`
instead, having ruled out five other tools by name. The command was reachable
only through the `AGENTS-LOCAL` command index, and adding the name to
`session_activity.py`'s docstring did **not** fix it: you cannot grep for the
name of a command you have never heard of. A method file named after the command
is what the browse route finds.

## When to run

- Andrew asks what an agent got done over a period, and wants to ask follow-up
  questions about it.
- You are reconstructing archived Kimi CLI work after the fact and the
  one-line-per-event digest is too coarse.

**Legacy Kimi CLI only.** `session_activity.py` does not cover current Kimi Code
sessions. Use `recover_extract.py --agent <identity>` for detailed current
session reading, or `session_summary.py` for a cross-agent overview, until
the activity tool gains Kimi Code support.

## Steps

### 1. Run it

```console
python ~/.local/bin/session_activity.py --hours 12
```

`--hours` defaults to 72. The window is a lookback from now.

### 2. Read the JSON, and keep it

It writes `~/Spem/temp/session_activity.json` (an absolute path in the script,
the shared root `temp/`, not your own worktree's). The JSON carries user prompts,
agent actions and significant events per session.

**Keep it in context for the follow-up questions.** That is the point of the
command: the digest is the thing Andrew then asks about, so re-running it for
each question wastes the work.

### 3. Answer from the JSON, not from recall

Quote what the digest says. Where it is thin on a session that matters, drill in
with `recover_extract.py --session <path> --prompts N --responses N` rather than
inferring from the summary.

## Known rough edges

- The output path is hardcoded to the shared `~/Spem/temp/`, while the script's
  docstring says a relative `temp/`. Two agents running it concurrently overwrite
  each other's digest.
- There is no per-agent filter: it covers the Kimi family and you select the
  agent when reading.
