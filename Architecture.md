# Architecture

Cross-cutting architectural knowledge for the Spem Player codebase. Unlike refactor reports, which are per-file and focused on bugs and code quality, these pages document how the system works — the build pipeline, data flows, rendering mechanisms, and integration points.

Agents should read the relevant architecture page before specifying or working on tickets in that area. This prevents repeated deep-dives into the same mechanisms.

## Pages

- Audio - [Audio and Playback Controls](Architecture-Controls) - `MusicControls.ts` - per-file
- Build/Deploy - [Build and Deploy](Architecture-Build) - `.github/workflows/*.yml`, `netlify.toml`, `packages/scores/build/*` - group-ci
- Canvas - [Canvas Overview](Architecture-Canvas) - `MusicCanvas.ts`, `MusicCanvasWatcher.ts`, `MusicElement.ts`, `packages/pwa/index.ts` - per-file
- Config - [Config](Architecture-Config) - `packages/pwa/src/ts/common.ts`, `packages/pwa/src/ts/config.ts`, `packages/pwa/src/ts/url.ts`, `package.json` - per-file
- Config - [Config](Architecture-Config) - `packages/pwa/public/spem.json`, `packages/pwa/public/site.webmanifest` - group-json
- Controls - [Audio and Playback Controls](Architecture-Controls) - `MusicControls.ts`, `MusicElement.ts`, `packages/pwa/index.ts` - per-file
- Lily - [Lily (Build-Time Parsing and Grammar)](Architecture-Lily) - `packages/scores/src/lily/lily.ts`, `packages/scores/src/lily/music-classes.ts`, `packages/scores/src/lily/serialise.ts`, `packages/scores/src/lily/structure.ts`, `packages/scores/build/buildLilyData.ts`, `packages/pwa/src/ts/lilyData.ts` - per-file
- Lily - [Scores and SVG Rendering](Architecture-Scores) - `packages/scores/src/**/*.ly` - group-lilypond
- Ohm - [Lily (Build-Time Parsing and Grammar)](Architecture-Lily) - `packages/scores/src/lily/ly-grammar.ohm` - per-file
- Score - [Scores and SVG Rendering](Architecture-Scores) - `MusicScore.ts`, `MusicElement.ts`, `packages/pwa/index.ts` - per-file
- Score - [Scores and SVG Rendering](Architecture-Scores) - `packages/pwa/src/scores/Hugh Keyte/**/*.svg` - group-svg-scores
- Score - [Scores and SVG Rendering](Architecture-Scores) - `packages/scores/build/buildScores.mjs`, `packages/scores/build/postprocessSvg.mjs` - per-file
- SCSS - [UI](Architecture-UI) - `packages/pwa/src/scss/style.scss` - per-file
- SVG - [UI](Architecture-UI) - `packages/pwa/src/icons/*.svg` - group-svg
- Test - [Test](Architecture-Test) - `packages/pwa/src/test/*.test.ts`, `packages/pwa/src/test/helpers.ts`, `packages/pwa/e2e/*.spec.ts`, `packages/pwa/e2e/helpers/computed-style.ts`, `packages/pwa/e2e/helpers/page-errors.ts`, `packages/scores/test/*.test.ts`, `packages/monitor/*.test.mjs` - per-file
- Tooling - [Tooling](Architecture-Tooling) - `packages/pwa/vite.config.ts`, `packages/pwa/playwright.config.ts`, `packages/pwa/tsconfig.json`, `packages/pwa/eslint.config.js`, `packages/pwa/index.html`, `packages/pwa/worktree-ports.ts`, `packages/pwa/src/ts/escapeHtml.ts`, `package.json`, `.nvmrc` - per-file
- Tooling - [Monitor](Architecture-Monitor) - `packages/monitor/monitor-resources.mjs`, `packages/monitor/render-burndown.mjs` - per-file
- Tooling - [Monitor](Architecture-Monitor) - `packages/monitor/constants.mjs`, `.github/workflows/monitor-*.yml` - group-monitor
- UI - [UI](Architecture-UI) - `packages/pwa/index.html`, `packages/pwa/src/scss/style.scss`, `packages/pwa/src/icons/*.svg`, `packages/pwa/src/ts/pwa-update.ts`, `packages/pwa/src/ts/MusicElement.ts`, `packages/pwa/index.ts` - per-file

