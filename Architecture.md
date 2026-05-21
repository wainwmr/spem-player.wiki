# Architecture

Cross-cutting architectural knowledge for the Spem Player codebase. Unlike refactor reports, which are per-file and focused on bugs and code quality, these pages document how the system works — the build pipeline, data flows, rendering mechanisms, and integration points.

Agents should read the relevant architecture page before specifying or working on tickets in that area. This prevents repeated deep-dives into the same mechanisms.

## Pages

| Area | Architecture page | Related files | Bug hunt treatment |
| --- | --- | --- | --- |
| Audio | [Audio and Playback Controls](Architecture-Controls) | `MusicControls.ts` | per-file |
| Canvas | [Canvas Overview](Architecture-Canvas) | `MusicCanvas.ts`, `MusicElement.ts`, `index.ts` | per-file |
| Config | [Config](Architecture-Config) | `spem.json`, `public/site.webmanifest`, `common.ts`, `config.ts` | per-file |
| Config | [Config](Architecture-Config) | `public/spem.json`, `.postcssrc.json`, `package.json` | group-json |
| Controls | [Audio and Playback Controls](Architecture-Controls) | `MusicControls.ts`, `MusicElement.ts`, `index.ts` | per-file |
| Lily | [Scores and SVG Rendering](Architecture-Scores) | `lily.ts`, `music-classes.ts` | per-file |
| Lily | [Scores and SVG Rendering](Architecture-Scores) | `src/lilypond/**/*.ly` | group-lilypond |
| Ohm | [Ohm Grammar](Architecture-Ohm) | `src/ohmjs/ly-grammar.ohm` | per-file |
| Score | [Scores and SVG Rendering](Architecture-Scores) | `MusicScore.ts`, `MusicElement.ts`, `index.ts` | per-file |
| Scripts | [Scripts](Architecture-Scripts) | `scripts/*.py` (local-only) | per-file |
| SCSS | [Tooling](Architecture-Tooling) | `src/scss/style.scss` | per-file |
| SVG | [SVG Icons](Architecture-Svg) | `src/icons/*.svg` | group-svg |
| Test | [Test](Architecture-Test) | `src/test/*.test.ts` | per-file |
| Tooling | [Tooling](Architecture-Tooling) | `vite.config.ts`, `playwright.config.ts`, `tsconfig.json`, `eslint.config.js`, `index.html`, `build/buildScores.mjs`, `build/postprocessSvg.py` | per-file |
| SVG scores | | `src/scores/**/*.svg` — generated on demand, not in git (Ticket #94) | — |

**Bug hunt treatment values:**

- `per-file` — single file, deep analysis, probes allowed, coverage assessed
- `group-*` — homogeneous group, shallow analysis, no coverage

**Tiebreaker:** If a file appears in multiple rows with conflicting treatments, deepest wins: per-file > group-\*. Surface the conflict in HANDOVER.

**Fallback:** If a file is not in the table, default to `per-file` and tell the user before proceeding.

**Exclusions (do not bug-hunt):**

- Generated artefacts: `src/ohmjs/ly-grammar.ohm-bundle.js`, `src/ohmjs/ly-grammar.ohm-bundle.d.ts`, future generated SVGs
- Binary content: `public/audio/**/*.mp3`, `*.png`, `*.ico`
- `package-lock.json`
- Local-only directories: `.claude/`, `.mcp/`, `temp/`, `probes/`, `wiki/`

## Workflow Methods

The agent workflow follows a standard lifecycle for each board ticket. Methods
are defined in `tests-local/method-*.md` and documented in the wiki. The full
command reference is in `AGENTS-LOCAL.md § Commands`.

### Ticket lifecycle

```text
ticket → specify → [bug-hunt] → work → publish
                                       ↑
                                  Vera gate (if triggered at step 9a)
                      ↓
                   redo-pr → publish
```

### Method summaries

**Ticket** — creates a GitHub issue on Mark's board with Type, Area, and
Difficulty fields set. Does not write a spec; that is a separate step.

**Specify** — reads the ticket and relevant codebase context (refactor reports,
architecture pages), writes a full specification to the issue body, and
consults Bob on testing approach and scope. Leaves the ticket in Todo with the
`specified` label.

**Bug Hunt** (investigation) — systematic logic-error hunt on a target file or
group. Produces attack vectors → probe scripts → tickets where bugs are
confirmed. Treatment per file (per-file or group) is looked up from the table
above.

v4 (prototype, `method-bug-hunt-v4-analyse.md`) adds three pr-review-toolkit
agents into step 3 (analyse):

- Step 3a: comment-analyzer + pr-test-analyzer in parallel — comment
  contradictions and untested paths as attack vectors.
- Step 3b: silent-failure-hunter — swallowed errors and silent defaults.
- Step 3c: existing static analysis, skipping error-handling (covered by 3b).
- Step 3d: deduplicate and rank the combined vector list.

Agents are briefed in file-mode (not diff-mode): full source content passed
directly, labelled "bug hunt, not PR review", filtered to critical+important
only.

**Work** — implements a ticket. Moves it from Todo → In Progress. TDD:
write failing tests (red) → write code (green) → commit. After committing
(step 9), calls `method-sub-vera-guidelines.md` to decide whether to invoke
Vera. If invoking Vera: sets the `Vera` label, pushes the branch, runs
`pause work`. User then calls `reopen NNN` → `publish NNN`. If not invoking
Vera: continues directly to publish.

**Publish** — the unified publish gate. Runs in sequence:

1. Step 0: detect mode (work vs redo-pr, based on whether a closed PR exists
   for the branch).
2. Step 0b: Vera gate (if `Vera` label is set on the ticket).
3. Step 0c: architecture documentation update.
4. Step 0d: UI sign-off (if Area is UI/Score/Canvas/Controls/Audio).
5. Steps 1–8: queue gate, open or reopen PR, move board, item capture.

**Redo PR** — reworks a PR after Mark requests changes. Steps 1–7: pre-flight,
gather PR state and feedback, evaluate each point, consult Bob, prepare branch,
implement changes. Step 7 checks for the `Vera` label and either pauses for the
gate or calls publish directly.

### Vera gate

The pr-review-toolkit (`Vera`) is the pre-publish quality gate. Five specialist
agents run in parallel against the branch diff:

- `pr-review-toolkit:code-reviewer`
- `pr-review-toolkit:pr-test-analyzer`
- `pr-review-toolkit:silent-failure-hunter`
- `pr-review-toolkit:type-design-analyzer`
- `pr-review-toolkit:comment-analyzer`

**Label:** the `Vera` label on a ticket is permanent. Set once by
`method-sub-vera-guidelines.md` when work judges sign-off is warranted;
never removed. It signals that every future rework cycle on this ticket
requires Vera sign-off before publish.

**Session state:** `VERA-NNN.md` on the feature branch is transient. Present =
gate in progress. Absent = gate passed (or never invoked). The file is
committed to the branch so it survives context compaction; it is deleted (via
`git rm`) when the gate passes.

**Gate criteria** (from `method-sub-vera-guidelines.md`): size >100 lines or
>3 non-trivial files changed; Area = UI/Canvas/Controls/Audio; new user-facing
behaviour; async or error-handling code; multiple components crossed; agent
confidence was low.

**Gate loop:** mirrors redo-pr steps 3–7. For each critical/important finding:
evaluate (valid/debatable/not-applicable), consult Bob, RGR per valid finding,
commit status to VERA-NNN.md after each finding. Re-run all five agents when
all findings are resolved or deferred. Repeat until clean.

### Sub-methods

- `method-sub-vera-guidelines.md` — Vera assessment criteria (called from work
  step 9a)
- `method-sub-vera-gate.md` — Vera gate loop (called from publish step 0b)
- `method-sub-update-architecture.md` — architecture doc capture (called from
  publish step 0c)
- `method-ensure-board-fields.md` — verifies Type/Area/Difficulty on a ticket
- `method-pause-work.md` — suspend a work session (commit WIP, checkout main,
  release lock)
- `method-reopen.md` — return to a paused branch (preflight, claim lock,
  checkout)

## Linkback policy

When a refactor report links to an architecture page, the architecture page must link back to that file. The table above serves as the canonical mapping. When a new link is created from a refactor report to an architecture page, add the file to the relevant row in this table.

## Contributing

Create a new architecture page when a deep-dive or bug hunt reveals cross-cutting knowledge that is relevant to multiple files or tickets. Do not duplicate per-file specifics that belong in refactor reports. If unsure whether knowledge is cross-cutting, consult Bob.
