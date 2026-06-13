# Architecture — Build and Deploy

- **Generated:** 2026-06-09
- **Updated:** 2026-06-09
- **Commit:** c2b5e59

This page documents the build pipeline, continuous integration, and deployment infrastructure. It is the canonical reference for any ticket touching `.github/workflows/`, `netlify.toml`, or the two-stage build process.

For development tooling (Vite, ESLint, TypeScript, test configuration), see [Architecture-Tooling](Architecture-Tooling). For score generation and SVG rendering details, see [Architecture-Scores](Architecture-Scores).

## Overview

Since PR #474 the project uses a **two-stage build**:

1. **LilyPond stage** — a slow, stable workflow (`.github/workflows/lilypond.yml`) that regenerates SVG scores from LilyPond source and commits them to `packages/pwa/src/scores/`.
2. **App stage** — a fast Netlify-native build (`npm run build`) that bundles the application without running LilyPond, because SVGs are already committed.

Production deploys and PR previews are handled by Netlify's native GitHub integration. No GitHub Actions deploy workflow exists.

## Two-stage build architecture

### LilyPond stage

Triggered on push/PR when `packages/scores/src/` or `packages/scores/build/` changes.

- Installs LilyPond
- Runs `npm run test:lilypond`
- Runs `npm run build:scores`
- Commits regenerated SVGs to `packages/pwa/src/scores/` with `[skip ci]`
- Requires `permissions: contents: write`

The SVG commit then triggers the app stage because `packages/scores/src/` is excluded from Netlify's `ignore` filter.

### App stage

Netlify builds the application on every push to `main` (production) and on every PR (preview).

- Build command: `npm run build`
- Publish directory: `dist`
- `ignore` filter skips builds when only excluded paths changed

See `Architecture-Scores` for the score-generation pipeline details (`buildScores.mjs`, `postprocessSvg.mjs`, and the two-notation requirement).

## CI/CD

All CI automation lives in `.github/workflows/*.yml`, `.github/dependabot.yml`, and `.github/scripts/*.mjs`. Workflows run on `ubuntu-latest` and read the Node.js version from `.nvmrc`.

### Workflow relationships

```text
push/PR to main ──→ ci.yml (test job)
                           │
                           └── scores-ci.yml (on changes to packages/scores/)

PR opened/synchronised ──→ Netlify native build + preview

daily cron 02:00 UTC ──→ e2e.yml
daily cron 08:00 UTC ──→ monitor-resources.yml

Dependabot patch PR ──→ dependabot-auto-merge.yml (after test job passes)
```

### `ci.yml`

The primary CI workflow. Triggered on push to `main`, pull requests to `main`, and nightly cron (00:00 UTC).

**`test` job** — required status check for branch protection. Runs `npm run check` (lint, format, type check, unused, deps), `npm run build`, and `npm run test:unit`. Uploads the `dist/` folder as a build artifact (retention: 1 day). Reports phase durations against soft budgets (unit tests < 120s, total measured phases < 360s). A budget breach emits a workflow warning annotation but does **not** fail the job.

**Score SVG cache:** `ci.yml` computes a cache key via `packages/scores/build/scoreCacheKey.mjs` and restores `src/scores` from `actions/cache`. On an exact-key hit, LilyPond installation and score generation are skipped entirely (~570s saved). There is no `restore_keys` fallback: a partial match would restore stale SVGs.

### `e2e.yml`

End-to-end test workflow. Triggered on daily cron (02:00 UTC) and manual `workflow_dispatch`. Installs Playwright browser binaries, runs `npm run build`, then `npm run e2e`. On failure, uploads the Playwright HTML report as an artifact (retention: 7 days). Intentionally excluded from the PR gate because Playwright tests are slow and can flake on infrastructure issues.

### `scores-ci.yml`

LilyPond SVG regeneration workflow. Triggered on push/PR when `packages/scores/src/` or `packages/scores/build/` changes. Installs LilyPond, runs `npm run test:lilypond`, then `npm run build:scores`, and commits updated SVGs to `packages/pwa/src/scores/` with `[skip ci]`. Requires `permissions: contents: write`.

### Dependabot and auto-merge

`.github/dependabot.yml` configures weekly grouped npm updates and monthly GitHub Actions updates. `.github/dependabot-auto-merge.yml` enables GitHub native auto-merge for Dependabot **patch** PRs once the `test` status check passes. Minor and major bumps remain open for manual review.

### Resource monitoring

`.github/workflows/monitor-resources.yml` runs daily at 08:00 UTC. It executes `.github/scripts/monitor-resources.mjs`, which queries the Netlify and GitHub APIs for current-period build-minute usage, posts a one-line summary to Telegram, and opens a critical issue if either service exceeds 90% of quota.

### Branch protection

The `main` branch has a GitHub Ruleset ("Main should be golden") that enforces:

- Pull requests required for all collaborators except the repository owner
- The `test` job from `ci.yml` must pass before merge
- Branches must be up to date with `main` before merging
- Force pushes and deletions are restricted

## Deployment

Netlify handles production deploys and PR previews natively via GitHub integration. No GitHub Actions deploy workflow exists.

Netlify configuration (`netlify.toml`):

- Build command: `npm run build`
- Publish directory: `dist`
- Deploy on push to `main` (production) and on PR (preview)
- `ignore` filter skips builds when only excluded paths changed
- `packages/scores/src/` is intentionally excluded from the ignore list — `.ly` changes trigger the LilyPond workflow, which commits updated SVGs, and the SVG commit then triggers Netlify

Live site: [www.spemplayer.net](https://www.spemplayer.net)

## Known fragility

- **SVG cache exact-match only** — `ci.yml` has no `restore_keys` fallback for the SVG cache. A partial cache hit would use stale SVGs and fail silently.
- **LilyPond workflow permissions** — `scores-ci.yml` requires `contents: write`. If the token scope is reduced, the SVG commit fails and the app stage builds with stale scores.
- **Netlify ignore list maintenance** — the `ignore` filter in `netlify.toml` must stay in sync with the actual source tree. New top-level directories that do not affect the app build should be added to the ignore list.
