- **Generated:** 2026-06-24 00:38 UTC
- **Updated:** 2026-07-04 (cross-refs from the test-file hunt, see refactor-monitor-resources.test.mjs: new Defect 1 `dispatchAlert` coupling [#748](https://github.com/wainwmr/spem-player/issues/748); TD 9/11/12 promoted into ticket [#747](https://github.com/wainwmr/spem-player/issues/747); stale untouched-paths list refreshed, remaining orchestration gaps [#750](https://github.com/wainwmr/spem-player/issues/750); `seedBackfillSeries` removal [#749](https://github.com/wainwmr/spem-player/issues/749)). 2026-07-12 refile: [#747](https://github.com/wainwmr/spem-player/issues/747) and [#750](https://github.com/wainwmr/spem-player/issues/750) closed not-planned (qualifying-but-ride-along, per the cold ticketability judge of Item #1293); TD 9/11/12 reverted to RR-only and the #750 orchestration gaps recorded as TD 15. 2026-07-16 post-merge #749 (PR #859, commit 0a0f43c): `paceBucket` and `seedBackfillSeries` removed; report header and coverage gap updated. 2026-07-16 post-merge #748 (PR #815, commit cff7c1a): `dispatchAlert` decoupled into per-leg try/catch; a Telegram failure no longer suppresses the tracking issue; log lines tagged `[telegram]`/`[issue]` for diagnosability.
- **Commit:** 92d6b37
- **Scope:** packages/monitor/monitor-resources.mjs, packages/monitor/constants.mjs
- **Target file hash:** 2af559a2e262bbebd5f1e2f201e09af92509ca3a8aaa5fab3aa26735618529ea
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 15
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 3 ([#747](https://github.com/wainwmr/spem-player/issues/747) and [#750](https://github.com/wainwmr/spem-player/issues/750) since closed not-planned and reverted to RR-only, 2026-07-12)
- Audited: 2026-06-24 (Tech debt filed corrected 2026-07-04: TD 9/11/12 promoted into [#747](https://github.com/wainwmr/spem-player/issues/747))
- BT-v2 reclassified: 2026-06-22
- BT-v3 (2026-06-24): re-hunted post-#702 (merge-time `refresh()` + `selectCommand()`). #702 VERIFIED SOUND by the silent-failure + code-simplifier reviewers and an independent trace: `overallStatus` is never null (total function), the write ordering admits no partial write (proven by tests), `mergedPRs = 0` is harmless (`scripts/throttle_gate.py` reads only `summary.overallStatus` plus a date-freshness fail-safe, never `mergedPRs`), and the `refresh()`/`main()` divergence is the right shape (not extractable — divergent error policy). Coverage 93.59% line (`refresh`/`selectCommand` tested). Item 2 partly resolved (`seedBackfillSeries` JSDoc now correct). +4 new RR-TD (items 3-6).
- **BT-v4 (2026-06-30):** post-merge #724 (PR #725, commit d405cd2). Rate-relative throttle curve landed: `statusFromCurve(actualRemaining, t)` in `monitor-resources.mjs` + alpha constants in new `packages/monitor/constants.mjs`. Coverage re-run: `monitor-resources.mjs` 93.83% line / 93.30% branch / 91.49% function; `constants.mjs` 100% line/branch/function; `render-burndown.mjs` 100% line / 93.18% branch.

## 1. File-level summary

Daily build-resource monitor for the Spem Player repository. Queries Netlify and GitHub APIs for current-period build-minute usage, computes a linear burn-rate projection, posts a summary/chart to Telegram, persists a daily series to `.github/monitor-series.json`, and opens a critical issue when usage breaches the configured threshold.

Invoked daily by `.github/workflows/monitor-run.yml`. Imports `packages/monitor/render-burndown.mjs` for chart rendering and reads/writes `.github/monitor-series.json` for historical data.

## 2. Code character

- Straight-line Node/ESM script with a clear top-to-bottom flow.
- Pure helper functions are well tested; API/network and `main()` orchestration paths are uncovered.
- Error handling is explicit but duplicated: the same "send Telegram + open issue + log failure" pattern appears four times.
- Date/period construction is homegrown and repeated in three places.
- Comments are mostly accurate; `seedBackfillSeries` and `buildSummary` JSDoc issues were resolved in #724. New `constants.mjs` shares throttle alphas between the status logic and the chart renderer.

## 3. Markers and attack vectors

- No unmapped markers were identified in this first-contact hunt.
- Cross-cutting doc drift: `doc/MONITOR-WORKSPACE.md` still references the pre-workspace path `.github/scripts/monitor-resources.mjs` while the code lives under `packages/monitor/`.

## 4. Test coverage

`node --test --experimental-test-coverage packages/monitor/monitor-resources.test.mjs packages/monitor/render-burndown.test.mjs`:

- `monitor-resources.mjs`: 93.83% line / 93.30% branch / 91.49% function (post-#724 re-run, 2026-06-30).
- `render-burndown.mjs`: 100% line / 93.18% branch / 100% function (post-#724 re-run).
- `constants.mjs`: 100% line / 100% branch / 100% function (new file in #724).

Remaining gaps (refreshed 2026-07-16; the network helpers and `main()` gained
mocked tests in #658, so the old untouched-paths list was stale):

- `main()`'s everyday send path, three of four failure-alert branches, PR-count
  persistence, critical-issue attribution, and request construction; was filed as
  [#750](https://github.com/wainwmr/spem-player/issues/750), closed not-planned 2026-07-12 (qualifying-but-ride-along) and
  recorded as TD 15.
- New pinning tests from #748 (PR #815, commit cff7c1a): a Telegram-leg failure
  still opens the tracking issue, and both legs failing log both `[telegram]` and
  `[issue]` tagged lines.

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

1. **Externalise hard-coded thresholds and GitHub limit** (RR-TD, Maintainable). *(Partially resolved 2026-06-30 by #724.)*
   - `THROTTLE_THRESHOLD_PCT` and `PROJECTION_CAP_PCT` are gone; the throttle alphas now live in `packages/monitor/constants.mjs`.
   - `WATCH_THRESHOLD_PCT`, `CRITICAL_THRESHOLD_PCT`, and the GitHub Actions 2000-minute limit remain inline. Item stays open until these are also externalised.

2. **Fix detached `buildSummary` JSDoc** (RR-TD, Maintainable). *(Resolved 2026-06-30 by #724, commit d405cd2.)*
   - `seedBackfillSeries` JSDoc — **resolved** 2026-06-24.
   - `buildSummary` — **resolved**: the floating docblock was relocated directly above `buildSummary`, and `statusName`'s docblock was removed with the function.

3. **Extract UTC-midnight helper and `MS_PER_DAY` constant** (RR-TD, Simplify; rule of three met).
   - The idiom `Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate())` is duplicated across `daysSince` (537-538), `daysInPeriod` (554-555), and `githubRunsToDailySeries` (663-672); `msPerDay = 24*60*60*1000` is redefined four times (539, 556, 662, 396). Extract `utcMidnightMs(d)` + a module-level `MS_PER_DAY`: 3 inline triples → 1 helper, 4 literals → 1 constant. BT-v3 (code-simplifier N3, the strongest new finding). RR-only (Q6 countable; small, build/tooling). **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight build-tooling; Ticket: Tech Debt, filed as [#885](https://github.com/wainwmr/spem-player/issues/885).

4. **Replace two nested ternaries** (RR-TD, Simplify; CLAUDE.md style). *(Partially resolved 2026-06-30 by #724.)*
   - `computeUsageStatus` `statusPct` nested ternary — **resolved**: replaced by `statusFromCurve` + a single guard ternary.
   - `overallStatusName` 3-level nested ternary — **stands**: still builds a name→rank map, `Math.max`es, then maps the rank back to a name. Replace with an array-index inverse lookup. RR-only (Q6). **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight build-tooling; Ticket: Tech Debt, filed as [#885](https://github.com/wainwmr/spem-player/issues/885).

5. **Guard `selectCommand` against unknown flags** (RR-TD, Maintainable).
   - `selectCommand(argv)` = `argv.includes("--refresh") ? "refresh" : "main"`, so a mistyped flag (`--refesh`) silently routes to the full daily `main()` instead of erroring. Not reachable via the only callers (`monitor-refresh.yml` passes a hard-coded `--refresh`; `monitor-run.yml` passes no flag), and even if triggered `main()` writes a correct entry — so LOW severity. Optional hardening: reject unknown flags with a thrown error. BT-v3 (silent-failure reviewer Q2). RR-only.

6. **Series entries carry no write-freshness marker** (RR-TD, Maintainable; design note). *(Pre-existing; #702 narrows it.)*
   - The committed `.github/monitor-series.json` carries a per-entry `date` but no write-timestamp, so within a day a consumer cannot distinguish a fresh `overallStatus` from one left stale by repeated merge-`refresh()` failures (today's entry keeps `date = today`). Mitigated: refresh failures surface as red workflow runs (no `continue-on-error`), the daily run alerts via `dispatchAlert`, and `scripts/throttle_gate.py` has a date-based freshness fail-safe (a stale entry leaves the throttle OFF). #702 *narrows* this window (it did not create it). BT-v3 (silent-failure reviewer). A design call for the maintainer (the inherent #646/#702 trade-off); held RR-only.

### Vera-gate #724 follow-ups (deferred from cycle 1, Item #1126)

These findings were surfaced during the Vera gate on [#724](https://github.com/wainwmr/spem-player/issues/724) and left as RR-TD; they are pre-existing or out of #724 scope.

- **TD 7.** **`formatCriticalIssue` projected-wording branch is dead** (RR-TD, Simplify).
  - Under the rate model `status === "stop"` implies `pct >= 90` (the #553 guard caps any sub-90 curve-stop to throttle), so `actualBreach` is always true for the stop service and the `projected N%` wording branch is unreachable in production. The test "names the projection-driven service with projected wording" pins an unreachable input. Either drop the dead branch + test, or keep it as a labelled defensive test.

- **TD 8.** **`formatCriticalIssue` neither-stop fallthrough** (RR-TD, Maintainable).
  - `status === "stop" ? "Netlify" : "GitHub"` attributes to GitHub when neither is stop. Safe at the only call site (guarded by `overallStatus === "stop"`); defensive nit on the exported function.

- **TD 9.** **Boundary inputs to the curve** (RR-TD, Maintainable). *(Promoted into ticket [#747](https://github.com/wainwmr/spem-player/issues/747), 2026-07-04, bundled with the silent-good input cases; the ticket was closed not-planned 2026-07-12 as qualifying-but-ride-along, so the finding stands RR-only.)*
  - A NaN `t` (unguarded period) yields `good`; `t <= 0` (now before period start, clock skew) yields a false `throttle`. Latent — `validatePeriod` guards live paths. Consider a guard in `computeUsageStatus` or `curveRemaining`.

- **TD 10.** **Stringly-typed status union** (RR-TD, Maintainable).
  - `"good"|"watch"|"throttle"|"stop"` is repeated at ~10 sites with no `MonitorStatus` typedef and no type-checker on the package. A rename must be hand-edited everywhere.

- **TD 11.** **Unknown-status fallbacks degrade to least-severe** (RR-TD, Maintainable). *(The `overallStatusName` half promoted into ticket [#747](https://github.com/wainwmr/spem-player/issues/747), 2026-07-04, closed not-planned 2026-07-12 as qualifying-but-ride-along; the whole item stands RR-only.)*
  - `overallStatusName` -> good on NaN; `statusColor` -> green on unknown. Wrong direction for an alerter.

- **TD 12.** **`UsageRecord.current` typed `{number}` but effectively `number|null`** (RR-TD, Maintainable). *(Promoted into ticket [#747](https://github.com/wainwmr/spem-player/issues/747), 2026-07-04; closed not-planned 2026-07-12 as qualifying-but-ride-along, the finding stands RR-only.)*
  - `buildBackfillSeries` constructs `current: null`; `buildSummary` special-cases it.

- **TD 13.** **`COLORS.diagonal` identifier is stale** (RR-TD, Simplify).
  - It now colours the throttle curve, not a diagonal. Rename for clarity.

- **TD 14.** **Chart `t` vs status `t` convention differ** (RR-TD, Maintainable).
  - `render-burndown.mjs` samples the reference curve at `i/SAMPLES` (day 0 -> t=0) while the status uses `daysSince/period` (day 0 -> t=1/period). They converge at period end but differ by up to one day mid-period. Cosmetic on a status image; align if exactness is wanted.

- **TD 15.** **Pin `main()` orchestration: send path, alerts, request construction** (RR-TD, Maintainable).
  - The pure-function layer is well pinned but `main()`'s orchestration is executed-but-unasserted, so realistic regressions merge green. The everyday path is untested (`main` is exercised only at skip and at stop: widening the `overallStatus === "stop"` issue gate (mjs:974) to watch/throttle would open an issue on every daily run and pass the suite); PR-count persistence is never asserted (losing the `todayEntry` update (mjs:933-946) silently empties the burndown PR histogram); critical-issue attribution is unasserted in the integration path (an arg swap in `formatCriticalIssue(netlifyStatus, githubStatus)` (mjs:975) mis-attributes the service and passes); three of four alert branches are uncovered (879-886, 917-924, 966-972) plus the PR-count catch (945-946); request construction is never asserted (Authorization headers, the Netlify `account_slug` threading, the GitHub `merged:>=YYYY-MM-DD` query (the documented #491 regression surface), and the `created=>=` filter); and the fixtures drift from reality (GitHub's list-runs payload carries no `run_duration_ms`, verified live 2026-07-04, so production always takes the `updated_at - run_started_at` fallback while most fixtures exercise the dead primary branch). Fix: mocked-`fetch` integration tests driving `main()` on the everyday path and each alert branch, asserting the series file, the issue-body attribution, and the outgoing request URLs and headers. Was ticket [#750](https://github.com/wainwmr/spem-player/issues/750); closed not-planned 2026-07-12 (qualifying-but-ride-along, the cold ticketability judge of Item #1293), the finding preserved here RR-only.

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

3. **Remove dead exports `paceBucket` and `seedBackfillSeries`** — ticketable (Simplify). See [#749](https://github.com/wainwmr/spem-player/issues/749). **Fixed in [#749](https://github.com/wainwmr/spem-player/issues/749)** (merged PR #859, commit 0a0f43c): 76 deletions, two public concepts removed; function coverage rises with the untested function gone.

4. **Decouple `dispatchAlert` Telegram and issue legs** — ticketable (Maintainable). See [#748](https://github.com/wainwmr/spem-player/issues/748). **Fixed in [#815](https://github.com/wainwmr/spem-player/pull/815)** (merge commit cff7c1a): split into per-leg try/catch; a Telegram failure no longer suppresses the tracking issue; log lines now carry `[telegram]`/`[issue]` leg tags for network-level fetch-failed diagnosability.
