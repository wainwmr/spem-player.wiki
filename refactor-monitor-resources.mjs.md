- **Generated:** 2026-06-17 23:42 UTC
- **Updated:** 2026-06-22 00:30 UTC
- **Commit:** 17ecc54
- **Scope:** packages/monitor/monitor-resources.mjs
- **Target file hash:** 64c1962bb2f500692b95cae7c284968d63d0ef0550de5b3f39f8c820fbe24241

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-22
- BT-v2 reclassified: 2026-06-22

## 1. File-level summary

Daily build-resource monitor for the Spem Player repository. Queries Netlify and GitHub APIs for current-period build-minute usage, computes a linear burn-rate projection, posts a summary/chart to Telegram, persists a daily series to `.github/monitor-series.json`, and opens a critical issue when usage breaches the configured threshold.

Invoked daily by `.github/workflows/monitor-run.yml`. Imports `packages/monitor/render-burndown.mjs` for chart rendering and reads/writes `.github/monitor-series.json` for historical data.

## 2. Code character

- Straight-line Node/ESM script with a clear top-to-bottom flow.
- Pure helper functions are well tested; API/network and `main()` orchestration paths are uncovered.
- Error handling is explicit but duplicated: the same "send Telegram + open issue + log failure" pattern appears four times.
- Date/period construction is homegrown and repeated in three places.
- Comments are mostly accurate, but `seedBackfillSeries` and `buildSummary` have stale or duplicate JSDoc blocks.

## 3. Markers and attack vectors

- No unmapped markers were identified in this first-contact hunt.
- Cross-cutting doc drift: `doc/MONITOR-WORKSPACE.md` still references the pre-workspace path `.github/scripts/monitor-resources.mjs` while the code lives under `packages/monitor/`.

## 4. Test coverage

`node --test --experimental-test-coverage packages/monitor/monitor-resources.test.mjs packages/monitor/render-burndown.test.mjs`:

- `monitor-resources.mjs`: 65.26% line / 95.05% branch / 70.27% function.
- `render-burndown.mjs`: 97.79% line / 87.50% branch / 100.00% function.

Untouched paths (Must for future work):

- `api`, `getNetlifyUsage`, `getGitHubRuns`, `getGitHubUsage`, `sendTelegram`, `sendTelegramPhoto`, `openIssue` — network helpers.
- `seedBackfillSeries` — backfill seeding.
- `main()` — daily orchestration and alert dispatch.

## 5. Call frequency

- `main()` runs once per day via the scheduled GitHub Actions workflow.
- Pure helpers (`projectedPct`, `computeUsageStatus`, `daysSince`, etc.) are exercised by tests and reused internally.
- `renderBurndown` is called once per non-skipped report.

## 6. Static analysis findings

- Windows anti-pattern screen (`scripts/grep_windows_antipatterns.py`) flagged two patterns; both are false positives in this file (see §10).
- No lint errors from `pnpm --filter @spem/monitor lint`.

## 7. Defects

None identified.

## 8. Tech Debt

1. **Externalise hard-coded thresholds and GitHub limit** (RR-TD, Maintainable).
   - `WATCH_THRESHOLD_PCT`, `THROTTLE_THRESHOLD_PCT`, `CRITICAL_THRESHOLD_PCT`, and the GitHub Actions 2000-minute limit are baked into the source.

2. **Fix stale JSDoc** (RR-TD, Maintainable).
   - `seedBackfillSeries` claims to convert "Telegram-reported Netlify percentages" but receives `NetlifyDailyMinutes`.
   - `buildSummary` has a duplicate/empty JSDoc block before the real one.

## 9. Investigations

None identified.

## 10. False Positives

1. **W04 — `fileURLToPath` usage** at lines 27, 39, and 916. Node's built-in `url.fileURLToPath` correctly handles Windows drive letters, so the pattern is benign here.
2. **W07 — case-sensitive `Map`/`Set` membership** at lines 636, 701, and 773. The keys are ISO date strings (`YYYY-MM-DD`) and numeric IDs, which have no case variation.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

1. **Refactor alert dispatch and period helpers, and add API/orchestration tests** — ticketable (Simplify + Maintainable). See [#658](https://github.com/wainwmr/spem-player/issues/658). **Fixed in [#658](https://github.com/wainwmr/spem-player/issues/658)** (merged PR #679): `dispatchAlert()` + `calendarMonthPeriod()` extracted; network/orchestration coverage ~65%→~93%; the series-write-failure invariant now pinned by a test.
   - Four near-identical alert blocks in `main()` (lines 790-797, 804-811, 844-851, 895-901) can be replaced by one helper.
   - Three copies of calendar-month period construction (lines 252-257, 385-387, 407-414) can be extracted.
   - Coverage for the network and orchestration paths is 0%; add mocked `fetch` tests.

2. **Module-level JSDoc threshold drift** — the module docstring cited stale alert thresholds (50/75) against the code's `WATCH_THRESHOLD_PCT=75` / `THROTTLE_THRESHOLD_PCT=82`. **Fixed in [#664](https://github.com/wainwmr/spem-player/issues/664)** (merged PR #685): the docstring's skip/watch/throttle values now match the constants.
