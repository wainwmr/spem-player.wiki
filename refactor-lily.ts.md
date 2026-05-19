- **Generated:** 2026-05-18 02:55 UTC
- **Updated:** 2026-05-18 02:55 UTC
- **Commit:** c0b846e
- **Scope:** src/ts/lily.ts
- **Target file hash:** de974cd1f66a8b8050f5f1dd508be595ade680b24f4a45f110c6db426fac0fbd

## File-level summary

`src/ts/lily.ts` is the LilyPond parser module. It uses Ohm.js grammar semantics to parse `spem.ly` into three global mutable data structures: `scores` (raw AST per choir/part), `dict` (sparse array of notes by position), and `ranges` (singing sections per choir/part). It also provides `noteToPitchClass()`, `detectFalseRelations()`, and a `romanise()` helper.

Consumption path: imported by `MusicCanvas.ts` (calls `processLilypond()` in `#init()`), `lily.test.ts`, `canvas.test.ts`, and `controls.test.ts`.

## Code character

- Complex parser with Ohm.js semantic actions
- Mutable global exports (`dict`, `ranges`, `scores`, `barCount`, `frLocations`)
- Closure state inside `setupLilypondParser()` (`lastNote`, `lastDuration`)
- Scattered `var` usage throughout
- One acknowledged HACK comment about fraction parsing

## Markers and attack vectors

- **HACK** (line 237): fraction denominator is ignored in parser

Attack vectors:

- Mutable globals are mutated by `processLilypond()` and consumed by `MusicCanvas.ts`
- `lastNote`/`lastDuration` closure state is invisible to callers
- Fraction parsing is incomplete

## Test coverage

When run in isolation:

- `lily.ts`: 97.5% statements, 84.72% branch, 100% functions, 97.24% lines
- Uncovered lines: 123-124 (`detectFalseRelations` edge case), 265 (semantics re-init), 271 (parse error `console.error`)

Must test:

- Parse error path (line 270-272)
- `processLilypond()` duplicate entry behavior on repeated calls

Should test:

- `detectFalseRelations` edge case where note name changes but accidental does not (lines 123-124)
- Fraction behavior with non-trivial denominators

Skip:

- `romanise()` is fully tested
- `noteToPitchClass()` is fully tested

## Call frequency

`processLilypond()` runs once per `MusicCanvas` instance during `#init()` (called from `connectedCallback()`). In tests it runs during `beforeAll` or `beforeEach` in `lily.test.ts`, `canvas.test.ts`, and `controls.test.ts`. The function takes ~0.7s in isolation, ~2.3s under full suite load (Item #139).

`setupLilypondParser()` runs once at module load (line 37) and potentially again if `semantics` is falsy (line 265, uncovered).

Import sites:

- `MusicCanvas.ts`: imports `processLilypond`, `dict`, `ranges`, `barCount`, `frLocations`
- `lily.test.ts`: imports `processLilypond`, `dict`, `ranges`, `frLocations`, `detectFalseRelations`, `exportedForTesting`
- `canvas.test.ts`: imports `processLilypond`
- `controls.test.ts`: imports `processLilypond`, `barCount`

## Static analysis findings

1. Multiple `var` usages instead of `let`/`const` (lines 37, 40, 55, 56, 169, 172, 213, 220, 284, 289, 291, 294).
2. Typo in comment line 31: `// a dictionary to hold the muic in the lilypond input file` — "muic" should be "music".
3. Loose equality check line 301: `dict[pos] == undefined` should be `dict[pos] === undefined`.
4. `for...in` loop line 57 over `lookup` object keys. While safe for this plain object, `Object.entries` would be clearer.
5. HACK comment line 237 documents that fraction denominators are ignored: `// HACK: we're ignoring the denominator altogether. Let's hope it's not there`.

## Refactor items

1. Replace `var` with `let`/`const` throughout
2. Fix typo "muic" → "music" in comment
3. Replace `== undefined` with `=== undefined` at line 301
4. Replace `for...in` with `Object.entries` in `romanise()`
5. Document or remove the fraction-denominator HACK; add a test if the behavior is intentional, or a ticket if it is not

## Investigation items

1. Is ignoring the fraction denominator intentional? The HACK comment suggests it is a known limitation, but there is no test or ticket documenting the expected behavior when a fraction with a non-1 denominator appears in LilyPond input.

## Already tracked

- Ticket #105: dict global in lily.ts has vague name and opaque nested-array type (Todo)
- Ticket #106: ranges triple-nested array in lily.ts lacks semantic type (Todo)
- Ticket #107: processLilypond() mutates global variables instead of returning parsed data (Todo)
- Ticket #170: Protect against grammar/switch divergence in Duration parsing (Todo)
- Ticket #178: processLilypond() accumulates duplicate entries in dict on repeated calls (Todo)
- Item [#138](https://github.com/wainwright1000/spem-tools/issues/138) — (Todo) barCount uses Math.floor(barCount) - 1 in processLilypond — the -1 subtraction is undocumented (Spem, Todo) — root cause confirmed by Ticket #315; fix changes to Math.ceil(barCount) - 1
- Ticket #315: bar input clamps to 137 but valid maximum is 139 (Todo) — fix in lily.ts:340 and MusicControls.ts:163
- Item [#139](https://github.com/wainwright1000/spem-tools/issues/139) — (Todo) processLilypond takes ~2.3s in full Vitest suite vs 0.7s isolated (Spem, Todo)
- Item [#55](https://github.com/wainwright1000/spem-tools/issues/55) — (Todo) lastNote and lastDuration closure state (Spem, Todo)
