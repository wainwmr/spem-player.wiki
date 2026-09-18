```text
changelog-check
```

Run the platform changelog check at the coordinator's 07:00 briefing, daily. For each source with news
since its marker, a subagent reads the full changelog and produces a report
tailored to how we use the tool; the reports consolidate into one categorised
report, delivered on the running agent's channel. Markers advance only if Andrew
engages with the report.

Runs at the **07:00 briefing every day, never skipped**, and is **fail-soft**: a fetch,
link-follow, or subagent failure warns for that source and continues; it never
blocks the briefing. Full design and rationale: the note on Workbench item #400 (the spec it replaced, `spec-changelog-check-v2.md`, was deleted on 18 September 2026).

## Steps

### 1. Diff the sources

```console
python ~/.local/bin/changelog_check_helper.py check --json
```

Emits, per source (the `SOURCES` registry in `changelog_check_helper.py`:
claude, kimi, kimi-code, vscode, kimi-ext, kimi-news, codex), `{"error": ..., "new": [{version,
date, body}, ...]}` against the single shared marker set. **No `--bump`**: the
marker advances only on engagement (step 5). A source with a non-null `error` is
noted and skipped (per-source fail-soft); a source with empty `new` has nothing to
report.

### 2. Tailor each source with news (a subagent per source)

For each source whose `new` is non-empty, resolve the spawn with
`python C:/Users/Andrew/Spem/scripts/op.py spawn-recipe --need search` and spawn what it prints (the
family-correct read-only builtin at the cheap tier; re-run at a higher tier only
if the output is shallow), briefing it with the source's new changelog bodies
and the usage brief `~/.local/bin/tool-usage-brief.md`, read verbatim. Brief it to return,
per change, a structured item (`category`, `source`, `version`, `item`,
`rationale`) flagging what we might adopt, use differently, or should note. For VS
Code, whose release body is usually just a link, the subagent follows the link
(WebFetch) for real content. For **Kimi Code (`kimi-code`)**, brief the subagent for MORE detail, not less, and resist the reflex to compress it to "not our product": we run Kimi CLI, not Kimi Code (the TS successor, Item #350), and new Kimi Code capabilities are the most likely trigger for that migration, so a thin `kimi-code` section defeats the check's purpose. Ask for each new capability described concretely (engine features, agent models, tool gating, provider and context support) and judged against "would this persuade us to move?", not a one-line dismissal. If `spawn-recipe` exits non-zero (no subagent capability, e.g. COPILOT),
present that source's raw structured news without tailoring (degraded, still
surfaced).

### 3. Consolidate into one categorised report

In detail, always (no truncation). Order the categories so the change that bites
if missed leads: **Changes how we work**, then **Worth adopting**, then **FYI**.
Tag each item with its source and a one-line relevance rationale. Keep the final
categorisation and cross-source merge on yourself (the parent); the subagents
supply evidence only.

**Read `~/.local/bin/tool-usage-brief.md` yourself before you categorise.** The
categories are relevance judgements about how WE work, and the parent makes them,
so the parent needs the same relevance criteria the subagents were given. Without
it the one participant deciding what matters is the only one not required to hold
the standard. It is 58 lines, so this costs almost nothing; ARCH is not a
substitute, being fifteen times the size and about architecture rather than tool
usage. **If the brief's last-modified date is well behind a capability you know we
have gained, say so in the report and tell Archie**, who owns it: a subagent
judging today's changelog against a months-old picture of our setup will
confidently file the thing that matters as FYI.

### 4. Deliver on your own channel

Present the report on the channel you are already talking to Andrew on (Telegram
if you are TELE, the terminal otherwise). Any agent that runs this check uses
the same shared markers.

### 5. Engagement-gated marker

Hold an in-session note of which source+version set the report covered. If Andrew
engages with it in the same session, a question, an instruction, a decision, or a
bare acknowledgement ("noted", "seen") adjacent to the report, bump **all** covered
markers:

```console
python ~/.local/bin/changelog_check_helper.py bump <source>
```

Silence or a switch to unrelated work is not engagement: leave the markers and the
report re-shows at the next 07:00 briefing. Do not chase either way. The note is
working-memory only; if a compaction drops it, the markers stay put and the report
re-shows, which is acceptable.

## Marker files

One JSON per source under `~/.local/share/agents/changelog-markers/`
(one per entry in the helper's `SOURCES` registry: claude, kimi, kimi-code,
vscode, kimi-ext, kimi-news, codex), a single shared set: any agent
running the check reads and advances the same markers, so a bump is global.
Each holds `last_check` (ISO timestamp) and `last_version` (string).
