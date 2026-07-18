# Spem Player Wiki

Welcome to the Spem Player wiki. This is a collection of documentation, guides, and resources for the project.

## Project Pages

- [False Relations](False-Relations) — visual effect for semitone clashes
- [I like it!](I-like-it!) — user feedback

## Agent Setup and Workflow

- [Session Startup](Session-Startup) — automating session boot checks
- [User Preferences and Commands](user) — customisation, commands, session management
- [Kimi Limitations](Kimi-Limitations) — known constraints and avoidances
- [Local Tooling Architecture](ARCH) — system-level descriptions of tools, workflows, and coordination mechanisms
- [What is a Bug](What-is-a-Bug) — the finding classifier: real / broken / worth-it / user-facing, the six buckets, classification vs disposition
- [Spem Reviewers](Spem-Reviewers) — the Vera-gate and bug-hunt reviewer definitions

## Commands

Human-facing commands, organised by purpose. See [Commands](Commands) for the full list with descriptions.

## Scripts and Tools

Scripts that support the workflow live in `scripts/` and `~/.local/bin/`.

## Method Files

- [Ticket](Method-Ticket)
- [Specification](Specification) — overview, templates, and summary
- [Specify](Method-Specify) — full procedure
- [Work](Method-Work)
- [Pause Work](Method-Pause-Work) — suspend a work session with a WIP commit and release the workspace lock
- [Resume Work](Method-Resume) — reclaim the workspace and return to a paused feature branch
- [Publish](Method-Publish)
- [Publish Merge](Method-Publish-Merge) — continue publish on the no-conflict path (PR open, board move, retro)
- [Publish Park](Method-Publish-Park) — continue publish on the conflict path (push to fork, park)
- [Publish Queue](Method-Publish-Queue) — plan a sweep of all parked branches; conflict-gate trial merge per PR; reorder Mark's Review column
- [Bug Hunt (per file)](Method-Bug-Hunt-Per-File)
- [Bug Hunt (group)](Method-Bug-Hunt-Group)
- [Bug Hunt v3](Method-Bug-Hunt) — unified entry method (replaces per-file and group)
- [1: Start](Method-Bug-Hunt-1-Start) — preflight, Architecture.md lookup, HANDOVER init
- [2: Survey](Method-Bug-Hunt-2-Survey) — markers, tickets, tests, risk calibration
- [3: Analyse](Method-Bug-Hunt-3-Analyse) — static analysis, coverage, probes
- [4: Classify](Method-Bug-Hunt-4-Classify) — Bob classification pass, duplicate scan
- [5: Ticket](Method-Bug-Hunt-5-Ticket) — ticket and PR creation
- [6: Report](Method-Bug-Hunt-6-Report) — refactor report generation
- [7: Tidy](Method-Bug-Hunt-7-Tidy) — probe cleanup, post-mortem
- [Audit Refactor Reports](Method-Audit-Refactor-Reports) — backfill Summary blocks, build bughunt-stats.json, quality audit
- [Re-rank Queue](Method-Bughunt-Rerank) — re-rank the bug hunt queue on demand
- [Investigate](Method-Investigate) — run a single investigation item from the Workbench
- [Bug Hunt Outcomes](Bug-Hunt-Outcomes) — the five outcomes when classifying a bug hunt finding
- [Ticket Status](Method-Ticket-Status)
- [Branch Tidy](Method-Branch-Tidy) — remove stale branches
- [Boot](Method-Boot)
- [Ensure Board Fields](Method-Ensure-Board-Fields) — populate Type, Area, Difficulty
- [Mark](Method-Mark) — Mark's recent activity
- [Project Startup](Method-Project-Startup)
- [Coordinate](Method-Coordinate) — run as the coordinator: allocate and verify work across agents, stay read-only off the shared tree, render the list (plan-session)
- [Rebase Parked](Method-Rebase-Parked) — rebase parked branches onto origin/main
- [Rebase PR](Method-Rebase-Pr) — rebase open PR branches onto origin/main when Mark is not active
- [Handover](Method-Handover) — see [Session Startup](Session-Startup)
- [Bye](Method-Bye) — see [Session Startup](Session-Startup)
- [Delint](Method-Delint)
- [Recover](Method-Recover)
- [Recover Search](Method-Recover-Search) — search Claude Code session logs for past events
- [Restructure Architecture](Method-Restructure-Architecture) — diff-driven review of architecture document structure and area alignment
- [Update Architecture Doc](Method-Sub-Update-Architecture) — capture cross-cutting architectural knowledge
- [Vera Gate](Method-Sub-Vera-Gate) — sub-method invoked by publish for Vera-labelled tickets
- [Redo PR](Method-Redo-Pr) — reopen and rework a rejected PR
- [Report](Method-Report) — read-only fetch and report half of the old sync method
- [Create Copilot](Method-Create-Copilot)
- [Revise User Skill](Method-Revise-User-Skill)
- [Review Session Errors](Method-Review-Session-Errors) — harvest tooling bugs and process gaps before session end
- [Test New Script](Method-Test-New-Script)
- [Scrutinise](Method-Scrutinise) — ad-hoc targeted review of a file or directory
- [Consequences](Method-Consequences) — review commits on origin/main since last check for side effects

