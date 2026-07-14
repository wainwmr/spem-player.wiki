# Architecture — Build and Deploy

- **Area(s):** Build/Deploy
- **Related files:** `.github/workflows/*.yml`, `netlify.toml`, `packages/scores/build/*`
- **Verified against:** origin/main@96cdf0a (2026-07-14)

This page documents the build pipeline, continuous integration, and deployment infrastructure. It is the canonical reference for any ticket touching `.github/workflows/`, `netlify.toml`, or the two-stage build process.

For development tooling (Vite, ESLint, TypeScript, test configuration), see [Architecture-Tooling](Architecture-Tooling). For score generation and SVG rendering details, see [Architecture-Scores](Architecture-Scores).

## Overview

Since PR #474 the project uses a **two-stage build**:

1. **LilyPond stage** — a slow, stable workflow (`.github/workflows/scores-ci.yml`) that regenerates SVG scores from LilyPond source and commits them to `packages/pwa/src/scores/`.
2. **App stage** — a fast Netlify-native build (`pnpm run build`) that bundles the application without running LilyPond, because SVGs are already committed.

Production deploys and PR previews are handled by Netlify's native GitHub integration. No GitHub Actions deploy workflow exists.

## Two-stage build architecture

### LilyPond stage

Triggered on push/PR when `packages/scores/src/` or `packages/scores/build/` changes.

- Installs LilyPond
- Runs `pnpm --filter @spem/scores test`
- Runs `pnpm run build:scores`
- Commits regenerated SVGs to `packages/pwa/src/scores/` (no `[skip ci]`) and pushes with `.github/scripts/push-with-rebase.sh`
- Requires `permissions: contents: write`

The SVG commit then triggers the app stage because `packages/pwa/src/scores/` is watched by Netlify's `ignore` filter.

### App stage

Netlify builds the application on every push to `main` (production) and on every PR (preview).

- Build command: `pnpm run build`
- Publish directory: `packages/pwa/dist`
- `ignore` filter skips builds when only excluded paths changed

See `Architecture-Scores` for the score-generation pipeline details (`buildScores.mjs`, `postprocessSvg.mjs`, and the two-notation requirement).

## CI/CD

All CI automation lives in `.github/workflows/*.yml` and `.github/dependabot.yml`. Workflows run on `ubuntu-latest` and read the Node.js version from `.nvmrc`.

### Workflow relationships

```text
push/PR to main, packages/pwa/** ──→ pwa-ci.yml (test job)
push/PR to main, packages/scores/** ──→ scores-ci.yml (SVG regeneration job)
push/PR to main, packages/monitor/** ──→ monitor-ci.yml (monitor test job)
push/PR to main, none of the above ──→ test-noop.yml

PR opened/synchronised ──→ Netlify native build + preview

daily cron 02:00 UTC ──→ pwa-e2e.yml
daily cron 02:29 UTC ──→ monitor-run.yml

Dependabot patch PR ──→ .github/workflows/dependabot-auto-merge.yml (after required checks pass)
```

### `pwa-ci.yml`

The primary CI workflow. Triggered on push to `main`, pull requests to `main`, and nightly cron (00:00 UTC) when `packages/pwa/**` or related workspace files change; otherwise `test-noop.yml` satisfies the required check.

**`test` job** — required status check for branch protection. Runs `pnpm ci` (the pnpm builtin, an alias of `clean-install`: it performs a frozen-lockfile install, NOT the root package.json `ci` script, which the builtin shadows — the W08 collision class), then `pnpm run check && pnpm run build`, then `pnpm run test:unit`. Nothing runs twice. It does not upload a build artifact.

### `pwa-e2e.yml`

End-to-end test workflow. Triggered on daily cron (02:00 UTC) and manual `workflow_dispatch`. Runs `pnpm ci`, installs Playwright browser binaries, runs `pnpm run build`, then `pnpm run e2e`. On failure, uploads the Playwright HTML report as an artifact (retention: 7 days). Intentionally excluded from the PR gate because Playwright tests are slow and can flake on infrastructure issues.

### `scores-ci.yml`

LilyPond SVG regeneration workflow. Triggered on push/PR when `packages/scores/**` or `.github/workflows/scores-ci.yml` changes. Installs LilyPond, runs `pnpm --filter @spem/scores test`, then `pnpm run build:scores`, and commits updated SVGs to `packages/pwa/src/scores/` (no `[skip ci]`). The commit is pushed via `.github/scripts/push-with-rebase.sh`. Requires `permissions: contents: write` and skips re-triggering when the actor is `github-actions[bot]`.

### Dependabot and auto-merge

`.github/dependabot.yml` configures weekly grouped npm updates and monthly GitHub Actions updates. `.github/workflows/dependabot-auto-merge.yml` enables GitHub native auto-merge for Dependabot **patch** PRs once the `test` status check passes. Minor and major bumps remain open for manual review.

### Resource monitoring

`.github/workflows/monitor-run.yml` runs daily at 02:29 UTC. It executes `packages/monitor/monitor-resources.mjs`, which queries the Netlify and GitHub APIs for current-period build-minute usage, posts a one-line summary to Telegram, and opens a critical issue if either service exceeds 90% of quota.

### Branch protection

The `main` branch has a GitHub Ruleset ("Main should be golden") that enforces:

- Pull requests required for all collaborators except the repository owner
- The `test` job from `pwa-ci.yml` must pass before merge
- Branches must be up to date with `main` before merging
- Force pushes and deletions are restricted

## Deployment

Netlify handles production deploys and PR previews natively via GitHub integration. No GitHub Actions deploy workflow exists.

Netlify configuration (`netlify.toml`):

- Build command: `pnpm run build`
- Publish directory: `packages/pwa/dist`
- Deploy on push to `main` (production) and on PR (preview)
- `ignore` filter skips builds when only excluded paths changed
- `packages/scores/src/lily` is intentionally watched because the PWA build consumes its precomputed `lilyData.json`; the rest of `packages/scores/src/` is excluded — `.ly` changes trigger the LilyPond workflow, which commits updated SVGs, and the SVG commit then triggers Netlify

Live site: [www.spemplayer.net](https://www.spemplayer.net)

## Known fragility

- **LilyPond workflow permissions** — `scores-ci.yml` requires `contents: write`. If the token scope is reduced, the SVG commit fails and the app stage builds with stale scores.
- **Netlify ignore list maintenance** — the `ignore` filter in `netlify.toml` must stay in sync with the actual source tree. New top-level directories that do not affect the app build should be added to the ignore list.
