# Architecture — Build-resource Monitor

- **Area(s):** Tooling
- **Related files:** `packages/monitor/constants.mjs`, `packages/monitor/monitor-resources.mjs`, `packages/monitor/render-burndown.mjs`, `.github/workflows/monitor-*.yml`, `.github/monitor-series.json`
- **Verified against:** origin/main@b750665d4917b11eb9e793dd1cf02b87d6c1cc02 (2026-07-07)
This page documents the build-resource monitor under `packages/monitor/`. The monitor tracks Netlify and GitHub Actions monthly build-minute usage, posts a daily burndown chart to Telegram, and opens a critical issue when usage is on track to exhaust the quota. It also exposes a reusable GitHub Actions -> Telegram + issue alert pattern that any workflow can adopt without adding secrets or local polling infrastructure.

For operational runbook details (local commands, environment variables, troubleshooting), see [`doc/MONITOR.md`](doc/MONITOR.md). For the repository's broader build and deploy pipeline, see [Architecture-Build](Architecture-Build).

## Components

### `monitor-resources.mjs`

The main monitor module. It fetches usage, computes status, updates `.github/monitor-series.json`, renders and posts the burndown chart, and opens critical issues. Key exported functions:

- `getNetlifyUsage()` — fetches the current billing-period usage from the Netlify API for the site in `NETLIFY_SITE_ID`.
- `getGitHubUsage(runs)` — sums workflow-run durations for the current calendar month, defaulting to a 2,000-minute quota.
- `computeUsageStatus(usage, now)` — turns a raw usage record into actual percentage, linear end-of-period projection, and rate-relative status.
- `buildSummary(date, netlify, github, mergedPRs)` — builds the daily status snapshot stored in the series file.
- `renderBurndown(...)` and `sendTelegramPhoto(...)` — chart rendering and Telegram photo post for the daily report.
- `main()` — the daily run entry point: fetch, update series, decide whether to skip, render and post, then open a critical issue if the overall status is `stop`.
- `refresh()` — the lightweight merge-time entry point used by `monitor-refresh.yml`; updates today's series entry only, with no Telegram, chart, or critical-issue logic.

### `render-burndown.mjs`

Pure, offline chart renderer. It consumes the daily series and the two usage records and produces a two-panel PNG buffer using the Node `canvas` package.