## Coaching Skills

- [agents-coach — Aggie](agents-coach) — AGENTS-LOCAL document stewardship
- [ai-coach — Clive](ai-coach) — AI tooling and human-agent interaction
- [arch-coach — Archie](arch-coach) — ARCH.md document stewardship
- [dev-coach — Bob](dev-coach) — software development methodology
- [process-coach — Fred](process-coach) — process integrity and improvement

## File Mappings and Refactor Reports

Every file in the repository belongs to a group with a canonical refactor report. See [File Mappings](File-Mappings) for the full mapping.

### Core TypeScript Modules

- [common.ts](refactor-common.ts)
- [config.ts](refactor-config.ts)
- [index.ts](refactor-index.ts)
- [lily.ts](refactor-lily.ts)
- [music-classes.ts](refactor-music-classes.ts)
- [MusicCanvas.ts](refactor-MusicCanvas.ts)
- [MusicCanvasWatcher.ts](refactor-MusicCanvasWatcher.ts)
- [MusicControls.ts](refactor-MusicControls.ts)
- [MusicElement.ts](refactor-MusicElement.ts)
- [MusicScore.ts](refactor-MusicScore.ts)
- [pwa-update.ts](refactor-pwa-update.ts)
- [url.ts](refactor-url.ts)

### Configuration

- [eslint.config.js](refactor-eslint.config.js)
- [tsconfig.json](refactor-tsconfig.json)
- [vite.config.ts](refactor-vite.config.ts)
- [playwright.config.ts](refactor-playwright.config.ts)
- [worktree-ports.ts](refactor-worktree-ports.ts)

### Entry

- [index.html](refactor-index.html)

### Tests