### Bug hunt treatment values

- `per-file` — single file, deep analysis, probes allowed, coverage assessed
- `group-*` — homogeneous group, shallow analysis, no coverage

**Tiebreaker:** If a file appears in multiple rows with conflicting treatments, deepest wins: per-file > group-\*. Surface the conflict in HANDOVER.

**Fallback:** If a file is not in the table, default to `per-file` and tell the user before proceeding.

### Exclusions (do not bug-hunt)

- Generated artefacts: `packages/scores/src/lily/ly-grammar.ohm-bundle.js`, `packages/scores/src/lily/ly-grammar.ohm-bundle.d.ts`, `packages/scores/src/lily/lilyData.json`
- Binary content: `packages/pwa/public/audio/**/*.mp3`, `*.png`, `*.ico`
- `package-lock.json`
- Local-only directories: `.claude/`, `.mcp/`, `temp/`, `probes/`, `wiki/`

## Linkback policy

When a refactor report links to an architecture page, the architecture page must link back to that file. The table above serves as the canonical mapping. When a new link is created from a refactor report to an architecture page, add the file to the relevant row in this table.

## Principles

1. **Identity = board Area, via a mapping layer.** A page's reason to exist is one or more board Areas with cross-cutting depth. Most board Areas map to a single archidoc domain (a page or a section), but an Area with distinct concerns may span more than one — for example, Lily covers runtime parsing (Architecture-Lily) and the LilyPond build (Architecture-Scores / Architecture-Build). The lookup is therefore (Area, file) → page, resolved through the table's file globs and its per-file > group tiebreaker, not Area → page alone. A single domain may still cover several Areas (for example, Audio + Controls). The table makes these mappings explicit; do not redesign the board Areas to fit the docs.
2. **Sub-areas are sections, not pages.** Ohm, SVG icons, SCSS belong as sections inside their parent Area page unless a sub-area has enough standalone depth to justify its own page.
3. **A page is born populated; a section is never left as a stub promise.** Never create a page or leave a section as an empty placeholder to be filled "later". Any page that exists carries real content.
4. **Four-way content boundary:**
   - **Archidoc** (`wiki/Architecture-*`) — how the app works: mechanisms, data flows, cross-file interactions, released-state behaviour.
   - **Refactor report** — per-file bugs and code-quality findings.
   - **`tests-local/ARCH.md`** — local tooling architecture, not the app.
   - **`doc/*`** — repo docs shipped with the code in the same PR.
5. **Mechanism-stable, not fix-transient.** Content should survive the next bug fix. If it changes every time a line of code changes, it belongs in a refactor report or a code comment.
6. **Every page carries a freshness contract:** Area(s), Related files (real, current paths), and an Updated/Commit stamp. Path references should be checkable so a restructure or consequences follow-up can detect drift automatically.
7. **Granularity: cohesion over length.** A page is right-sized when it covers **one Area/domain** and a reader can navigate it by its `##` sections; length alone never forces a split, and a single Area is never split across two pages (principle 1's `Area → page` lookup is load-bearing). Two signals prompt a cohesion *review* — they are triggers, not caps: a heading with **5+ subheads** (a section doing too much — the stronger signal), or a page past **~250–300 lines**. If the page is one coherent Area and well-sectioned, leave it.

## Contributing

Create a new architecture page when a deep-dive or bug hunt reveals cross-cutting knowledge that is relevant to multiple files or tickets. Do not duplicate per-file specifics that belong in refactor reports. If unsure whether knowledge is cross-cutting, consult Bob.
