# Refactor Report — `packages/pwa/src/test/common.test.ts`

- **Generated:** 2026-06-10 14:25 UTC
- **Updated:** 2026-06-23 15:42 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/test/common.test.ts
- **Target file hash:** c1471d84b4c0b50527654330b7a80b5d2e159deec6400256b7ba0c38cc8487d8
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

> **Note:** Re-hunted 2026-06-23 (freshness sweep). The test file is byte-identical to the 2026-06-17 audit (hash unchanged); only the repository HEAD has moved. This pass ran the has-vera reviewer insurance (pr-test-analyzer + silent-failure-hunter + type-design-analyzer) and added four test-quality tech-debt items (4-7) plus minor notes; 0 defects, 0 bugs. The source reviewers' `common.ts` findings all dedup to `refactor-common.ts.md` (already tracked).

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/common.test.ts` (324 lines, 11.9 KB) tests `packages/pwa/src/ts/common.ts`, which exports audio-sync helpers (`getBarFromTime`, `getTimeFromBar`), numeric utilities (`toNum`, `toRecordingIndex`), and theme access (`colors`). These functions sit on the hot path between `MusicControls` and the audio element.

## Code character

Low error proneness. The tests are dense assertions against expected values, with extensive boundary pinning. Dominant risk is missing structural tests (round-trip, inverse) that would catch asymmetric drift between `getBarFromTime` and `getTimeFromBar`.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.

## Test coverage

- **File:** `packages/pwa/src/test/common.test.ts`
- **Status:** 23 tests pass.
- **Coverage of `common.ts`:** 91.66% statements, 95.23% branch, 100% functions, 89.18% lines.

**Untested branches (defensive / unreachable):**

- Line 140: module-scope throw when `config.recording.length !== 2`.
- Line 152: module-scope throw when `config.bartime[v].length !== config.barno[v].length`.
- Line 204: unreachable throw at the end of `getBarFromTime`.
- Line 242: unreachable throw at the end of `getTimeFromBar`.

**Must test:**

- Round-trip: `getTimeFromBar(getBarFromTime(t, v), v)` approximates `t` at sampled points.
- `getTimeFromBar` interior interpolation (midpoint between two internal boundaries).
- `toNum` with the `HDSQTIME` epsilon for non-bar callers (choir / part indices).

**Should test:**

- Module-scope config validation throws (lines 140, 152) — requires mutating config imports, which may need a separate probe or integration test.

**Skip:**

- Unreachable throws (lines 204, 242) — mathematically unreachable for valid inputs; the boundary-sweep and clamp tests cover every entry path.

## Call frequency

- Test file executed once per `npm run test` or `npm run coverage` invocation.
- `getBarFromTime` and `getTimeFromBar` are called on every `requestAnimationFrame` tick during playback (`MusicControls.ts`), and on every user-initiated bar change.
- `toNum` is called on every attribute change that sets choir, part, or bar (`MusicElement.ts`, `MusicScore.ts`).
- `colors` is called on every view-mode toggle and on initial load.

## Static analysis findings

None.

## Defects

None identified.

## Tech Debt

### 1. No round-trip test for `getBarFromTime` / `getTimeFromBar`

**Location:** `packages/pwa/src/test/common.test.ts`.

The two functions are inverses (up to floating-point error) for interior points, but no test verifies this. An asymmetric bug in one function would not be caught by the boundary-sweep tests, which only assert against the pre-computed `config.bartime` / `config.barno` tables.

**Recommended fix:** add a test that samples `t` values across the ALC and CotE ranges, asserts `getTimeFromBar(getBarFromTime(t, v), v)` is close to `t`, and vice versa for `getBarFromTime(getTimeFromBar(b, v), v)` close to `b`.

**BT-v2 classification:** Tech Debt, ticketable under Q7 (Maintenance): pins a hot-path inverse invariant that is currently unverified.

### 2. No interior interpolation test for `getTimeFromBar`

**Location:** `packages/pwa/src/test/common.test.ts`.

`getBarFromTime` has a dedicated interpolation test (midpoint between internal boundaries). `getTimeFromBar` has boundary-sweep tests but no equivalent midpoint test. A regression in the inverse tempo formula would only be caught by the round-trip test (refactor item 1) or by explicit boundary assertions.

**Recommended fix:** add a midpoint interpolation test for `getTimeFromBar`, mirroring the `getBarFromTime` test at lines 98-116.

**Sharpened 2026-06-23 (pr-test-analyzer):** the gap is wider than "no midpoint test". The named `getTimeFromBar` point tests (lines 191-206, 237-252) all assert against bars 1/65/140, which coincide with `config.barno` anchor points, so they exercise only the boundary lookup — the `currenttempo` division (`common.ts:268-274`) is never run for a non-anchor bar. A regression dividing by the wrong tempo term passes every existing `getTimeFromBar` test.

**BT-v2 classification:** Tech Debt, RR-only. Qualifies under Q7 (Maintenance) but is small and adjacent to item 1; fold into the same coherent unit if ticketed.

### 3. `toNum` integer floor is offset by `HDSQTIME`

**Location:** `packages/pwa/src/ts/common.ts`, lines 113-121.

`toNum` with `integer=true` computes `Math.floor(nums + HDSQTIME)`. `HDSQTIME` is derived from the ALC recording tempo (~0.0575 s). This shifts the floor boundary for all callers:

- `MusicElement.ts` uses `toNum(c, true, config.choirs[0].length - 1)` for choir index.
- `MusicElement.ts` uses `toNum(p, true, config.parts.length - 1)` for part index.
- `MusicScore.ts` uses `toNum(this.bar, true, this.bars.length)` for bar index.

A choir input of `0.94` floors to `0`, but `0.95` floors to `1`. The epsilon is tested only for the bar case (`"10.999999958333332"` → `11`). There is no test documenting why this offset is safe for part/choir indices, which have much smaller valid ranges.

**Recommended fix:** add tests for `toNum` at the integer boundary with small values (e.g. `toNum(0.94, true)` and `toNum(0.95, true)`) and document the rationale for applying a tempo-derived epsilon to non-temporal values.

**BT-v2 classification:** Tech Debt, RR-only. The behaviour is intentional and not broken; the improvement is documentation and boundary tests, which is small enough to ride along with adjacent work.

### 4. `colors()` "returns cached value when reload is false" is a vacuous test

**Location:** `packages/pwa/src/test/common.test.ts:268-272`.

The test calls `colors(true)` then `colors(false)` and asserts only `expect(result).toBeTypeOf("object")`. It never checks that the `reload=false` call returned the *cached* value. The assertion stays green even if the cache short-circuit `if (!reload && loadedColors) return loadedColors` (`common.ts:116`) were deleted — the recompute path also returns an object. The whole point of the branch (return the memoised singleton, skip `getComputedStyle`) is unasserted. Production caching is correct; the test simply does not pin it.

**Recommended fix:** assert reference identity — `const a = colors(true); expect(colors(false)).toBe(a)` — so deleting the cache short-circuit fails the test.

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance). Surfaced 2026-06-23 by the has-vera pr-test-analyzer (rated its single highest-value fix) and corroborated by the universal sweep. Test-code maintainability is a weak ticketing argument (#630); fold into a test-hardening pass with items 1-3. A borderline standalone-ticket candidate as part of the broader covered-but-unasserted cluster (cf. #706, #654).

### 5. CSS-present `colors()` test leaves `scoreHighlight` and `choir[1..6]` unasserted

**Location:** `packages/pwa/src/test/common.test.ts:254-266`.

The test sets `--color-score-highlight` and `--color-c1..c8` but asserts only `background`, `highlight`, `choir[0]`, `choir[7]`. The `scoreHighlight` read (`common.ts:126`) and the middle six choir hues are covered-but-unasserted: deleting the `scoreHighlight` field or transposing a `--color-cN` index passes the test.

**Recommended fix:** assert `result.scoreHighlight === "#ffffff"` and `result.choir` deep-equals `[10,20,30,40,50,60,70,80]`.

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance). Surfaced 2026-06-23 by pr-test-analyzer.

### 6. Test order / shared-state fragility (no `beforeEach` reset)

**Location:** `packages/pwa/src/test/common.test.ts` (whole file) + the module singleton `loadedColors` (`common.ts:113`).

No `beforeEach` resets `document.body`'s `--color-*` custom properties or the module-level `loadedColors` cache, both of which persist across `it` blocks. The cache test (item 4) is green partly by ordering accident — it relies on earlier CSS-present tests having populated `loadedColors`, and the fallback tests return without writing the cache (`common.ts:121`). A future re-order could silently change what the cache test observes.

**Recommended fix:** add a `beforeEach` that clears the relevant `--color-*` properties (and resets the cache to a known state) so the tests are order-independent.

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance). Surfaced 2026-06-23 by pr-test-analyzer.

### 7. Minor test-quality notes (low severity)

**Location:** `packages/pwa/src/test/common.test.ts`.

Three low-severity assertion-strength notes from the 2026-06-23 pr-test-analyzer pass, recorded for completeness; each is an acceptable guard today, not a defect:

- `choirHues` range test (274-282) admits a degenerate all-0 / all-360 config — a loose invariant, fine as a sanity guard but it does not pin hue values.
- Non-finite clamp tests (139-158) cannot distinguish "clamped to first bar" from an accidental literal `return 0`, because `barno[v][0] === 0`; the docstring explicitly disclaims a 0 sentinel (`common.ts:217`).
- Out-of-range clamp assertions (160-171, 224-235) read the expected value from the same `config` array the production code clamps to — mildly tautological, but acceptable given the data-driven design.

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance). Ride-along only.

## Investigations

None.

## False Positives

None.

## Known / Yeah-We-Know

None.

## Resolved

### Previously tracked

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) fix: handle all boundary values in getBarFromTime and getTimeFromBar.
- [#368](https://github.com/wainwmr/spem-player/issues/368) — (closed — completed) Wider semantic question: clamp / throw / log for non-finite inputs in getBarFromTime.
