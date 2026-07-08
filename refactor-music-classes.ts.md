<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-16 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-11 18:24 UTC
- **Updated:** 2026-06-23 17:33 UTC
- **Commit:** `3981fb2`
- **Target file hash:** ce52654be70b084183b6ade86b11eeed79d3a9c31743d9c56f45a55e9db5b63e
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 10
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## 1. File-level summary

`packages/pwa/src/ts/music-classes.ts` defines the domain model for musical elements parsed from LilyPond source. It exports six classes: `Duration`, `Component` (abstract base), `BarLine`, `Note`, `Rest`, and `Command`.

**Consumption path:** Imported by `packages/pwa/src/ts/lily.ts` (runtime Ohm.js parser), `packages/pwa/src/test/lily.test.ts`, and `packages/pwa/src/test/music-classes.test.ts`. Objects are instantiated by Ohm.js semantic actions during `processLilypond()`.

**File size:** 141 lines, 3363 bytes.

## 2. Code character

Small, stable domain model. Last meaningful change was [#170](https://github.com/wainwmr/spem-player/issues/170) (2026-06-12): the `Duration` constructor now throws on an unknown duration and requires the `duration` argument. Prior substantive change 2026-05-11 (knip/dead code removal); copyright-year update 2026-05-03. The double-dot duration formula was fixed in [#229](https://github.com/wainwmr/spem-player/issues/229).

Style is imperative with loose equality (`!=`) in several places. No TODO, FIXME, or HACK markers.

## 3. Markers and attack vectors

No markers found.

Attack vectors:

- Invalid duration strings reaching the constructor (defensive default sets `sfths = 0`)
- Triple-dotted or higher notes in LilyPond source (formula accuracy unverified beyond double-dot)

## 4. Test coverage

Run 2026-06-23 with `pnpm --filter @spem/pwa exec vitest run --coverage src/test/music-classes.test.ts`:

- Statements: 100% (65/65)
- Branches: 100% (36/36)
- Functions: 100% (12/12)
- Lines: 100% (59/59)

Full coverage (17 tests). [#642](https://github.com/wainwmr/spem-player/issues/642) closed the prior gap — `Component.toString()` (the `"huh"` placeholder, formerly the lone uncovered line) is now exercised, so the earlier 98.48%/line-68 figure is superseded.

### Categorisation

- Skip: All branches covered.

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

### 7. Domain classes are fully mutable — no `readonly`/`private` fields

**Location:** all classes (`Duration` 4-8, `Component` 67-68, `Note`/`Rest`/`BarLine`/`Command`).

Every field is public and writable, including `Duration.sfths` (the derived timing value). `sfths` is computed once in the constructor but can be overwritten (`d.sfths = 999`), and the inputs (`duration`/`dotted`/`multiplier`) reassigned, leaving `sfths` stale while `toString` emits a value that no longer matches. The construction-time `switch`/throw guard (the #170 protection) has no equivalent after construction. §5 confirms these objects are referenced but never mutated post-parse, so this is **not broken** — but `readonly` fields would make the corruption-by-mutation class unrepresentable at near-zero behavioural cost.

**Borderline Ticketable-TD (Q7, production code):** the strongest standalone candidate in this file — a single coherent "make the domain model immutable" change. Held RR-TD pending a maintainer call (2026-06-23 sweep: not filed unattended). (type-design-analyzer.)

### 8. Base-field nullability erases the per-subclass `duration` invariant

**Location:** `Component.duration: Duration | null` (68); `Note` (86-116); `Rest` (118-132).

`Component` declares `duration` once as `Duration | null`, so every subclass inherits the loosest contract. `Note`'s constructor narrows the parameter to non-null `Duration`, but the field stays nullable, so consumers still null-check (the dead guard at `lily.ts:350`). `Rest`'s constructor types `duration: Duration` (non-null) yet `toString` guards `this.duration != null` (129) and the `music-classes.test.ts` null-duration test passes `null as unknown as Duration` — the type contradicts the runtime behaviour and its own test. Making `Component` abstract (Item [#512](https://github.com/wainwright1000/spem-tools/issues/512)) with a per-subclass `readonly duration` type would make "notes always have a duration; bar lines never do" a compile-time fact. Pairs with item 7 and #512. (type-design-analyzer, 2026-06-23.)

### 9. `multiplier` and `dotted` accept out-of-domain values

**Location:** `Duration` constructor (10, 54-56), `dotted: string` (6).

`multiplier: number` accepts negative and zero (the `music-classes.test.ts` suite pins `*-2` → `sfths -32` as intended), and `dotted: string` accepts any string (length drives `2 - 0.5**n`; `toString` emits the literal). A negative/zero `sfths` would move or stall bar-position advance — the class the #170 throw guards against — but reachable through a typed parameter rather than the duration token. **LATENT:** the Ohm grammar never emits a zero/negative multiplier or a non-dot `dotted`, and the bundled `spem.ly` has integer multipliers only. Tighten the types only if the domain genuinely forbids these; confirm whether negative multipliers are a real requirement (the test suggests intent). (type-design + silent-failure, 2026-06-23.)

### 10. `BarLine` and `Command` lack a discriminant for compile-time exhaustiveness

**Location:** `BarLine` (77--84), `Command` (134--141).

`BarLine` and `Command` are empty `Component` subclasses distinguished only by a `toString` literal — no state, no discriminant field. Callers must use `instanceof`, and subtype exhaustiveness over `Component` cannot be compiler-checked with `never`. Benign today (no consumer needs an exhaustive `switch`); a `readonly kind` literal discriminant would make exhaustive handling compiler-enforceable if it is ever wanted.

**RR-TD 2026-06-23:** minor maintainability note (type-design-analyzer). Low priority; does not clear the standalone-ticket bar (#484, #1012 sprawl guard) — record only.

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
- [#105](https://github.com/wainwmr/spem-player/issues/105) — (closed — completed, child of #508) `dict` global in `lily.ts` has vague name (related consumption path).
- Item [#159](https://github.com/wainwright1000/spem-tools/issues/159) — (closed — completed) Triple-dot duration accuracy in music-classes.ts
- Item [#160](https://github.com/wainwright1000/spem-tools/issues/160) — (closed — completed) Duration switch coverage gap in music-classes.ts

### Re-classified to Resolved in BT-v2 sweep

- **Duration default case silently accepted invalid durations.** Fixed in [#170](https://github.com/wainwmr/spem-player/issues/170) (2026-06-12): the `default` case now throws `Unknown duration: ${this.duration}` instead of silently setting `sfths = 0`. Grammar/switch parity is now guarded at CI by `packages/pwa/src/test/grammar-consistency.test.ts`, so a future grammar value with no switch arm fails the build rather than slipping through to the (previously silent) default.
- **Duration switch coverage gap.** Fixed in [#170](https://github.com/wainwmr/spem-player/issues/170) (2026-06-12): the Ohm grammar restricts `duration` to exactly the nine values handled by the switch, and the default case now throws on any unexpected input.
