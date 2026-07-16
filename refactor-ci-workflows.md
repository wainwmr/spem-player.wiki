# Refactor Report: CI/CD Workflows

- **Generated:** 2026-06-08 13:09 UTC
- **Updated:** 2026-07-16 (post-merge [#810](https://github.com/wainwmr/spem-player/issues/810), merge commit 1f7be55; added `version-check.yml`, updated `push-helper-test.yml` path filter)
- **Commit:** 92d6b37
- **Scope:** `.github/workflows/*.yml`, `.github/dependabot.yml`, `.github/scripts/*.mjs`

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 7
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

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

7. **`dependabot.yml`** — Dependabot configuration. Weekly npm updates (grouped) and weekly GitHub Actions updates (both Monday 09:00 UTC).

8. **`monitor-resources.mjs`** — Node.js script under `packages/monitor/` invoked by `monitor-run.yml`. Queries Netlify and GitHub APIs, computes usage percentages, renders a burndown chart, and opens a critical issue at 90% quota. **Burn-rate status model landed in [#536](https://github.com/wainwmr/spem-player/issues/536)** (merged f72f115): `computeUsageStatus` does the minutes-to-percentage conversion once and projects from the unrounded percentage; `validatePeriod` guards the getters' alert path; `formatCriticalIssue` attributes the critical from `statusPct`; and `shouldSkipReport` combines the cross-service actual/projected maxima in one place. Two criticals from the Vera gate were fixed pre-merge; see the Vera reports on #536 for the full finding set. Follow-on: [#553](https://github.com/wainwmr/spem-player/issues/553) (day-one projection damping, closed — shipped). See `doc/MONITOR.md` for current thresholds, workflow permissions, and runbook.

9. **`monitor-refresh.yml`** — Merge-time refresh of the build-usage series (#699, PR #702). Runs on push to `main`, capped to one series-changing refresh per hour via `git log --grep` (`fetch-depth: 0`), with a 5-minute timeout and Netlify + GitHub env only. Calls `monitor-resources.mjs --refresh` so the usage series refreshes intra-day rather than only on `monitor-run.yml`'s daily cron, letting the throttle gate ([#646](https://github.com/wainwmr/spem-player/issues/646)) react within the day; the `[skip ci]` self-commit keeps it loop-safe.

10. **`push-with-rebase.sh`** — Shared helper under `.github/scripts/` (landed in [#727](https://github.com/wainwmr/spem-player/issues/727), commit c94ba81). Bot-commit steps call it in place of a bare `git push` to main. On non-fast-forward rejection it fetches the current main tip, rebases the single bot commit onto `FETCH_HEAD` with `--autostash -X theirs`, and retries, bounded by `PUSH_RETRIES` (default 5). The rebase preserves concurrent changes to other files; `-X theirs` resolves conflicts on the rewritten file in favour of the replayed commit. Used by the score-SVG regeneration and monitor-series refresh jobs.

11. **`push-helper-test.yml`** — Regression workflow for `push-with-rebase.sh` and the version-check guard (landed in [#727](https://github.com/wainwmr/spem-player/issues/727), commit c94ba81; extended by [#810](https://github.com/wainwmr/spem-player/issues/810), merge commit 1f7be55). Runs `bash .github/scripts/push-with-rebase.test.sh` and `node --test .github/scripts/version-check.test.mjs` on pushes to `main` and on pull requests that touch `.github/scripts/**`, this workflow, `.github/workflows/version-check.yml`, or `packages/monitor/merge-monitor-series.mjs`. Added because changes under `.github/scripts/` otherwise only triggered `test-noop`, leaving the helper unexercised.

12. **`version-check.yml`** — Advisory CI guard for the app version (landed in [#810](https://github.com/wainwmr/spem-player/issues/810), merge commit 1f7be55). Triggered on every pull request to `main` (`opened`, `synchronize`, `reopened`, `edited`; not path-filtered, deliberately, so the guard sees every PR). Job `version` checks out the PR head with `filter: blob:none` plus `sparse-checkout: .github` plus `fetch-depth: 0` (the pair is load-bearing: dropping the sparse checkout while keeping the filter re-introduces the 775.8 MiB audio download). It runs `node .github/scripts/version-check-cli.mjs`. The job is advisory until `version` is added to the "Main should be golden" ruleset (Item [#1307](https://github.com/wainwright1000/spem-tools/issues/1307)).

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

### 3. Parameterise the LilyPond version in CI workflows

**Location:** `.github/workflows/scores-ci.yml`.

Hardcoded LilyPond version `lilypond-2.26.0` appears in `scores-ci.yml` (`export PATH="$HOME/.local/lilypond/lilypond-2.26.0/bin:$PATH"`). The authoritative version lives in `packages/scores/build/install-lilypond.sh` as `LILYPOND_VERSION`.

**Recommended fix:** read `LILYPOND_VERSION` from `packages/scores/build/install-lilypond.sh` or a dedicated `.lilypond-version` file instead of hardcoding it. This ensures a version bump in the install script automatically propagates to CI.

**BT-v2 classification:** Tech Debt, ticketable under Q7 (Maintenance): removes a manual sync step that is easy to miss on version bump.

### 4. Add `timeout-minutes` to all workflows

**Location:** `.github/workflows/*.yml`.

No workflow currently sets `timeout-minutes`. Runaway jobs can consume GitHub Actions quota indefinitely.

**Recommended fix:** set conservative timeouts: `pwa-ci.yml` `test` job ~10 min, `pwa-e2e.yml` ~30 min, `scores-ci.yml` ~10 min, `monitor-run.yml` ~5 min, `monitor-ci.yml` ~5 min, `test-noop.yml` ~5 min.

**BT-v2 classification:** Tech Debt, **RR-only** (not ticketable). On a ten-question re-run it fails Q5 — adding `timeout-minutes` removes no current waste (a normal job's minutes are unchanged); the benefit is contingent on a hung job, i.e. risk insurance, not waste removal — and Q7 is weak and further discounted as build/tooling code (area-weighting). Rides along with the next CI-workflow change.

**History:** briefly filed as [#691](https://github.com/wainwmr/spem-player/issues/691) during the 2026-06-21 under-filed-#484 sweep, then closed `not_planned` 2026-06-22 on that re-run. Verified on `main`: all 7 workflows lack `timeout-minutes`, including `dependabot-auto-merge.yml`.

### 5. `monitor-resources.mjs` hardcodes the GitHub Actions plan limit

**Location:** `packages/monitor/monitor-resources.mjs`, line 430.

The script hardcodes `limit: 2000` for GitHub Actions minutes. If the plan changes, the percentage calculation becomes silently wrong.

**Recommended fix:** query the repository or billing API to discover the current limit, or at minimum document the hardcoded assumption and validate it periodically.

**BT-v2 classification:** Tech Debt, ticketable under Q7 (Maintenance): a configuration drift that silently breaks the monitor's core calculation.

### 7. Stale `github-actions` block comment in `dependabot.yml`

**Location:** `.github/dependabot.yml`, the `github-actions` block comment.

The comment `# Keep GitHub Actions up to date (if you add workflows later)` is stale: seven workflows already exist, so the parenthetical describes a hypothetical future that is the present. A maintainer could read the block as speculative/unused and wrongly deprioritise or remove it; the [#641](https://github.com/wainwmr/spem-player/issues/641) move from monthly to weekly only sharpens the mismatch.

**Recommended fix:** reword, e.g. `# Keep GitHub Actions used by our workflows up to date`. Rides along with the next `dependabot.yml` touch.

**BT-v2 classification:** Tech Debt, **RR-only**. Q7 (Maintenance: replacing a misleading comment with a clear one), but a one-line reword in tooling config — area-weighted weak, below the standalone-ticket bar (cf. item 4). Surfaced by the #641 Vera gate (comment-analyzer); deliberately not folded into #641 to keep the XS schedule change clean.

### 8. `github-actions` block omits `target-branch` (asymmetry with the npm block)

**Location:** `.github/dependabot.yml`, the `github-actions` block.

The npm block sets `target-branch: "main"`; the `github-actions` block omits it. Dependabot defaults to the repository default branch (`main`), so it is functionally correct, but the two blocks are asymmetric and `doc/CI.md`'s "targeting `main`" rests on the default rather than an explicit key.

**Recommended fix:** add `target-branch: "main"` to the `github-actions` block for symmetry, or accept the default and drop the doc's "targeting `main`" phrase. Rides along with the next `dependabot.yml` touch.

**BT-v2 classification:** Tech Debt, **RR-only**. Q7 (Maintenance: explicitness/symmetry), trivial + tooling-weighted — below the standalone-ticket bar. Surfaced by the #641 Vera gate (code-reviewer).

### 9. No YAML-lint / actionlint guard for `.github` config

**Location:** group-level (`.github/workflows/*.yml`, `.github/dependabot.yml`).

Nothing in CI lints or schema-validates the `.github` YAML. A malformed workflow or dependabot config relies on GitHub's server-side validation (surfaced on the repo's Dependency-graph tab or a failing config check), with no local or PR-time signal.

**Recommended fix:** a single `yamllint`/`actionlint` job would cover every workflow and the dependabot config at once — better value than a per-file check. Defence-in-depth, not a current defect.

**BT-v2 classification:** Tech Debt, **RR-only**. Q7 (Maintenance: a guard making the config robust), but no current waste (Q5 fails) and GitHub already validates server-side; area-weighted weak. A future call on whether the defence-in-depth earns a standalone tooling ticket. Surfaced by the #641 Vera gate (pr-test-analyzer).

### 10. Monitor-only PRs are never linted (`monitor-ci.yml` has no lint step)

`.github/workflows/monitor-ci.yml:15-26` runs the monitor tests but no lint step; `pwa-ci.yml` (the only workflow running the root `check`, which includes `pnpm --filter @spem/monitor lint`) is path-filtered to `packages/pwa/**` and root files, not `packages/monitor/**`. A PR touching only `packages/monitor/` therefore triggers `monitor-ci.yml` and never runs the monitor linter, so lint errors in monitor code can reach `main` undetected. **BT-v2:** Tech Debt, RR-only. Cold-verified (defect-verifier: refactor, real but not broken; smell-weigher: qualifying-but-ride-along, Q7 maintainability, tooling-weighted per [#630](https://github.com/wainwmr/spem-player/issues/630)). Was ticket [#838](https://github.com/wainwmr/spem-player/issues/838), closed as rr-only by the 2026-07-15 cold-verify sweep. Fix: add a lint step to `monitor-ci.yml`, or widen the `pwa-ci.yml` path filter to cover `packages/monitor/**`.

## Investigations

None.

## False Positives

1. **`pnpm ci` in `pwa-ci.yml` and `pwa-e2e.yml` is a valid install command.** `package.json` pins `pnpm@11.5.3`, and in that version `pnpm ci` runs `pnpm clean` followed by `pnpm install --frozen-lockfile`. It does not fall back to the `ci` npm script. Verified with `pnpm ci --help`.

   **Resolved 2026-06-16:** False Positive. Question 1 (is the finding real?): No. The `pnpm ci` subcommand exists and performs the intended clean frozen-lockfile install. See Item [#464](https://github.com/wainwright1000/spem-tools/issues/464).

## Staleness note (2026-06-17)

This report predates #463, #474 and #533. Several workflows referenced in the file inventory (`ci.yml`, `e2e.yml`, `deploy-production.yml`, `netlify-preview.yml`) have been renamed or removed on `origin/main` as of 2026-06-17; the current tracked workflow set is `dependabot-auto-merge.yml`, `monitor-ci.yml`, `monitor-run.yml`, `pwa-ci.yml`, `pwa-e2e.yml`, `scores-ci.yml`, `test-noop.yml`, and `.github/dependabot.yml`. The inventory above is retained for history; the active findings below have been re-verified against the current files.

## Known / Yeah-We-Know

None.

## Resolved

### Reclassified to Resolved

- **Tech Debt 1 → Resolved:** `actions/checkout` and `actions/setup-node` are now uniformly `v6` across all workflows (`dependabot-auto-merge.yml`, `monitor-ci.yml`, `monitor-run.yml`, `pwa-ci.yml`, `pwa-e2e.yml`, `scores-ci.yml`, `test-noop.yml`). Verified against `.github/workflows/*.yml` on `origin/main`, 2026-06-17.
- **Tech Debt 2 → Resolved:** The duplicated score cache key block no longer exists; no `actions/cache` or cache key logic remains in `.github/workflows/*.yml`. Verified against current workflow files, 2026-06-17.
- **Tech Debt 6 → Resolved:** `deploy-production.yml` no longer exists; production deploys are Netlify-native (#533). The artifact-verification concern is therefore moot. Verified against `.github/workflows/*.yml` on `origin/main`, 2026-06-17.
- **Investigation I1 → Resolved:** `netlify-preview.yml` no longer exists; PR previews are Netlify-native (#533). The fork-PR permission question is moot. Verified against `.github/workflows/*.yml` on `origin/main`, 2026-06-17.

### Previously tracked

- [#302](https://github.com/wainwmr/spem-player/issues/302) — (closed — completed) buildScores.mjs hardcodes `python3`; related CI concern because the same PATH construction pattern is used in workflows.
- [#318](https://github.com/wainwmr/spem-player/issues/318) — (closed — completed) LilyPond install in Netlify preview workflow (the caching optimisation that landed in `netlify-preview.yml`).
- [#421](https://github.com/wainwmr/spem-player/issues/421) — (closed — completed) Score cache key computation and validation (the logic now duplicated in `ci.yml` and `netlify-preview.yml`).
- [#558](https://github.com/wainwmr/spem-player/issues/558) — (closed — completed) lilypond/test-only PRs trigger no workflow (`ci.yml` ignores `packages/scores/**`; `scores-ci.yml` paths omit `packages/scores/test/**`), so the required `test` check never runs and the PR cannot merge. Includes the `doc/CI.md` § test job correction. (Shipped as a no-op test sibling added to `ci.yml` in 7d9dd76; the more elaborate paths-mirror test floated during the gate was on the unmerged branch / PR #572 and did not land.)
- [#536](https://github.com/wainwmr/spem-player/issues/536) — (closed — completed) monitor-resources burn-rate projection status model (merged f72f115; see file-inventory item 8).
- [#553](https://github.com/wainwmr/spem-player/issues/553) — (closed — completed) monitor-resources: damp early-period burn-rate projections (avoid day-one false CRITICAL) — follow-on from #536.
