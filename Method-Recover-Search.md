```text
recover-search
```

Search agent session logs for past events, decisions, or discussions.
Isolates keyword-search iteration cost in a subagent's context window so the
parent window receives only a compact structured summary.

## When to Use

When the user asks you to find content from a prior session:

- "Use the recover technique to find what we said about X"
- "Find when we decided Y"
- "Search the logs for Z"

When the user asks what an agent is currently doing or what it did most recently,
use `--tail` mode instead of spawning a subagent:

```console
python "C:/Users/Andrew/.local/bin/recover_extract.py" --tail 20 --agent kimi
python "C:/Users/Andrew/.local/bin/recover_extract.py" --tail 20 --agent claude
```

This returns the last 20 prompts and mutating tool calls without keyword
iteration. Use this first whenever the query is "what is X doing?" or "what
happened most recently?".

For post-compaction audit (finding mistakes made after a context compaction),
use `method-recover.md` instead.

**Supported agents:** pass the current roster identity to `recover_extract.py`;
historical identities remain valid for their old logs. The resolver maps each
identity to its session format. Do not infer the current roster from this method.

## Steps

1. List recent sessions.

   ```console
   python "C:/Users/Andrew/.local/bin/recover_extract.py" --list-sessions \
   --lookback 240
   python "C:/Users/Andrew/.local/bin/recover_extract.py" --list-sessions \
   --agent <identity> --lookback 240
   ```

   Output shows modification time, size, and filename for each session.
   Pick the session most likely to contain the content based on any time
   reference the user gave ("yesterday", "last week", "the session where we
   discussed X"). If unclear, start with the most recent and repeat the
   method on older sessions if the first search returns nothing.

2. Spawn a search subagent (the default path).

   Run the keyword-search loop in a subagent. Resolve
   `python scripts/op.py --agent <AGENT> spawn-recipe --need search --thoroughness medium`
   and use the tool, arguments, wait and failure route it returns for this
   agent. Do not hard-code `Agent`, `TaskStop` or background options
   across runtimes. Construct the prompt using the template below.
   If a run stalls, follow the recipe's stop route and re-run a stopped
   member once before proceeding (the gap rule).

   ### Prompt template

   ```text
   You are a session log search agent. Find content matching a query in an
   agent session log file. Use keyword search only — do not read the
   raw file.

   Session file: SESSION_PATH
   Query: QUERY

   Steps:

   1. Extract 2–4 search keywords from the query. Prefer specific terms:
      method names, file names, ticket numbers, technical terms. Avoid
      generic words like "the" or "when".

   2. For each keyword, run this exact command:
      python "C:/Users/Andrew/.local/bin/recover_extract.py" --search KEYWORD \
      --session "SESSION_PATH" --agent AGENT

      --search is index-backed (FTS5 BM25, ~100ms): it matches prompt and
      response text (--scope tools|all adds tool_result output). The index
      refreshes only at boot, so on the newest (live) session recent turns
      are missing silently and a thin or stale-looking result may be index
      lag, not absence: use --deep there. --deep full-parses, also matching
      tool-call and tool-result bodies (slower).

   3. Evaluate the results:
      - 0 matches: try a variant or synonym and continue.
      - More than 15 matches: try a more specific sub-term.
      - Relevant matches found: record them and continue to the next keyword.

   4. Stop when you have found the relevant content, or after 6 keywords
      without useful matches.

   5. Return ONLY the block below, filled in from your findings:

   Session: FILENAME  (SIZE KB)
   Keywords tried: ["k1", "k2", ...]

   Findings:
     [HH:MM:SS] line NNN — PROMPT — "excerpt"
     [HH:MM:SS] line NNN — TOOL — ToolName detail

   Reconstruction:
     2–3 sentences synthesising what was happening at the relevant point,
     and what was decided or done. If nothing was found, say so explicitly.
   ```

3. Report to the user.

   Read the subagent return. Report the Reconstruction section directly.
   Offer the Findings list if the user wants detail on specific events.

   If the Reconstruction says nothing was found, offer to search the next
   most recent session and repeat from step 1.
