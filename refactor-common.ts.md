# Refactor Report — common.ts

- **Generated:** 2026-06-15 18:50 UTC
- **Updated:** 2026-06-23
- **Commit:** 779e912
- **Target file hash:** 170c5ce2f2c040a67a601ef01e7291f5e15e53d9e3586ae0fde911aa09555860

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 18
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-19
- BT-v2 reclassified: 2026-06-17
- bh3 perf-lens pass: 2026-06-19 (CLAUDE) — no biggie: `colors()` is memoised (cheap per-frame), `getBarFromTime`/`getTimeFromBar` are O(tempo-anchor-points) linear scans (cheap); the colors-robustness + type bundles are already filed (#653); 0 new tickets.

## File-level summary

`packages/pwa/src/ts/common.ts` (243 lines) is a utility module providing shared types,
constants, and helper functions used across the application. It defines the
central `State` interface, `Position`, `Colors`, and `Config` types, plus three
runtime functions: `colors()` (reads CSS custom properties for theming),
`toNum()` (string-to-number parsing with clamping), and `getBarFromTime()` /
`getTimeFromBar()` (bidirectional audio-to-bar mapping).

The module has no internal state beyond a cached `loadedColors` object. It
depends on `./config` for tempo arrays and on the DOM for CSS custom properties.
All functions are pure except `colors(reload)`, which mutates the module-level
`loadedColors` cache.

## Code character

Low error proneness for a utility file. The dominant risk categories are:

- **Boundary arithmetic:** `getBarFromTime` and `getTimeFromBar` interpolate
between tempo-change boundaries using linear interpolation. Off-by-one or
exact-boundary conditions are the main risk.

- **Type coercion:** `toNum` uses `Number(s)` and an `undefined` check on `max`
  (previously a truthy check, fixed in Item #157). Edge values are now clamped
  correctly.

- **DOM dependency:** `colors()` assumes `document.body` exists and CSS custom
properties are populated. In test environments without full DOM setup, this path
falls back to defaults.

Emotional indicators: one TODO (line 63) and one HACK (line 79). No console.logs,
no commented-out code.

## Markers and attack vectors

- **Mapped: Line 63 TODO** — "Need to use config to load the hues for each choir"
— mapped to [#101](https://github.com/wainwmr/spem-player/issues/101).

- **Mapped: Line 79 HACK** — "needs to be time of a 64th note" — mapped to
[#102](https://github.com/wainwmr/spem-player/issues/102).

- **Item #130** — HDSQTIME hardcodes ALC tempo calculation for all recordings.
- **Unmapped:** `colors()` returns the cached `loadedColors` object directly (line 79),
  so a caller can mutate shared state. Tracked as Refactor item 19.

- `toNum()` clamps with `if (max)` (truthy check), which skips clamping when `max = 0`.
  Tracked as Refactor item 1 below; fix never applied.

## Test coverage

- **File:** `packages/pwa/src/test/common.test.ts`
- **Status:** 23 tests pass.
- **Coverage:** Statements 91.66%, Branches 95.23%, Functions 100%, Lines 89.18%.
- **Uncovered:** Lines 140, 152, 204, 242 (error-throw paths guarded by
  module-load validation and input clamping). Line 57 (CSS fallback path when
  `getComputedStyle` returns empty custom properties).

### Must test

- Boundary fallback in `getBarFromTime` and `getTimeFromBar` at exact boundary
values. Already ticketed as [#176](https://github.com/wainwmr/spem-player/issues/176).

### Should test

- `toNum` with `max = 0` to verify clamping behaviour.
- `colors()` CSS fallback path — currently uncovered.

### Skip

- None.

## Call frequency

- `colors()` — Called by `MusicCanvas.ts` on every animation frame to read choir
hues, and by `MusicScore.ts` on theme changes.

- `toNum()` — Called by `MusicElement.ts` for parsing choir, part, bar, and
recording input values, and by `MusicScore.ts` for scroll-bar clamping.

- `getBarFromTime()` — Called by `MusicControls.ts` during playback to sync
visual bar position with audio time.

- `getTimeFromBar()` — Called by `MusicControls.ts` when the user seeks to a
specific bar.

- `HDSQTIME` — Referenced directly by `toNum()` for flooring.
- Type exports (`State`, `Position`, `Colors`) — Imported by almost every module
in `packages/pwa/src/ts/`.

## Defects

None identified.

## Tech Debt

### 1. `toNum()` uses truthy check on `max`

**Status:** unresolved — fix never applied. Tracked as Item [#157](https://github.com/wainwright1000/spem-tools/issues/157).

`if (max)` skips clamping when `max = 0`. Probe confirms `toNum(5, true, 0)`
returns `5`, not `0`. The claimed fix to `if (max !== undefined)` was never
merged; line 119 still carries the original truthy check (last changed
2024-05-08). Current callers do not pass `max = 0`, so the defect is latent.

**Reachability verification (2026-06-11):** All callers pass positive max values:
`config.choirs[0].length - 1 = 7`, `config.parts.length - 1 = 4`,
`this.bars.length = 139`. No user action can produce `max = 0` in the current
production configuration. Downgraded from Bug candidate to Refactor; thread is
dead unless the configuration changes.

### 2. `toNum()` does not validate negative `max`

**Location:** Line 90.

If `max` is negative, `Math.min(Math.max(0, nums), negative)` returns the
negative value, which is nonsensical for a clamp upper bound. Add `max >= 0`
validation or clamp `max` itself to `0`.

### 3. `toNum()` silently returns `NaN` for invalid strings

**Location:** Line 89.

`Number("invalid")` produces `NaN`, which propagates through `Math.floor` and
returns `NaN`. Callers receive `NaN` with no feedback. Consider adding an
explicit check and throwing a `RangeError` for non-numeric input.

### 4. `HDSQTIME` rounding hack is undocumented and ALC-hardcoded

**Location:** Lines 79-82.

Adding `HDSQTIME` (approximately 0.0575) before `Math.floor` is an unusual
rounding mechanism. It is calculated from ALC tempo (`config.bartime[0]` and
`config.barno[0]`) regardless of which recording is active.

The actual semantics: `Math.floor(x + HDSQTIME)` returns `N` for
`x ∈ [N - HDSQTIME, N + 1 - HDSQTIME)`, i.e. it snaps UP to the next integer
only when within ~0.058 below it, and floors otherwise. This is **not**
equivalent to `Math.round()` (which flips at 0.5); a substitution would change
behaviour for any input with fractional component in `[0.058, 0.5)`. Confirmed
real-world effect: arrow-key stepping after alt-arrow fine-step
(`packages/pwa/index.ts:320,327`) takes `floor(current.bar) + 1`; substitution with
`Math.round` would skip a bar at `current.bar = N + 0.5`. The current
behaviour is intentional.

Recommended: document the snap semantics in a comment above `HDSQTIME` and
`toNum`. If the epsilon must vary with recording, derive it from the active
recording's tempo (see also Item [#130](https://github.com/wainwright1000/spem-tools/issues/130)
on the ALC-hardcoding angle). The "replace with Math.round" option is closed
by the investigation of Item [#47](https://github.com/wainwright1000/spem-tools/issues/47).

### 5. `colors()` default colours contain trailing semicolons

**Location:** Lines 45-50.

`defaultColors.background` is `"hsl(210, 65%, 100%);"` with a trailing semicolon.
CSS `getPropertyValue` returns values without semicolons, so the fallback format
is inconsistent. Canvas `fillStyle` and SVG `style.fill` may tolerate the
semicolon, but it is technically invalid as a colour value. Remove the
semicolons to match the loaded-colour format.

### 6. `colors()` default colours incomplete

**Location:** Lines 45-50.

The default `choir` array has only one hue (`[360]`), but the app expects 8. If
CSS custom properties are missing (e.g. in tests or early page load),
`colors().choir[c]` returns `undefined` for `c > 0`.

### 9. `colors()` uses `var` instead of `let`

**Location:** Lines 51 and 55.

```typescript
var loadedColors: Colors;
var style = getComputedStyle(document.body);
```

The rest of the project uses `let` and `const`. These should be updated for
consistency.

### 10. `Config` type is unused and incorrect

**Location:** Lines 35-42.

The `Config` type defines `choirs: number`, `parts: string[]`, etc., which does
not match the actual runtime config shape (which includes `recording`,
`recording_label`, `intro_beats`, `bartime`, `barno`, and `choirs` as a
`string[][]`). The type is not imported by any module.

**Status:** unresolved — type still present. Confirmed 2026-05-28: no source
file imports or uses the `Config` type. It should be removed. Related:
`packages/pwa/public/spem.json` is also dead data (see
Item [#161](https://github.com/wainwright1000/spem-tools/issues/161) and
refactor-json.md item B). The type remains in code (lines 53–60) as of
2026-06-10.

**Recommended fix:** remove the unused type, or update it to match the actual
`config.ts` export shape.

### 11. `colors()` silently produces `NaN` for missing CSS hue properties

**Location:** Lines 64-77 (the live CSS-present branch).

`Number(getPropertyValue("--color-cN"))` returns `NaN` when the property is
absent or non-numeric. `NaN` flows into `hsla(NaN, 80%, 55%, 1)` at
`MusicCanvas.ts:435,473,513` and `MusicScore.ts:229`, which browsers render
as transparent with no console error. The CSS-present gate only checks
`--color-background`; a partial-load state can pass that gate while leaving
`--color-c5` empty.

**Recommended fix:** validate each hue with `Number.isFinite` and either
substitute the matching `config.choirHues[i]` value, or `logError` and return
`defaultColors` for the whole call. Surfaced by Vera 101-03 during the #101
gate; the runtime hazard is pre-existing. **Filed as [#653](https://github.com/wainwmr/spem-player/issues/653)** (colors() robustness bundle: items 6, 11, 19; type item 13; #593 recovery sweep).

### 12. `defaultColors` fallback path tested in jsdom may not match the production fallback

**Location:** Lines 50-55, exercised by the fallback test at
`packages/pwa/src/test/common.test.ts:137-148`.

The test simulates the fallback by calling `removeProperty` on
`document.body.style`. Under jsdom this makes `getComputedStyle(...)
.getPropertyValue("--color-background")` return `""` and the fallback branch
runs. In a real browser before stylesheet load, `getComputedStyle` may still
inherit values from `<html>` or a partially-loaded sheet, so the production
"stylesheet not yet present" condition may not always reach the same
`length == 0` gate.

**Recommended fix:** add a Playwright pre-stylesheet test, OR (cheaper) test
the realistic partial-load case (`--color-background` present but `--color-cN`
missing) so at least the partial-CSS path is covered. Surfaced by Vera 101-05.

### 13. `Colors.choir` should be `readonly number[]` (or a fixed-length tuple)

**Location:** Line 32.

`choir: number[]` is mutable; nothing in the codebase mutates it, but the
type lets a caller do so. Tightening to `readonly number[]` documents intent
and prevents downstream mutation bugs. A length-8 tuple (`readonly [number,
number, number, number, number, number, number, number]`) would additionally
let TypeScript check the 8-element literal in the CSS-present branch
(lines 68-77). Surfaced by Vera 101-08.

### 14. `Colors.choir` field comment under-specifies the contract

**Location:** Line 32.

The pre-existing inline comment `// Choir color hues` does not record the
range (HSL degrees, 0-360) or the positional ordering convention (index
matches choir number, length must equal `choirs[0].length`). The new vitest
in `common.test.ts` asserts these invariants but the comment on the
type itself does not communicate them.

**Recommended fix:** one-line tweak to
`// HSL hue (0-360) per choir; index matches choirs[*].`. Surfaced by Vera
101-13.

### 15. Empty `bartime[v]` / `barno[v]` arrays propagate `undefined`

The module-load length-check (added in #104) only verifies that the two
arrays have equal length. Equal lengths of zero pass. `getBarFromTime`
and `getTimeFromBar` then read `bartime[v][0]` and `bartime[v][lastIdx]`
unconditionally, both yielding `undefined`, and the post-#104 trailing
`throw` fires on what looks like a valid call. The fix is to strengthen
the module-load guard to require length `>= 2` (the tempo formula needs
at least two anchor points). Surfaced by Vera 104-08.

### 16. Invalid `v` parameter throws opaque `TypeError` far from caller

`config.bartime[v]` returns `undefined` for any `v` outside `0..1`; the
subsequent `.length` read throws `TypeError: Cannot read properties of
undefined` inside the `requestAnimationFrame` loop in
`MusicControls.ts:253` with no error id, no `logError`, no user message.
The right fix is to narrow `v: number` to `v: 0 | 1` (tracked as Vera
104-10 and board ticket [#369](https://github.com/wainwmr/spem-player/issues/369)),
which makes the failure mode unrepresentable. Surfaced by Vera 104-09;
duplicates 104-10 at the type-system level.

### 17. Missing `TempoMap` pair type

`config.bartime[v]` and `config.barno[v]` always travel together, have a
same-length invariant enforced at module load, and are indexed in
lockstep on every line of `getBarFromTime` and `getTimeFromBar`. A
`TempoMap = { bars: readonly number[]; times: readonly number[] }` (or
a fixed-length tuple) would make the invariant unrepresentable to
violate and let the two functions take a `TempoMap` rather than reach
into `config` by index. The module-load `throw` is a runtime patch over
a structural weakness. Surfaced by Vera 104-11; pairs with 104-10 if
done as a single typing pass.

### 18. `toNum` rounding-semantic regression test missing

Surfaced by investigation of Item [#47](https://github.com/wainwright1000/spem-tools/issues/47).
The test suite (`packages/pwa/src/test/common.test.ts`) covers integer inputs and the
upper-boundary snap-up edge (`toNum("10.999999958333332", true) === 11`) but
does not exercise the divergence range where `Math.floor(x + HDSQTIME)` differs
from `Math.round(x)` (fractional component in `[0.058, 0.5)`). A future
maintainer who substitutes `Math.round()` would not see a test failure, even
though arrow-key stepping after alt-arrow fine-step (`packages/pwa/index.ts:320,327`) would
break at `current.bar = N + 0.5`.

**Recommended fix:** add assertions to lock in the floor-not-round semantics,
e.g.

```ts
expect(toNum(5.5, true)).toBe(5);
expect(toNum(3.4, true)).toBe(3);
expect(toNum(0.5, true)).toBe(0);
expect(toNum(0.057, true)).toBe(0);
expect(toNum(0.943, true)).toBe(1);
```

### 19. `colors()` returns the mutable cached `loadedColors` object

**Location:** Lines 79-105.

`colors()` returns the module-level `loadedColors` object directly on subsequent
Calls (line 79). A caller that mutates the returned object (for example
`colors().choir.push(0)` or `colors().background = "red"`) corrupts the cache for
every future caller. The fallback branch already defends against this by
returning `{ ...defaultColors, choir: [...defaultColors.choir] }`, but the
CSS-present branch stores and returns a single shared object.

**Recommended fix:** return a shallow copy from the cached branch as well, e.g.
`return { ...loadedColors, choir: [...loadedColors.choir] };`, or freeze the
cached object with `Object.freeze` after construction.

### 20. No compile-time link between `MusicEventType` and the `HTMLElementEventMap` augmentation

**Location:** Lines 18-30 (the `MusicEventType` union) and 54-67 (the
`HTMLElementEventMap` augmentation).

The 12-member event-name union and the 12-key event-map augmentation are two
hand-kept lists with no type-level cross-check. Adding a name to the union but
not the map compiles on the `fireEvent` side (`MusicElement.ts:94`), and only
fails at a consumer's `addEventListener`, where the listener silently falls back
to `Event` and loses `.detail` typing — an impossible-state-representable gap
(a "valid" event whose listener is untyped). The reverse drift (map key absent
from the union) is also unguarded. The lists match exactly today, so this is a
latent maintainability risk, not a current defect. The author's comment notes the
DRY `Record<MusicEventType, ...>` form is blocked by `eslint no-empty-object-type`.

Surfaced 2026-06-23 by the `musicelement.test.ts` bug-hunt (type-design reviewer,
empirically verified: removing the `music-controls-changed` map entry produced
`TS2339` at the test listener and at `index.ts:567`). Q7 — a compiler-enforced
invariant that removes a specific way to use the event system wrongly; RR-only
ride-along, consistent with this report's convention.

**Recommended fix:** one module-scope compile assertion, e.g.
`type _AssertEventMapCoverage = MusicEventType extends keyof HTMLElementEventMap ? true : never; const _c: _AssertEventMapCoverage = true;` — converts a silent
drift into an immediate `tsc` failure at the definition site, with no eslint
conflict.

## Investigations

None identified.

## False Positives

None identified.

## Known

None identified.

## Resolved

### Previously tracked

- **[#176](https://github.com/wainwmr/spem-player/issues/176)** — `getBarFromTime`
and `getTimeFromBar` return `0` at final boundary, breaking audio sync at end of
piece.

- **[#104](https://github.com/wainwmr/spem-player/issues/104)** — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation at boundaries. Fixed in PR [#370](https://github.com/wainwmr/spem-player/pull/370) — boundary clamping, half-open intervals, non-finite guard, JSDoc, module-load length check, 8 new tests. See item 8 above for details.
- **[#368](https://github.com/wainwmr/spem-player/issues/368)** — NaN-semantics follow-up surfaced during the #104 Vera gate.
- **[#369](https://github.com/wainwmr/spem-player/issues/369)** — Type-narrowing follow-up surfaced during the #104 Vera gate.
- **[#101](https://github.com/wainwmr/spem-player/issues/101)** — TODO: use config
to load choir hues dynamically.

- **[#102](https://github.com/wainwmr/spem-player/issues/102)** — HACK: `HDSQTIME`
needs to be time of a 64th note.

- Item [#47](https://github.com/wainwright1000/spem-tools/issues/47) — (closed — completed) Does HDSQTIME correctly handle all rounding scenarios?
- Item [#49](https://github.com/wainwright1000/spem-tools/issues/49) — (closed — completed) What happens when config.choirs changes?
- Item [#50](https://github.com/wainwright1000/spem-tools/issues/50) — (closed — completed) Are bartime and barno arrays guaranteed to be the same length?
- Item [#125](https://github.com/wainwright1000/spem-tools/issues/125) — (closed — completed) toNum() without max allows negative bar values to propagate before clamping
- Item [#157](https://github.com/wainwright1000/spem-tools/issues/157) — (closed — completed) toNum() treats max===0 as no-max — latent clamping bug
- Item [#130](https://github.com/wainwright1000/spem-tools/issues/130) — (closed — completed) HDSQTIME hardcodes ALC tempo calculation for all recordings.
- Item [#161](https://github.com/wainwright1000/spem-tools/issues/161) — (closed — completed) `spem.json` and `Config` type appear unused. **Resolved 2026-05-28:** Refactor. `Config` type is exported but never imported; `spem.json` is dead data served into the void.

### Reclassified to Resolved

### 8. `getBarFromTime` / `getTimeFromBar` access out-of-bounds array index

**Location:** Lines 96 and 111.

**Resolved by PR [#370](https://github.com/wainwmr/spem-player/pull/370)** (ticket [#104](https://github.com/wainwmr/spem-player/issues/104)). Both functions now clamp boundary values, use half-open intervals to avoid the `index + 1` overrun, add a non-finite guard, and check input length at module load. Eight new tests pin the boundary behaviour. The throw-on-impossible-input invariant is now part of the contract — see the JSDoc on each function.

Cross-references: ticket [#368](https://github.com/wainwmr/spem-player/issues/368) (NaN semantics follow-up) and [#369](https://github.com/wainwmr/spem-player/issues/369) (type narrowing follow-up) carry the remaining design questions surfaced during the Vera gate on #104. Items 15–17 below are the deferred follow-ups from the same Vera cycle.

### A. Does `HDSQTIME` correctly handle all rounding scenarios

#### Investigation document

`scripts/investigations/common.ts-does-hdsqtime-correctly-handle-all-rounding-scenarios.md`
(status: resolved)

`HDSQTIME` (approximately 0.0575) is added before flooring. Test `toNum` with
fractional inputs across the range `[-0.1, 0.1]` to verify the rounding
behaviour matches the intended musical semantics. If `Math.round(nums)` produces
the same results, the hack can be removed.

**Resolved 2026-05-27:** Refactor. `Math.floor(x + HDSQTIME)` and `Math.round(x)`
are not equivalent; they diverge for fractional inputs in `[N + 0.058, N + 0.5)`
(probe at `probes/hdsqtime-rounding.cjs`). The current behaviour is intentional —
arrow-key stepping after alt-arrow fine-step (`packages/pwa/index.ts:320,327`) relies on
`floor(current.bar) + 1`; substitution with `Math.round` would skip a bar at
`current.bar = N + 0.5`. The hack cannot be removed. Refactor item 4 updated;
regression test gap captured as Refactor item 18. No board ticket filed.

### D. `toNum()` without max allows negative bar values to propagate

**Workbench item:** [#125](https://github.com/wainwright1000/spem-tools/issues/125)
(status: resolved — not a distinct bug)

`MusicElement.setBar(b)` calls `toNum(b, false)` with no max. Negative values
propagate into `this.bar` and are carried by the `music-controls-changed` event.

**Outcome:** The negative value is handled safely downstream.
`MusicScore.scrollSmooth()` calls `toNum(this.bar, true, this.bars.length)` which
clamps to 0. `packages/pwa/index.ts setBar()` wraps negative values to 139 (end of piece).
No component crashes on negative input.

The wrap-around behaviour (`b < 0` → `b = 139`) is a separate bug tracked as
Workbench [#61](https://github.com/wainwright1000/spem-tools/issues/61). #125 is
not a duplicate — #61 is an overflow in `MusicControls.ts`, #125 is an
underflow enabled by missing clamping in `MusicElement.ts` — but the user-visible
symptom is the same wrap-around. Fix belongs in #61 or by adding a default
`max` guard to `toNum()`.
