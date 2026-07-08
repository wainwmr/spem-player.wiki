- **Generated:** 2026-06-23 16:43 UTC
- **Updated:** 2026-06-23 16:43 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/test/music-classes.test.ts
- **Target file hash:** 580005949af714034a91af0bafe578ceaf939353e1f95e270676ac85eafe8d74
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 6
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/music-classes.test.ts` is a unit test file for `music-classes.ts`, which defines the domain model classes used by the LilyPond parser: `Duration`, `Note`, `Rest`, `BarLine`, and `Command`. The test verifies constructor behaviour and `toString()` formatting.

Consumption path: executed by Vitest as part of `npm test`.

## Code character

- Clean, well-organised unit tests
- 12 tests across 5 describe blocks
- Fast execution (~14ms)
- Missing edge case coverage for the base `Component` class

## Markers and attack vectors

No BUG/HACK/TODO/FIXME/XXX markers in the file or source.

Attack vectors:

- `Component.toString()` placeholder value is untested and potentially misleading
- Edge cases in `Duration` constructor are not fully exercised

## Test coverage

When run in isolation:

- `music-classes.ts`: 100% statements, 100% branch, 100% functions, 100% lines (run 2026-06-23, `pnpm --filter @spem/pwa exec vitest run --coverage src/test/music-classes.test.ts`; 17 tests)

The prior 98.48% / uncovered-line-68 gap is closed: [#642](https://github.com/wainwmr/spem-player/issues/642) (merged) added cases pinning the `Component`-subclass `toString` overrides and the base `"huh"` placeholder, `Note.toString` field order, `Rest.toString` null-duration guard, and `Duration` negative-multiplier formatting. Line and branch coverage is now complete; the remaining gaps below are assertion-quality (covered-but-unasserted paths) which coverage cannot see.

Must test:

- None — line and branch coverage are complete.

Should test (assertion-quality, 2026-06-23):

- `Duration` zero / fractional multiplier (`*0` → `sfths` 0 silently; `*1/3`) — see Tech Debt 4
- `Note.toString` empty-string fields (the `!= undefined` guard) — Tech Debt 5
- `Rest.toString(false)` with a null duration (left-operand short-circuit) — Tech Debt 6

Skip:

- No coverage gaps worth skipping

## Call frequency

Run once per `npm test` invocation. Very fast (~14ms). Imported by Vitest via standard test discovery. The test file imports `Duration`, `Note`, `Rest`, `BarLine`, and `Command` from `../ts/music-classes`.

## Static analysis findings

1. `Component.toString()` returns `"huh"` — this appears to be a placeholder that was never replaced. All subclasses (`BarLine`, `Note`, `Rest`, `Command`) override `toString()`, so the base implementation is never reached in practice.
2. `music-classes.ts` uses `var` instead of `let`/`const` (lines 54, 102, 121).
3. Vague comment on line 43: `this.sfths = 0; // How did you get here??`
4. Test gap: no test for `Component.toString()`.
5. Test gap: no test for `Duration` with empty string input (defaults to `sfths = 0`).
6. Test gap: no test for `Note` with all fields combined (notename + accidental + octave + duration + slur).
7. Test gap: no test for `Rest` with null duration.
8. Test gap: no test for `Duration` with negative multiplier.

## Defects

None identified.

## Tech Debt

### 1. Replace `Component.toString()` placeholder `"huh"` with a meaningful value, or make `Component` abstract

All subclasses override `toString()`, so the base implementation is unreachable. Making `Component` abstract would remove the footgun. Folds into Workbench Item [#512](https://github.com/wainwright1000/spem-tools/issues/512).

**2026-06-23 note:** #642 added `new Component(null).toString() === "huh"`, which now *pins* the placeholder. Making `Component` abstract (Item #512) therefore requires changing or removing that test in the same change — the test and the proposed fix are in tension.

### 2. Replace `var` with `let`/`const` in `music-classes.ts`

**Location:** Lines 54, 102, 121.

The rest of the project uses `let` and `const`; update for consistency.

### 4. Pin the zero / fractional multiplier cases in `Duration`

`new Duration("4","",0)` yields `sfths = 0` and `toString` `"4*0"` silently — the same timing-stall value the unknown-duration `default` throws to avoid — and a fractional multiplier (`*1/3`) is untested; the suite covers only `1`/`2`/`-2`. A refactor that special-cased `0` (e.g. `if (multiplier)` instead of `!== 1`) would pass unnoticed. Add a `*0` case asserting both `sfths` and `toString`, plus one fractional multiplier. (pr-test-analyzer, 2026-06-23.)

### 5. Pin empty-string `Note` fields

`Note.toString` guards fields with `!= undefined`; the existing cases pass a value or `null`, never `""`, so the guard cannot be distinguished from `!= null` or a truthiness check. Add `new Note("c","","",d,"")`. (pr-test-analyzer, 2026-06-23.)

### 6. Cover `Rest.toString(false)` with a null duration

The null-duration test calls `toString()` (default `true`), exercising only the right operand of `showDuration && this.duration != null`. `toString(false)` + null duration (the left-operand short-circuit) is uncovered; a `&&`→`||` regression would throw and stay green. (pr-test-analyzer, 2026-06-23.)

### 7. Strengthen `toString` field-ordering pins

Ordering is proven by one combined `Note` case (`cis'4(`); the duration-before-slur order and `Rest` ordering rest on it. A second case with a multi-char duration would harden it. Low priority. (pr-test-analyzer, 2026-06-23.)

## Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- Item [#55](https://github.com/wainwright1000/spem-tools/issues/55) — (closed — completed) lastNote and lastDuration closure state (Spem, Todo) — relates to `lily.ts` usage of these classes, not the classes themselves
- [#642](https://github.com/wainwmr/spem-player/issues/642) — (closed — completed) closed the former test gaps 4-8 (Component.toString incl. base placeholder, Duration empty-string, Note all-fields, Rest null-duration, Duration negative-multiplier). Coverage now 100%/100%; the 2026-06-23 hunt re-scoped the open Tech Debt to assertion-quality gaps (new items 4-7).

### Reclassified to Resolved

### 3. Improve comment on line 43 to explain the default case

**Location:** Lines 42-49 in `packages/pwa/src/ts/music-classes.ts`.

The default-branch comment now explains that the branch is unreachable via the parser and throws to avoid corrupting bar-position timing. No further action needed.

### I1. Should `Component` be abstract?

No caller instantiates `Component` directly (`new Component(` has zero matches repo-wide), so the base `toString()` returning `"huh"` is unreachable. Making `Component` abstract is safe and removes the footgun. Folded into Tech Debt item 1; tracked in Workbench Item [#512](https://github.com/wainwright1000/spem-tools/issues/512).
