# Architecture — Tooling

- **Generated:** 2026-05-11 19:30 UTC
- **Updated:** 2026-05-19
- **Commit:** d62328d

This page documents the Vite build pipeline, Ohm.js grammar bundling, version injection, and test configuration. It is the canonical reference for any ticket touching `vite.config.ts`, the build scripts, or CI setup.

## Overview

The project uses Vite 7 as both the development server and the production bundler. Vitest 3 handles unit tests. Playwright handles end-to-end browser tests. The Ohm.js grammar is pre-compiled into a CommonJS bundle that Vite converts to ES modules at build time.

## Vite Configuration

File: `vite.config.ts`

### Vitest test settings

- `globals: true` — test globals (`describe`, `it`, `expect`) are available without import
- `environment: "jsdom"` — DOM simulation for component tests
- `exclude: ["e2e/**", "node_modules/**"]` — e2e tests run via Playwright, not Vitest
- Coverage excludes SVG, SCSS, LilyPond, grammar bundle, and test files

### Asset handling

`assetsInclude: ["**/*.ohm", "**/*.ly"]` allows Vite to import Ohm grammar files and LilyPond source as strings via `?raw` suffix.

### Plugins

#### vite-plugin-commonjs

The Ohm.js CLI generates `src/ohmjs/ly-grammar.ohm-bundle.js` as a CommonJS module. `vite-plugin-commonjs` converts it to ES modules during the build. The plugin is filtered to only process this file:

```typescript
commonjs({
  filter(id) {
    return id.match(/[/]src[/]ohmjs[/]ly-grammar.ohm-bundle.js/) !== null;
  },
});
```

#### html-version

Replaces placeholders in `index.html` at build time:

- `%VERSION%` → `package.json` version (with branch suffix on non-main branches)
- `%YEAR%` → current year
- `data-branch="%BRANCH%"` → branch name attribute (removed on `main`)

The branch name is detected from `process.env.BRANCH` or by running `git branch --show-current`. On non-main branches the version string becomes `version-branch` (for example, `2.3.0-fix-123`).

## Build Pipeline

### Development

```console
npm run dev
```

Vite dev server with hot module replacement. `--host` flag makes it accessible on the local network.

### Production build

```console
npm run build
```

Runs in sequence:

1. `npm run format:check` — Prettier formatting verification
2. `npm run lint` — ESLint
3. `npm run build:ohm` — regenerates `ly-grammar.ohm-bundle.js` from `src/ohmjs/ly-grammar.ohm`
4. `vite build` — bundles to `dist/`

### Ohm grammar bundle

```console
npm run build:ohm
```

Invokes `@ohm-js/cli` to compile the `.ohm` grammar file into a self-contained JavaScript bundle. This step is required before tests can run because `lily.ts` imports the bundle.

**Skip-worktree note:** the generated bundle files (`ly-grammar.ohm-bundle.js` and `.d.ts`) are tracked in git but have `--skip-worktree` set locally to ignore working-tree changes. Do not commit local versions.

### Score generation

```console
npm run build:scores
```

Runs `build/buildScores.mjs` (Node.js), which iterates over all `Choir*.ly` files under `src/lilypond/Hugh Keyte/` and invokes LilyPond to generate SVG scores. Then runs `build/postprocessSvg.mjs` (Node.js), which annotates parts and strips `height` and `width` attributes from each generated SVG.

**Bug-hunt note:** `build/postprocessSvg.mjs` applies structural transformations to LilyPond-generated SVG; it is a candidate for separate bug-hunt analysis under the Tooling area.

## Entry (index.html)

File: `index.html`

The single-page application shell. Defines the document structure, loads module scripts, hosts custom element tags, and contains static content (help panel, feedback modal, Netlify form).

### Custom element host tags

Four autonomous custom elements are declared:

- `<music-score>` — SVG sheet music display
- `<music-canvas>` — Canvas 2D overview of all 40 parts
- `<music-controls>` — Audio playback controls
- `<music-canvas-watcher>` — Footer status line

These tags are not void elements in HTML5 and should have explicit closing tags (`</music-score>` etc.). Browsers auto-close them, but the markup is technically invalid without closers.

### Script loading order

Module scripts load in dependency order:

1. `src/ts/common.ts` — shared types and utilities
2. `src/ts/music-classes.ts` — domain models
3. `src/ts/lily.ts` — Ohm.js grammar and LilyPond parsing
4. `src/ts/MusicCanvas.ts` — deferred
5. `src/ts/MusicControls.ts` — deferred
6. `src/ts/MusicScore.ts` — deferred
7. `index.ts` — application bootstrap, deferred

