# Architecture — Tooling

> Scope: the repository's own build/test/CI tooling; the local multi-agent tooling (lock, methods, T18, worktrees, `apply-shared`, Vera/Zimi) is in [`tests-local/ARCH.md`](tests-local/ARCH.md).

- **Area(s):** Tooling
- **Related files:** `packages/pwa/vite.config.ts`, `packages/pwa/playwright.config.ts`, `packages/pwa/tsconfig.json`, `packages/pwa/eslint.config.js`, `packages/pwa/index.html`, `packages/pwa/worktree-ports.ts`, `packages/pwa/src/ts/escapeHtml.ts`, `package.json`, `.nvmrc`
- **Verified against:** origin/main@b750665d4917b11eb9e793dd1cf02b87d6c1cc02 (2026-07-07)
This page documents the Vite build pipeline, Ohm.js grammar bundling, version injection, test configuration, and CI/CD setup. It is the canonical reference for any ticket touching `packages/pwa/vite.config.ts`, the build scripts, or CI workflows.

## Overview

The project uses Vite 8 as both the development server and the production bundler. Vitest 4 handles unit tests. Playwright handles end-to-end browser tests. The Ohm.js grammar is pre-compiled into a CommonJS bundle that Vite converts to ES modules at build time.

## Vite Configuration

File: `packages/pwa/vite.config.ts`

### Vitest test settings

- `globals: true` — test globals (`describe`, `it`, `expect`) are available without import
- `environment: "jsdom"` — DOM simulation for component tests
- `exclude: ["packages/pwa/e2e/**", "node_modules/**"]` — e2e tests run via Playwright, not Vitest
- Coverage excludes SVG, SCSS, LilyPond, grammar bundle, and test files

### Asset handling

`assetsInclude: ["**/*.ohm", "**/*.ly"]` allows Vite to import Ohm grammar files and LilyPond source as strings via `?raw` suffix.

### Plugins

#### vite-plugin-commonjs

The Ohm.js CLI generates `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js` as a CommonJS module. `vite-plugin-commonjs` converts it to ES modules during the build. The plugin is filtered to only process this file:

```typescript
commonjs({
  filter(id) {
    return id.match(/[/]src[/]ohmjs[/]ly-grammar.ohm-bundle.js/) !== null;
  },
});
```

#### html-version

Replaces placeholders in `packages/pwa/index.html` at build time:

- `%VERSION%` → `package.json` version (with branch suffix on non-main branches)
- `%YEAR%` → current year
- `data-branch="%BRANCH%"` → branch name attribute (removed on `main`)

Values are escaped via `escapeHtml()` from `packages/pwa/src/ts/escapeHtml.ts` before injection.

The branch name is detected from `process.env.BRANCH` or by running `git branch --show-current`. On non-main branches the version string becomes `version-branch` (for example, `2.3.0-fix-123`).

### Module resolution

The `@lilypond` alias resolves `packages/pwa/src/ts/lily.ts` imports to `packages/scores/src/Hugh Keyte` at build time. It was introduced in #610 to replace a tracked symlink that checks out as a plain text file on Windows when `core.symlinks` is false.

```typescript
resolve: {
  alias: {
    "@lilypond": resolve(__dirname, "../scores/src/Hugh Keyte"),
  },
},
```

A second plugin, `manifest-version`, updates `dist/site.webmanifest` during `writeBundle` to include the same version string.

#### vite-plugin-pwa

`vite-plugin-pwa` configures service-worker behaviour:

- `registerType: "prompt"` with `injectRegister: false` — the app manually registers the update worker via `pwa-update.ts`.
- Runtime caching for audio files (`*.mp3`, `*.ogg`, `*.wav`) in a `CacheFirst` `audio-cache` with a one-year expiration.
- Runtime caching for Google Fonts (stylesheets `StaleWhileRevalidate`, static fonts `CacheFirst`).
- Precaching of the app shell assets (`js,css,html,svg,png,ico,json,webmanifest`) but **not** the audio files.
- `navigateFallback: "index.html"` for offline SPA navigation.

Because the target directory name contains a space, the resolved path may need quoting or URL-encoding in any context that treats it as a raw string. The dev server is configured to serve files from outside the PWA package:

```typescript
server: {
  fs: {
    allow: ["..", "../.."],
  },
},
```

### Dev/preview ports

Dev and preview ports are imported from `packages/pwa/worktree-ports.ts` so parallel worktrees do not collide. The offset is resolved from `SPEM_PORT_OFFSET` first, then from a `.worktree-offset` file. `playwright.config.ts` imports the same `PREVIEW_PORT` so the e2e harness polls the correct preview server.

```typescript
import { DEV_PORT, PREVIEW_PORT } from "./worktree-ports.ts";

server: {
  port: DEV_PORT,
  strictPort: false,
},
preview: {
  port: PREVIEW_PORT,
  strictPort: true,
},
```

Dev tolerates port collisions and auto-increments; preview hard-fails because Playwright expects the exact configured port.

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

1. `pnpm run build:ohm` — regenerates `ly-grammar.ohm-bundle.js` from `packages/pwa/src/ohmjs/ly-grammar.ohm` (via `prebuild`)
2. `vite build` — bundles to `packages/pwa/dist/`

