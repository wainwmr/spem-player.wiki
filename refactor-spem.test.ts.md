- **Generated:** 2026-06-10 15:21 UTC
- **Updated:** 2026-06-12
- **Commit:** 32ea49e
- **Scope:** packages/pwa/src/test/spem.test.ts
- **Target file hash:** 775ae09556eaa8280e175e12289a3f71b262373b189a95a697c7588af022b101

## Summary

- Refactor items: 5
- Investigation items: 0
- Bugs filed: 0
- Tooling bugs filed: 1
- Audited: 2026-06-10

## File-level summary

`spem.test.ts` (81 lines) is a musical-verification test for Tallis's *Spem in alium*. It calls `processLilypond()` from `lily.ts` and checks structural facts about the parsed score: 8 choirs of 5 parts, universal rests at specific bars, and the "respice" entry at bar 122.

Consumption path: imported by Vitest during `npm test`. Runs in the jsdom environment.

## Code character

Small test file with one critical broken assertion and two incomplete loops. Uses `var` throughout (11 instances) and string concatenation for test messages. Calls `processLilypond()` at module-evaluation time rather than inside a test hook, relying on Vitest's per-file module isolation to prevent global-state pollution.

## Markers and attack vectors

No explicit TODO, FIXME, HACK, or XXX markers in the test file. `lily.ts` contains one HACK at line 237 (fraction denominator ignored).

Attack vectors identified:

1. Broken `find()` predicate that assigns instead of comparing, making a test always pass.
2. Loop bounds that check only 1 of 5 parts despite test names claiming "everyone."
3. Module-level side effect that mutates shared global state.

## Test coverage

Coverage not instrumented for this file in isolation. From static analysis:

- 8-choir / 5-part structure: tested.
- Universal finish at bar 138: tested, but only for part 0.
- "Respice" at bar 122: tested, but assertion is broken and only checks part 0.
- Rests at bars 74.5, 108.5, 121.75: tested for all 5 parts (correct loops).

Untested branches (Should):

- Correct comparison in the bar-122 respice test.
- All 5 parts in the bar-138 finish and bar-122 respice tests.

## Call frequency

`processLilypond()` is called once per module import (not per test). The test file runs once per `npm test` invocation, early in the suite because it imports `lily.ts` which is a heavy dependency.

## Static analysis findings

None identified beyond the items listed in Refactor and Investigation.

## Refactor items

1. `spem.test.ts:30` — `x.from = 122` uses assignment (`=`) instead of comparison (`===`). The `find()` predicate `(x) => (x.from = 122)` assigns 122 to the first element's `from` property, returns 122 (truthy), and causes `find()` to return immediately. The test always passes regardless of whether any singer actually starts at bar 122. It also mutates `ranges[c][p][0].from`. **Fixed in [#537](https://github.com/wainwmr/spem-player/issues/537)** (merged 32ea49e). The now-active assertion is mutation-verified (probes in the Vera reports on the ticket).

2. `spem.test.ts:17,28` — `for (var p = 0; p < 1; p++)` checks only part 0 (Soprano), not all 5 parts. The tests "Everyone finishes at the end of bar 138" and "Everyone is singing respice at bar 122" claim to verify all singers but only check 1/5 of the parts. **Fixed in [#537](https://github.com/wainwmr/spem-player/issues/537)** (merged 32ea49e) — the loops now cover all 5 parts.

3. `spem.test.ts:4` — `processLilypond()` is called at the `describe` level, outside any `beforeAll` or `beforeEach` hook. This causes it to run at module-evaluation time and mutate `lily.ts` global state (`scores`, `barCount`) before any test executes. The test relies on Vitest's default per-file module isolation to prevent cross-file pollution.

4. `spem.test.ts` — 11 `var` usages instead of `let` or `const` (lines 8, 9, 16, 17, 27, 28, 38, 39, 53, 54, 68).

5. `spem.test.ts` — string concatenation (`"choir/part " + c + "/" + p`) instead of template literals (`` `choir/part ${c}/${p}` ``) in test failure messages (lines 31, 45, 60, 75).

## Investigation items

None. Item #144 was resolved as a false positive on 2026-05-28.

## Already tracked

- [#537](https://github.com/wainwmr/spem-player/issues/537) — (closed — completed) spem.test.ts has broken assertions and incomplete part loops (merged 32ea49e; refactor items 1 and 2). Open preventions remain: [#544](https://github.com/wainwmr/spem-player/issues/544) (now also covers no-return-assign).
- [#107](https://github.com/wainwmr/spem-player/issues/107) — (closed — completed) `processLilypond()` mutates global variables instead of returning parsed data.
- [#178](https://github.com/wainwmr/spem-player/issues/178) — (closed — completed) `processLilypond()` accumulates duplicate entries in `dict` on repeated calls.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed) `dict` global in `lily.ts` has vague name and opaque nested-array type.
- [#106](https://github.com/wainwmr/spem-player/issues/106) — (closed — completed) `ranges` triple-nested array in `lily.ts` lacks semantic type.
