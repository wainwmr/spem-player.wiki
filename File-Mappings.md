Every file in the repository belongs to a group. Each group has a canonical refactor report in the wiki. When specifying or investigating a ticket, read the refactor report for the group before opening the source code.

## Per-File TypeScript Modules

Individual refactor reports for each core source file.

- `src/ts/common.ts` — [refactor-common.ts](refactor-common.ts)
- `src/ts/config.ts` — [refactor-config.ts](refactor-config.ts)
- `src/ts/index.ts` — [refactor-index.ts](refactor-index.ts)
- `src/ts/lily.ts` — [refactor-lily.ts](refactor-lily.ts)
- `src/ts/music-classes.ts` — [refactor-music-classes.ts](refactor-music-classes.ts)
- `src/ts/MusicCanvas.ts` — [refactor-MusicCanvas.ts](refactor-MusicCanvas.ts)
- `src/ts/MusicCanvasWatcher.ts` — [refactor-MusicCanvasWatcher.ts](refactor-MusicCanvasWatcher.ts)
- `src/ts/MusicControls.ts` — [refactor-MusicControls.ts](refactor-MusicControls.ts)
- `src/ts/MusicElement.ts` — [refactor-MusicElement.ts](refactor-MusicElement.ts)
- `src/ts/MusicScore.ts` — [refactor-MusicScore.ts](refactor-MusicScore.ts)

## Configuration and Build Tools

Individual refactor reports for tool configuration files.

- `vite.config.ts` — [refactor-vite.config.ts](refactor-vite.config.ts)
- `playwright.config.ts` — [refactor-playwright.config.ts](refactor-playwright.config.ts)
- `e2e/smoke.spec.ts` — [refactor-smoke.spec.ts](refactor-smoke.spec.ts)

## SCSS

Refactor report for the single SCSS source file. Coverage is excluded from Vitest; assess manually.

- `src/scss/style.scss`

Report: [refactor-style.scss](refactor-style.scss)

## SVG Icons and Assets

Group refactor report covering icon SVGs, static assets, and accessibility.

- `src/icons/darkswitch.svg`
- `src/icons/loading.svg`
- `src/icons/pause.svg`
- `src/icons/play.svg`
- `src/icons/recordingswitch.svg`
- `src/icons/scoreswitch.svg`
- `public/master-icon.svg`

Report: [refactor-svg](refactor-svg)

## Generated SVG Scores

Group refactor report covering the LilyPond-generated score SVGs consumed by `music-score`.

- `src/scores/Hugh Keyte/early/*.svg`
- `src/scores/Hugh Keyte/modern/*.svg`
- `src/scores/OUP/early/*.svg`
- `src/scores/OUP/modern/*.svg`

Report: [refactor-svg-scores](refactor-svg-scores)

## LilyPond Source

Group refactor report covering notation source files, variant symmetry, and Ohm grammar compatibility.

- `src/lilypond/Hugh Keyte/spem.ly`
- `src/lilypond/Hugh Keyte/basic.ly`
- `src/lilypond/Hugh Keyte/spem words.ly`
- `src/lilypond/Hugh Keyte/early/*.ly`
- `src/lilypond/Hugh Keyte/modern/*.ly`
- `src/lilypond/OUP/spem.ly`
- `src/lilypond/OUP/spem words.ly`
- `src/lilypond/OUP/early/*.ly`
- `src/lilypond/OUP/modern/*.ly`

Report: [refactor-lilypond](refactor-lilypond)

## Ohm Grammar

Group refactor report covering the grammar source, generated bundle, and type declarations.

- `src/ohmjs/ly-grammar.ohm`
- `src/ohmjs/ly-grammar.ohm-bundle.js`
- `src/ohmjs/ly-grammar.ohm-bundle.d.ts`

Reports: [refactor-ohm](refactor-ohm) for grammar and bundle; [refactor-ly-grammar.ohm-bundle.d.ts](refactor-ly-grammar.ohm-bundle.d.ts) for type declarations

## Build Scripts

Individual and group refactor reports covering the SVG generation pipeline and legacy Bash scripts.

- `build/buildScores.mjs` — [refactor-buildScores.mjs](refactor-buildScores.mjs)
- `build/postprocessSvg.mjs` — [refactor-postprocessSvg.mjs](refactor-postprocessSvg.mjs)
- `build/postprocessSvg.py` — [refactor-postprocessSvg.py](refactor-postprocessSvg.py) (archived — Python version, ported in PR #336)

## JSON Files

Group refactor report covering configuration JSON, runtime data, and board dumps.

- `public/spem.json`
- `package.json`
- `tsconfig.json`
- `.postcssrc.json`
- `scripts/board_baseline.json`
- `scripts/marker_registry.json`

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

- `index.html` — consumed by `index.ts` and `MusicScore.ts`
- `src/test/*.test.ts` — test files are investigated alongside their source modules
- `.github/workflows/*.yml` — CI configuration
- `public/*.png`, `public/*.ico`, `public/site.webmanifest` — static assets
