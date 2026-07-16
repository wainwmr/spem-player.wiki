- **Generated:** 2026-07-04 01:05 UTC
- **Updated:** 2026-07-16 (post-merge #749 via PR #859, commit 0a0f43c: `paceBucket` and `seedBackfillSeries` removed; cross-refs updated).
- **Commit:** 92d6b373be5653af12147d1f0e8ee578cf304b17
- **Scope:** packages/monitor/monitor-resources.test.mjs
- **Target file hash:** e7a18975a877f95438ec0e8803eb4a7368384ab4c499be60f5bf05347adc2d2d
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 1 (user-facing: 0, internal: 1)
- Tech Debt: 10
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 1
- Tech debt filed: 3
- Audited: 2026-07-04

## 1. File-level summary

The node:test suite (1,427 lines, 102 tests, ~4.9s) for
`packages/monitor/monitor-resources.mjs`, the daily build-resource monitor.
Covers the pure maths (linear projection, the #724 rate-relative curves and
their band boundaries, the #553 guard at the 89/90 boundary), period
validation and date helpers, series persistence (load/save/append), the
backfill transforms, and, since #658, the mocked network and orchestration
paths (`getNetlifyUsage`, `getGitHubRuns/Usage`, `getMergedPRCount`, Telegram
and issue posting, `dispatchAlert`, `main`, `refresh`, `selectCommand`).
Consumption: `packages/monitor/package.json` `test` script, run by
`monitor-ci.yml` on push/PR path-filtered to `packages/monitor/**`; the
module's `isMain` realpath guard stops CLI execution on import.

## 2. Code character

Deliberate and comment-rich: tests carry intent comments naming the design
decisions they pin (the #724 "not stop" surplus-use guard, the #553 boundary
pair, clock-independence notes on the main/refresh fixtures). A local fetch
harness (`res` / `routeFetch` / `startMock`) with env save/restore keeps the
network paths offline. Minor style drift only (a single-space-indented block
around lines 506-517, tolerated by the package's ESLint config).

## 3. Markers and attack vectors

- No TODO/HACK/FIXME/XXX markers anywhere in the package.
- Attack vectors examined: env-mutation ordering, route-needle overlap in the
  fetch stub, clock dependence, fixture-reality drift, and swallowed-error
  masking in the capture/restore blocks.

## 4. Test coverage

Module coverage measured this hunt (`node --test
--experimental-test-coverage`): `monitor-resources.mjs` 93.83% lines / 93.30%
branch / 91.49% functions.

- **Must** (filed as [#750](https://github.com/wainwmr/spem-player/issues/750)):
  main's everyday send-without-critical-issue path (untested end to end); the
  GitHub-usage, PR-search, and chart/Telegram failure-alert branches
  (879-886, 917-924, 966-972); PR-count persistence read-back; critical-issue
  title attribution; request construction (the #491 `merged:>=` query pin).
- **Should**: the PR-count update catch (945-946); the alpha-nesting
  invariant assertion.
- **Skip**: the `isMain` CLI block (1032-1037). `seedBackfillSeries` (827-859)
  was removed in [#749](https://github.com/wainwmr/spem-player/issues/749)
  (merged PR #859, commit 0a0f43c).

## 5. Call frequency

Runs on every PR/push touching `packages/monitor/**` (monitor-ci) and locally
via `pnpm --filter @spem/monitor test`. Not part of the PWA `pnpm run ci`
gate.

## 6. Static analysis findings

Windows anti-pattern screen (W01-W09): clean. Suite green 102/102 at audit
time.

## 7. Defects

1. internal — `dispatchAlert` couples its two legs in one try block
   (monitor-resources.mjs:557-559): a Telegram-leg failure prevents the
   tracking issue from ever being attempted, so an alert degrades to one
   console.error line with no durable record, exactly during an incident.
   Corroborated by [#659](https://github.com/wainwmr/spem-player/issues/659)/
   [#660](https://github.com/wainwmr/spem-player/issues/660): the chart branch
   opened issues during the fork's Telegram-404 spell only because it is
   issue-only. Filed as
   [#748](https://github.com/wainwmr/spem-player/issues/748) (tooling bug).

## 8. Tech Debt

1. Status pipeline fails open on out-of-contract inputs
   (monitor-resources.mjs:327-328, 262-268, 237-253; typedef 123-128): missing
   Netlify `current` reads as 0-used/good, a non-numeric limit NaNs to good, an
   unknown status string ranks as good (stop-to-good direction; the committed
   `summary.overallStatus` feeds the publish throttle gate), and a
   `now`-before-period-start classifies throttle at 0% usage; `UsageRecord.current`
   is typed `number` while `null` is a live production state. Filed bundled as
   [#747](https://github.com/wainwmr/spem-player/issues/747).
2. Dead exports: `paceBucket` (superseded by the #724 curves; kept alive only
   by its three tests) and `seedBackfillSeries` (the one-shot #566 seed,
   unconsumed, untested). Filed bundled as
   [#749](https://github.com/wainwmr/spem-player/issues/749); resolved in
   [#749](https://github.com/wainwmr/spem-player/issues/749) (merged PR #859,
   commit 0a0f43c).
3. Orchestration layer executed-but-unasserted (everyday send path, alert
   branches, PR-count persistence, critical-issue title, request construction,
   `run_duration_ms` fixture drift — the real list-runs payload lacks the
   field, verified live, so production always takes the timestamp fallback the
   fixtures barely drive). Filed bundled as
   [#750](https://github.com/wainwmr/spem-player/issues/750).
4. `shouldSkipReport` test names imply three thresholds ("watch" 75,
   "throttle" 82, "STOP" 90) where the helper knows only the 75% watch
   threshold; the 82/90 cases duplicate the 75-crossing behaviour
   (test.mjs:412-422). Rename and collapse to a 74/75 boundary pair when next
   in the file.
5. Two env save/restore idioms coexist (the bespoke `ORIG_GITHUB_REPOSITORY`
   block at test.mjs:445-452 vs the #658 `setNetEnv`/`restoreNetEnv` harness);
   fold the former onto the latter (~10 lines).
6. Month-boundary clock race: two tests compare against
   `calendarMonthPeriod(new Date())` evaluated at assert time
   (test.mjs:988-993, 1030-1035); a run straddling UTC midnight at month end
   can flake. Also self-referential (a `calendarMonthPeriod` bug passes both
   sides). Noted for recognisability; not worth a fixed-date injection alone.
7. Diagnosability notes (monitor-resources.mjs): the chart try-block wraps
   loadSeries + render + send, so a malformed-series error opens an issue
   titled "Telegram chart error" (misattribution, rethrown not silent); the
   CLI runner logs only `err.message` (stack lost, `undefined` for non-Error
   throws); `getGitHubUsage` silently skips runs lacking both duration and
   timestamps (the analogous skip is pinned for `githubRunsToDailySeries`
   only).
8. Test-harness traps (test.mjs): `res()` defaults `ok: true` independently of
   `status` (a `res("x", {status: 500})` mistake silently turns a failure-path
   test into a success-path one; derive `ok` from `status` when next in the
   harness — rides with [#750](https://github.com/wainwmr/spem-player/issues/750));
   `startMock` sits before the try that guarantees restore; `SAVED_NET_ENV` is
   shared module state; console captures push only the first argument; the
   loadSeries describe leaks all but the last tmpdir.
9. Theoretical hardening notes (monitor-resources.mjs): main's
   `{...todayEntry.summary, mergedPRs}` spread of a null summary would persist
   a shape-violating entry; the statusFromCurve cascade relies on
   `WATCH_ALPHA < THROTTLE_ALPHA < STOP_ALPHA` (held by construction, no test
   states it — the assert rides with
   [#750](https://github.com/wainwmr/spem-player/issues/750));
   `appendOrReplaceDay` assumes unique dates and `series.with()` needs
   Node >= 20 (`.nvmrc` pins 24).
10. The refresh replace-test deliberately does not assert `mergedPRs`
    (test.mjs:1375-1416): that assertion is the regression-test slot for
    [#728](https://github.com/wainwmr/spem-player/issues/728)'s fix (noted on
    that ticket, comment 2026-07-04).

## 9. Investigations

None identified.

## 10. False Positives

None identified.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.
