# Refactor report: packages/monitor/render-burndown.mjs

- **Generated:** 2026-07-08 09:46 UTC
- **Updated:** 2026-07-08 10:57 UTC
- **Commit:** 110b599
- **Scope:** packages/monitor/render-burndown.mjs
- **Target file hash:** e9199df8cb0282effcd90cb8c27703a61842f062a65ee79230bd86599ee5e189
- **Reviewers:** hand-applied: code-reviewer, type-design-analyzer, silent-failure-hunter, spem-domain (ZIMI)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 6
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-08

## 1. File-level summary

`render-burndown.mjs` is a pure, offline chart renderer in the `@spem/monitor` package. It consumes the daily usage series produced by `monitor-resources.mjs`, two usage records (GitHub and Netlify), and an optional merged-PR histogram, and returns a two-panel PNG buffer using the Node `canvas` package. The left panel shows GitHub Actions minutes, the right panel Netlify minutes, and a shared histogram of merged PRs is drawn underneath.

The module is imported by `packages/monitor/monitor-resources.mjs` and called once per daily monitor run to generate the Telegram report image. It is also exercised by `packages/monitor/render-burndown.test.mjs`.

## 2. Code character

The file is straightforward, layout-heavy rendering code. It uses a small set of pure helpers (`remainingPct`, `buildPoints`, `dayDiff`, `periodDays`, `projectedEndPct`) and a large `drawPanel` function that composes the background, labels, grid, throttle curve, usage line, projection, today dot, and service icon. Comments are sparse but accurate. The main readability cost is the length of `drawPanel` (lines 221-343), which mixes several independent rendering concerns.

## 3. Markers and attack vectors

- No unmapped markers from the architecture page.
- No open board tickets specifically targeting this file.
- No open Workbench Spem investigations for this file.
- Attack vectors considered: degenerate period inputs, missing icon assets, null/undefined series values, division-by-zero in layout, untested helper branches.

## 4. Test coverage

`render-burndown.test.mjs` covers:

- `renderBurndown` returning a valid PNG with correct dimensions.
- `renderBurndown` with an empty series.
- `renderBurndown` tolerating null Netlify values.
- `drawThrottleCurve` geometry.
- `drawHistogram` past/future/today/zero-count behaviour.
- `statusColor` mapping and fallback.

Untested branches (Must):

- `remainingPct` edge cases (`limit <= 0`, `current > limit`).
- `buildPoints` filtering of out-of-period and future entries.
- `projectedEndPct` rounding and clamping of `daysElapsed`.
- `periodDays` and single/degenerate-period handling.
- Conditional fire-icon loading path.

These are blocked because the helpers are not exported for testing.

## 5. Call frequency

Called once per daily monitor run (`monitor-resources.mjs` `main()`). The histogram and chart are not rendered on the lightweight `refresh()` path. Test runs invoke it a handful of times per suite execution.

## 6. Static analysis findings

- `pnpm --filter @spem/monitor lint`: clean.
- `python scripts/grep_windows_antipatterns.py packages/monitor/render-burndown.mjs`: W04 flagged the import of `fileURLToPath` at line 14. This is a false positive: the file uses the canonical `fileURLToPath(import.meta.url)` at line 182.

## 7. Defects

None identified.

## 8. Tech Debt

1. **Conditional fire-icon loading** (`renderBurndown`, lines 429-433). The fire icon is loaded unconditionally even when neither panel status is `"stop"`. Load it only when needed to remove an unnecessary asset dependency and a small amount of wasted work. (Maintainability / Q7)
2. **Guard against degenerate single-day periods** (`drawPanel` lines 297-300 and 314; `drawHistogram` line 367). Layout calculations divide by `days - 1`. A malformed usage record with `periodStartDate === periodEndDate` would produce `NaN` coordinates. Normal monthly periods preclude this, but the renderer is pure and accepts arbitrary inputs, so an explicit guard would make the failure loud and clear. (Maintainability / Q7)
3. **Export internal helpers for testing** (`remainingPct`, `buildPoints`, `periodDays`, `projectedEndPct`). These pure helpers are only exercised indirectly through `renderBurndown`. Adding them to `exportedForTesting` would let the test suite pin their edge-case behaviour directly. (Maintainability / Q7) *(Updated 2026-07-18: the gap is mutation-verified, not theoretical — deleting `buildPoints`' null guard or the empty-series fallback changes no test outcome, per the render-burndown.test.mjs hunt, its Tech Debt item 1.)*
4. **Decompose `drawPanel`** (lines 221-343). The function mixes panel background, value label, fire icon, grid, throttle curve, usage line, projection, today dot, and service icon. Splitting it into smaller helpers would reduce the risk that future visual changes accidentally affect unrelated elements and would make panel elements unit-testable. This is a design-level observation with no #484 qualifier; record as RR-only and revisit only when the panel is next touched.
5. **Required parameter after optional parameters** (`renderBurndown`, lines 414-420). The `statuses` object is required by the function's contract, but it follows two optional parameters with defaults (`now` and `prCounts`). Callers that do not want to override `now` or `prCounts` must still pass placeholders to reach `statuses`. Reordering so required parameters precede optional ones, or collecting all chart inputs into a single options object, would remove this misuse surface. (Maintainability / Q7)
6. **Silent fallback for unknown status** (`statusColor`, line 150-152). An unrecognised status string returns `COLORS.green`, making a bad status look healthy. Because statuses are produced upstream this path is not exercised in normal runs, but a future producer/consumer drift or typo would be masked rather than surfaced. Throwing or logging for unexpected values would make the drift loud. (Maintainability / Q7)

## 9. Investigations

None identified.

## 10. False Positives

- W04 Windows anti-pattern flag on `import { fileURLToPath } from "url";` at line 14. The import is used for the canonical `fileURLToPath(import.meta.url)` pattern at line 182, so the warning does not indicate a Windows defect.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.

## 13. Reviewer pass

Reviewer pass run on 2026-07-08 by ZIMI, applying the four vendored reviewers manually because this agent cannot spawn Claude-format subagents: `code-reviewer`, `type-design-analyzer`, `silent-failure-hunter`, `spem-domain`. The pass surfaced two additional maintainability findings (Tech Debt items 5 and 6 above); no new defects were identified. The original zero-defect result is now insured.
