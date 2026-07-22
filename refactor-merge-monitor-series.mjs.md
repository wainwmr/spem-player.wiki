- **Generated:** 2026-07-13 14:10 UTC
- **Updated:** 2026-07-13 (post-merge documentation for [#728](https://github.com/wainwmr/spem-player/issues/728), merge commit 5ba965e; Item [#1143](https://github.com/wainwright1000/spem-tools/issues/1143))
- **Commit:** 5ba965e
- **Scope:** packages/monitor/merge-monitor-series.mjs
- **Target file hash:** bdd3a75b679782f7ce357ac8268046983a531141f49838e8f9c98fe72305d022
- **Reviewers:** unrecorded (post-merge documentation, not a bug hunt; no reviewer passes run)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-13 (post-merge documentation of the new merge driver; first-contact read, no bug hunt)
- This report adds the driver to the monitor area's bug-hunt coverage (Item [#1143](https://github.com/wainwright1000/spem-tools/issues/1143)). The sibling report `refactor-monitor-resources.mjs.md` scopes `monitor-resources.mjs` + `constants.mjs` only.

## 1. File-level summary

Value-preserving git merge driver for `.github/monitor-series.json`, added by [#728](https://github.com/wainwmr/spem-player/issues/728) (merged PR #802, commit 5ba965e). The monitor series is accumulated, not regenerated: the daily `main()` run writes the real `mergedPRs` count while the merge-time `refresh()` writes `0`, and the content-blind `-X theirs` rebase in `push-with-rebase.sh` let whichever push landed second overwrite the other's count. The driver reconciles by value: per day it keeps the entry with the larger `mergedPRs`, so the richer count always survives a concurrent rebase or merge.

Bound to the series path by `.gitattributes` (`merge=monitor-series`) and registered per checkout by the monitor workflows (`git config merge.monitor-series.driver 'node packages/monitor/merge-monitor-series.mjs %O %A %B %P'` in `monitor-refresh.yml` and `monitor-run.yml`). Git invokes it as `node merge-monitor-series.mjs %O %A %B %P`; the merged result is written back to `%A`, exiting 0, and a malformed input exits non-zero so the conflict surfaces loudly.

## 2. Code character

- Small single-purpose Node/ESM module (~105 lines): one pure exported function (`mergeSeries`) plus a `main()` owning all file I/O and the formatting that must match `saveSeries`.
- The merge is a commutative union+max, so the result is independent of which side git passes as `%A`/`%B` (the rebase inverts the usual ours/theirs; the header comment documents this). The only ordering effect is the documented equal-count tie-break.
- Direct-invocation guard (`resolve(process.argv[1]) === fileURLToPath(import.meta.url)`) keeps the module importable by tests without running `main()`.
- Error handling is explicit and loud: non-array input throws, `main()` prints and exits 1. Comments are accurate and explain the load-bearing trade-offs (wholesale winner; no ancestor needed).

## 3. Markers and attack vectors

- No unmapped markers identified in this first-contact read.
- Attack vector considered and covered by tests: a `refresh()`-written `0` colliding with a real daily count (the #728 bug itself), reverse argument ordering, multi-day backfill vs single-day refresh, missing `mergedPRs` field, and malformed (non-array) input.
- Residual vector, by design: on a `main`-vs-`refresh` collision the wholesale winner drops the loser's possibly fresher `overallStatus` (see §8 TD 2).

## 4. Test coverage

`packages/monitor/merge-monitor-series.test.mjs` (added in the same PR) carries 8 `node --test` cases over the pure `mergeSeries`: richer-side wins in both argument orders, union of distinct days with date sorting, the 727-12 multi-day backfill regression, missing-`mergedPRs`-as-0, equal-count tie determinism, both-sides-non-zero, and loud throw on a non-array side. Coverage of the pure function is complete; the `main()` I/O path is uncovered (§8 TD 1).

## 5. Call frequency

- Invoked by git itself, only when a merge or rebase touches `.github/monitor-series.json`: the daily `monitor-run.yml` push and the merge-time `monitor-refresh.yml` rebase are the two realistic call sites, both low-frequency (daily and per-monitor-commit).
- Imported by its test file (`mergeSeries`); no production importer exists.
- `%O` (ancestor) and `%P` (path) arguments are accepted but unused: a union+max merge needs no base.

## 6. Static analysis findings

- Windows anti-pattern screen (`scripts/grep_windows_antipatterns.py`) flagged one W04 pattern; it is a false positive (see §10).
- No lint run for this report; the file shipped under the package's existing `pnpm --filter @spem/monitor lint` gate in PR #802.

## 7. Defects

None identified.

## 8. Tech Debt

1. **`main()` I/O path and git wiring are untested** (RR-TD, Maintainable).
   - The 8 tests cover `mergeSeries` only; `main()`'s read-%A/read-%B/write-%A sequence, the `JSON.stringify(..., null, 2) + "\n"` formatting contract with `saveSeries`, and the exit-code behaviour on malformed input are unpinned. A formatting drift (for example a dropped trailing newline) would corrupt the series on the next real merge and pass the suite. Fix: a temp-file integration test driving `main(argv)` directly. RR-only (Q7; build/tooling weight). **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched maintainable, area weight build-tooling; Ticket: Tech Debt, filed as [#896](https://github.com/wainwmr/spem-player/issues/896).
2. **Wholesale winner drops the loser's fresher `overallStatus`** (RR-TD, Maintainable; design note, deliberate).
   - On a `main`-vs-`refresh` collision the entry with the larger `mergedPRs` wins wholesale, so the loser's `overallStatus` is lost until the next refresh rewrites it. Deliberate and documented in the module header: `mergedPRs` loss is permanent, `overallStatus` self-heals, and `scripts/throttle_gate.py` tolerates day-scale staleness. Same class as `refactor-monitor-resources.mjs` TD 6 (series entries carry no write-freshness marker); a field-wise merge becomes possible only if that marker ever lands. Held RR-only as a maintainer design call.

## 9. Investigations

None identified.

## 10. False Positives

1. **W04 — `fileURLToPath` import** at line 37. The screen flags the import line; the usage is the canonical `fileURLToPath(import.meta.url)` in the direct-invocation guard, which Node handles correctly on Windows drive letters (same disposition as `refactor-monitor-resources.mjs` §10 item 1).

## 11. Known / Yeah-We-Know

None identified.