- [canvas.test.ts](refactor-canvas.test.ts)
- [canvaswatcher.test.ts](refactor-canvaswatcher.test.ts)
- [common.test.ts](refactor-common.test.ts)
- [config.test.ts](refactor-config.test.ts)
- [spem.test.ts](refactor-spem.test.ts)
- [darkmode.test.ts](refactor-darkmode.test.ts)
- [feedback.test.ts](refactor-feedback.test.ts)
- [grammar-consistency.test.ts](refactor-grammar-consistency.test.ts)
- [helpers.ts](refactor-helpers.ts) — shared test infrastructure (fixture + waitForEvent)
- [ohm-eol.test.ts](refactor-ohm-eol.test.ts)
- [controls.test.ts](refactor-controls.test.ts)
- [keyboard.test.ts](refactor-keyboard.test.ts)
- [lily.test.ts](refactor-lily.test.ts)
- [main.test.ts](refactor-main.test.ts)
- [music-classes.test.ts](refactor-music-classes.test.ts)
- [musicelement.test.ts](refactor-musicelement.test.ts)
- [ohm-build-normalise.test.ts](refactor-ohm-build-normalise.test.ts)
- [postprocessSvg.test.ts](refactor-lilypond-test-postprocessSvg.test.ts) — current (moved to lilypond/ in PR #474)
- [postprocessSvg.test.ts (archived)](refactor-postprocessSvg.test.ts) — Python/execSync version at src/test/
- [score.test.ts](refactor-src-test-score.test.ts)
- [computed-style.spec.ts](refactor-computed-style.spec.ts)
- [touch-drag.spec.ts](refactor-touch-drag.spec.ts)
- [lightmode-contrast.spec.ts](refactor-lightmode-contrast.spec.ts)
- [playback-toggle.spec.ts](refactor-playback-toggle.spec.ts)
- [pwa-update-toast.spec.ts](refactor-pwa-update-toast.spec.ts)
- [bar-navigation.spec.ts](refactor-bar-navigation.spec.ts)
- [feedback-modal.spec.ts](refactor-feedback-modal.spec.ts)
- [setbar.test.ts](refactor-setbar.test.ts)
- [smoke.spec.ts](refactor-smoke.spec.ts)
- [third-party-stall.spec.ts](refactor-third-party-stall.spec.ts)
- [worktree-ports.test.ts](refactor-worktree-ports.test.ts)

### Build Scripts and Grammar

- [scripts/*.py](refactor-scripts) — local helper scripts
- [apply_board_status.py](refactor-apply_board_status.py)
- [build-ohm.mjs](refactor-build-ohm.mjs)
- [buildScores.mjs](refactor-buildScores.mjs)
- [buildScores.integration.test.ts](refactor-buildScores.integration.test.ts)
- [buildScores.security.test.ts](refactor-buildScores.security.test.ts)
- [buildScores.test.ts](refactor-buildScores.test.ts)
- [ci group: workflows + netlify.toml](refactor-ci)
- [ly-grammar.ohm](refactor-ly-grammar.ohm)
- [monitor-resources.mjs](refactor-monitor-resources.mjs)
- [monitor-resources.test.mjs](refactor-monitor-resources.test.mjs)
- [render-burndown.mjs](refactor-render-burndown.mjs)
- [render-burndown.test.mjs](refactor-render-burndown.test.mjs)
- [postprocessSvg.mjs](refactor-postprocessSvg.mjs)
- [postprocessSvg.cli.integration.test.ts](refactor-postprocessSvg.cli.integration.test.ts)
- [postprocessSvg.py](refactor-postprocessSvg.py) (archived — Python version, ported in PR #336)
- [Ohm grammar](refactor-ohm)
- [ly-grammar.ohm-bundle.d.ts](refactor-ly-grammar.ohm-bundle.d.ts)

### Styling and Assets

- [style.scss](refactor-style.scss)
- [SVG icons and assets](refactor-svg)
- [Generated SVG scores](refactor-svg-scores)

### Data and Notation

- [JSON files](refactor-json)
- [LilyPond source](refactor-lilypond)

## Architecture

Cross-cutting architectural knowledge. See [Architecture](Architecture) for the index.

- [Audio and Playback Controls](Architecture-Controls)
- [Canvas Overview](Architecture-Canvas)
- [Config](Architecture-Config) — runtime config, State interface, bar-time mappings
- [Lily (Runtime Parsing and Grammar)](Architecture-Lily) — LilyPond runtime parsing + Ohm grammar
- [Scores and SVG Rendering](Architecture-Scores)
- [Test](Architecture-Test) — Vitest + Playwright architecture
- [Tooling](Architecture-Tooling) — Vite, build pipeline, deployment

## Other

- [The Bob File](The-Bob-File) — log of Bob's more memorable interventions
- [PR Rejection Workflow](Pr-Rejection-Workflow) — why PRs get closed instead of iterated, and how to fix it
- [Workflow Design Rationale](Workflow-Design-Rationale) — design decisions, findings, and entry-point analysis behind the workflow-method redesign
