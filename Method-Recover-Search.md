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

**Supported agents:** every identity in the capability matrix (`kimi`, `zimi`,
`claude`, `vera`, `tele`, `sauron`, `copilot`). Pass `--agent <identity>` to
`recover_extract.py`; the identity is resolved to its session format via the
`actual-agent` field.

## Steps

1. List recent sessions.

   ```console
   python "C:/Users/Andrew/.local/bin/recover_extract.py" --list-sessions \
   --lookback 240
   python "C:/Users/Andrew/.local/bin/recover_extract.py" --list-sessions \
   --agent kimi --lookback 240
   ```

   Output shows modification time, size, and filename for each session.
   Pick the session most likely to contain the content based on any time
   reference the user gave ("yesterday", "last week", "the session where we
   discussed X"). If unclear, start with the most recent and repeat the
   method on older sessions if the first search returns nothing.

2. Spawn a search subagent (the default path, always).

   Run the keyword-search loop in a subagent, never inline in the main window:
   resolve the spawn with the recipe helper
   (`python scripts/op.py spawn-recipe --need search --thoroughness medium`)
   and call the `Agent` tool with exactly what it prints (the read-only
   search builtin at the cheap tier). The search is now FTS5-index-backed (~100ms per query,
   #1123), so the loop is cheap subagent-tier work; running
   `recover_extract --search` directly in the parent is the main-window-cost
   anti-pattern this method exists to
   remove (#422). Construct the prompt using the template below, substituting
   `SESSION_PATH`, `QUERY`, and `AGENT`.

   The subagent's iteration cost stays inside its own context window; only its
   ~500-token structured return enters the parent. If you fan out across several
   sessions at once rather than one at a time, apply the #359 batch guard:
   spawn with
   `run_in_background`, treat a run past ~15 minutes as a stall and `TaskStop` it,
   then re-run a stopped member once before proceeding (the gap rule).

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
