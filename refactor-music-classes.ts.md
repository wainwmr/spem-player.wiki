<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-05-19 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-11 18:24 UTC
- **Updated:** 2026-06-13
- **Commit:** `f72f115`
- **Target file hash:** 224e7dba83cff62c3be12d5094152a12f8423913b35ce2f8c0c1cdf7448a3ef9

## Summary

- Defects: 0
- Tech Debt: 7
- Investigations: 2
- False Positives: 0
- Dispositions: open 9, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-06-11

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

**Categorisation:**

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

### 1. Loose equality in `Duration` constructor `open`

**Location:** Lines 46 and 49.

```typescript
if (dotted != undefined && this.dotted.length > 0) {
if (multiplier != undefined && multiplier !== 1) {
```

Use strict equality (`!==`). The `dotted` parameter has a default of `""`, so the `undefined` guard is technically unreachable unless `undefined` is passed explicitly.

**Verdict 2026-06-11:** dead thread. `dotted` is always a string from the grammar and `multiplier` is always a number, so no real input makes `!=` differ from `!==`.

**Refactor (surfaced again at the #170 Vera gate, out of scope for #170):** beyond the equality style, the `!= undefined` guards are themselves dead, because both `dotted` and `multiplier` are defaulted and are never `undefined` on any real call. The conditions therefore reduce to `this.dotted.length > 0` and `multiplier !== 1`; drop the redundant `!= undefined` conjuncts.

### 2. Loose equality in `Duration.toString` `open`

**Location:** Line 57.

```typescript
if (this.multiplier != 1) str += "*" + this.multiplier;
```

Use strict equality (`!== 1`).

**Verdict 2026-06-11:** dead thread. `this.multiplier` is always a number in production, so `!= 1` and `!== 1` are equivalent on reachable input.

### 3. Loose equality in `Note.toString` `open`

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

### 4. Redundant `duration` assignment in `Note` and `Rest` `open`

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

### 5. `Component.toString()` placeholder `open`

**Location:** Lines 67--69.

```typescript
toString() {
  return "huh";
}
```

The base class returns an unhelpful placeholder. Consider making `toString` abstract or returning the class name. This line is uncovered by tests.

### 6. `Duration` default case silently accepts invalid durations `open`

**Location:** Lines 42--44.

```typescript
default:
  this.sfths = 0; // How did you get here??
  break;
```

An unknown duration string produces `sfths = 0`, which would break timing calculations if it ever reached production. Consider throwing an error instead of silently defaulting.

**Verdict 2026-06-11:** reachability re-confirmed unreachable — dead thread. The Ohm grammar (`ly-grammar.ohm` line 51) restricts `duration` to exactly the nine values handled by the switch, so no real score input reaches the default case. The defensive default is only reachable from direct constructor calls or future grammar changes.

**Fixed in #170 (2026-06-12):** the `default` case now throws `Unknown duration: ${this.duration}` instead of silently setting `sfths = 0`. Grammar/switch parity is now guarded at CI by `packages/pwa/src/test/grammar-consistency.test.ts`, so a future grammar value with no switch arm fails the build rather than slipping through to the (previously silent) default.

### 7. `Duration` constructor parameter types are implicit `open`

**Location:** Line 10.

```typescript
constructor(duration = "", dotted = "", multiplier = 1) {
```

Parameters are implicitly typed. Add explicit types: `constructor(duration: string = "", dotted: string = "", multiplier: number = 1)`.

## 8. Investigations

### 1. Triple-dot duration accuracy `open`

The dotted duration formula `this.sfths * (2 - 0.5 ** this.dotted.length)` was fixed for double-dot in [#229](https://github.com/wainwmr/spem-player/issues/229). Verify correctness for triple dots and beyond. Does the LilyPond source contain any triple-dotted notes?

**Resolved 2026-05-28:** False positive. The formula is mathematically correct for all dot counts:

- Single dot: `2 - 0.5^1 = 1.5` ✓
- Double dot: `2 - 0.5^2 = 1.75` ✓
- Triple dot: `2 - 0.5^3 = 1.875` ✓

All results are exact in IEEE 754 binary floating point because `0.5^n` is always a power of 2, and base `sfths` values are powers of 2. For triple dot, `sfths * 1.875` = `sfths * 15/8`, which is exact for all base durations (1, 2, 4, 8, 16, 32, 64, 128, 256). Accumulation in `lily.ts` (`pos += sfths / 128`) is also exact because all terms are binary fractions with denominator at most 1024.

Probe confirmed: no rounding error across any base duration or dot count, and accumulation across a full bar is exact. The LilyPond source (`spem.ly`) contains no triple-dotted notes — only single dots (`\breve.`).

### 2. Duration switch coverage `open`

The `Duration` switch covers `\longa`, `\breve`, `1`, `2`, `4`, `8`, `16`, `32`, `64`. Are there other duration values in the LilyPond source that are not handled? If so, they would silently produce `sfths = 0`.

**Resolved 2026-05-28:** Refactor. No valid duration values fall through the switch.

- The Ohm grammar (`ly-grammar.ohm` line 51) restricts `duration` to exactly the 9 values handled by the switch: `("\\longa" | "\\breve" | "64" | "32" | "16" | "8" | "4" | "2" | "1") "."*`.
- The LilyPond source (`spem.ly` and included files) was searched for `\maxima`, `128`, and other potential duration values. No unhandled durations were found.
- The default case (`sfths = 0`) is unreachable through normal parsing but is not safe: a note with `sfths = 0` would not advance the bar position in `lily.ts`, silently corrupting timing for all subsequent notes in the bar. The default case should throw an error instead of silently defaulting to zero. **Implemented in #170 (2026-06-12): the default case now throws.**

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#229](https://github.com/wainwmr/spem-player/issues/229) — (closed — completed) fixed double-dot duration formula.
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed) `dict` global in `lily.ts` has vague name (related consumption path).
- Item [#159](https://github.com/wainwright1000/spem-tools/issues/159) — (closed — completed) Triple-dot duration accuracy in music-classes.ts
- Item [#160](https://github.com/wainwright1000/spem-tools/issues/160) — (closed — completed) Duration switch coverage gap in music-classes.ts
