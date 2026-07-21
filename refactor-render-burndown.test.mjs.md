# Refactor report: packages/monitor/render-burndown.test.mjs

- **Generated:** 2026-07-17 23:51 UTC
- **Updated:** 2026-07-17 23:51 UTC
- **Commit:** f5e7a74
- **Scope:** packages/monitor/render-burndown.test.mjs
- **Target file hash:** 13738b63c64d5472e9e3d1ad51d60bcbe712f9fef1f6d4baba1368d28aad203f
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter, spem-domain, spem-performance, spem-comment-analyzer, spem-pr-test-analyzer

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 12
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-17

## 1. File-level summary

`render-burndown.test.mjs` is the `node:test` suite for `render-burndown.mjs`, the pure offline burndown-chart renderer in `@spem/monitor`. Ten tests: three integration renders asserting PNG container properties (buffer, magic bytes, IHDR dimensions), one `drawThrottleCurve` geometry test, four `drawHistogram` tests against a hand-rolled recording mock context, and two `statusColor` contract tests. The suite runs via `node --test` (`packages/monitor/package.json` `test` script, alongside `merge-monitor-series.test.mjs` and `monitor-resources.test.mjs`) and is CI-gated by `monitor-ci.yml`, path-filtered to `packages/monitor/**`.

## 2. Code character

Deterministic throughout: every test injects `now` with Z-suffixed timestamps, matching the subject's UTC date handling; no wall-clock, network, or timezone dependence. The mock-ctx approach (recording `moveTo`/`lineTo`/`fillRect` operations) lets the histogram tests assert behaviour without brittle pixel snapshots, and is proportionate. The central weakness is bimodal coverage: the small pure helpers get real behavioural assertions, while the two functions carrying the most logic (`buildPoints` filtering, `drawPanel` status-driven rendering) are exercised only at smoke level.

## 3. Markers and attack vectors

- No unmapped markers from the architecture page (0 found by preflight grep).
- No open board tickets or Workbench items targeting this file.
- Attack vectors considered: weak assertions that cannot fail when their named behaviour breaks, fixture drift, implementation-coupled assertions, untested status/alarm semantics, date-math edge cases.

## 4. Test coverage

