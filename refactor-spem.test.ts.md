# Refactor Report: packages/pwa/src/test/spem.test.ts

- **Generated:** 2026-06-10 15:21 UTC
- **Updated:** 2026-06-23 15:57 UTC
- **Commit:** 3981fb2
- **Scope:** packages/scores/test/spem.test.ts (corrected 2026-07-22; the header still carried the pre-monorepo path `packages/pwa/src/test/spem.test.ts`, which no longer exists)
- **Target file hash:** 775ae09556eaa8280e175e12289a3f71b262373b189a95a697c7588af022b101
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

`spem.test.ts` (96 lines) is a musical-verification test for Tallis's *Spem in alium*. It calls `processLilypond()` from `lily.ts` and checks structural facts about the parsed score: 8 choirs of 5 parts, universal finish at bar 138/139, universal rests at specific bars, and the "respice" entry at bar 122. A final test (lines 82-95) pins the `Range` fields as compile-time `readonly` (#551).

Consumption path: imported by Vitest during `npm test`. Runs in the jsdom environment.

## Code character

Small, structurally-sound test file. The pre-#537 defects (a `find()` predicate using `=` assignment instead of `===`, and loops checking only part 0) are FIXED and verified on `main` (line 30 uses `===`; every loop iterates `c<8`, `p<5`). Uses `var` throughout (11 instances) and string concatenation for test messages (both RR-TD style, items 2-3). Calls `processLilypond()` at module-evaluation time rather than inside a test hook (item 1), relying on Vitest's per-file module isolation to prevent global-state pollution (confirmed: `vite.config.ts` sets no `pool`/`test.isolate` override, so each file re-evaluates `lily.ts`). The file's real-defect-detection power against a degraded-but-nonempty parse rests on two assertions — `notesByQuant.get(122)!.length === 40` (line 34) and `last.to === 139` (line 20) — see Tech Debt items 4-6.

## Markers and attack vectors

No explicit TODO, FIXME, HACK, or XXX markers in the test file. The two `@ts-expect-error` directives (lines 90, 92) are intentional #551 readonly pins, not markers. `lily.ts` contains one HACK (fraction denominator ignored).

Attack vectors (updated 2026-06-23):

1. ~~Broken `find()` predicate that assigns instead of comparing~~ — FIXED by #537 (line 30 uses `===`).
2. ~~Loop bounds that check only 1 of 5 parts~~ — FIXED by #537 (every loop iterates `c<8`, `p<5`).
3. Module-level side effect that mutates shared global state — stands; RR-TD item 1.
4. Empty/degraded-parse blind spot — a part parsing to an empty range is invisible to 4 of 7 tests (item 4).
5. Load-bearing `!` non-null assertions crash cryptically on the regression they target (item 5).

## Test coverage

