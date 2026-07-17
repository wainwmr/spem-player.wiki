# Spem reviewers — sources and governance

This directory owns the review-gate and bug-hunt reviewer definitions
(Item #1060). Roles per file:

## `vendored/` — the registered reviewer set (the live set)

The directory the `.claude/agents` junctions point at: every file here is a
spawnable agent definition. Two kinds live side by side:

- **The six upstream reviewers** — verbatim copies of the pr-review-toolkit
  agent definitions
  (`~/.claude/plugins/marketplaces/claude-plugins-official/plugins/pr-review-toolkit/agents/`).
  The **system prompts are byte-identical to upstream**; the only change is the
  frontmatter `name:` gaining a `spem-` prefix so invocations are unambiguously
  ours (`spem-code-reviewer`, `spem-code-simplifier`, `spem-comment-analyzer`,
  `spem-pr-test-analyzer`, `spem-silent-failure-hunter`,
  `spem-type-design-analyzer`). The fingerprint regime below applies to these.
- **Our own adopted additions** — flagged as ours in the file, admitted only
  through the adoption rule below. Currently two, neither with an upstream or
  fingerprint entry: `spem-performance.md` (Performance lens, adopted
  2026-07-04 after the Item #1060 step 4 trial: five-file reference set, three
  confirmed new findings, zero false positives) and `spem-domain.md` (the
  project-invariant correctness lens; Item #245 Phase 2). Now at **v2**
  (2026-07-04): seven defect classes mined from the project's own bug history
  plus a false-positive-mined precision list, admitted after all seven classes
  re-found their historical exemplars in retro-detection (Item #245 Phase 2b
  comments carry the runs). v1's evidence: #757, #758, Item #1193.

Registration: each Claude-family worktree carries a junction
`.claude/agents -> ~/Spem/tests-local/reviewers/vendored`, so every agent
spawns the same single copy. A new Claude-family worktree needs the junction
created once. **The agent registry is scanned at extension-host process start
only** (probe-verified 2026-07-04, three sessions: `/clear` starts a new
conversation in the same process and does NOT rescan): a process older than
the junction, or than a newly added definition, cannot spawn it. Restart VS
Code (or the extension host), not just the session, first.
Kimi-format emission is live (Item #1258): `generate_kimi_reviewers.py` writes
the canonical set at `tests-local/reviewers/kimi/`; each worktree's
`.kimi/agents/` is a derived copy distributed by `scripts/seed_kimi_agents.py`
(seeded by `clone-kimi` step 6, re-synced on every `spem-launch.ps1` run;
Item #1366), and the ACP adapter loads the worktree copy with `--agent-file`
for headless workers.

### Upstream fingerprints (sha256, first 16 hex; vendored 2026-07-04)

- `code-reviewer.md` `019395c3ce457460`
- `code-simplifier.md` `976ddb22b84bc5a7`
- `comment-analyzer.md` `4a9c1f2eb8234a4b`
- `pr-test-analyzer.md` `fcb1cde9ba7b2169`
- `silent-failure-hunter.md` `fa9b0daec5a267e7`
- `type-design-analyzer.md` `c1cf67843d3c4fd2`

On an upstream plugin update: hash the new upstream files, diff against
`vendored/`, and adopt changes only through the adoption rule below. (This
replaces the fingerprint history formerly kept on closed Item #195.)

## Named registration is ergonomics; pointer-prompt is the capability floor

A registered reviewer (the Claude `.claude/agents` junction, or the Kimi
`--agent-file` emission) can be spawned by NAME. That is ergonomics, not
capability. Any agent, panel or headless, can run a vendored persona WITHOUT the
registration by spawning a builtin subagent (`coder` / `explore`, or Claude's
general agent) and telling it to read the persona file and act as it (the
pointer-prompt route, in active use per the session logs: builtin spawns carrying
descriptions like "test spem-domain reviewer"). So an agent that lacks the named
registration is NOT barred from any reviewer or `defect-verifier`; it uses the
pointer-prompt form. Do not conflate "no named registration" with "cannot use the
subagent" (the #1291 error, 2026-07-12).

**What "named registration" IS, per family (source-verified 2026-07-17):**
Claude-family agents get names from the `.claude/agents` junction to
`vendored/`. Kimi-family names exist only in a session launched from an agent
spec file: the ACP launcher passes `--agent-file` pointing into the seeded
`.kimi/agents/` (headless workers). kimi_cli has no directory discovery, and
the panel extension has no args channel, so interactive Kimi panels can never
named-spawn as launched today; they always use pointer-prompt. The seeded
`.kimi/agents/` copies are input for `--agent-file`, not a discovery path.

## `defect-verifier` — a classifier, not a detection reviewer

`defect-verifier.md` lives here because `vendored/` is the one place that
registers a definition for BOTH families (the `.claude/agents` junction and
`generate_kimi_reviewers.py`). It is NOT a detection reviewer: it rules on Q1/Q2
(real? broken?) for a single candidate finding, called by `method-isitabug.md`
Steps 5-6. Its adoption gate is therefore NOT the reference-set detection trial
below but the **shadow pilot** (Item #1289): 20 findings judged hot-and-cold,
kept if cold catches hot's misfiles. Read-only (the generator's read-only tool
set fits it) and refute-first. Ours, admitted 2026-07-12.

`smell-weigher` (DV3) is its surviving cold-weighing sibling. **`defect-weigher`
(DV2) was RETIRED on 2026-07-14** (Item #1289 close-out): the cold worth-it call is
gone, because Q3 weighs cost against harm and that needs the whole context, which a
cold slice does not have. Its definition is kept below, marked retired, as the record
of what was asked. Do not spawn it. `defect-weigher` (DV2) and `smell-weigher` (DV3)
were its two cold-weighing siblings
(Item #1293): the worth-it decider (Q3 + the Q8-Q10 harm-floor + the Q4 route) and
the ticketability decider (the #484 Q5-Q7, area-weighted), run by `isitabug`
Step 6a after `defect-verifier` on its fork (`defect` -> DV2, `refactor` -> DV3).
Same governance: adopted via the shadow pilot, not the reference-set detection
trial; both families register them by their living in `vendored/`. Spawn tiers are a
per-family call-site concern (isitabug Step 6a), never a vendor model baked into the
shared definition: `defect-weigher` a stronger tier, `smell-weigher` the cheapest,
each family mapping the tier to its own model.

## The adoption rule (the #1060 measurement gate)

**No change to a vendored prompt, and no new reviewer, is adopted without a
comparison against the current baseline on a small reference set of diffs or
files.** The reference set, defined at the first trial (#1060 step 4,
2026-07-04): `MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `lily.ts`,
plus `MusicCanvasWatcher.ts` as the low-signal control (a candidate must be
able to answer "none" there). Earlier tweaking demonstrated it is easy to make detection
worse; the 2026-07-04 audit of nine gates found no prompt-side problem to fix
(75% of critical/important findings fixed in-gate). Framing changes
(diff-mode vs whole-file, output format, bucket mapping) belong in the
*invocation* prompt at the call site, never in the vendored definitions.

## Other files (not part of the live set)

- `performance.md` — retired 2026-07-04: trialled, adopted, and moved into
  the live set as `vendored/spem-performance.md` (see above).
- `code-reviewer.md` — an earlier rewrite attempt ("in-housed... retuned"),
  **superseded** as a code-reviewer replacement by `vendored/code-reviewer.md`.
  Retained because its Spem-specific content (the carry-forward trap, the
  bar-range and `Note` invariants) is raw material for the Spem-domain
  reviewer candidate (#1060 step 5).
- `_common.md` — an earlier shared preamble from the same rewrite attempt.
  Not used by the Claude gate (the gate methods carry their own invocation
  text). Retained as a starting point for the #245 Kimi invocation preamble.
