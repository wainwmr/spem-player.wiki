- **Generated:** 2026-06-24 00:38 UTC
- **Updated:** 2026-06-24 00:38 UTC
- **Commit:** 3981fb2
- **Scope:** packages/monitor/monitor-resources.mjs
- **Target file hash:** a9d1ab00e7c62cf8d635ce5ce4cd2fa09a9d46649d3cf235d95e08f1ea58b24f

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 6
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-22
- BT-v3 (2026-06-24): re-hunted post-#702 (merge-time `refresh()` + `selectCommand()`). #702 VERIFIED SOUND by the silent-failure + code-simplifier reviewers and an independent trace: `overallStatus` is never null (total function), the write ordering admits no partial write (proven by tests), `mergedPRs = 0` is harmless (`scripts/throttle_gate.py` reads only `summary.overallStatus` plus a date-freshness fail-safe, never `mergedPRs`), and the `refresh()`/`main()` divergence is the right shape (not extractable — divergent error policy). Coverage 93.59% line (`refresh`/`selectCommand` tested). Item 2 partly resolved (`seedBackfillSeries` JSDoc now correct). +4 new RR-TD (items 3-6).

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

- `monitor-resources.mjs`: 93.59% line (post-#658/#702; `refresh`/`selectCommand` now covered, per the BT-v3 2026-06-24 re-hunt). The earlier 65.26% line / 95.05% branch / 70.27% function predated #658's network/orchestration tests.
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

2. **Fix detached `buildSummary` JSDoc** (RR-TD, Maintainable). *(Partly resolved 2026-06-24.)*
   - `seedBackfillSeries` JSDoc — **resolved**: it now reads correctly against the current signature (`netlifyDailyMinutes`, `filePath`); the earlier stale-param flag no longer applies.
   - `buildSummary` — **stands**: its docblock (lines 204-212, `@param date/netlify/github/mergedPRs`) floats four declarations above the real `buildSummary` (line 241), stacked above `statusName`'s own docblock. Delete or relocate the 204-212 block (−9 lines).

3. **Extract UTC-midnight helper and `MS_PER_DAY` constant** (RR-TD, Simplify; rule of three met).
   - The idiom `Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate())` is duplicated across `daysSince` (537-538), `daysInPeriod` (554-555), and `githubRunsToDailySeries` (663-672); `msPerDay = 24*60*60*1000` is redefined four times (539, 556, 662, 396). Extract `utcMidnightMs(d)` + a module-level `MS_PER_DAY`: 3 inline triples → 1 helper, 4 literals → 1 constant. BT-v3 (code-simplifier N3, the strongest new finding). RR-only (Q6 countable; small, build/tooling).

4. **Replace two nested ternaries** (RR-TD, Simplify; CLAUDE.md style).
   - `overallStatusName` (233-239) builds a name→rank map, `Math.max`es, then a 3-level nested ternary maps the rank back to a name (duplicating the name-set) — replace with an array-index inverse lookup. `computeUsageStatus` `statusPct` (195-200) is a 2-level nested ternary — convert to an if/else chain. Both violate CLAUDE.md "avoid nested ternary operators". BT-v3 (code-simplifier N1/N2). RR-only (Q6).

5. **Guard `selectCommand` against unknown flags** (RR-TD, Maintainable).
   - `selectCommand(argv)` = `argv.includes("--refresh") ? "refresh" : "main"`, so a mistyped flag (`--refesh`) silently routes to the full daily `main()` instead of erroring. Not reachable via the only callers (`monitor-refresh.yml` passes a hard-coded `--refresh`; `monitor-run.yml` passes no flag), and even if triggered `main()` writes a correct entry — so LOW severity. Optional hardening: reject unknown flags with a thrown error. BT-v3 (silent-failure reviewer Q2). RR-only.

6. **Series entries carry no write-freshness marker** (RR-TD, Maintainable; design note). *(Pre-existing; #702 narrows it.)*
   - The committed `.github/monitor-series.json` carries a per-entry `date` but no write-timestamp, so within a day a consumer cannot distinguish a fresh `overallStatus` from one left stale by repeated merge-`refresh()` failures (today's entry keeps `date = today`). Mitigated: refresh failures surface as red workflow runs (no `continue-on-error`), the daily run alerts via `dispatchAlert`, and `scripts/throttle_gate.py` has a date-based freshness fail-safe (a stale entry leaves the throttle OFF). #702 *narrows* this window (it did not create it). BT-v3 (silent-failure reviewer). A design call for the maintainer (the inherent #646/#702 trade-off); held RR-only.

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
