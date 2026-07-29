# Refactor Report — common.ts

- **Generated:** 2026-06-24 01:03 UTC
- **Updated:** 2026-06-27 (post-merge #653, 60cda8b: items 5/9/11/13/14/19/21 resolved, items 30-32 added); 2026-07-13 (post-merge #772, 11257f0: `State.status` removed; see File-level summary); 2026-07-16 (post-merge #813, a1fa4ae: item 20 resolved; see Tech Debt item 20)
- **Commit:** 92d6b37
- **Scope:** packages/pwa/src/ts/common.ts
- **Target file hash:** f9d83a859ca4f3725ec49367436322f4e9fcfe336db5c1ddd259232109275c7b
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 21
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-17
- bh3 perf-lens pass: 2026-06-19 (CLAUDE) — no biggie: `colors()` is memoised (cheap per-frame), `getBarFromTime`/`getTimeFromBar` are O(tempo-anchor-points) linear scans (cheap); the colors-robustness + type bundles are already filed (#653); 0 new tickets.

## File-level summary

`packages/pwa/src/ts/common.ts` (281 lines) is a utility module providing shared types,
constants, and helper functions used across the application. It defines the
central `State` interface plus `Position`, `PartType`, `Colors`, `Status`,
`RecordingIndex`, `Brightness`, `ScoreType`, `TestSvgLoader`, the (dead) `Config`
type, and the `MusicEventType` union + `MusicEventDetail` + `HTMLElementEventMap`
augmentation that type every `music-*` event (#646/#673). Runtime members:
`colors()` (reads CSS custom properties for theming), `toNum()` (string-to-number
parse + optional clamp + `HDSQTIME` floor-snap), `toRecordingIndex()` (narrows to
`RecordingIndex` 0|1, construct-don't-cast), `getBarFromTime()` /
`getTimeFromBar()` (bidirectional audio-to-bar mapping), and the `HDSQTIME`
constant.

**Post-merge note (2026-07-13, [#772](https://github.com/wainwmr/spem-player/issues/772), 11257f0):** the `State` type lost its `status` field. Playback status is no longer stored; it is derived at read time in `packages/pwa/index.ts` (`deriveFeedbackStatus()`). The `Status` union is retained as the derivation's return type.

**Post-merge note (2026-07-13, [#813](https://github.com/wainwmr/spem-player/pull/813), a1fa4ae):** the module now exports the compile-time-only types `AssertNever` and `MusicEventMapIsExhaustive`, which enforce that every `MusicEventType` member has a matching key in the `HTMLElementEventMap` augmentation. See Tech Debt item 20 for the full resolution.

The module has no internal state beyond a cached `loadedColors` object. It
depends on `./config` for tempo arrays and on the DOM for CSS custom properties.
All functions are pure except `colors(reload)`, which mutates the module-level
`loadedColors` cache.

## Code character

Low error proneness for a utility file. The dominant risk categories are:

- **Boundary arithmetic:** `getBarFromTime` and `getTimeFromBar` interpolate
between tempo-change boundaries using linear interpolation. Off-by-one or
exact-boundary conditions are the main risk.

- **Type coercion:** `toNum` uses `Number(s)` and a **truthy** check on `max`
  (`if (max)`, line 156), so `max = 0` silently skips clamping (Tech Debt item 1).
  The claimed Item #157 fix to `if (max !== undefined)` was **never merged**; the
  defect is latent (no caller passes `max = 0`). (Corrected 2026-06-24: an earlier
  revision of this summary wrongly stated the fix had been applied.)

- **DOM dependency:** `colors()` assumes `document.body` exists and CSS custom
properties are populated. In test environments without full DOM setup, this path
falls back to defaults.

Emotional indicators: one TODO (line 127, the `choirHues`->CSS sync note). The
former line-79 HACK marker is gone; the `HDSQTIME` derivation (line 144) is a
plain comment, not a HACK. No console.logs, no commented-out code.

## Markers and attack vectors

- **Mapped: Line 127 TODO** — "hues here are still read from --color-c1..c8 in
style.scss, not from config.choirHues" — its tracker
[#101](https://github.com/wainwmr/spem-player/issues/101) is **CLOSED** but the
CSS-present branch still reads CSS, so the TODO's substance stands (Tech Debt
item 24). The former line-79 HACK ("needs to be time of a 64th note",
[#102](https://github.com/wainwmr/spem-player/issues/102), closed) is no longer a
marker; see Tech Debt item 23 for the `HDSQTIME` comment accuracy.

- **Item #130** — HDSQTIME hardcodes ALC tempo calculation for all recordings.
- **Unmapped:** `colors()` returns the cached `loadedColors` object directly (line 79),
  so a caller can mutate shared state. Tracked as Refactor item 19.

- `toNum()` clamps with `if (max)` (truthy check), which skips clamping when `max = 0`.
  Tracked as Refactor item 1 below; fix never applied.

## Test coverage

- **File:** `packages/pwa/src/test/common.test.ts`
- **Status:** 23 tests pass.
- **Coverage:** Statements 91.66%, Branches 95.23%, Functions 100%, Lines 89.18%.
- **Uncovered:** Lines 177, 189, 241, 279 — all four are defensive `throw`
  statements (the two module-load validations and the two "unreachable" throws),
  intentionally hard to reach. The CSS fallback path is now **covered**
  (`common.test.ts:284-308`), as are the `toRecordingIndex` NaN/negative cases and
  the #369-series — the previous "should test" gaps here are closed in the live
  test file.

### Must test

- Boundary fallback in `getBarFromTime` and `getTimeFromBar` at exact boundary
values. Already ticketed as [#176](https://github.com/wainwmr/spem-player/issues/176).

### Should test

- `toNum` floor-vs-round divergence band `[0.058, 0.5)` (item 18) and the
  non-numeric->`NaN` / `max = 0` contracts (item 29) — currently unpinned.
- `getTimeFromBar` interior-interpolation + just-below-final-boundary pins,
  mirroring `getBarFromTime` (item 27).
- A real `colors()` cache-identity pin (item 28) and the partial-CSS `NaN` path
  (items 11/12).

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

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — trailing semicolons stripped from `defaultColors`.

**Location:** Lines 45-50.

`defaultColors.background` is `"hsl(210, 65%, 100%);"` with a trailing semicolon.
CSS `getPropertyValue` returns values without semicolons, so the fallback format
is inconsistent. Canvas `fillStyle` and SVG `style.fill` may tolerate the
semicolon, but it is technically invalid as a colour value. Remove the
semicolons to match the loaded-colour format.

### 6. `colors()` default colours incomplete

**Status:** RESOLVED 2026-06-24. `defaultColors.choir` is now
`[...config.choirHues]` (8 elements, `common.ts:111`), so the fallback no longer
yields `undefined` for `c > 0`. Fixed by the #101 choir-hue centralisation
(commit 11b6b13); pinned by `common.test.ts:284-308`. (Was: default `choir`
array had only one hue `[360]`.)

### 9. `colors()` uses `var` instead of `let`

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — now `let`/`const`.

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
`string[][]`). It also declares `lilypond: string`, a **phantom field with no key
in the real config at all**, and omits 7 real keys. The type is not imported by
any module (knip cannot detect it here: `knip.json` globs every src file as an
entry, so it reads all exports as reachable — confirmed by grep instead).

**Status:** unresolved — type still present. Confirmed 2026-05-28: no source
file imports or uses the `Config` type. It should be removed. Related:
`packages/pwa/public/spem.json` is also dead data (see
Item [#161](https://github.com/wainwright1000/spem-tools/issues/161) and
refactor-json.md item B). The type remains in code (lines 53–60) as of
2026-06-10.

**Recommended fix:** remove the unused type, or update it to match the actual
`config.ts` export shape.

### 11. `colors()` silently produces `NaN` for missing CSS hue properties

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — each hue is now finite/empty-guarded, substituting `config.choirHues[i]` for a missing or blank value (defensive; the partial-load state is unreachable in normal production).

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

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — `Colors.choir` is now `readonly number[]`, `colors()` returns `Readonly<Colors>`, and an import-time assertion enforces the eight-entry invariant (the fixed-length tuple was deliberately declined). See item 21.

**Location:** Line 32.

`choir: number[]` is mutable; nothing in the codebase mutates it, but the
type lets a caller do so. Tightening to `readonly number[]` documents intent
and prevents downstream mutation bugs. A length-8 tuple (`readonly [number,
number, number, number, number, number, number, number]`) would additionally
let TypeScript check the 8-element literal in the CSS-present branch
(lines 68-77). Surfaced by Vera 101-08.

### 14. `Colors.choir` field comment under-specifies the contract

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — comment reworded to record the HSL-hue range and the index-matches-choir ordering.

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

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — the cached object and its `choir` array are now frozen, so a caller can no longer corrupt the shared cache.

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

**Status:** RESOLVED by [#813](https://github.com/wainwmr/spem-player/pull/813) (a1fa4ae, 2026-07-13).

**Location:** Lines 18-30 (the `MusicEventType` union) and 54-67 (the
`HTMLElementEventMap` augmentation), plus the new guard at lines 70-93.

The 12-member event-name union and the 12-key event-map augmentation were two
hand-kept lists with no type-level cross-check. PR #813 added the exported
`AssertNever<_T extends never>` helper and `MusicEventMapIsExhaustive` assertion
(`AssertNever<Exclude<MusicEventType, keyof HTMLElementEventMap>>`), so adding a
name to the union without a matching map key now fails `tsc` at the definition
site. The reverse direction (a map key with no union member) remains unguarded
because `HTMLElementEventMap` is the global DOM map; it is low-harm because
`fireEvent`'s `MusicEventType` parameter rejects dispatching orphan names.

Surfaced 2026-06-23 by the `musicelement.test.ts` bug-hunt (type-design reviewer,
empirically verified: removing the `music-controls-changed` map entry produced
`TS2339` at the test listener and at `index.ts:567`). Q7 — a compiler-enforced
invariant; promoted to board ticket [#716](https://github.com/wainwmr/spem-player/issues/716) and fixed in PR #813.

**Resolution:** `AssertNever` and `MusicEventMapIsExhaustive` are exported from
`common.ts` and pinned by a `@ts-expect-error` probe in
`musicelement.test.ts` (see `refactor-musicelement.test.ts.md`).

### 21. Missing module-load guard: choirHues.length vs choirs[0].length

**Status:** RESOLVED by [#653](https://github.com/wainwmr/spem-player/issues/653) (60cda8b) — the third module-load guard (`config.choirHues.length === config.choirs[0].length`) was added in the established throw style, with a test pinning the 8-finite-entry invariant. (This is the same guard board ticket #717 proposed independently; #717 closed as superseded.)

**Location:** Lines 107-112 (`defaultColors`), alongside the two existing
module-load guards (176-193).

The module fails fast at import on `config.recording.length !== 2` and on
`bartime[v].length !== barno[v].length`, but there is **no** parallel assert that
`config.choirHues.length === config.choirs[0].length`. `defaultColors.choir` is
`[...config.choirHues]` and consumers index `colors().choir[c]` up to
`choirs[0].length - 1`. Add a 9th choir without extending `choirHues` and the
fallback silently yields `colors().choir[8] === undefined`, so `hsla(undefined, ...)`
renders transparent with no error. Latent (shipped config has `8 === 8`).
**Borderline-ticketable** (completes a fail-fast invariant the file already
commits to twice) but held RR-TD per the sweep default (latent + area-weighting, #630). Surfaced 2026-06-24 by the type-design reviewer (the strongest new finding).

**Recommended fix:** a third module-load `throw` in the established style:
`if (config.choirHues.length !== config.choirs[0].length) throw new Error(...)`.

### 22. State/Position choir/part carry no range invariant

**Location:** Lines 73-81 (`State`), 8-12 (`Position`).

`recording` was narrowed to `RecordingIndex` (0|1), but `choir`/`part` are left as
bare `number` / `PartType`; nothing ties them to `config.choirs[0].length` /
`config.parts.length`. An out-of-range `choir` reaches `colors().choir[choir]` and
`config.choirs[recording][choir]`, yielding `undefined`. Latent: callers clamp at
the input boundary via `toNum(..., choirs[0].length - 1)` (`MusicElement.ts:62`),
so out-of-range values are not produced in normal use; the type does not enforce
it. Same illegal-state-representable class as item 16 (the `v` narrowing), applied
to `choir`/`part`. Low value given the boundary clamps already hold. Surfaced
2026-06-24 (type-design reviewer).

(Updated 2026-07-08, `url.ts` hunt: **one clamp does not hold, for `part`.** `PartType`
is `"all" | number` (`common.ts:6`), so `?part=2.5` passes `url.ts:36`'s
`n >= 0 && n < config.parts.length` guard and is stored raw in `State.part` —
`setPart` (`index.ts:142-146`) is the only setter that assigns bare, where
`setRecording` narrows, `setChoir` clamps and `setBar` clamps. Downstream the value
splits: `MusicElement.setPart` floors it to 2 via `toNum(p, true, 4)` so canvas and
score render Tenor, while `MusicControls.setPart` writes the raw `String(p)` to the
select (`MusicControls.ts:313`), which matches no `<option>` and blanks the dropdown.
The `config.parts[voicePart]` filename at `MusicControls.ts:224` would yield
`"Choir 1-undefined"` and a 404, but is unreachable *only* because of that
coincidental `toNum` floor three layers from the type — the invariant is held by a
coincidence at one call site, not by the type. The type-design reviewer argued this
makes the narrowing ticketable; Bob overruled on cost/benefit at the 2026-07-08
`url.ts` hunt: the harm is a blanked dropdown behind a hand-edited URL (cosmetic,
Q2-excluded), while the fix is a seven-file migration plus a `toPartType` narrowing
constructor and an import-time `config.parts.length === 5` assertion, mirroring
`toRecordingIndex`. **Stays RR-only; narrow it when substantive `common.ts` work next
lands.** The one-line cause of the desync is recorded separately in
`refactor-MusicControls.ts.md`.)

### 23. HDSQTIME "64th note" comment is an approximation resting on an unstated assumption

**Location:** Line 144.

The comment calls `HDSQTIME` "the time of a hemidemisemiquaver (64th note) ...
derived from the default recording tempo". The arithmetic is
`bartime[0][last] / barno[0][last] / 64 = 512 / 139 / 64`, about 0.0576 s, i.e.
1/64 of the **average** bar duration (about 3.68 s/bar), which equals a 64th note
only if every bar is exactly one semibreve, an unstated and unverified assumption.
"default recording tempo" is also loose: it is the ALC whole-recording average,
not a tempo. The test (`common.test.ts:12-17`) pins only `HDSQTIME == formula`, not
the interpretation, so it gives false reassurance. Surfaced 2026-06-24
(comment-analyzer reviewer).

**Recommended fix:** comment to state what it does ("about 1/64 of the average bar
duration of the default (ALC) recording, used as a flooring epsilon"); if the
64th-note intent is real, state the semibreve-per-bar assumption explicitly.

### 24. TODO (line 127) tracker #101 is closed; this report dual-listed #101

**Location:** Line 127-129 (the TODO).

The line-127 TODO ("hues still read from `--color-c1..c8` in style.scss, not
config") cites no ticket; its tracker
[#101](https://github.com/wainwmr/spem-player/issues/101) is **CLOSED**. #101
closed the *fallback*-from-config work (`defaultColors`, line 111) but left the
*CSS-present branch*-from-config work undone: `style.scss:54-61` still hardcodes
`--color-c1..c8` (= `config.choirHues` by hand) and the live branch (130-139)
still reads CSS, not config. This report previously dual-listed #101 as both the
live marker mapping and Resolved, internally contradictory; reconciled here.
Surfaced 2026-06-24 (comment-analyzer reviewer).

**Recommended fix:** either refile a ticket for the CSS-branch-from-config residual
and cite it in the TODO, or downgrade the TODO to a plain NOTE.

### 25. JSDoc over-statements: getTimeFromBar trigger + closed-#368 citation

**Location:** Lines 252-253 (`getTimeFromBar` JSDoc), 211-212 (`getBarFromTime`).

`getTimeFromBar`'s JSDoc says its non-finite guard is "Reachable from
`MusicControls.setBar` when a user types a non-numeric value", but
`MusicControls.#handleControlsChanged` (`:185`) coerces non-numeric/empty to 0
before `this.bar` is set, so a finite number always reaches the function and the
stated trigger does not occur (the guard is still correct defence). Separately,
`getBarFromTime` cites [#368](https://github.com/wainwmr/spem-player/issues/368) as
"tracked in" though #368 is closed (reads as live). Surfaced 2026-06-24
(silent-failure + comment-analyzer reviewers).

**Recommended fix:** correct the `getTimeFromBar` trigger wording; change #368
"tracked in" to "decided in".

### 26. Event-map augmentation does not check per-event detail type

**Location:** Lines 54-67 (`HTMLElementEventMap` augmentation),
`MusicElement.ts:102` (the `CustomEvent` constructor).

The augmentation narrows `addEventListener` for all 12 `music-*` events to one
uniform `CustomEvent<MusicEventDetail>` detail type; the `CustomEvent` constructor
is not keyed by event name, so TypeScript never checks that a given event's detail
matches a per-event declaration (the map gives one detail type to all 12 names).
The intended payoff is partly unrealised: `canvas.test.ts:621-625` still casts
`as CustomEvent<{position:Position}>`. Adjacent to item 20 (union/map drift); a
per-event keyed map or generic `fireEvent<K>` would close it, but the eslint
`no-empty-object-type` block constrains the DRY form. Low priority. Surfaced
2026-06-24 (type-design reviewer).

### 27. getTimeFromBar lacks the interpolation pins getBarFromTime has

**Location:** `common.test.ts` (`getTimeFromBar` tests, around 208-235).

`getBarFromTime` has dedicated interior-interpolation tests plus an explicit
`not.toBe(clamp)` "just below final boundary" test; `getTimeFromBar` has only the
boundary sweep plus brittle magic-number spot checks (about 234.3, about 251.631).
Its reciprocal-tempo interior path (lines 268-273) is a distinct code path: a
degenerate implementation returning the lower anchor would pass the boundary sweep.
Surfaced 2026-06-24 (pr-test reviewer).

**Recommended fix:** add the mirror of `getBarFromTime`'s two interpolation tests
for `getTimeFromBar`.

### 28. colors() cached-value test is near-vacuous

**Location:** `common.test.ts:268-272`.

The "returns cached value when reload is false" test asserts only
`expect(result).toBeTypeOf("object")`, trivially true of the fallback object too;
it does not verify caching (no identity check, no "CSS change not re-read while
`reload=false`"). Caching is the one piece of mutable state in the module and is
currently unpinned. Surfaced 2026-06-24 (pr-test reviewer).

**Recommended fix:** set CSS, `a = colors(true)`; mutate a CSS var;
`b = colors(false)`; `expect(b).toBe(a)` and assert `b` still holds the old value.

### 29. toNum NaN / floor-vs-round / max=0 contracts unpinned

**Location:** `common.test.ts` (`toNum` tests), `common.ts:155-157`.

`toNum("foo")` returns `NaN` (both branches) and `toNum(5, true, 0)` returns 5 (the
truthy `if (max)` skips the clamp); neither is pinned, and the floor-vs-round band
`[0.058, 0.5)` (item 18) is unpinned. `toNum` is the parse boundary for
choir/part/bar/recording inputs; a later change (throw, coerce-to-0, `Math.round`)
would pass green while changing the contract. The defects themselves are latent
(items 1/2/3, fenced upstream); the gap is the missing *assertions*. Surfaced
2026-06-24 (pr-test reviewer).

**Recommended fix:** pin the contracts: `expect(toNum("foo", false)).toBeNaN()`;
the item-18 floor-vs-round band (`toNum(5.5, true) === 5`, `toNum(0.5, true) === 0`,
`toNum(0.057, true) === 0`, `toNum(0.943, true) === 1`); and `toNum(5, true, 0) === 5`
pinning the current truthy-skip.

### 30. Dead `!style` guard in `colors()`

**Location:** the CSS-present gate in `colors()`.

`getComputedStyle(document.body)` never returns `null` (it throws if `document.body`
is itself `null`), so the `!style` disjunct in `colors()`'s gate is unreachable. Drop
it, or replace it with the condition that can actually occur. RR-only — Q6 (dead
branch removed). Surfaced during the #653 Vera gate; pre-existing, not introduced by
the diff.

### 31. Sibling colour strings (`highlight`/`scoreHighlight`) unhardened

**Location:** the CSS-present branch of `colors()`.

The `--color-background` presence gate decides the whole branch; on a partial load
`highlight` and `scoreHighlight` are assigned the raw (possibly blank) CSS strings with
no validation — the same silent-blank class the choir hues are now guarded against
(item 11). Either give them consistent finite/empty treatment or add an explicit
"deliberately raw" comment. RR-only — Q7 maintainability. Surfaced during the #653 Vera
gate; pre-existing.

### 32. `config.choirs[0]` non-empty assumption in the new import-time guard

**Location:** the module-load assertion added by #653.

The new import-time assertion reads `config.choirs[0].length`; an empty `config.choirs`
would throw a bare `TypeError` ahead of the descriptive `Error`. Pre-existing config-shape
fragility, shared with the `bartime`/`barno` loop (items 15-17). RR-only — Q7, latent
(the shipped config is non-empty). Surfaced during the #653 Vera gate.

## Investigations

None identified.

## False Positives

None identified.

## Known

None identified.

## Resolved

### Previously tracked

- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime`
and `getTimeFromBar` return `0` at final boundary, breaking audio sync at end of
piece.

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` / `getTimeFromBar` tempo calculation at boundaries. Fixed in PR [#370](https://github.com/wainwmr/spem-player/pull/370) — boundary clamping, half-open intervals, non-finite guard, JSDoc, module-load length check, 8 new tests. See item 8 above for details.
- [#368](https://github.com/wainwmr/spem-player/issues/368) — (closed — completed) NaN-semantics follow-up surfaced during the #104 Vera gate.
- [#369](https://github.com/wainwmr/spem-player/issues/369) — (closed — completed) Type-narrowing follow-up surfaced during the #104 Vera gate.
- [#101](https://github.com/wainwmr/spem-player/issues/101) — (closed — completed) TODO: use config
to load choir hues dynamically.

- [#102](https://github.com/wainwmr/spem-player/issues/102) — (closed — completed) HACK: `HDSQTIME`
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
