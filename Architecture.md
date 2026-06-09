# Architecture

Cross-cutting architectural knowledge for the Spem Player codebase. Unlike refactor reports, which are per-file and focused on bugs and code quality, these pages document how the system works — the build pipeline, data flows, rendering mechanisms, and integration points.

Agents should read the relevant architecture page before specifying or working on tickets in that area. This prevents repeated deep-dives into the same mechanisms.

## Pages

- Audio - [Audio and Playback Controls](Architecture-Controls) - `MusicControls.ts` - per-file
- Build/Deploy - [Build and Deploy](Architecture-Tooling) - `.github/workflows/*.yml`, `netlify.toml`, `lilypond/build/*` - group-ci
- Canvas - [Canvas Overview](Architecture-Canvas) - `MusicCanvas.ts`, `MusicElement.ts`, `index.ts` - per-file
- Config - [Config](Architecture-Config) - `public/spem.json`, `public/site.webmanifest`, `src/ts/common.ts`, `src/ts/config.ts`, `package.json` - per-file
- Controls - [Audio and Playback Controls](Architecture-Controls) - `MusicControls.ts`, `MusicElement.ts`, `index.ts` - per-file
- Lily - [Scores and SVG Rendering](Architecture-Scores) - `src/ts/lily.ts`, `src/ts/music-classes.ts` - per-file
- Lily - [Scores and SVG Rendering](Architecture-Scores) - `lilypond/src/**/*.ly` - group-lilypond
- Ohm - [Ohm Grammar](Architecture-Ohm) - `src/ohmjs/ly-grammar.ohm` - per-file
- Score - [Scores and SVG Rendering](Architecture-Scores) - `MusicScore.ts`, `MusicElement.ts`, `index.ts` - per-file
- SCSS - [UI](Architecture-UI) - `src/scss/style.scss` - per-file
- SVG - [UI](Architecture-UI) - `src/icons/*.svg` - group-svg
- Test - [Test](Architecture-Test) - `src/test/*.test.ts`, `e2e/*.spec.ts` - per-file
- Tooling - [Tooling](Architecture-Tooling) - `vite.config.ts`, `playwright.config.ts`, `tsconfig.json`, `eslint.config.js`, `index.html`, `package.json`, `.nvmrc` - per-file
- UI - [UI](Architecture-UI) - `index.html`, `src/scss/style.scss`, `src/icons/*.svg` - per-file

### Bug hunt treatment values

- `per-file` — single file, deep analysis, probes allowed, coverage assessed
- `group-*` — homogeneous group, shallow analysis, no coverage

**Tiebreaker:** If a file appears in multiple rows with conflicting treatments, deepest wins: per-file > group-\*. Surface the conflict in HANDOVER.

**Fallback:** If a file is not in the table, default to `per-file` and tell the user before proceeding.

### Exclusions (do not bug-hunt)

- Generated artefacts: `src/ohmjs/ly-grammar.ohm-bundle.js`, `src/ohmjs/ly-grammar.ohm-bundle.d.ts`
- Binary content: `public/audio/**/*.mp3`, `*.png`, `*.ico`
- `package-lock.json`
- Local-only directories: `.claude/`, `.mcp/`, `temp/`, `probes/`, `wiki/`

## Linkback policy

When a refactor report links to an architecture page, the architecture page must link back to that file. The table above serves as the canonical mapping. When a new link is created from a refactor report to an architecture page, add the file to the relevant row in this table.

## Contributing

Create a new architecture page when a deep-dive or bug hunt reveals cross-cutting knowledge that is relevant to multiple files or tickets. Do not duplicate per-file specifics that belong in refactor reports. If unsure whether knowledge is cross-cutting, consult Bob.