The first three scripts have no `defer` attribute, but `type="module"` implies defer by default. The explicit `defer` on scripts 4–7 is redundant but harmless.

### Placeholders consumed by `html-version` plugin

The Vite `html-version` plugin replaces placeholders at build time:

- `%VERSION%` → `package.json` version (with branch suffix on non-main branches)
- `%YEAR%` → current year
- `%BRANCH%` → branch name, consumed by `data-branch="%BRANCH%"` on `<body>` (removed on `main`)

### Meta tags and assets

- `charset="UTF-8"` and `viewport` are standard
- Favicon set: `apple-touch-icon.png`, `favicon-32x32.png`, `favicon-16x16.png`
- `site.webmanifest` for PWA support
- No `<meta name="description">` for SEO

### External scripts

- Google Fonts via `@import` in `<style>` (render-blocking)
- Google Analytics (`gtag.js`) — placed between `</head>` and `<body>`, suboptimal
- Cloudflare Web Analytics — deferred, in `<head>`
- Buy Me a Coffee button script — loaded twice (help panel and feedback modal)

### Static content

- **Help panel** (`#help`): keyboard shortcuts table, Buy Me a Coffee button, version/copyright footer
- **Feedback modal** (`#feedback-modal`): star rating, message textarea, Netlify form submission
- **Hidden Netlify form** (`name="feedback"`): honeypot field for bot protection

### Fragility notes

- Duplicate BMC script may not be idempotent; second execution could create duplicate buttons or overwrite state.
- Missing `<main>` landmark affects screen reader navigation.
- Custom element tags without explicit closers are invalid HTML5.
- Commented-out dead code (lines 181–188) should be removed.

## SCSS (style.scss)

_(stub — populated by bug-hunt sessions; expected topics: single-file structure, dark/light theme variables, PostCSS pipeline interaction via `.postcssrc.json`, autoprefixer)_

## Test Configuration

### Unit and integration tests

```console
npm test                    # all tests, single run
npm run test:unit           # unit tests only (fast; what CI's required job runs)
npm run test:integration    # integration tests only (subprocess-heavy, slower)
npm run test:watch          # watch mode
npm run test:coverage       # single run with coverage
```

Unit tests live anywhere under `src/test/` except `src/test/integration/`.
Integration tests live in `src/test/integration/` and typically spawn
subprocesses (LilyPond, the build pipeline). See `doc/TESTING.md` for
the canonical layout and `doc/CI.md` for the path-filter that gates
the integration job on PRs.

### End-to-end tests

```console
npm run e2e
```

Playwright runs against Chromium, Firefox, and WebKit. Browser binaries are installed at `C:\Users\Andrew\AppData\Local\ms-playwright\`.

**Critical note:** e2e tests can pass against a stale build if `npm run preview` is already running in another terminal. See [#239](https://github.com/wainwmr/spem-player/issues/239).

## Deployment

Netlify configuration (`netlify.toml`):

- Build command: `npm run build`
- Publish directory: `dist`
- Automated deploy on merge to `main`

Live site: [www.spemplayer.net](https://www.spemplayer.net)

## Implications for Features

### New assets

If a feature requires importing a new file type (for example, a new grammar or data format), add the extension to `assetsInclude` in `vite.config.ts`.

### New environment variables

The build reads `process.env.BRANCH` before falling back to `git branch --show-current`. CI environments should set `BRANCH` explicitly to avoid git-dependent behaviour.

### Grammar changes

Modifying `src/ohmjs/ly-grammar.ohm` requires running `npm run build:ohm` before tests or deployment. The grammar is only a subset of LilyPond syntax; extending it may require careful testing against the `spem.ly` source structure.

## Refactor items

### 1. Add duration logging and budget to CI integration job

**File:** `.github/workflows/ci.yml`

The `test` job measures and reports duration for `check + build` and `unit tests` phases. The `integration` job runs `npm run test:integration` with no timing telemetry. Add `start=$(date +%s)` / `end=$(date +%s)` measurement around the integration test step, emit a `duration` output, and add a reporting step that compares against a soft budget (suggested: 900s). Tracked as Item [#285](https://github.com/wainwright1000/spem-tools/issues/285). ~~*(Fixed in `andrew/workbench-quick-wins`.)*~~
