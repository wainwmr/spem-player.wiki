Every file in the repository belongs to a group. Each group has a canonical refactor report in the wiki. When specifying or investigating a ticket, read the refactor report for the group before opening the source code.

Paths follow the post-#604 monorepo layout: the app lives under `packages/pwa/`, the LilyPond/score build under `packages/scores/`, and the monitor under `packages/monitor/`. The generated score SVGs stayed under `packages/pwa/src/scores/`; local tooling under `scripts/` is not re-rooted.

## Per-File TypeScript Modules

Individual refactor reports for each core source file.

- `packages/pwa/src/ts/common.ts` — [refactor-common.ts](refactor-common.ts)
- `packages/pwa/src/ts/config.ts` — [refactor-config.ts](refactor-config.ts)
- `packages/pwa/src/ts/index.ts` — [refactor-index.ts](refactor-index.ts)
- `packages/pwa/src/ts/lily.ts` — [refactor-lily.ts](refactor-lily.ts)
- `packages/pwa/src/ts/music-classes.ts` — [refactor-music-classes.ts](refactor-music-classes.ts)
- `packages/pwa/src/ts/MusicCanvas.ts` — [refactor-MusicCanvas.ts](refactor-MusicCanvas.ts)
- `packages/pwa/src/ts/MusicCanvasWatcher.ts` — [refactor-MusicCanvasWatcher.ts](refactor-MusicCanvasWatcher.ts)
- `packages/pwa/src/ts/MusicControls.ts` — [refactor-MusicControls.ts](refactor-MusicControls.ts)
- `packages/pwa/src/ts/MusicElement.ts` — [refactor-MusicElement.ts](refactor-MusicElement.ts)
- `packages/pwa/src/ts/MusicScore.ts` — [refactor-MusicScore.ts](refactor-MusicScore.ts)

## Configuration and Build Tools

Individual refactor reports for tool configuration files.

- `packages/pwa/vite.config.ts` — [refactor-vite.config.ts](refactor-vite.config.ts)
- `packages/pwa/playwright.config.ts` — [refactor-playwright.config.ts](refactor-playwright.config.ts)
- `packages/pwa/e2e/smoke.spec.ts` — [refactor-smoke.spec.ts](refactor-smoke.spec.ts)

## SCSS

Refactor report for the single SCSS source file. Coverage is excluded from Vitest; assess manually.

- `packages/pwa/src/scss/style.scss`

Report: [refactor-style.scss](refactor-style.scss)

## SVG Icons and Assets

Group refactor report covering icon SVGs, static assets, and accessibility.

- `packages/pwa/src/icons/darkswitch.svg`
- `packages/pwa/src/icons/loading.svg`
- `packages/pwa/src/icons/pause.svg`
- `packages/pwa/src/icons/play.svg`
- `packages/pwa/src/icons/recordingswitch.svg`
- `packages/pwa/src/icons/scoreswitch.svg`
- `packages/pwa/public/master-icon.svg`

Report: [refactor-svg](refactor-svg)

## Generated SVG Scores

Group refactor report covering the LilyPond-generated score SVGs consumed by `music-score`. They stayed under `packages/pwa/` (not moved to `packages/scores/`).

- `packages/pwa/src/scores/Hugh Keyte/early/*.svg`
- `packages/pwa/src/scores/Hugh Keyte/modern/*.svg`
- `packages/pwa/src/scores/OUP/early/*.svg`
- `packages/pwa/src/scores/OUP/modern/*.svg`

Report: [refactor-svg-scores](refactor-svg-scores)

## LilyPond Source

Group refactor report covering notation source files, variant symmetry, and Ohm grammar compatibility. The notation source moved to `packages/scores/src/` (#604).

- `packages/scores/src/Hugh Keyte/spem.ly`
- `packages/scores/src/Hugh Keyte/basic.ly`
- `packages/scores/src/Hugh Keyte/spem words.ly`
- `packages/scores/src/Hugh Keyte/early/*.ly`
- `packages/scores/src/Hugh Keyte/modern/*.ly`
- `packages/scores/src/OUP/spem.ly`
- `packages/scores/src/OUP/spem words.ly`
- `packages/scores/src/OUP/early/*.ly`
- `packages/scores/src/OUP/modern/*.ly`

Report: [refactor-lilypond](refactor-lilypond)

## Ohm Grammar

Group refactor report covering the grammar source, generated bundle, and type declarations.

- `packages/pwa/src/ohmjs/ly-grammar.ohm`
- `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js`
- `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.d.ts`

Reports: [refactor-ohm](refactor-ohm) for grammar and bundle; [refactor-ly-grammar.ohm-bundle.d.ts](refactor-ly-grammar.ohm-bundle.d.ts) for type declarations

## Build Scripts

Individual and group refactor reports covering the SVG generation pipeline and legacy Bash scripts.

- `packages/scores/build/buildScores.mjs` — [refactor-buildScores.mjs](refactor-buildScores.mjs)
- `packages/scores/build/postprocessSvg.mjs` — [refactor-postprocessSvg.mjs](refactor-postprocessSvg.mjs)
- `packages/scores/build/postprocessSvg.py` — [refactor-postprocessSvg.py](refactor-postprocessSvg.py) (archived — Python version removed, ported in PR #336)

## JSON Files

Group refactor report covering configuration JSON, runtime data, and board dumps.

- `packages/pwa/public/spem.json`
- `packages/pwa/package.json`
- `packages/pwa/tsconfig.json`
- `packages/pwa/.postcssrc.json`
- `scripts/board_baseline.json`

Report: [refactor-json](refactor-json)

## Monitor

Build-resource monitor package. Architecture and reusable-alert mechanism: [Architecture-Monitor](Architecture-Monitor).

- `packages/monitor/monitor-resources.mjs`
- `packages/monitor/render-burndown.mjs`
- `packages/monitor/constants.mjs`
- `packages/monitor/package.json`
- `.github/workflows/monitor-ci.yml`
- `.github/workflows/monitor-run.yml`
- `.github/workflows/monitor-refresh.yml`
- `.github/monitor-series.json`

Report: [refactor-monitor-resources.mjs](refactor-monitor-resources.mjs) for the `.mjs` sources; the workflows ride under [refactor-ci-workflows](refactor-ci-workflows).

## Files Without Refactor Reports

The following files have no dedicated refactor report. Investigation context for these files is accumulated in the relevant per-file reports of the modules that consume them, or in working notes that are deleted after the session.

- `packages/pwa/index.html` — consumed by `index.ts` and `MusicScore.ts`
- `packages/pwa/src/test/*.test.ts` — test files are investigated alongside their source modules
- `.github/workflows/*.yml` — CI configuration
- `packages/pwa/public/*.png`, `packages/pwa/public/*.ico`, `packages/pwa/public/site.webmanifest` — static assets
