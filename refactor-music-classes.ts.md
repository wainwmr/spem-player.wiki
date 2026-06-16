<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-16 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-11 18:24 UTC
- **Updated:** 2026-06-17
- **Commit:** `f72f115`
- **Target file hash:** 224e7dba83cff62c3be12d5094152a12f8423913b35ce2f8c0c1cdf7448a3ef9

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## 1. File-level summary

`packages/pwa/src/ts/music-classes.ts` defines the domain model for musical elements parsed from LilyPond source. It exports six classes: `Duration`, `Component` (abstract base), `BarLine`, `Note`, `Rest`, and `Command`.

**Consumption path:** Imported by `packages/pwa/src/ts/lily.ts` (runtime Ohm.js parser), `packages/pwa/src/test/lily.test.ts`, and `packages/pwa/src/test/music-classes.test.ts`. Objects are instantiated by Ohm.js semantic actions during `processLilypond()`.

**File size:** 136 lines, 2963 bytes.

## 2. Code character

Small, stable domain model. Last meaningful change was 2026-05-11 (knip/dead code removal). Prior change was 2026-05-03 (copyright year update). The double-dot duration formula was fixed in [#229](https://github.com/wainwmr/spem-player/issues/229).

Style is imperative with loose equality (`!=`) in several places. No TODO, FIXME, or HACK markers.

## 3. Markers and attack vectors

No markers found.

Attack vectors:

- Invalid duration strings reaching the constructor (defensive default sets `sfths = 0`)
- Triple-dotted or higher notes in LilyPond source (formula accuracy unverified beyond double-dot)

## 4. Test coverage

Run 2026-05-19 with `npx vitest run --coverage packages/pwa/src/test/music-classes.test.ts`:

- Statements: 98.48%
- Branches: 100%
- Functions: 91.66%
- Lines: 98.33%

Uncovered: line 68 (`Component.toString()` returning `"huh"`).

### Categorisation

- Must: Cover `Component.toString()` — currently unreachable in tests.
- Skip: All other branches are covered.

## 5. Call frequency

**Hot path:** `processLilypond()` in `lily.ts` creates thousands of `Duration`, `Note`, and `Rest` objects during initial parse. After parse, these objects are referenced by `scores`, `dict`, and `ranges` but not mutated.

**Cold path:** `toString()` is called only in tests and debug output.

## 6. Static analysis findings

No TypeScript errors (`tsc --noEmit` clean). ESLint clean.

## Defects

None identified.

## 7. Tech Debt

### 1. Loose equality in `Duration` constructor

**Location:** Lines 46 and 49.

```typescript
if (dotted != undefined && this.dotted.length > 0) {
if (multiplier != undefined && multiplier !== 1) {
```

Use strict equality (`!==`). The `dotted` parameter has a default of `""`, so the `undefined` guard is technically unreachable unless `undefined` is passed explicitly.

**Verdict 2026-06-11:** dead thread. `dotted` is always a string from the grammar and `multiplier` is always a number, so no real input makes `!=` differ from `!==`.

**Refactor (surfaced again at the #170 Vera gate, out of scope for #170):** beyond the equality style, the `!= undefined` guards are themselves dead, because both `dotted` and `multiplier` are defaulted and are never `undefined` on any real call. The conditions therefore reduce to `this.dotted.length > 0` and `multiplier !== 1`; drop the redundant `!= undefined` conjuncts.

**BT-v2 reclassification 2026-06-16:** Tech Debt (RR-only). Real, not broken on reachable input; a mechanical style-only change that does not clear the standalone-ticket bar under Q5–Q7.

### 2. Loose equality in `Duration.toString`

**Location:** Line 57.

```typescript
if (this.multiplier != 1) str += "*" + this.multiplier;
```

Use strict equality (`!== 1`).

**Verdict 2026-06-11:** dead thread. `this.multiplier` is always a number in production, so `!= 1` and `!== 1` are equivalent on reachable input.

**BT-v2 reclassification 2026-06-16:** Tech Debt (RR-only). Real, not broken; trivial style change, not worth a standalone ticket.

### 3. Loose equality in `Note.toString`

**Location:** Lines 105, 106, 108.

```typescript
if (this.accidental != undefined) str += this.accidental;
if (this.octave != undefined) str += this.octave;
if (this.slur != undefined) str += this.slur;
```

**Verdict 2026-06-11:** reachable coercion difference, but currently correct — refactor, not a bug. On real LilyPond input `accidental`, `octave`, and `slur` are `null` when absent (`lily.ts` assigns `null` for empty matches), and `null != undefined` is `false`, so the current code correctly skips `null`. Changing to `!== undefined` would silently append `"null"` to the output.

Refactor to an explicit, intentional guard that cannot be broken by a mechanical `===` pass. Options:

- `if (this.accidental != null) ...` (keeps the current null-skip behaviour explicit), or
- a non-empty-string check such as `if (this.accidental) ...` if the empty-string case should also be skipped.

This path is cold (`toString` is used only in tests and debug output) and the null case is not covered by tests, so the guard must be self-documenting.

**BT-v2 reclassification 2026-06-16:** Tech Debt (RR-only). Real, not broken; the guard change is a small maintainability improvement that does not justify a standalone ticket.

### 4. Redundant `duration` assignment in `Note` and `Rest`

**Location:** Lines 98 and 118.

```typescript
// Note constructor
super(duration);
this.duration = duration;  // redundant — super already sets it

// Rest constructor
super(duration);
this.duration = duration;  // redundant
```

Remove the redundant assignments.

**BT-v2 reclassification 2026-06-16:** Tech Debt (RR-only). Real, not broken; a trivial simplification that rides along with adjacent work.

### 5. `Component.toString()` placeholder

**Location:** Lines 67--69.

```typescript
toString() {
  return "huh";
}
```

The base class returns an unhelpful placeholder. Consider making `toString` abstract or returning the class name. This line is uncovered by tests.

**BT-v2 reclassification 2026-06-16:** Tech Debt (RR-only). Real, not broken; a minor maintainability cleanup, not a standalone ticket.

### 6. `Duration` constructor parameter types are implicit

**Location:** Line 10.

```typescript
constructor(duration = "", dotted = "", multiplier = 1) {
```

Parameters are implicitly typed. Add explicit types: `constructor(duration: string = "", dotted: string = "", multiplier: number = 1)`.

**BT-v2 reclassification 2026-06-16:** Tech Debt (RR-only). Real; the `duration` parameter is now explicit in `main` but `dotted` and `multiplier` remain implicit. A trivial typing cleanup that rides along in the report.

## 8. Investigations

None identified.

## 9. False Positives

### 1. Triple-dot duration accuracy

The dotted duration formula `this.sfths * (2 - 0.5 ** this.dotted.length)` was fixed for double-dot in [#229](https://github.com/wainwmr/spem-player/issues/229). Verify correctness for triple dots and beyond. Does the LilyPond source contain any triple-dotted notes?

**Resolved 2026-05-28:** False positive. The formula is mathematically correct for all dot counts:

- Single dot: `2 - 0.5^1 = 1.5` ✓
- Double dot: `2 - 0.5^2 = 1.75` ✓
- Triple dot: `2 - 0.5^3 = 1.875` ✓

All results are exact in IEEE 754 binary floating point because `0.5^n` is always a power of 2, and base `sfths` values are powers of 2. For triple dot, `sfths * 1.875` = `sfths * 15/8`, which is exact for all base durations (1, 2, 4, 8, 16, 32, 64, 128, 256). Accumulation in `lily.ts` (`pos += sfths / 128`) is also exact because all terms are binary fractions with denominator at most 1024.

Probe confirmed: no rounding error across any base duration or dot count, and accumulation across a full bar is exact. The LilyPond source (`spem.ly`) contains no triple-dotted notes — only single dots (`\breve.`).

**BT-v2 reclassification 2026-06-16:** False Positive. The concern was not real: the formula is exact for all dot counts and the source contains no triple-dotted notes.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#229](https://github.com/wainwmr/spem-player/issues/229) — (closed — completed) fixed double-dot duration formula.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed) `dict` global in `lily.ts` has vague name (related consumption path).
- Item [#159](https://github.com/wainwright1000/spem-tools/issues/159) — (closed — completed) Triple-dot duration accuracy in music-classes.ts
- Item [#160](https://github.com/wainwright1000/spem-tools/issues/160) — (closed — completed) Duration switch coverage gap in music-classes.ts

### Re-classified to Resolved in BT-v2 sweep

- **Duration default case silently accepted invalid durations.** Fixed in [#170](https://github.com/wainwmr/spem-player/issues/170) (2026-06-12): the `default` case now throws `Unknown duration: ${this.duration}` instead of silently setting `sfths = 0`. Grammar/switch parity is now guarded at CI by `packages/pwa/src/test/grammar-consistency.test.ts`, so a future grammar value with no switch arm fails the build rather than slipping through to the (previously silent) default.
- **Duration switch coverage gap.** Fixed in [#170](https://github.com/wainwmr/spem-player/issues/170) (2026-06-12): the Ohm grammar restricts `duration` to exactly the nine values handled by the switch, and the default case now throws on any unexpected input.