- Draws the throttle-pace reference curve (`R(t) = (1 - t) ^ THROTTLE_ALPHA`) as a dashed line, replacing the old straight critical-pace diagonal (#724).
- Colours the current-usage line and value by status (green, yellow, red, red-with-fire for `stop`).
- Renders a small histogram of merged PRs per day at the bottom of each panel.

### `constants.mjs`

Shared rate-relative band exponents (#724):

- `WATCH_ALPHA = 0.85`
- `THROTTLE_ALPHA = 0.90`
- `STOP_ALPHA = 1.00`

These live in their own module so `monitor-resources.mjs` and `render-burndown.mjs` share one source of truth without a circular import (`monitor-resources` already imports from `render-burndown`).

## Reusable capabilities

The monitor exports three small, environment-driven alert primitives that are intentionally generic. Any workflow running in this repository can use them to send Telegram messages or open GitHub issues with no extra secrets and no local polling code.

### `sendTelegram(text)`

Direct `fetch` POST to `https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/sendMessage`.

Requires `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.

### `sendTelegramPhoto(pngBuffer, caption)`

Multipart/form-data `fetch` POST to `https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/sendPhoto`.

Used by the daily run to post the burndown chart as a photo. Requires the same two Telegram secrets.

### `openIssue(title, body)`

Direct `fetch` POST to `https://api.github.com/repos/<owner>/<repo>/issues` using `GITHUB_TOKEN` and the `GITHUB_REPOSITORY` environment variable (`owner/repo`).

### `dispatchAlert({ telegramText, issueTitle, issueBody, onErrorLog })`

Combines the two channels:

1. Sends the Telegram message if `telegramText` is provided.
2. Opens the GitHub issue.
3. Swallows any secondary-alert failure and logs it with `onErrorLog`, so an alert-path failure never masks the caller's own error.

Used by `main()` when a primary API (Netlify, GitHub, PR search, chart render) fails, and when the overall status reaches `stop` and a critical issue must be opened.

### The GHA -> Telegram + issue pattern

A workflow that needs to alert can copy this shape:

1. Read `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, and `GITHUB_TOKEN` from repository secrets.
2. Import `sendTelegram` / `openIssue` / `dispatchAlert` from `packages/monitor/monitor-resources.mjs`.
3. Call `dispatchAlert` with a Telegram message and an issue title/body.

No new secrets, no webhook server, and no persistent process are required. The pattern is stateless: each workflow run constructs the message and posts it.

## Workflows

### `monitor-run.yml`

Scheduled daily at 02:29 UTC and runnable via `workflow_dispatch`.

Permissions:

- `actions: read`
- `issues: write`
- `contents: write`
- `pull-requests: read`

Steps:

1. Check out with `MONITOR_PUSH_TOKEN`.
2. Install monitor dependencies.
3. Run `monitor-resources.mjs`.
4. Commit any change to `.github/monitor-series.json` with `[skip ci]` and push.

The schedule-only trigger plus `[skip ci]` keep the self-commit from looping.

### `monitor-refresh.yml`

Runs on every push to `main`.

A lightweight, merge-time refresh (#699). It re-fetches Netlify and GitHub usage and upserts today's entry in `.github/monitor-series.json`, then commits with `[skip ci]` if changed. It skips Telegram, chart rendering, and critical-issue logic. An hourly cap (checked via `git log --grep`) prevents commit storms.

Permissions:

- `actions: read`
- `contents: write`

Requires `MONITOR_PUSH_TOKEN`, `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`, and `GITHUB_TOKEN`.

### `monitor-ci.yml`

Runs on push to `main` and on pull requests, path-filtered to `packages/monitor/**` and the workflow file. It installs dependencies and runs `pnpm --filter @spem/monitor test`. It is a separate, optional gate that does not run the main PWA build.

### `.github/monitor-series.json`

Daily cumulative usage series, committed by the workflows above. Each entry contains:

- `date` — ISO date.
- `netlifyCurrent` — cumulative Netlify minutes, or `null` for backfilled days.
- `githubMinutes` — cumulative GitHub Actions minutes.
- `mergedPRs` — number of PRs merged on that day.
- `summary` — pre-computed status snapshot.
- `source` — `"logged"` or `"backfill"`.

Do not edit this file by hand; the workflow owns it.

## Status model

Status is the worse of the Netlify and GitHub statuses, computed rate-relatively (#724).

### Rate-relative bands

For a service at elapsed fraction `t` of the billing period, the sustainable-remaining curve is:

```text
R(t) = (1 - t) ^ alpha
```

A service's actual remaining-budget fraction is compared against three curves:

- `good` — remaining above the watch curve (`alpha = 0.85`).
- `watch` — remaining at or below the watch curve.
- `throttle` — remaining at or below the throttle curve (`alpha = 0.90`).
- `stop` — remaining at or below the stop curve (`alpha = 1.00`), which means on track to exhaust the budget by period end.

Because every curve converges to full budget near `t = 0`, the bands are tightest at the start of the period.

### Guards and suppression

- **Early-period guard (#553):** a curve-driven `stop` is capped to `throttle` unless actual usage has already breached the 90% critical threshold. This stops a small early-month burst from opening a critical issue on projection alone.
- **Late-period behaviour:** the stop curve falls to zero as `t` approaches 1, so high late-period usage that is still on a sustainable pace is deliberately not escalated to `stop`. Only genuine exhaustion (remaining at or below zero) always reports `stop`.
- **Daily report suppression:** the Telegram post is skipped only when no PRs were merged in the last 24 hours **and** both actual and projected usage are below the 75% watch threshold. `watch` and worse always send.

### Linear projection

`computeUsageStatus` still returns a linear end-of-period projection (`projected`), computed from the unrounded percentage to avoid scaling the rounding error. The projection no longer drives the status, but it still gates report suppression and appears in critical-issue wording.

## Related tickets

- [#536](https://github.com/wainwmr/spem-player/issues/536) — monitor burn-rate projection status model.
- [#553](https://github.com/wainwmr/spem-player/issues/553) — damp early-period projections.
- [#564](https://github.com/wainwmr/spem-player/issues/564) — monitor CI wiring.
- [#581](https://github.com/wainwmr/spem-player/issues/581) — split monitor tests into their own workflow.
- [#646](https://github.com/wainwmr/spem-player/issues/646) — publish throttle gate.
- [#699](https://github.com/wainwmr/spem-player/issues/699) — merge-time refresh.
- [#724](https://github.com/wainwmr/spem-player/issues/724) — rate-relative status model.
