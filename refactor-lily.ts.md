<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-16 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-13 16:10 UTC
- **Updated:** 2026-06-13 22:10 UTC
- **Commit:** 73dbee2
- **Scope:** packages/pwa/src/ts/lily.ts
- **Target file hash:** ab4989d38de33507594dce0515e45565378f073c88375dbe7a9f1a23584ca792

## Summary

- Defects: 0
- Tech Debt: 22
- Investigations: 5
- False Positives: 0
- Dispositions: open 22, fixed 0, accepted 0, resolved 5
- Bugs filed: 0
- Audited: 2026-06-16

## 1. File-level summary

`packages/pwa/src/ts/lily.ts` is the LilyPond parser module. It uses Ohm.js grammar semantics to parse `spem.ly` into data structures returned by `processLilypond()`: `dict` (sparse array of notes by position), `ranges` (singing sections per choir/part), `barCount` (total bars), and `frLocations` (false-relation hotspot locations). `scores` (raw AST per choir/part) remains a module-level variable. It also provides `noteToPitchClass()`, `detectFalseRelations()`, and a `romanise()` helper.

**Consumption path:** Imported by `MusicCanvas.ts` (calls `processLilypond()` in `#init()` and destructures result), `MusicControls.ts` (imports `barCount` global — backward-compat export, see HACK comment in source), `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`, and `spem.test.ts`.

**File size:** 351 lines, 9462 bytes.

## 2. Code character

- Complex parser with Ohm.js semantic actions
- `processLilypond()` returns `LilypondData` (`dict`, `ranges`, `barCount`, `frLocations`); `scores` and `semantics` remain module-level
- `barCount` still exported as a module-level global for `MusicControls.ts` backward compatibility (HACK comment in source)
- Closure state inside `setupLilypondParser()` (`lastNote`, `lastDuration`)
- Scattered `var` usage throughout
- One acknowledged HACK comment about fraction parsing (but see Investigation 3 — the fix was reverted)
- Active history: 36 commits, last modified 2026-05-22

## 3. Markers and attack vectors

**Markers:**

- **HACK** (line ~235): fraction denominator is ignored in parser
- **HACK** (barCount export): backward-compat global for MusicControls.ts

**Attack vectors:**

- `lastNote`/`lastDuration` closure state is invisible to callers
- Fraction parsing is incomplete (fix in 05e3d0b was reverted in 451ee0e)
- Parse failure is logged but not thrown
- `barCount` global still mutated as a side effect for MusicControls.ts

## 4. Test coverage

Run 2026-06-13 with `cd packages/pwa && npx vitest run --coverage src/test/lily.test.ts`:

- `lily.ts`: 98.82% statements, 87.83% branch, 100% functions, 98.7% lines
- Uncovered lines: 123-124 (`detectFalseRelations` edge case where note name changes but accidental does not)

