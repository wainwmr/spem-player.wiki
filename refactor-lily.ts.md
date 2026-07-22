<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-07-13 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-13 16:10 UTC
- **Updated:** 2026-06-30 (post-merge #700, 59dd7cc: items 24/25 resolved; items 700-01 to 700-06 added)
- **Updated:** 2026-07-13 (post-merge #693/#703, 7ad3a8b: items 20/27/16 resolved; romanise/noteToPitchClass dropped in the move; file relocated to packages/scores/src/lily/lily.ts)
- **Commit:** 7ad3a8b
- **Scope:** packages/scores/src/lily/lily.ts (relocated from packages/pwa/src/ts/lily.ts by #693)
- **Target file hash:** 2caa91073a0fcb13138b175dc74735698e5aef5d0f19ee7ee169a534f9b0afb0
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 27
- Investigations: 1
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-17
- bh fast-path re-confirm: 2026-06-24 (TELE) — byte-identical to 06-22 (target hash unchanged); 2 reviewers (type-design + silent-failure) re-run, both productive, 0 false all-clears, no #359 stall; both blind-rediscovered the documented items -> 0 new findings, 0 defects; #1043 verified still open; item 17 sharpened (fail-loud-assert suggestion)
- bh3 perf-lens pass: 2026-06-19 (CLAUDE) — surfaced one Q5 biggie candidate (build-time precompute, item 20, pending a design call); 0 new tickets
- performance-reviewer trial pass: 2026-07-04 (VERA) — re-surfaced item 20 with measurements (667 ms cold parse; ~30-40 KB gzip of the entry bundle); no new findings
- bh3 widened-hunt pass: 2026-06-22 (VERA, dogfood) — design lens + 5 toolkit reviewers (has-vera); +7 RR-TD (items 21-27), +2 Investigations (#1043 noteToPitchClass orphaned, #1044 parse-operation result-type vs #644); corrected items 6/7 (reached-but-inert) and 13 (branch mis-described); 0 defects, 0 new tickets (item 20 already #693)

## 1. File-level summary

`packages/scores/src/lily/lily.ts` is the LilyPond parser module, relocated from `packages/pwa/src/ts/lily.ts` by [#693](https://github.com/wainwmr/spem-player/issues/693) (PR [#804](https://github.com/wainwmr/spem-player/pull/804), merge commit 7ad3a8b). It uses Ohm.js grammar semantics to parse `spem.ly` into the data structures returned by `processLilypond(source)`: `notesByQuant` (sparse map of notes by position), `ranges` (singing sections per choir/part), `barCount` (total bars), and `frLocations` (false-relation hotspot locations). `scores` (raw AST per choir/part) remains a module-level variable. The parse now runs once at build time (`packages/scores/build/buildLilyData.ts`, via tsx) and the result ships as the committed `packages/scores/src/lily/lilyData.json`; `serialise.ts` provides the plain-JSON projection (`serialise`) and the validating loader (`loadLilyData`). The dead `romanise()` and `noteToPitchClass()` helpers were dropped in the move ([#703](https://github.com/wainwmr/spem-player/issues/703)'s approved disposition).

**Consumption path:** the pwa no longer parses at runtime. `packages/pwa/src/ts/lilyData.ts` imports `lilyData.json` via the `@scores` alias and exports `lilyData = loadLilyData(raw)` plus `barCount` as a plain const (replacing the old module-level HACK export). `MusicCanvas.ts` imports `lilyData` from `./lilyData`; `config.ts` imports `choirNames`/`parts` from `@scores/lily/structure`. Parser/grammar tests moved to `packages/scores/test/` (`lily.test.ts`, `lily-precompute.test.ts`); the pwa keeps `lily-types.test.ts` (type guards) and `bundle-composition.test.ts` (guards Ohm out of the pwa bundle).

**File size:** 393 lines (was 407).

## 2. Code character

- Complex parser with Ohm.js semantic actions.
- `processLilypond()` returns `LilypondData` (`notesByQuant`, `ranges`, `barCount`, `frLocations`); `scores` and `semantics` remain module-level.
- `barCount` no longer a module-level export (#693): a returned `LilypondData` field, re-exported by the pwa as a plain const from the loaded data.
- Closure state inside `setupLilypondParser()` (`lastNote`, `lastDuration`).
- Scattered `var` usage throughout.
- Active history: 36 commits, last modified 2026-05-22.

## 3. Markers and attack vectors

### Markers

- **HACK** (line ~235): fraction denominator handling in `durationScaled`/`fraction`.
- **HACK** (`barCount` export): resolved by #693; the global is gone and `barCount` is a plain pwa const from the loaded data.

### Attack vectors

- `lastNote`/`lastDuration` closure state is invisible to callers.
- Fraction parsing is fixed on `main` but the HACK comment remains.
- Parse failure throws; no garbage semantics call follows.
- `barCount` global mutation: resolved by #693 (no global remains).

## 4. Test coverage

Run 2026-06-13 with `cd packages/pwa && npx vitest run --coverage src/test/lily.test.ts`:

- `lily.ts`: 98.82% statements, 87.83% branch, 100% functions, 98.7% lines.
- Uncovered lines: 123-124 (`detectFalseRelations` edge case where note name changes but accidental does not).

New tests added 2026-05-22 (PR #107):

- `processLilypond() returns a result object with notesByQuant, ranges, barCount, frLocations`.
- `processLilypond() is idempotent — repeated calls give same dict length`.

### Categorisation

- Must:
  - Parse error path (lines 310-313).
- Should:
  - `detectFalseRelations` edge case where note name changes but accidental does not (lines 123-124).
  - Fraction behaviour with non-trivial denominators.
- Skip:
  - (None. The `romanise()` and `noteToPitchClass()` entries were dropped on
    2026-07-13: both functions were deleted in the #693 move, so there is no
    longer any coverage decision to record for them.)
- Fixed:
  - `processLilypond()` duplicate entry behaviour on repeated calls — resolved by #107.

## 5. Call frequency

`processLilypond(source)` runs once at build time, called by `packages/scores/build/buildLilyData.ts` (via `pnpm build:lilydata`), and from the scores test suite (`lily.test.ts`, `spem.test.ts`, `lily-precompute.test.ts`). The runtime no longer calls it: the pwa loads the emitted `lilyData.json` at module init (`packages/pwa/src/ts/lilyData.ts`).

**Module-level caching (PR [#376](https://github.com/wainwmr/spem-player/issues/376)): superseded by #693.** The `lilypondCache` described in earlier revisions of this report was removed with the runtime parse; a single build-time call needs no cache, and `exportedForTesting.resetLilypondCache()` went with it.

### Import sites

- `packages/scores/build/buildLilyData.ts`: imports `processLilypond` and `serialise`.
- `packages/pwa/src/ts/lilyData.ts`: imports `loadLilyData` / `PlainLilypondData` from `@scores/lily/serialise` and `lilyData.json`; exports `lilyData` and `barCount`.
- `MusicCanvas.ts`: imports `lilyData` from `./lilyData` and the `LilypondData` type from `@scores/lily/lily`.
- `config.ts`: imports `choirNames` / `parts` from `@scores/lily/structure`.
- `canvas.test.ts`: imports `barCount as lilyBarCount` from `../ts/lilyData`; `Duration`, `Note` from `@scores/lily/music-classes`.
- `controls.test.ts`: imports `barCount` from `../ts/lilyData`.
- scores tests (`lily.test.ts`, `spem.test.ts`): import `processLilypond`, `detectFalseRelations`, `exportedForTesting` from `../src/lily/lily`.

## 6. Static analysis findings

1. Multiple `var` usages instead of `let`/`const` (lines 29, 35, 37, 38, 53, 54, 55, 56, 170, 172, 173, 177, 187, 213, 220, 221, 235, 284, 289, 291, 294, 326, 329, 331, 333, 336, 350, 386).
2. Typo in comment line 28: `// a dictionary to hold the muic in the lilypond input file` - "muic" should be "music".
3. Loose equality checks throughout:
   - Line 174: `d == undefined` in `getDuration()`.
   - Line 187: `v[0] != undefined` in `RelativeClause`.
   - Line 301: `dict[pos] == undefined` (no longer present; replaced by Map in #107).
   - Line 306: `comp.duration != null`.
   - Line 322: `from != undefined`.
   - Line 327: `comp.duration != null`.
   - Line 331: `from != undefined`.
4. `for...in` loop line 55 over `lookup` object keys. While safe for this plain object, `Object.entries` would be clearer.
5. HACK comment line 237 documents that fraction denominators are ignored. The fix is on `main` (`lily.ts:237-244`); the comment is stale.
6. Parse failure (lines 310-313) throws an error; the stale comment about `console.error` is outdated.
7. `repeatedNote` hardcodes octave to `""` instead of `lastNote.octave` (line 205).
8. `noteToPitchClass` silently returns 0 for unknown notename via `?? 0` (line 74).
9. Magic number `0.0625` (1/16 bar) appears in lines 130, 142, 293, 311, 335 without a named constant.
10. `barCount` global is mutated before `detectFalseRelations` returns (line 386 vs line 387). If `detectFalseRelations` ever throws, the global reflects the current parse but `processLilypond()` will not return.
11. `detectFalseRelations` branch at lines 123-124 (note name changes but accidental stays same) is reachable but uncovered by tests.
12. `getDuration` undefined-on-first-note branch is untested. When a note omits its duration before any `lastDuration` has been set, `getDuration` returns `undefined` and yields a `Note` with an `undefined` duration.
13. `lastNote`/`lastDuration` closure state has no reset between `RelativeClause` blocks (`lily.ts:185-191`). Across the single production parse this is latent because every voice block in `spem.ly` opens with an explicit duration.
14. `activeNotes` 1/16 quantization drops sub-eighth onsets (`lily.ts:354-364`). `step` is an eighth note; the second note of a sub-eighth pair starts off-grid and registers at no 1/16 position, so it never enters `activeNotes` and is invisible to `detectFalseRelations`. Probe confirmed no missed false-relation clashes on the current score.

## Defects

None identified.

## 7. Tech Debt

Most items below are **RR-only Tech Debt** under BT-v2: real, not broken on a reachable path, and not worth a standalone ticket individually. They are grouped into coherent units that could be ticketed together if the team wants to prioritise `lily.ts` hygiene.

### Style / clarity bundle (RR-only individually; ticketable as a coherent unit)

#### 1. Replace `var` with `let`/`const` throughout `open`

**Location:** Lines 49, 62, 149, 152, 155, 202, 216, 312, 315, 317, 319, 322, re-derived 2026-07-13 against the relocated file `packages/scores/src/lily/lily.ts` (merge commit 7ad3a8b). The previous list indexed the deleted `packages/pwa/src/ts/lily.ts`; the `romanise()`-internal instances went with the function.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q6-qualifying in aggregate (removes one variable-declaration regime), but each change is a one-line substitution and not worth a standalone ticket.

#### 2. Fix typo "muic" to "music" in comment (line 28) `open`

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying (clear comment), but a one-line fix.

#### 3. Replace loose equality with strict equality `open`

**Location:** Lines 174 (`d == undefined`), 187 (`v[0] != undefined`), 306 (`comp.duration != null`), 322 (`from != undefined`), 327 (`comp.duration != null`), 331 (`from != undefined`).

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying in aggregate (removes a specific class of silent-coercion hazards), but several checks intentionally distinguish `null`/`undefined` and the refactor is low value on its own.

#### 4. Replace `for...in` with `Object.entries` in `romanise()` `RESOLVED`

**Location:** Lines 55-60.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q6-qualifying (clearer iteration), trivial.

**Status:** RESOLVED (moot) 2026-07-13: `romanise()` was deleted in the #693 move (see item 21); nothing left to refactor.

#### 5. Extract magic number `0.0625` to a named constant `open`

**Location:** Lines 130, 142, 335 and the `to` offsets at lines 130, 142 (inside `detectFalseRelations`).

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q6-qualifying in aggregate, trivial.

### Defensive-improvements bundle (ticketable as a coherent unit)

#### 6. `repeatedNote` should use `lastNote.octave` instead of hardcoded `""` (line 205) `open`

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 7–9). Q7-qualifying (removes a specific way the parser silently produces wrong pitch data if `q`/repeated-note syntax is ever used), but no `q` token occurs in the current `spem.ly`, so the path is not reachable today.

**Correction (2026-06-22, VERA):** the "not reachable today" claim is wrong. silent-failure-hunter found a real repeated-note token at `spem.ly` line 1937 (`| r2 e2 e e4 4` — the trailing bare `4` parses as `repeatedNote`), so the hardcoded `""` octave **is** produced on the production path. It is **inert**, not unreachable: `grep '\.octave'` finds no consumer outside `music-classes.ts` `Note.toString` (debug-only); `noteToPitchClass`, `detectFalseRelations`, and `processLilypond` never read octave. So the finding stays Tech Debt (real, reached-but-inert), not a defect — but the rationale is "inert", not "unreachable".

**Re-verified 2026-07-05 (#1206 candidate 5, verification queue):** confirmed inert, and stronger — the hardcoded `""` is the **correct** octave for a repeated note in `\relative` mode. A repeat applies zero octave adjustment relative to the reference pitch, so inheriting `lastNote.octave` (which may carry the previous note's own `'`/`,` shift) would *double-apply* that shift and be the actual defect. So the "should use `lastNote.octave`" title is itself a false lead; `""` is right. No change warranted. Item [#1206](https://github.com/wainwright1000/spem-tools/issues/1206) closed.

#### 7. `noteToPitchClass` should throw or warn on unknown notename instead of silently returning 0 (line 74) `RESOLVED`

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 6, 8–9). Q7-qualifying (fail-fast instead of silent 0), but the current source never produces unknown notenames.

**Status:** RESOLVED (moot) 2026-07-13: `noteToPitchClass` was dropped in the #693 move ([#703](https://github.com/wainwmr/spem-player/issues/703)'s approved disposition, merge commit 7ad3a8b); `git grep noteToPitchClass origin/main` returns nothing.

#### 8. Wrap `semantics(result).parse()` in a try-catch that re-throws with "Lilypond semantic parse failed" `open`

**Location:** Line 315.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 6–7, 9). Q7-qualifying (distinguishes grammar failure from semantic failure), but the current grammar match already guards against the only known failure mode.

#### 9. `scores[key]` is not guarded before iteration in `processLilypond()` (line 329) `open`

A missing voice key (e.g. from a variable name change in `spem.ly`) produces a context-free `TypeError` with no indication of which key was absent.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 6–8). Q7-qualifying (better error message), but the current source never produces a missing key.

### Type-safety / data-shape bundle (ticketable as a coherent unit)

**Resolved by [#652](https://github.com/wainwmr/spem-player/issues/652)** (PR [#737](https://github.com/wainwmr/spem-player/pull/737), commit aa6457b; items 10-12 below).

#### 10. Introduce named aliases for the collection shapes in `LilypondData` `RESOLVED`

**Location:** `LilypondData` type definition, lines 306-326.

**Status:** RESOLVED by [#652](https://github.com/wainwmr/spem-player/issues/652) (PR [#737](https://github.com/wainwmr/spem-player/pull/737), commit aa6457b). `LilypondData` now uses `NotesByQuant = ReadonlyMap<number, readonly NoteEntry[]>` and `SingingRanges = ReadonlyMap<string, readonly Range[]>`. The aliases express the choir/part indexing semantics at the type level and make the readonly contract explicit.

#### 11. Collapse `MusicCanvas`'s four parsed-data instance fields into one `lilyData` field `RESOLVED`

**Location:** `packages/pwa/src/ts/MusicCanvas.ts`.

**Status:** RESOLVED by [#652](https://github.com/wainwmr/spem-player/issues/652) (PR [#737](https://github.com/wainwmr/spem-player/pull/737), commit aa6457b). `MusicCanvas` now stores a single `lilyData: LilypondData | null` field, populated by one `processLilypond()` call in `#init()`. All consumers destructure from `this.lilyData` and guard on null at entry points. The uninitialised state is now explicit and partial population is impossible.

#### 12. Extend `ranges` immutability one collection level `RESOLVED`

**Location:** `LilypondData` type definition and `processLilypond()`.

**Status:** RESOLVED by [#652](https://github.com/wainwmr/spem-player/issues/652) (PR [#737](https://github.com/wainwmr/spem-player/pull/737), commit aa6457b). `LilypondData.ranges` is now typed `SingingRanges = ReadonlyMap<string, readonly Range[]>`; `Range` leaves were already readonly (since #551), and the Map and array levels are now compiler-enforced readonly. `processLilypond()` also freezes the `ranges` and `notesByQuant` arrays at runtime so the shared cache cannot be mutated.

### Test-coverage bundle (ticketable as a coherent unit)

#### 13. `detectFalseRelations` branch at lines 123-124 is uncovered `open`

The branch is reachable but not exercised by tests.

**Correction (2026-06-22, VERA, via pr-test-analyzer):** the earlier description ("note name changes but accidental stays the same") mis-states the branch. The guard at 119-122 fires when `existing.notename !== note.n.notename` **OR** `existing.accidental !== note.n.accidental`; the 123-124 path is the **push-and-replace** when a key stays *involved* across positions while its own identity changes (e.g. a part sings `bes` then `b` at the next 1/16 slot while still clashing). The "merges consecutive positions" test holds both equal, so it exercises the `else` extend (132-133), never 123-124. The untested regression is a lost/merged false-relation span on a mid-clash pitch change. Two adjacent flush paths (145-148 absent-from-involved; 151-157 part-absent) are likewise untested. Bundles with items 14-15.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 14–15). Q7-qualifying (pins a specific branch), small.

#### 14. `getDuration` undefined-on-first-note branch is untested `open`

When a note omits its duration before any `lastDuration` has been set, `getDuration` returns `undefined` and yields a `Note` with an `undefined` duration. The real `spem.ly` source always opens each block with an explicit duration, so the branch is latent.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 13, 15). Q7-qualifying (pins durationless-leading-note behaviour), but the intended behaviour is undecided.

#### 15. `draw() early returns` test exercised the wrong guard `RESOLVED`

**Location:** `packages/pwa/src/test/canvas.test.ts`.

**Status:** RESOLVED by [#652](https://github.com/wainwmr/spem-player/issues/652) (PR [#737](https://github.com/wainwmr/spem-player/pull/737), commit aa6457b). The test is renamed to name the `!this.canvas` guard it actually covers, and a sibling test now exercises the new `lilyData == null` guard (and the `notesByQuant.size === 0` empty-parse short-circuit).

### State-coupling items (RR-only)

#### 16. `barCount` global is mutated before `detectFalseRelations` returns (line 386) `RESOLVED`

If `detectFalseRelations` ever throws, the global reflects the current parse but `processLilypond()` will not return, leaving `MusicCanvas` instance fields stale while `MusicControls` (reading the global) sees the new value. Currently latent — `detectFalseRelations` does not throw today.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying (atomicity hazard), but the throw path is not reachable and the global export is already scheduled for removal as part of the `barCount` migration.

**Status:** RESOLVED by [#693](https://github.com/wainwmr/spem-player/issues/693) (merge commit 7ad3a8b). The module-level `barCount` global is gone: `barCount` is a returned `LilypondData` field, and the pwa re-exports it as a plain const from the loaded data (`packages/pwa/src/ts/lilyData.ts`). There is no longer a global to mutate out of order.

#### 17. `lastNote`/`lastDuration` closure state has no reset between `RelativeClause` blocks (`lily.ts:185-191`) `open`

Across the single production parse this is latent because every voice block in `spem.ly` opens with an explicit duration, but a source edit (or a test snippet) whose first note omits a duration would silently inherit the prior block's value. The intended behaviour for a durationless leading note is undecided (see item 14).

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q7-qualifying only after item 14 pins the intended behaviour; a reset without that design call swaps one latent failure for another.

**Hardening (2026-06-24, TELE):** both reviewers independently flagged that the authoring invariant — a part's first component must carry an explicit duration — is enforced nowhere (`var lastDuration: Duration` is uninitialised), so a future `spem.ly` edit breaking it would propagate `undefined` -> `NaN` into `pos` silently. A cheap, design-call-free improvement is a fail-loud assert/comment at `getDuration` (`lily.ts:172-180`) that throws if `lastDuration` is consulted while unset, making the invariant explicit and loud rather than silent. (Independent of item 14's design call.)

**Ticket [#844](https://github.com/wainwmr/spem-player/issues/844) closed to this item (2026-07-15, retro-triage).** The #758 Vera gate re-found this cluster as four facets: the lying non-optional declarations (`lily.ts:152`), the silent zero-length note from an unset carry, the cross-block leak (this item), and the `*N` multiplier riding the carried `Duration`. Cold `defect-verifier` ruled refactor — all four facets real, and a token-level simulation over `spem.ly` (9,313 notes, all 40 `\relative` blocks) found zero trigger occurrences. Cold `smell-weigher` ruled qualifying-but-ride-along (Q7, area-weighted as build tooling; roughly 15 product lines plus 40 test lines, riding with adjacent Lily work). The closed ticket's body keeps the best statement of the combined fix (facets 1 to 3 as one change: honest optional declarations, `getDuration` throws, per-block reset here, consumer guards become throws) and of the structural alternative (fold the carry over the component list once, roughly 60 to 100 lines, making the invariant unforgettable for future grammar growth). Two decisions it preserves: the multiplier-carry semantics (facet 4) need establishing against LilyPond's actual behaviour before changing, and they apply to `note`, `rest` and `repeatedNote` alike; and #758's carve-out of `getDuration`'s undefined branch was right for that diff but must not survive into the follow-up.

#### 18. `activeNotes` 1/16 quantization drops sub-eighth onsets (`lily.ts:354-364`) `open`

`step` is an eighth note; the second note of a sub-eighth pair starts off-grid and registers at no 1/16 position, so it never enters `activeNotes` and is invisible to `detectFalseRelations`. `spem.ly` has 17 such notes, one an editorial `\ficta bes`. A false-relation highlight could be missed (cosmetic). Probe confirmed no missed false-relation clashes on the current score.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Q5/Q7 in principle, but the probe showed no missed clash and no user-facing defect; a finer grid would add complexity without a demonstrable benefit on the current score.

#### 19. `MusicCanvas.connectedCallback()` does not catch the throw from `processLilypond()` `open`

A parse failure throws inside `processLilypond()`; the rejection is unhandled, `MusicCanvas.lilyData` stays `null`, and the canvas leaves a frozen "Loading…" screen with no user-facing error. Not reachable in normal use (the bundled `spem.ly` always parses), so RR-only. Pre-existing, not introduced by [#652](https://github.com/wainwmr/spem-player/issues/652); the new `lilyData == null` guard simply makes the failure mode explicit.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Previously reclassified from Bug by the 2026-05-30 note; confirmed under BT-v2. Q7-qualifying (user-visible error state), but the trigger path is not reachable.

### Performance (2026-06-19 perf-lens pass — biggie candidate, pending a design call)

#### 20. Precompute the LilyPond parse at build time `RESOLVED`

`processLilypond()` parses `spem.ly` with Ohm at runtime (~500-700 ms, blocking, in `MusicCanvas.#init()` at cold load). The module-level cache (#376) only spares repeats within a process — every fresh page load re-parses. But the input is **static** and the output **invariant** (the cache comment at `lily.ts:283` says so): `spem.ly` is the fixed score, so the runtime parse re-derives a build-time constant on every cold load.

Precomputing at build (parse `spem.ly` -> ship `lilyData.json` -> import/fetch it) would remove the ~500-700 ms from cold load and could drop the Ohm runtime + grammar bundle from production. **Q5 Performance** (load time + bundle size); the static-input / invariant-output framing makes the waste deterministic, not speculative — the same class as the #649 idle-redraw win, but at load time.

**Evidence strengthened (2026-07-04, performance-reviewer trial, VERA):** measured rather than inferred from the in-file comment — cold parse 667 ms, two cold calls 1153 ms (`npx vitest run src/test/lily.test.ts --reporter=verbose`). The same root cause also costs first-load bytes: the entry chunk statically includes ohm-js (95.7 KB raw / 24.6 KB gzip), the grammar recipe (11.8 KB raw), and the raw `spem.ly` text (67.7 KB raw / 15.6 KB gzip) — order 30-40 KB of the 61 KB gzip entry bundle — all solely to derive build-time-constant data (verified in `dist/assets/index-*.js`: `makeRecipe` and the literal score text are present; the only dynamic import in `src/ts` is the SVG score in MusicScore.ts). One build-time-precompute change removes both the ~600 ms cold parse and the parser-plus-text bundle weight.

Not filed: it is an architectural change (build step, data format, runtime load path, the `barCount` / `Config` plumbing, and it touches `buildScores.mjs`) that warrants a design call, and the cold-load UX impact is unmeasured (needs a Playwright / DevTools trace on the deployed app). Surfaced as a biggie candidate 2026-06-19 (CLAUDE).

**Filed 2026-06-22 as [#693](https://github.com/wainwmr/spem-player/issues/693)** (tech debt, Area Lily; `question` to Mark for the architecture call). The under-filed-#484 sweep first parked this; a confirming measurement (~500 ms cold parse) settled the cost, and it was filed as a question ticket carrying the design decision to Mark.

**Status:** RESOLVED by [#693](https://github.com/wainwmr/spem-player/issues/693) (PR [#804](https://github.com/wainwmr/spem-player/pull/804), merge commit 7ad3a8b). The parse moved to build time in `@spem/scores` as proposed: `buildLilyData.ts` parses `spem.ly` via tsx and writes the committed `lilyData.json`; the pwa loads it once at module init (a ~15 ms JSON parse replacing the ~500-700 ms Ohm parse), and ohm-js plus the grammar left the pwa runtime bundle (guarded by `bundle-composition.test.ts`).

### Widened-hunt findings (2026-06-22 design + toolkit lenses, VERA) `RR-only`

The 2026-06-22 hunt re-ran with the widened method (design lens + the five pr-review-toolkit reviewers under `has-vera`). All items below are real, not broken on the static-score path, and RR-only individually. They could bundle into a `lily.ts` typing/hygiene unit (items 22, 24, 25, 26 share the parser-typing theme).

#### 21. `romanise()` is production-dead (test-only) `RESOLVED`

**Location:** Lines 37-62 (+ `exportedForTesting` line 399).

`romanise()` has no production consumer — a repo-wide grep finds only its definition and `lily.test.ts`. It is kept alive by the test import, so knip (exit 0) and 100% function coverage both miss it. Q6 Simplify (delete ~26 lines + its test). Routed RR-TD; bundle candidate with Item [#1043](https://github.com/wainwright1000/spem-tools/issues/1043) (`noteToPitchClass`, also test-only). Deleting it would also retire the `var`/`for...in` items (1, 4) that live inside it.

**Status:** RESOLVED by [#703](https://github.com/wainwmr/spem-player/issues/703) (folded into PR [#804](https://github.com/wainwmr/spem-player/pull/804), merge commit 7ad3a8b). `romanise()` was deleted in the move to `@spem/scores`; `git grep romanise origin/main` returns nothing. The `for...in` item (4) that lived inside it went with it; the wider `var` item (1) stays open (`var scores` and others remain).

#### 22. `NoteEntry` and `ActiveNote` are structurally identical types `open`

**Location:** Lines 11-17.

Both are `{c,p,n:Note}`. Structural typing makes the two names express a distinction the compiler cannot enforce; either could flow where the other is expected. Q6/Q7. Rides with [#652](https://github.com/wainwmr/spem-player/issues/652) (LilypondData typing). Collapse to one type or add a discriminant.

#### 23. `detectFalseRelations` duplicates the FRlocation literal `open`

**Location:** Lines 124-131 and 136-143 build the identical `{c,p,notename,accidental,from:pos,to:pos+0.0625}`; the magic `0.0625` appears at 130/133/143.

Extract `makeLoc(note, pos)`; collapses ~6 duplicated lines and reduces the `0.0625` sites (sharpens item 5). Q6. RR-TD.

#### 24. `RelativeClause` returns `scores[v]` with an array key (dead/wrong return) `RESOLVED`

**Location:** Line 190 (`return scores[v]`); `v` is the array from `_iter`.

**Status:** RESOLVED by [#700](https://github.com/wainwmr/spem-player/issues/700) (PR [#741](https://github.com/wainwmr/spem-player/pull/741), commit 59dd7cc). The return was changed to `scores[v[0]]`, using the string key. The return value is still discarded by `processLilypond` (which reads `scores` directly), so the change is behaviourally inert but no longer coerces an array key.

#### 25. Type the `parse` operation result and remove the `this` double-cast `RESOLVED`

**Location:** `addOperation("parse", {...})` lines 182-251; `this as unknown as ohm.Node` at line 238.

**Status:** RESOLVED by [#700](https://github.com/wainwmr/spem-player/issues/700) (PR [#741](https://github.com/wainwmr/spem-player/pull/741), commit 59dd7cc). `setupLilypondParser()` now returns `LilypondSemantics`; the operation is declared as `addOperation<ParseValue>("parse", {...})` where `ParseValue` is a union of the scalar/vector return shapes. The `fraction` action dropped the `this as unknown as ohm.Node` cast. Call sites now route through `parseMatch(match)`, which returns `ParseValue`; per-rule arity and `this` typing are compile-checked by the generated `LilypondActionDict<ParseValue>`.

**Residual:** the `ParseValue` union still contains `any`-shaped escapes because `ohm.Node` is `[index:string]: any`; the casts are individually sound but the type does not fully eliminate them. See items 700-03 / 700-04 below.

#### 26. `from <= to` interval invariant unexpressed on `Range` / `FRlocation` `open`

**Location:** Lines 19-26 (`FRlocation`), 256-259 (`Range`).

Both carry an ordering invariant (`from = pos`, `to = pos + 0.0625`) that no type enforces. Beyond [#652](https://github.com/wainwmr/spem-player/issues/652) (which covers deep-readonly on `Range`, not ordering). A shared interval type with a smart-constructor would guard both. Q7. RR-TD.

#### 27. `readonly`-fields comment block is stale post-#598 `RESOLVED`

**Location:** Lines 267-275.

The comment claims `canvas.test.ts` mutates `LilypondData.notesByQuant` to exercise `seek()`'s defensive path. Post-#598 that is false: the test mutates the `MusicCanvas` instance field, and `canvas.test.ts:369` records "seek no longer reads notesByQuant (#598)". A maintainer trusting it would preserve a non-readonly Map for a test that no longer exists. Q7 (misleading comment). Minor adjuncts: the unverifiable "~500-700 ms" in the cache comment (283-288) and "index of the last bar" (295) imprecision. RR-TD.

**Status:** RESOLVED (folded into [#693](https://github.com/wainwmr/spem-player/issues/693), merge commit 7ad3a8b). The comment block was rewritten in the reshape: the stale `canvas.test.ts` claim and the cache timing comment are gone, and the surviving comments describe the type-level versus runtime-freeze split accurately (`packages/scores/src/lily/lily.ts:259-282`).

### Vera-gate #700 follow-ups (deferred from cycle 1, Item #1054)

These findings were surfaced during the Vera gate on [#700](https://github.com/wainwmr/spem-player/issues/700) and left as RR-TD; they are not introduced by the PR but are the residual work the PR deliberately did not do.

#### 700-01. The anti-regression test does not pin `ParseValue`

**Location:** `packages/pwa/src/test/lily.test.ts`.

The new test guards against a future `any`-regression by asserting the parse result is not `any`, but it does not positively pin that `parseMatch(m)` returns `ParseValue`. Tighten it with `expectTypeOf(parseMatch(m)).toEqualTypeOf<ParseValue>()` and migrate the two `fraction` tests (`lily.test.ts:64,70`) off the untyped `semantics().parse()` path onto `parseMatch`.

#### 700-02. `parseMatch()` return type is imprecise for the root

**Location:** `packages/pwa/src/ts/lily.ts`, `parseMatch(match: ohm.MatchResult): ParseValue`.

`parseMatch` types the root as `ParseValue`, but the root of a successful match returns `ParseValue[]` (the `music` action returns an array of components). The honest return type is `ParseValue | ParseValue[]` (or `void`, since the return is discarded by the only caller). The current type is not wrong at call sites but is misleading about the root shape.

#### 700-03 / 700-04. `ParseValue` union + `as` casts relocate `any`, not remove it

**Location:** `packages/pwa/src/ts/lily.ts`, the `ParseValue` union and the semantic actions that cast child nodes.

`ohm.Node` is typed with `[index:string]: any`, so the `ParseValue` union and the `as` / `as unknown as` casts do not eliminate `any`; they move it around. The casts are individually sound against the grammar, but the type system does not prove that. The fuller fix is per-rule return typing so that each action's `this` and children are narrowed to the concrete node type, removing the need for casts. This is a larger typing pass, not a local cleanup.

#### 700-06. `RelativeClause` dead return can be removed

**Location:** `packages/pwa/src/ts/lily.ts`, `RelativeClause` action.

The `RelativeClause` action returns `scores[v[0]]`, but that return value is discarded by `processLilypond` (it reads `scores` directly). The action can be reduced to an optional `return;` or no return at all. Behaviourally inert; Q6 Simplify. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight build-tooling; Ticket: Tech Debt, filed as [#895](https://github.com/wainwmr/spem-player/issues/895).

## 8. Investigations

Opened by the 2026-06-22 widened-hunt design/type lenses (VERA):

- Item [#1043](https://github.com/wainwright1000/spem-tools/issues/1043) — (closed — completed) `noteToPitchClass()` is orphaned (no production consumer; `detectFalseRelations` uses notename+accidental string comparison, not pitch class). Decide wire-into-FR vs delete; needs Mark's intent. Bundle candidate with item 21 (`romanise` dead).
- Item [#1044](https://github.com/wainwright1000/spem-tools/issues/1044) — (closed — completed) verify the `parse` Ohm operation's result-type safety gap (call sites `duration.parse()[0]` etc. effectively `any`). Must be confirmed **distinct from closed [#644](https://github.com/wainwmr/spem-player/issues/644)** (which was action *arity*, already type-checked — see False Positive F3) before any ticket; a `tsc` probe settles it.

  **Resolved 2026-06-30:** Ticket [#700](https://github.com/wainwmr/spem-player/issues/700) merged (PR [#741](https://github.com/wainwmr/spem-player/pull/741), commit 59dd7cc). The parse operation is now typed with `ParseValue`; residual gaps are recorded as items 700-01 to 700-06.

See False Positives and Resolved for closed investigations.

## False Positives

### F1. `semantics(result).parse()` on a failed Ohm.js match throws or produces garbage (was Investigation 1)

The code checks `result.failed()` and throws before reaching `semantics(result).parse()` (`lily.ts:310-313`). A probe confirmed that calling `semantics(match).parse()` on a failed match throws a `TypeError`; the production path never does so. All call sites are properly guarded. Reclassified 2026-06-17.

### F2. Fraction denominators in the LilyPond source are silently ignored (was Investigation 2)

The `fraction` semantic action divides numerator by denominator (`lily.ts:237-244`). A source-wide search confirmed no `*N/M` fractional multipliers exist in the current `.ly` files; only integer multipliers are present. The denominator path is unexercised but not broken. Reclassified 2026-06-17.

### F3. Action arity is not compile-checked because the action dictionary is untyped (was Ticket #644)

The premise of #644 — that `lily.ts` passes an untyped action dictionary to `addOperation`, so a grammar change can silently shift action parameter positions — is false. `lyGrammar` is typed `LilypondGrammar`, so `var s = lyGrammar.createSemantics()` (`lily.ts:167`) is already `LilypondSemantics`, whose `addOperation` takes `LilypondActionDict<T>`; the dictionary is therefore type-checked against the generated grammar. A probe on `main` confirmed it: adding an extra parameter to the 7-child `note` action makes `check:types` fail (TS7006 — the wrong arity breaks contextual typing), while correct arity passes. Arity drift already breaks the build. The proposed change adds no checking (extracting the dict to a typed `const` uses the same contract; narrowing the return type touches only callers of `semantics(...)`), and would not have caught #568 (a received-but-ignored child, not arity drift). #644 closed not_planned 2026-06-19. The only residual is item 1 (`var semantics` -> `const`), which stays as RR-only tech debt.

### F4. Null/undefined-duration freezes bar-position advance (defect-path candidate)

The `if (comp.duration != null)` guard at `lily.ts:350,371` skips the `pos += comp.duration.sfths / barsize` advance for components with a null duration. This is correct for `BarLine`/`Command` (duration `null` by design — they do not advance time). The "freeze" failure mode silent-failure-hunter raised — a `Note` whose `getDuration` falls back to an unset `lastDuration`, yielding `undefined` duration, then stacks subsequent notes at one position — is **unreachable in production**: the only parsed input is the bundled `spem.ly` (no user-supplied LilyPond), and every part's first component carries an explicit duration (`r1`, `g''1`, `g''1.`, …), so `lastDuration` is set before any duration-less note is processed. #170 already throws on *unknown* durations to prevent a silent stall; the *omitted*-duration path is defended by the input. Not a defect. Recorded 2026-06-23 (defect-path insurance triage, VERA).

### F5. Courtesy accidentals are dropped by the note semantic action (was Ticket #568)

The grammar recognises `courtesy = "?"` (`ly-grammar.ohm:30,46`), but the `note` action captures it as the throwaway `_` (`lily.ts:208`) and never passes it to `Note`, which has no `courtesy` field (`music-classes.ts:86-104`). Real, but **not broken**: a courtesy `?` is a print-reminder accidental that changes neither pitch nor duration, so `fis?4` still parses to the correct note (only the reminder flag is dropped, not the note); audio is unaffected, and the courtesy marks users see are rendered by the pre-built LilyPond SVG, not this parser. A grep confirms nothing in the codebase consumes `courtesy`. It clears none of the #484 qualifier (Q5-Q7): not performance, not a simplification (the fix adds a field and a constructor argument), and the maintainability case is purely speculative — the ticket defers any consumer ("no current requirement"). RR-only Tech Debt; rides along if a feature that genuinely reads `Note.courtesy` is ever built. #568 closed not_planned 2026-06-24 (VERA).

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#568](https://github.com/wainwmr/spem-player/issues/568) — (closed — not_planned) Courtesy accidentals are silently dropped during LilyPond parsing. RR-only Tech Debt (see F5).
- [#644](https://github.com/wainwmr/spem-player/issues/644) — (closed — not_planned) Engage the typed Ohm action dict: type safety already present (see F3).
- [#321](https://github.com/wainwmr/spem-player/issues/321) — (closed — completed) Restore fraction denominator parsing. Fixed in PR [#346](https://github.com/wainwmr/spem-player/pull/346); two regression tests added.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed) `dict` global in `lily.ts` has vague name and opaque nested-array type.
- [#106](https://github.com/wainwmr/spem-player/issues/106) — (closed — completed) `ranges` triple-nested array in `lily.ts` lacks semantic type.
- [#107](https://github.com/wainwmr/spem-player/issues/107) — (closed — completed) `processLilypond()` mutates global variables instead of returning parsed data.
- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- [#178](https://github.com/wainwmr/spem-player/issues/178) — (closed — completed) `processLilypond()` accumulates duplicate entries in `dict` on repeated calls.
- [#217](https://github.com/wainwmr/spem-player/issues/217) — (closed — not_planned) Split out Lilypond into separate repo.
- [#315](https://github.com/wainwmr/spem-player/issues/315) — (closed — completed) bar input clamps to 137 but valid maximum is 139.
- [#414](https://github.com/wainwmr/spem-player/issues/414) — (closed — not_planned) Surface parse errors to user.
- [#415](https://github.com/wainwmr/spem-player/issues/415) — (closed — not_planned) Complete `barCount` migration away from module-level global.
- Item [#55](https://github.com/wainwright1000/spem-tools/issues/55) — (closed — completed) `lastNote` and `lastDuration` closure state.
- Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) — (closed — completed) `#(...)` lexification edge cases.
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) — (closed — completed) `barCount` uses `Math.floor(barCount) - 1` in `processLilypond`.
- Item [#139](https://github.com/wainwright1000/spem-tools/issues/139) — (closed — completed) `processLilypond` takes ~2.3s in full Vitest suite vs 0.7s isolated.
- Item [#185](https://github.com/wainwright1000/spem-tools/issues/185) — (closed — completed) Fraction denominator fix (`05e3d0b`) was reverted in PR #175.
- Item [#230](https://github.com/wainwright1000/spem-tools/issues/230) — (closed — completed) Post-#107: surface parse errors to user + complete barCount migration.
- Item [#420](https://github.com/wainwright1000/spem-tools/issues/420) — (closed — completed) Investigate activeNotes quantization edge case in `lily.ts detectFalseRelations`.
- Item [#502](https://github.com/wainwright1000/spem-tools/issues/502) — (closed — completed) Investigate semantics(result).parse() behavior on failed Ohm.js match in `lily.ts`.
- Item [#503](https://github.com/wainwright1000/spem-tools/issues/503) — (closed — completed) Investigate fraction denominator handling in `lily.ts` LilyPond parser.
- Item [#504](https://github.com/wainwright1000/spem-tools/issues/504) — (closed — completed) Verify fraction denominator fix regression guard in `lily.ts`.
- Item [#505](https://github.com/wainwright1000/spem-tools/issues/505) — (closed — completed) Investigate lastNote and lastDuration closure state in `lily.ts`.