In CI this is the **app stage** of the two-stage build: `scores-ci.yml` regenerates and commits SVGs, then Netlify builds and deploys the app without running LilyPond. See [Architecture-Build](Architecture-Build) for the full CI/deploy picture.

### Ohm grammar bundle

```console
npm run build:ohm
```

`build:ohm` first runs `packages/pwa/build/build-ohm.mjs`, which normalises `ly-grammar.ohm` to LF in place so a CRLF working copy cannot bake carriage returns into the generated bundle (a Windows hazard `.gitattributes` fixes only for fresh checkouts; [#648](https://github.com/wainwmr/spem-player/issues/648)), then `@ohm-js/cli` compiles the `.ohm` grammar into a self-contained JavaScript bundle. This step is required before tests can run because `lily.ts` imports the bundle. Caveat: the normaliser runs under a main-module check that is junction-sensitive — invoked through a junction or symlink path it silently skips ([#755](https://github.com/wainwmr/spem-player/issues/755) hardens this).

The generated bundle files are tracked in git at `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.{js,d.ts}`. They are regenerated by `pnpm run build:ohm` (chained into `prebuild` and `check`), so CI and local builds always see a fresh bundle.

### Score generation

```console
npm run build:scores
```

Runs `packages/scores/build/buildScores.mjs` (Node.js), which iterates over all `Choir*.ly` files under `packages/scores/src/Hugh Keyte/` and invokes LilyPond to generate SVG scores. Then runs `packages/scores/build/postprocessSvg.mjs` (Node.js), which annotates parts and strips `height` and `width` attributes from each generated SVG.

**Bug-hunt note:** `packages/scores/build/postprocessSvg.mjs` applies structural transformations to LilyPond-generated SVG; it is a candidate for separate bug-hunt analysis under the Tooling area.

### Linting

ESLint runs per workspace package, not repo-wide. `packages/pwa` has its own flat config (`packages/pwa/eslint.config.js`), and since [#616](https://github.com/wainwmr/spem-player/issues/616) `packages/monitor` carries a separate config for its Node `.mjs` files (`packages/monitor/eslint.config.js`), invoked via `pnpm --filter @spem/monitor lint` and wired into the root `pnpm run check`. See `doc/MONITOR.md` for the full monitor package documentation.

## Entry (packages/pwa/index.html)

File: `packages/pwa/index.html`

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

1. `packages/pwa/src/ts/common.ts` — shared types and utilities
2. `packages/pwa/src/ts/music-classes.ts` — domain models
3. `packages/pwa/src/ts/lily.ts` — Ohm.js grammar and LilyPond parsing
4. `packages/pwa/src/ts/MusicCanvas.ts` — deferred
5. `packages/pwa/src/ts/MusicControls.ts` — deferred
6. `packages/pwa/src/ts/MusicScore.ts` — deferred
7. `packages/pwa/index.ts` — application bootstrap, deferred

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

- The BMC double-embed is intended (one button per modal; verified live, recorded as a False Positive in refactor-index.html.md), but both embeds are parser-blocking scripts in body and `init()` waits for `window load`, so render and interactivity are hostage to third-party hosts (#799).
- The FOUC guard (inline `.viewportDiv { visibility: hidden }`) has no failure path: its only release ships inside the bundled CSS, so a first visit whose CSS fetch fails stays blank (#801).
- Missing `<main>` landmark affects screen reader navigation.
- Custom element tags without explicit closers are invalid HTML5.
- Commented-out dead code (lines 181–188) should be removed.

## Test Configuration

### Unit and integration tests

```console
pnpm test                   # all PWA tests, single run
pnpm run test:unit          # unit tests only (what CI's required job runs)
pnpm --filter @spem/scores test:integration  # integration tests only (subprocess-heavy, slower)
pnpm run test:watch         # watch mode
pnpm run test:coverage      # single run with coverage
```

Unit tests live in `packages/pwa/src/test/*.test.ts`.
Integration tests live in `packages/scores/test/*.integration.test.ts` and typically spawn
subprocesses (LilyPond, the build pipeline). Run them via `pnpm --filter @spem/scores test:integration`.
See `doc/TESTING.md` for the canonical layout and `doc/CI.md` for the path-filter that gates
the integration job on PRs.

### End-to-end tests

```console
npm run e2e
```

Playwright runs against Chromium, Firefox, and WebKit. Browser binaries are installed under the local user's AppData (or equivalent platform directory).

**Critical note:** e2e tests can pass against a stale build if `npm run preview` is already running in another terminal. See [#239](https://github.com/wainwmr/spem-player/issues/239).

For CI/CD workflows, deployment, and the two-stage build architecture, see [Architecture-Build](Architecture-Build).

## Implications for Features

### New assets

If a feature requires importing a new file type (for example, a new grammar or data format), add the extension to `assetsInclude` in `packages/pwa/vite.config.ts`.

### New environment variables

The build reads `process.env.BRANCH` before falling back to `git branch --show-current`. CI environments should set `BRANCH` explicitly to avoid git-dependent behaviour.

### Grammar changes

Modifying `packages/pwa/src/ohmjs/ly-grammar.ohm` requires running `npm run build:ohm` before tests or deployment. The grammar is only a subset of LilyPond syntax; extending it may require careful testing against the `spem.ly` source structure.