The target is itself a test suite; the relevant measure is what it pins in the subject. Baseline verified green (119/119 across the package's three suites, 2026-07-18).

Pinned well: `statusColor` contract including fallback; throttle-curve endpoints and bow direction; histogram past/today/future/zero-count behaviour at the mock level.

Weak or absent (Must, per the Tech Debt items below): `buildPoints` filters (future-date, null/NaN, dayIndex bounds) and the empty-series fallback (item 1); `drawPanel` and the statuses wiring including the stop fire-icon branch (item 2); the curve's identity with `THROTTLE_ALPHA` (item 3); exact baseline geometry (item 6); placeholder count (item 7); single-entry series (item 8); the histogram count clamp (item 9); `dayDiff` (item 10).

Should: comment accuracy batch (item 13); fixture hygiene (items 5, 14, 15).

Skip: performance (measured by spem-performance: suite 1.17s, one render ~69ms; no qualifying finding).

## 5. Call frequency

The suite is invoked by `node --test` via the `test` script in `packages/monitor/package.json`, in CI by `.github/workflows/monitor-ci.yml` on pushes and PRs touching `packages/monitor/**`. Its subject is imported by `monitor-resources.mjs` (`import { renderBurndown, dayDiff }`) and called once per daily monitor run at line 954.

## 6. Static analysis findings

- `python scripts/grep_windows_antipatterns.py packages/monitor/render-burndown.test.mjs`: clean.
- `pnpm --filter @spem/monitor test`: 119/119 green at hunt time.

## 7. Defects

None identified.

## 8. Tech Debt

1. **`buildPoints` and the render fallbacks are behaviourally untested** (`render-burndown.test.mjs:30-57`; logic at `render-burndown.mjs:81-97,242-245`). The three render tests assert only container properties; deleting the null guard, the dayIndex bounds, or the empty-series fallback changes no outcome (mutation-verified). Export `buildPoints` via `exportedForTesting` and unit-test each filter plus the fallback; keep one full-render smoke. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
2. **The statuses wiring and stop fire-icon branch are unverified** (`render-burndown.test.mjs:8,30-57`; wiring at `render-burndown.mjs:446-456,258-268`). Fixtures are panel-asymmetric but no assertion distinguishes panels, so a panel/key/status transposition passes all 10 tests, and the stop-status fire-icon branch never executes. Add one `statuses.github = "stop"` render asserted to differ from the good-status render. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
3. **The throttle-curve test pins only alpha < 1, not `THROTTLE_ALPHA`, and couples to `SAMPLES` parity** (`render-burndown.test.mjs:85-116`). The drawn curve could drift from the band math (`pow(1-t, 0.5)`) with the suite green; the exact-midpoint find fails on any odd `SAMPLES`. Import `THROTTLE_ALPHA` and assert the midpoint against the formula; use a nearest-sample tolerance. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
4. **Four verbatim `usage` fixtures with a hand-coded `periodDays`** (`render-burndown.test.mjs:120-126,145-151,163-169,185-191`). Hoist one shared fixture, derive `periodDays` via the exported `dayDiff`, and slim to the fields `drawHistogram` reads. (Simplify / Q6; DV3 rr-only, the ordinary-tidying case)
5. **The baseline assertion accepts any `moveTo` with `x > 0`** (`render-burndown.test.mjs:130-133`). It pins neither y, the paired `lineTo`, nor the stroke; any earlier path added to `drawHistogram` validates the wrong op. Assert the `moveTo`/`lineTo` pair at y = 576 or filter on x = 56. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
6. **The future-placeholder count is unpinned** (`render-burndown.test.mjs:161-181`). Exactly 25 placeholders are expected for the fixture; the test passes for any count >= 1 and for placeholders over past days. Assert the count and the absence over past days. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
7. **No single-entry-series test** (absent case; guard at `render-burndown.mjs:291`). The day-1-of-month production state (single point) renders untested; the guard itself is redundant (the loop self-protects), so the remaining pin is the no-throw single-point path. Add one smoke test with a single-entry series. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
8. **The histogram count clamp is untested and its calibration comment is stale** (`render-burndown.mjs:358,393`). Removing `Math.min(count / 15, 1)` passes all 10 tests while an over-cap day over-paints the panels; the corpus holds a 21-PR day, which saturates at full height by design. Extend the past-bars test with a count-30 bar asserting `h <= 80`, and refresh the "observed month max" comment. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
9. **`dayDiff` is untested everywhere** (`render-burndown.mjs:106-120`, public export consumed at `monitor-resources.mjs:951`). Its UTC-safe math is deliberate; a local-time refactor shifts chart positions across DST. Add 2-3 cases: same-day, month boundary, DST straddle. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
10. **`statuses.overall` is a dead slot** (`render-burndown.mjs:411,414`; caller `monitor-resources.mjs:960`; fixture `:8`). Required by the JSDoc, computed and passed by the caller, read by nothing. Drop it from the JSDoc, the param docs, and the fixture (the caller keeps its own `overallStatus` for other logic), or render it. (Simplify / Q6; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#881](https://github.com/wainwmr/spem-player/issues/881))
11. **Comment-accuracy batch** (`render-burndown.test.mjs:36,83-84,108-109,201,24`). The bow comment lacks the alpha < 1 precondition; "its y is above the midline" reads backwards in coordinate space; "bytes 16-24" should be width 16-19, height 20-23; the #724 note narrates history instead of naming the guard; a redundant `statusColor` comment restates the test name while stop == throttle sharing `#dc2626` is unexplained; the fixture's `source` field is unread and undocumented. One comment pass fixes all six. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#880](https://github.com/wainwmr/spem-player/issues/880))
12. **Histogram tests hardcode private palette constants** (`render-burndown.test.mjs:138,156,174,178,179`). Noted with the counter-consideration: hardcoded literals are the non-circular way to pin values against drift, and exporting the subject's constants would expand the API surface and weaken the pins. No action; recorded so a future palette change is read as intentional. (Maintainability; DV3 rr-only)

## 9. Investigations

None identified.

## 10. False Positives

- The "today in green" test was suspected of not pinning the green bar's position (a wrong-day colouring passing). Refuted by mutation analysis (spem-code-reviewer): a wrong-day mutation yields no green bar and fails the test, because the fixture's only non-zero count sits on today.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.