New tests added 2026-05-22 (PR #107):

- `processLilypond() returns a result object with dict, ranges, barCount, frLocations`
- `processLilypond() is idempotent — repeated calls give same dict length`

**Categorisation:**

- Must:
  - Parse error path (lines 270-272)
- Should:
  - `detectFalseRelations` edge case where note name changes but accidental does not (lines 123-124)
  - Fraction behavior with non-trivial denominators
- Skip:
  - `romanise()` is fully tested
  - `noteToPitchClass()` is fully tested
- Fixed:
  - `processLilypond()` duplicate entry behaviour on repeated calls — resolved by #107

## 5. Call frequency

`processLilypond()` is called from `MusicCanvas` `#init()` (in turn from `connectedCallback()`) and from `beforeAll`/`beforeEach` in `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`, and `spem.test.ts`.

**Module-level caching (PR [#376](https://github.com/wainwmr/spem-player/issues/376)).** Only the first call performs the full Ohm parse (~500–700ms isolated, longer under suite load). Subsequent calls return the cached `LilypondData` reference directly; `barCount` is re-synced from the cached value on every call. The `LilypondData` fields are `readonly` to flag the cache contract — consumers must not mutate. Tests that need a fresh parse call `exportedForTesting.resetLilypondCache()`.

`setupLilypondParser()` runs once at module load (eager init, line 37). The previous `if (!semantics)` fallback inside `processLilypond` was unreachable given eager init and has been removed.

**Import sites:**

- `MusicCanvas.ts`: imports `processLilypond`, `Dictionary`, `Range`, `FRlocation` (uses return value; `dict`, `ranges`, `frLocations`, `barCount` now instance properties)
- `MusicControls.ts`: imports `barCount` (global backward-compat export)
- `lily.test.ts`: imports `processLilypond`, `detectFalseRelations`, `exportedForTesting`
- `canvas.test.ts`: imports `processLilypond`
- `controls.test.ts`: imports `processLilypond`, `barCount`
- `spem.test.ts`: imports `processLilypond` (destructures return value)

## 6. Static analysis findings

1. Multiple `var` usages instead of `let`/`const` (lines 37, 40, 55, 56, 169, 172, 213, 220, 284, 289, 291, 294).
2. Typo in comment line 31: `// a dictionary to hold the muic in the lilypond input file` - "muic" should be "music".
3. Loose equality checks throughout:
   - Line 173: `d == undefined` in `getDuration()`
   - Line 186: `v[0] != undefined` in `RelativeClause`
   - Line 301: `dict[pos] == undefined`
   - Line 306: `comp.duration != null`
   - Line 322: `from != undefined`
   - Line 327: `comp.duration != null`
   - Line 331: `from != undefined`
4. `for...in` loop line 57 over `lookup` object keys. While safe for this plain object, `Object.entries` would be clearer.
5. HACK comment line 237 documents that fraction denominators are ignored. Commit `05e3d0b` fixed this but the fix was reverted in `451ee0e` (PR #175). The current `main` has the broken code.
6. Parse failure (lines 310-313) throws an error; the stale comment about `console.error` is outdated.
7. `repeatedNote` hardcodes octave to `""` instead of `lastNote.octave` (line 205).
8. `noteToPitchClass` silently returns 0 for unknown notename via `?? 0` (line 74).
9. Magic number `0.0625` (1/16 bar) appears in lines 130, 142, 293, 311 without a named constant.

## Defects

None identified.

## 7. Tech Debt

1. Replace `var` with `let`/`const` throughout `open`
2. Fix typo "muic" to "music" in comment (line 31) `open`
3. Replace all loose equality (`== undefined`, `!= undefined`, `!= null`) with strict equality `open`
4. Replace `for...in` with `Object.entries` in `romanise()` `open`
5. Re-apply the fraction-denominator fix from commit `05e3d0b` (reverted in `451ee0e`); add a test `open`
6. ~~Parse failure should throw or return early instead of logging and continuing (lines 270-274)~~ — fixed in PR #107 `open`
7. `repeatedNote` should use `lastNote.octave` instead of hardcoded `""` (line 204) `open`
8. `noteToPitchClass` should throw or warn on unknown notename instead of silently returning 0 (line 76) `open`
9. Extract magic number `0.0625` to a named constant (lines 130, 142, 293, 311) `open`
10. ~~`console.error` on parse failure should be replaced with thrown error (line 271)~~ — fixed in PR #107 `open`
11. Wrap `semantics(result).parse()` in a try-catch that re-throws with "Lilypond semantic parse failed" to distinguish semantic evaluation failure from grammar match failure (line 315). `open`
12. Introduce named aliases for `Dictionary[][]` and `Range[][][]` in `LilypondData` to express choir/part indexing semantics (blocked on #105 and #106) `open`
13. `MusicCanvas.connectedCallback()` does not catch the throw from `processLilypond()`; a parse failure produces an unhandled promise rejection and a frozen loading spinner with no user feedback. Needs a try-catch with a user-visible error state on the canvas. **Resolved 2026-05-30:** Refactor. Reclassified from Bug — parse failure is not reachable under normal user interaction (static well-formed source). Theoretical symptom only; no user can trigger it. Retained as a defensive improvement. `open`
14. `scores[key]` is not guarded before iteration in `processLilypond()` (line 329); a missing voice key (e.g. from a variable name change in `spem.ly`) produces a context-free `TypeError` with no indication of which key was absent. `open`
15. `MusicCanvas` stores `dict`, `ranges`, `barCount`, and `frLocations` as four separate instance fields, but they are invariantly populated together from a single `processLilypond()` call. Collapsing them into a single `lilyData: LilypondData | null = null` field would make the uninitialised state explicit and prevent partial population. `open`
16. `draw() early returns` test in `canvas.test.ts` exercises the `!this.canvas` guard (element not in DOM) rather than the `ranges.length === 0` guard it names. The `ranges.length` guard is untested; fixing requires either DOM attachment with a drawing context or guard restructuring. `open`

17. `barCount` global is mutated before `detectFalseRelations` returns. At `lily.ts:386` the global `barCount` is written before `detectFalseRelations(activeNotes)` is called on line 387. If `detectFalseRelations` ever throws, the global reflects the current parse but `processLilypond()` will not return, leaving `MusicCanvas` instance fields stale while `MusicControls` (reading the global) sees the new value. Currently latent — `detectFalseRelations` does not throw today. Fix: move `barCount = localBarCount` to immediately before `return`. `open`
18. `detectFalseRelations` branch at lines 123-124 (note name changes but accidental stays same) is reachable but uncovered by tests. Probe confirmed the branch executes correctly; the gap is test coverage only. Add a Vitest case that covers this branch. `open`

19. Extend ranges immutability one collection level: `readonly ranges: ReadonlyMap<string, readonly Range[]>` on `LilypondData` (and the matching `MusicCanvas.ranges` field). #551 compiler-enforces the Range leaf fields; the Map and array levels remain convention-only. The documented deep-readonly blocker (canvas.test.ts mutating to exercise seek()'s defensive path) applies only to `notesByQuant`; `ranges` is never structurally mutated (the builder's local mutable Map remains assignable to the readonly view). Would also make mutable-alias annotations like the one removed from MusicCanvas.ts in #551's gate a compile error. From Vera 551-06 (2026-06-11); update the lily.ts immutability comment if taken. `open`

20. `getDuration` undefined-on-first-note branch is untested. When a note omits its duration before any `lastDuration` has been set (a `RelativeClause` whose first note carries no explicit duration), `getDuration` returns `undefined` and yields a `Note` with an `undefined` duration. The real `spem.ly` source always opens each block with an explicit duration, so the branch is latent, but it is uncovered by tests. Add a test that drives a leading durationless note and asserts the intended behaviour (throw, or inherit a defined default). Surfaced at the #170 Vera gate (around `lily.ts` lines 172-179), out of scope for #170. `open`

21. `lastNote`/`lastDuration` closure state has no reset between `RelativeClause` blocks (`lily.ts:185-191`). Across the single production parse this is latent because every voice block in `spem.ly` opens with an explicit duration, but a source edit (or a test snippet) whose first note omits a duration would silently inherit the prior block's value. Real but not broken: tech debt that does not clear the #484 bar on its own. The triggering risk is speculative on a fixed score, and the intended behaviour for a durationless leading note is undecided (see item 20), so "make it robust" has no defined target; a reset to `undefined` just swaps one latent failure for another. Therefore rr-only: it rides along with adjacent `lily.ts` work rather than earning its own ticket, and the real prerequisite is the design call in item 20 (decide the behaviour, pin it with a test), not a 2-line reset. (From Item #505, 2026-06-16; supersedes the false "resolved 2026-05-27" claim under Investigation 4, where the reset was never applied.) `open`

22. `activeNotes` 1/16 quantization drops sub-eighth onsets (`lily.ts:354-364`). `step` is an eighth note; the second note of a sub-eighth pair starts off-grid and registers at no 1/16 position, so it never enters `activeNotes` and is invisible to `detectFalseRelations`. `spem.ly` has 17 such notes, one an editorial `\ficta bes`. A false-relation highlight could be missed (cosmetic). Fix shape: register off-grid onsets at their true position, or use a finer grid. Confirmation/guard: a coarse-vs-fine comparison test over `spem.ly`. **Probe 2026-06-16:** no missed false-relation clashes on the current score; the one off-grid onset (II A Soprano `\ficta bes` at bar 130, beat 12/64) does not clash. (From Item #420, 2026-06-16.) `open`

## 8. Investigations

1. **Does `semantics(result).parse()` on a failed Ohm.js match throw or produce garbage?** `open`
   The code logs parse failure on line 271 but continues to call `semantics(result).parse()` on line 274. Ohm.js documentation says semantics require a successful match. Verify whether this throws an exception or produces undefined behavior.
   **Resolved 2026-05-29:** False positive. The current code checks `result.failed()` and throws before reaching `semantics(result).parse()`. A probe confirmed that calling `semantics(match).parse()` on a failed Ohm.js match throws a `TypeError` ('cannot apply Semantics to [match failed]') rather than producing garbage. All call sites in the codebase are properly guarded.
   **Verified 2026-06-16:** False Positive. Question 1 (is the finding real?): No. The throw-before-parse guard is still on `main` (`lily.ts:311-313`) and pinned by `lily.test.ts:94` ("processLilypond() throws on parse failure"). No defect. Item #502 closed.
   Item [#502](https://github.com/wainwright1000/spem-tools/issues/502) — (open — Todo) Investigate semantics(result).parse() behavior on failed Ohm.js match in lily.ts.

2. **Are there fraction denominators in the LilyPond source being silently ignored?** `open`
   The `fraction` semantic action ignored the denominator (`return parseInt(a.sourceString)`). Fixed in PR [#346](https://github.com/wainwmr/spem-player/pull/346) for ticket [#321](https://github.com/wainwmr/spem-player/issues/321): the action now correctly handles fractional multipliers (parses `a4*3/4` as 0.75). No fractions with denominators were found in the current LilyPond source, so the latent bug was pre-emptive.
   **Resolved 2026-05-29:** False positive. The fix in PR #346 is in place — the `fraction` action divides numerator by denominator. A source-wide search confirmed no `*N/M` duration multipliers exist in the current `.ly` files; only integer multipliers (e.g., `R\breve*14`) are present. All 16 `lily.test.ts` cases pass.
   **Verified 2026-06-16:** False Positive. Question 1 (is the finding real?): No. The `fraction` action still divides numerator by denominator (`lily.ts:237-244`). A fresh scan of `spem.ly` found 0 `*N/M` fractional multipliers (319 integer ones, e.g. `R\breve*14`, `r4*5`), so the denominator path is unexercised by the real source — the fix is pre-emptive. Item #503 closed.
   Item [#503](https://github.com/wainwright1000/spem-tools/issues/503) — (open — Todo) Investigate fraction denominator handling in lily.ts LilyPond parser.

3. **Fraction fix regression: commit `05e3d0b` was reverted in `451ee0e`** `open`
   The fix for fraction denominator parsing (commit `05e3d0b`) was accidentally reverted when PR #175 was merged. Re-applied in PR [#346](https://github.com/wainwmr/spem-player/pull/346); regression guard added to `refactor-lily.test.ts.md`.
   **Verified 2026-06-16:** confirmed in place. Question (regression guard present?): Yes. Two guard tests live in `lily.test.ts:59-69` (`3/4` -> 0.75 and `3` -> 3), and the parser divides numerator by denominator. Item #504 closed.
   - Item [#185](https://github.com/wainwright1000/spem-tools/issues/185) - (closed — completed) Fraction denominator fix (05e3d0b) was reverted in PR #175 (Spem, Todo)

   Item [#504](https://github.com/wainwright1000/spem-tools/issues/504) — (open — Todo) Verify fraction denominator fix regression guard in lily.ts.

4. **`lastNote` and `lastDuration` closure state leaks across parses on the reused semantics object.** `open`
   Probe confirmed: parsing `c1 d2` then `e` on the same semantics object causes the second note to inherit duration `2`. The actual `spem.ly` source does not trigger this because every `RelativeClause` block starts with an explicit duration, but the parser has hidden mutable state that could silently mis-parse if the source is edited or if custom snippets are used in tests.
   **Resolved 2026-05-27:** Refactor. Reset `lastNote` and `lastDuration` to `undefined` at the top of each `RelativeClause` semantic action. Item [#55](https://github.com/wainwright1000/spem-tools/issues/55).
   **CORRECTION 2026-06-16:** the line above describes the *recommended* fix, not work that landed. The reset was **never applied to `main`** — `git grep` finds no reset, and `lily.ts:185-191` (the `RelativeClause` action) has none. Item #55 was closed "completed" with an empty Result field while the code change never merged. Question 1 (real?): Yes — the hidden mutable closure state has no reset. Question 2 (broken on a reachable path?): No — production runs a single `processLilypond` parse, and all 40 voice blocks in `spem.ly` open with an explicit duration, so cross-voice inheritance never fires (the probe's two-separate-parses scenario is not reachable in production). Bucket: **Tech Debt (rr-only)** — latent. Remains an open refactor item below (reset, or block-scope `lastNote`/`lastDuration`); not board-ticketed. Item #505 closed.
   Item [#505](https://github.com/wainwright1000/spem-tools/issues/505) — (open — Todo) Investigate lastNote and lastDuration closure state in lily.ts.

5. **activeNotes quantization edge case in `detectFalseRelations`.** `open`
   `processLilypond` quantizes note positions to 1/16-bar steps (`step = 0.0625`) when populating `activeNotes`. Notes shorter than one step, or notes whose start/end fall between step boundaries, may be represented inaccurately. Verify whether this affects false-relation detection for the actual score.
   **Resolved 2026-06-16:** Tech Debt (rr-only). Question 1 (real?): Yes. Question 2 (broken on a reachable path?): not demonstrated.
   **Verified 2026-06-16:** Question 2 (broken on a reachable path?): No. A read-only probe (`probes/item420-quantization.cjs`) compared the production 1/16-bar `activeNotes` grid with a 1/64-bar grid and a ground-truth interval scan over `spem.ly`. It found one invisible sub-eighth onset (II A Soprano `\ficta bes` at bar 130, beat 12/64) but zero missed false-relation clashes: coarse, fine and unique ground-truth keys all match 56. The approximation is safe for the current score. The worst case remains cosmetic (no harm-floor). Action: update refactor item 22 to record the probe result. Item #420 can rest.
   Item [#420](https://github.com/wainwright1000/spem-tools/issues/420) — (closed — completed) Investigate activeNotes quantization edge case in lily.ts detectFalseRelations.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#568](https://github.com/wainwmr/spem-player/issues/568) — (Todo) Courtesy accidentals are silently dropped during LilyPond parsing
- [#321](https://github.com/wainwmr/spem-player/issues/321) — (closed — completed) Restore fraction denominator parsing. Fixed in PR [#346](https://github.com/wainwmr/spem-player/pull/346); two regression tests added.
- [#105](https://github.com/wainwmr/spem-player/issues/105) - (closed — completed) `dict` global in `lily.ts` has vague name and opaque nested-array type (Todo)
- [#106](https://github.com/wainwmr/spem-player/issues/106) - (closed — completed) `ranges` triple-nested array in `lily.ts` lacks semantic type (Todo)
- [#107](https://github.com/wainwmr/spem-player/issues/107) - (closed — completed) `processLilypond()` mutates global variables instead of returning parsed data — **fixed in PR for this commit**
- [#170](https://github.com/wainwmr/spem-player/issues/170) - (closed — completed) Protect against grammar/switch divergence in Duration parsing (Todo)
- [#176](https://github.com/wainwmr/spem-player/issues/176) - (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece (Todo)
- [#178](https://github.com/wainwmr/spem-player/issues/178) - (closed — completed) `processLilypond()` accumulates duplicate entries in `dict` on repeated calls — **resolved as side-effect of #107 fix**
- [#217](https://github.com/wainwmr/spem-player/issues/217) - (closed — not_planned) Split out Lilypond into separate repo (Todo)
- [#315](https://github.com/wainwmr/spem-player/issues/315) - (closed — completed) bar input clamps to 137 but valid maximum is 139 (In Progress) - fix in `lily.ts:340` and `MusicControls.ts:163`
- Item [#55](https://github.com/wainwright1000/spem-tools/issues/55) - (closed — completed) `lastNote` and `lastDuration` closure state (Spem, Todo)
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) - (closed — completed) `#(...)` lexification edge cases (Spem, Todo)
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) - (closed — completed) `barCount` uses `Math.floor(barCount) - 1` in `processLilypond` — the `-1` subtraction was removed in board ticket [#315](https://github.com/wainwmr/spem-player/issues/315) (Spem, Todo)
- Item [#139](https://github.com/wainwright1000/spem-tools/issues/139) - (closed — completed) `processLilypond` takes ~2.3s in full Vitest suite vs 0.7s isolated (Spem, Todo)
- Item [#230](https://github.com/wainwright1000/spem-tools/issues/230) — (closed — completed) Post-#107: surface parse errors to user + complete barCount migration. Two findings filed as board tickets [#414](https://github.com/wainwmr/spem-player/issues/414) and [#415](https://github.com/wainwmr/spem-player/issues/415); one refactor item retained.
- Item [#420](https://github.com/wainwright1000/spem-tools/issues/420) — (closed — completed) Investigate activeNotes quantization edge case in lily.ts detectFalseRelations.
- Item [#502](https://github.com/wainwright1000/spem-tools/issues/502) — (Todo) Investigate semantics(result).parse() behavior on failed Ohm.js match in lily.ts.
- Item [#503](https://github.com/wainwright1000/spem-tools/issues/503) — (Todo) Investigate fraction denominator handling in lily.ts LilyPond parser.
- Item [#504](https://github.com/wainwright1000/spem-tools/issues/504) — (Todo) Verify fraction denominator fix regression guard in lily.ts.
- Item [#505](https://github.com/wainwright1000/spem-tools/issues/505) — (Todo) Investigate lastNote and lastDuration closure state in lily.ts.
