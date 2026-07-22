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
Kimi-family agents run these personas via the **pointer route only**: spawn
a builtin subagent (`coder`/`explore`) told to read the vendored file and
act as it. The named-registration machinery (the Kimi-format emission, the
per-worktree `.kimi/agents/` seeding, the adapter's `--agent-file`) was
dismantled on 2026-07-21 (Item #1394, closing Andrew's 2026-07-17 removal
decision): the named spawn never worked on the headless path, and the
emitted registration once silently unregistered the builtins
(YASMIN's 2026-07-17 finding).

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

**What "named registration" IS, per family (source-verified 2026-07-17; the
full Kimi mechanism established by YASMIN the same day, so this loop stops
recurring):**

- **Claude family:** names come from the `.claude/agents` junction to
  `vendored/`; the registry is scanned at extension-host process start only.
- **Kimi family:** subagent types are registered at session startup from the
  ROOT agent spec the session was launched with, and nowhere else
  (`kimi_cli/soul/agent.py` loops the spec's `agent.subagents` map into the
  labor market). There is NO directory discovery of `.kimi/agents/`: the
  seeded yamls are input files for `--agent-file`, inert on their own.
  Four load-bearing facts:
  1. **The root spec is the registry.** `spem-reviewers.yaml` (generated) is
     a root spec: `extend: default` plus the `subagents:` map.
  2. **Replace, not merge** (`agentspec.py:157`): a declared `subagents:`
     REPLACES the base map, so the emission re-declares the three builtins
     (`coder`/`explore`/`plan`) as passthroughs copied from the live install
     (`generate_kimi_reviewers.builtin_passthroughs`, 2026-07-17). Before
     that fix, `--agent-file` workers had silently lost the builtins, and
     with them the pointer-prompt route.
  3. **Startup-only.** A running session cannot gain types; re-registration
     needs a fresh session (headless: the launcher passes `--agent-file` per
     respawn; panels: see 4).
  4. **Panels.** The panel extension exposes only `<name>.executablePath`
     (no args channel), so a panel launched on the bare CLI has only what
     `default` registers. To give a panel the named set, point its
     `executablePath` at a wrapper that injects
     `--agent-file <worktree>/.kimi/agents/spem-reviewers.yaml` (pilot shim:
     `.kimi/kimi-with-agents.cmd` in the worktree). Until a panel runs the
     shim, it uses pointer-prompt.

**Do not follow kimi-code docs for any of this:** the TypeScript rewrite
removed custom subagent types entirely (MoonshotAI/kimi-code#502).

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
the ticketability decider (the #484 Q5-Q7 test, in which Q7 alone is asked
at a higher bar in build and tooling code), run by `isitabug`
Step 6a after `defect-verifier` on its fork (`defect` -> DV2, `refactor` -> DV3).
Same governance: adopted via the shadow pilot, not the reference-set detection
trial; both families register them by their living in `vendored/`. Spawn tiers are a
per-family call-site concern (isitabug Step 6a), never a vendor model baked into the
shared definition: `defect-weigher` a stronger tier, `smell-weigher` the cheapest,
each family mapping the tier to its own model.

## Adopting a change to a vendored prompt

Run the changed prompt on **at least one real case the change should affect**,
and record in the adoption log what the verdict was before and after. If nothing
moved, say so: that is a result, and it usually means the change was cosmetic or
the case was badly chosen.

That is the whole rule. It exists because a prompt tweak can silently make a
reviewer worse and nobody notices. One before-and-after is the least that makes
that visible, and the log is what makes it visible to whoever comes next.

For a detection reviewer, prefer a file it should find something in and one it
should not. That is a hint, not a gate.

Framing changes (diff-mode vs whole-file, output format, bucket mapping) belong
in the *invocation* prompt at the call site, never in the vendored definitions.

(This replaced the #1060 measurement gate on 2026-07-22, by Andrew's decision.
That gate required a comparison against a five-file reference set:
`MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `lily.ts`, plus
`MusicCanvasWatcher.ts` as a low-signal control. It ran once, at the 2026-07-04
trial, and was waived on both later uses, because a reference set of source
files cannot gate a classifier: run one over a file and it has nothing to judge.
Log entries dated before 2026-07-22 that mention waiving "the measured-comparison
requirement above" refer to that gate. The reference-set technique is not
forbidden, it is simply no longer required; reach for it deliberately if a
detection change warrants it.)

Adoption log:

- 2026-07-22 (CLAUDE): `smell-weigher.md` **area-weighting rewording**. Step 1
  said "the area-weighting applies to **Q7 only**", which reads as ordering
  ("apply it to the Q7 result") when it was meant as scoping ("not to Q5 or
  Q6"). Cold judges took the ordering sense: seven of seven Q7 findings in build
  or tooling code returned `ticketable`, one reasoning that the finding
  "receives the #630 down-weighting, but the Q7 match is not eliminated". Step 1
  now states that Q7 is asked at a higher bar there, that the weighting is part
  of answering Q7 rather than a test applied to the answer afterwards, and that
  Q5 and Q6 are not area-weighted. The same rewrite landed in
  `tests-local/what-is-a-bug.md` Q7. Driver: Andrew's ruling, 2026-07-22, that
  the #630 decision is part of the Q7 decision.
  **The measured-comparison requirement above was WAIVED for this change by
  Andrew (2026-07-22), who added that the gate is not serving us well here.**
  The evidence taken instead was a seven-finding before-and-after by the pointer
  route, over findings judged under the old wording hours earlier: two flipped
  to `rr-only` (`postprocessSvg.mjs` item 12, `spem.test.ts` item 1), two had
  their ground corrected (`canvas.test.ts` item 17 from Q7 to Q6; item 18 from
  build-tooling to app weight via the test-escape clause), and three stood while
  now naming the higher bar explicitly. The movement in both directions is the
  point: the rewrite sharpened the judgement rather than only tightening it.

- 2026-07-21 evening (CLAUDE): `smell-weigher.md` **second-size-test removal**.
  **Supersedes the morning entry below**, which recast a "worth call" that this
  change deletes outright. The persona now decides one thing, whether the finding
  matches Q5, Q6 or Q7, and returns `ticketable` or `rr-only`; the verdict
  `qualifying-but-ride-along` is retired because it named a state that cannot
  occur (each of the three already carries its own size bar). Also: the word
  "qualifier" was used in the file for both the whole test and one of the three
  and now has one sense; and step 1's area-weighting is scoped to **Q7 only**, per
  #630, after a cold reader read it as a blanket modifier over Q5 and Q6 too.
  Driver: Andrew's ruling, 2026-07-21, Workbench Item #1414.
  **The measured-comparison requirement above was WAIVED for this change by
  Andrew (2026-07-21), deliberately and not by omission.** The evidence taken
  instead was a single live behavioural probe by the pointer route: the
  `style.scss` twenty-line dead-CSS finding, which returned
  `qualifying-but-ride-along` from this persona that morning, returned
  `ticketable` afterwards, citing Q6's dead-code clause rather than reasoning
  about size.

- 2026-07-21 (CLAUDE): `smell-weigher.md` wording repair. Restored the
  what-is-a-bug Q7 test clause ("weighted by what it guards") dropped when the
  rule was transcribed into the persona, and recast the triviality call as the
  **worth call** (improvement-size, never diff-size; Andrew's ruling,
  2026-07-21). A judge persona, so the finder reference set does not apply; the
  analogue was a two-sided verdict test: the wrongly-blocked dedup test-gap
  finding flipped to `ticketable` with the judge citing the new clauses
  unprompted, and a negligible negative control (the clef-overlay duplicate
  `<defs>`) held at `rr-only`.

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
