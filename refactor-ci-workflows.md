# Refactor Report: CI/CD Workflows

- **Generated:** 2026-06-08 13:09 UTC
- **Updated:** 2026-06-12
- **Commit:** f72f115
- **Scope:** `.github/workflows/*.yml`, `.github/dependabot.yml`, `.github/scripts/*.mjs`

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 1
- False Positives: 1
- Dispositions: open 7, fixed 0, accepted 0, resolved 1
- Bugs filed: N/A
- Audited: 2026-06-08

## Group-level summary

The CI/CD configuration defines automated testing, build, preview deploy, production deploy, dependency update, and resource monitoring for the Spem Player project. All workflows run on `ubuntu-latest` and read the Node.js version from `.nvmrc`.

The group comprises six workflow files, one Dependabot configuration, and one monitoring script. Key cross-cutting concerns are score-SVG caching, LilyPond version consistency, action-version uniformity, and timeout coverage.

## File inventory

1. **`ci.yml`** — The primary CI workflow. Triggered on push to `main`, pull requests to `main`, and nightly cron (00:00 UTC). Contains the `test` job (lint, build, unit tests, duration budget reporting, artifact upload) plus a `test-noop` sibling for the paths `ci.yml` ignores (#558). The separate `integration` job described in earlier versions was removed by #463/#474; lilypond integration tests now run in `scores-ci.yml`.

2. **`e2e.yml`** — End-to-end test workflow. Triggered on daily cron (02:00 UTC) and manual `workflow_dispatch`. Installs Playwright browsers, builds, runs `npm run e2e`, uploads report on failure.

3. **`deploy-production.yml`** — Production deploy workflow. Triggered by `workflow_run` on successful `CI` completion for `main` branch pushes. Downloads the `dist` artifact and deploys to Netlify via CLI.

4. **`netlify-preview.yml`** — PR preview deploy workflow. Triggered on `pull_request` (opened, synchronize). Builds the site, deploys to Netlify with a PR-number alias, posts or updates a bot comment on the PR.

5. **`dependabot-auto-merge.yml`** — Enables GitHub native auto-merge for Dependabot patch PRs once the `test` status check passes.

6. **`monitor-run.yml`** — Daily resource monitor (02:29 UTC). Runs `packages/monitor/monitor-resources.mjs` to check Netlify and GitHub Actions usage quotas, post a burndown chart to Telegram, and open a critical issue near quota. See `doc/MONITOR.md` for the canonical monitor documentation.

7. **`dependabot.yml`** — Dependabot configuration. Weekly npm updates (grouped) and monthly GitHub Actions updates.

8. **`monitor-resources.mjs`** — Node.js script under `packages/monitor/` invoked by `monitor-run.yml`. Queries Netlify and GitHub APIs, computes usage percentages, renders a burndown chart, and opens a critical issue at 90% quota. **Burn-rate status model landed in [#536](https://github.com/wainwmr/spem-player/issues/536)** (merged f72f115): `computeUsageStatus` does the minutes-to-percentage conversion once and projects from the unrounded percentage; `validatePeriod` guards the getters' alert path; `formatCriticalIssue` attributes the critical from `statusPct`; and `shouldSkipReport` combines the cross-service actual/projected maxima in one place. Two criticals from the Vera gate were fixed pre-merge; see the Vera reports on #536 for the full finding set. Follow-on: [#553](https://github.com/wainwmr/spem-player/issues/553) (day-one projection damping, closed — shipped). See `doc/MONITOR.md` for current thresholds, workflow permissions, and runbook.

Entry points: All workflows are event-driven (GitHub Actions triggers). The monitoring script is invoked only by its workflow. No local developer calls these files directly.

## Static errors

- No YAML syntax errors identified in workflow files on first pass.
- No JavaScript syntax errors in `monitor-resources.mjs`.
- All workflow files are valid GitHub Actions syntax.
- The monitoring script uses native `fetch` (Node.js 18+) and modern ESM syntax.

## Cross-file inconsistencies

- `actions/checkout` version drift: `ci.yml` and `e2e.yml` use `v6`; `netlify-preview.yml` and `monitor-resources.yml` use `v4`.

- `actions/setup-node` version drift: `ci.yml` and `e2e.yml` use `v6`; `netlify-preview.yml` uses `v4`.

- Score cache key computation is duplicated verbatim between `ci.yml` and `netlify-preview.yml` (~15 lines of bash logic). A change to the key schema or validation must be edited in two places.

- Hardcoded LilyPond version `lilypond-2.26.0` appears in `ci.yml` (line 73 PATH export) and `netlify-preview.yml` (line 65 GITHUB_PATH append). The authoritative version lives in `build/install-lilypond.sh` as `LILYPOND_VERSION`.

- Timeout coverage is uneven: the `test` job, `e2e.yml`, and `monitor-run.yml` have no explicit timeout. (The separate `integration` job, `netlify-preview.yml`, and `deploy-production.yml` referenced earlier were removed by #463/#474/#533.)

- `monitor-resources.mjs` hardcodes a GitHub Actions limit of `2000` minutes (line 77). If the plan changes, the percentage calculation becomes silently wrong.

## Defects

None identified.

## Tech Debt

1. **Standardise `actions/checkout` and `actions/setup-node` versions across all workflows.** Pin to the latest stable version (currently `v6`) in every workflow. The drift between v4 and v6 creates inconsistent behaviour and makes bulk security updates harder. `open`

2. **Extract the score cache key computation into a reusable composite action or script.** The identical bash block in `ci.yml` and `netlify-preview.yml` should live in one place. A composite action under `.github/actions/score-cache/` would eliminate the duplication and reduce the risk of the two workflows diverging on cache logic. `open`

3. **Parameterise the LilyPond version in CI workflows.** Read `LILYPOND_VERSION` from `build/install-lilypond.sh` or a dedicated `.lilypond-version` file instead of hardcoding `lilypond-2.26.0` in `ci.yml` and `netlify-preview.yml`. This ensures a version bump in the install script automatically propagates to CI. `open`

4. **Add `timeout-minutes` to all workflows.** Set conservative timeouts: `test` job ~10 min, `e2e.yml` ~30 min, `netlify-preview.yml` ~10 min, `deploy-production.yml` ~10 min, `monitor-run.yml` ~5 min. Prevents runaway jobs from consuming quota. `open`

5. **`monitor-resources.mjs` should query the actual GitHub plan limit instead of hardcoding 2000.** Use the repository or billing API to discover the current limit. At minimum, document the hardcoded assumption and validate it periodically. `open`

6. **`deploy-production.yml` should verify the downloaded artifact before deploying.** Add a sanity check (for example, `test -f dist/index.html`) after `actions/download-artifact` to fail fast if the artifact is missing or corrupted, rather than deploying an empty directory to production. `open`

## Investigations

1. **Does `netlify-preview.yml` handle fork PRs safely?** The workflow has `pull-requests: write` permission and posts comments. Fork PRs may not have access to repository secrets (`NETLIFY_AUTH_TOKEN`). Verify whether the workflow fails gracefully or requires `pull_request_target`. `open`

## False Positives

1. **`pnpm ci` in `pwa-ci.yml` and `pwa-e2e.yml` is a valid install command.** `package.json` pins `pnpm@11.5.3`, and in that version `pnpm ci` runs `pnpm clean` followed by `pnpm install --frozen-lockfile`. It does not fall back to the `ci` npm script. Verified with `pnpm ci --help`.

   **Resolved 2026-06-16:** False Positive. Question 1 (is the finding real?): No. The `pnpm ci` subcommand exists and performs the intended clean frozen-lockfile install. See Item [#464](https://github.com/wainwright1000/spem-tools/issues/464).

## Staleness note (2026-06-11)

This report predates #463 and #474 and no longer matches reality: the
`integration` job, `deploy-production.yml`, and `netlify-preview.yml` no
longer exist (production deploys and PR previews are Netlify-native, #533);
`test:lilypond` runs in `scores-ci.yml`, not `ci.yml`. Treat the descriptions
above as historical until the next `.github/workflows` hunt rewrites them.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#302](https://github.com/wainwmr/spem-player/issues/302) — (closed — completed) buildScores.mjs hardcodes `python3`; related CI concern because the same PATH construction pattern is used in workflows.
- [#318](https://github.com/wainwmr/spem-player/issues/318) — (closed — completed) LilyPond install in Netlify preview workflow (the caching optimisation that landed in `netlify-preview.yml`).
- [#421](https://github.com/wainwmr/spem-player/issues/421) — (closed — completed) Score cache key computation and validation (the logic now duplicated in `ci.yml` and `netlify-preview.yml`).
- [#558](https://github.com/wainwmr/spem-player/issues/558) — (closed — completed) lilypond/test-only PRs trigger no workflow (`ci.yml` ignores `packages/scores/**`; `scores-ci.yml` paths omit `packages/scores/test/**`), so the required `test` check never runs and the PR cannot merge. Includes the `doc/CI.md` § test job correction. (Shipped as a no-op test sibling added to `ci.yml` in 7d9dd76; the more elaborate paths-mirror test floated during the gate was on the unmerged branch / PR #572 and did not land.)
- [#536](https://github.com/wainwmr/spem-player/issues/536) — (closed — completed) monitor-resources burn-rate projection status model (merged f72f115; see file-inventory item 8).
- [#553](https://github.com/wainwmr/spem-player/issues/553) — (closed — completed) monitor-resources: damp early-period burn-rate projections (avoid day-one false CRITICAL) — follow-on from #536.