Coverage not instrumented for this file in isolation. From static analysis (current state, post-#537):

- 8-choir / 5-part structure: tested (all 40 keys), but passes even for an empty part — see item 4.
- Universal finish at bar 139: tested for all 40 (loops fixed by #537); catches an empty part only via a cryptic `TypeError`, not a diagnostic failure — see item 5.
- "Respice" at bar 122: tested for all 40 with a correct `===` comparison (#537); `notesByQuant.get(122)!.length === 40` is the strongest single assertion in the file.
- Rests at bars 74.5, 108.5, 121.75: tested for all 5 parts (correct loops); the `notesByQuant` clause checks note onsets only, not sustained coverage — see item 6.

Untested / weak (Should):

- Up-front "score is non-trivially populated" guard so an empty parse fails diagnostically rather than passing 4 tests and crashing the 5th (item 4).
- The #551 readonly invariant is exercised by `check:types` (tsc), not by `vitest run` (item 7 note).

## Call frequency

`processLilypond()` is called once per module import (not per test). The test file runs once per `npm test` invocation, early in the suite because it imports `lily.ts` which is a heavy dependency.

## Static analysis findings

None identified beyond the items listed in Tech Debt.

## Defects

None identified.

## Tech Debt

1. `spem.test.ts:4` — `processLilypond()` is called at the `describe` level, outside any `beforeAll` or `beforeEach` hook. This causes it to run at module-evaluation time and mutate `lily.ts` global state (`scores`, `barCount`) before any test executes. The test relies on Vitest's default per-file module isolation to prevent cross-file pollution. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — module-level side effect; not ticketable under #484). **Judged 2026-07-22 by the cold smell-weigher, confirming the verdict recorded above:** matched none of Q5-Q7, area weight build-tooling; RR: Tech Debt, rides along with adjacent real work.

2. `spem.test.ts` — `var` usages instead of `let` or `const` (lines 8, 9, 16, 17, 27, 28, 38, 39, 53, 54, 68, 69). BT-v2: real, not broken, RR-only Tech Debt (style; no countable simplification under #484).

3. `spem.test.ts` — string concatenation (`"choir/part " + c + "/" + p`) instead of template literals (`` `choir/part ${c}/${p}` ``) in test failure messages (lines 31, 45, 60, 75). BT-v2: real, not broken, RR-only Tech Debt (style; no countable simplification under #484).

### 4. Empty / degraded-parse blind spot — invisible to 4 of 7 tests

**Location:** `spem.test.ts:6-13, 37-80` (vs `lily.ts:325`).

`ranges` is pre-seeded with 40 empty arrays unconditionally (`lily.ts:325`) before the parse loop. So a part that parses to nothing (a key-name or RelativeClause regression leaving `scores[key]` empty/absent) is invisible to test 1 (`ranges.size === 40` + `toBeDefined()` — the key exists, maps to `[]`) and to the three "nobody singing" tests (`.find()` over `[]` returns `undefined`, which is exactly what they assert). Only tests 2 and 3 catch an under-parse, and test 2 catches an empty part only via a cryptic `TypeError` on `last.to`. The suite has no up-front assertion that the score is non-trivially populated. Surfaced 2026-06-23 by pr-test-analyzer and silent-failure-hunter independently (both MEDIUM). Production parse is correct now (`spem.ly` is a fixed, valid score); this is a future-regression *detectability* gap, not a present break.

**Recommended fix:** add an early guard asserting the score is non-trivially populated (total note count, or sampled `ranges.get("0-0")!.length > 0`).

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance). Test-code maintainability is a weak ticketing argument (#630); a borderline standalone-ticket candidate as a spem.test.ts diagnostic-hardening unit with items 5-6.

### 5. Load-bearing `!` non-null assertions crash cryptically on the targeted regression

**Location:** `spem.test.ts:18-20, 34`.

The presence checks that do the real anti-regression work use `!`: `ranges.get(k)!` then `list[list.length-1].to` (18-20), and `notesByQuant.get(122)!.length` (34). If the key/entry is genuinely absent (a real parse regression), these throw a bare `TypeError: Cannot read properties of undefined`, naming neither the bar nor the choir/part, although `c`/`p` are in scope. Asymmetric: the "nobody singing" absence-checks (lines 49, 64, 79) correctly omit `!` and fail cleanly. So a "nobody parsed at bar 122" regression surfaces as an opaque crash, not "no respice onset at 122". Surfaced 2026-06-23 by silent-failure-hunter (MEDIUM, HIGH for line 34), corroborated by pr-test and type-design.

**Recommended fix:** `expect(notesByQuant.get(122), "bar 122 entries").toBeDefined()` before the `.length` deref, and a `c`/`p`-labelled `toBeDefined()` / `length > 0` before line 20's deref.

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance).

### 6. `notesByQuant` rest-clauses are weaker than their test names claim

**Location:** `spem.test.ts:37-80` (the `notesByQuant.get(P)` clause in each rest-test) + line 23.

`notesByQuant` is keyed by note *onset* positions only (`lily.ts:343/347`), so `expect(notesByQuant.get(74.5)).toBeUndefined()` proves only that no note *begins* at 74.5, not that "nobody is singing" there (an onset at 74.25 sustained to 75.0 covers 74.5 yet leaves `get(74.5)` undefined and passes). The genuine "nobody singing" guarantee comes entirely from the `ranges.find()` clause above it. Line 23 (`notesByQuant.size > 0`) is a smoke test, not a coverage check. Surfaced 2026-06-23 by pr-test-analyzer and silent-failure-hunter.

**Recommended fix:** drop the `notesByQuant` clause from the rest-tests or rename to "no note onset at …"; keep the `ranges.find()` clause as the real assertion.

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance).

### 7. Minor notes (low severity)

**Location:** `spem.test.ts`.

- The #551 readonly pin (82-95) is sound, but its protection lives in the `check:types` (tsc) gate via the two `@ts-expect-error` directives, **not** in `vitest run` (the runtime `expect(r.from).toBe(0)` is tautological once `readonly` is erased). Worth a one-line comment so nobody "simplifies" it away thinking vitest covers it.
- The test named "Everyone finishes at the end of bar 138" asserts `last.to === 139` (exclusive end of bar 138 = start of 139) — assertion correct, name loose.
- `async` on the `it()` callbacks at lines 6, 15 with no `await` — a minor inconsistency (later tests dropped it).

**BT-v2 classification:** Tech Debt, RR-only (Q7 Maintenance). Ride-along only.

## Investigations

None. Item #144 was resolved as a false positive on 2026-05-28.

## Known / Yeah-We-Know

None identified.

## Resolved

- [#537](https://github.com/wainwmr/spem-player/issues/537) — (closed — completed) spem.test.ts has broken assertions and incomplete part loops (merged 32ea49e; refactor items 1 and 2). Verified on `main`: line 30 uses `===` and loops at lines 17 and 28 cover all 5 parts. Open preventions remain: [#544](https://github.com/wainwmr/spem-player/issues/544) (now also covers no-return-assign).
- [#107](https://github.com/wainwmr/spem-player/issues/107) — (closed — completed) `processLilypond()` mutates global variables instead of returning parsed data.
- [#178](https://github.com/wainwmr/spem-player/issues/178) — (closed — completed) `processLilypond()` accumulates duplicate entries in `dict` on repeated calls.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed) `dict` global in `lily.ts` has vague name and opaque nested-array type.
- [#106](https://github.com/wainwmr/spem-player/issues/106) — (closed — completed) `ranges` triple-nested array in `lily.ts` lacks semantic type.
