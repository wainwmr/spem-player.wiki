- **Generated:** 2026-06-11 18:26 UTC
- **Updated:** 2026-06-11 18:26 UTC
- **Commit:** f72f115
- **Scope:** packages/pwa/src/test/music-classes.test.ts
- **Target file hash:** 76a4785a0fe5b7325c34ce70eb8d6ae52d77a1a57412cd9586ac9cc03de9465b

## Summary

- Refactor items: 8
- Investigation items: 1
- Bugs filed: 0
- Tooling bugs filed: 0
- Audited: 2026-06-11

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

- `music-classes.ts`: 98.48% statements, 100% branch, 91.66% functions, 98.33% lines

Uncovered line: 68 (`Component.toString()` returning `"huh"`)

Must test:

- `Component.toString()` behaviour (currently untested)
- `Duration` with empty string input (default case)

Should test:

- `Note.toString()` with all fields present (notename + accidental + octave + duration + slur)
- `Rest.toString()` with null duration
- `Duration` with negative multiplier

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

## Refactor items

1. Replace `Component.toString()` placeholder `"huh"` with a meaningful value, or make `Component` abstract
2. Replace `var` with `let`/`const` in `music-classes.ts`
3. Improve comment on line 43 to explain the default case
4. Add test for `Component.toString()`
5. Add test for `Duration` with empty string input
6. Add test for `Note` with all fields combined
7. Add test for `Rest` with null duration
8. Add test for `Duration` with negative multiplier

## Investigation items

1. Should `Component` be abstract? It has no useful default behaviour — `toString()` is overridden by every subclass and `duration` is always provided by subclasses. Making it abstract would prevent accidental instantiation and remove the placeholder `toString()`. Tracked as Item [#512](https://github.com/wainwright1000/spem-tools/issues/512).

## Already tracked

- Item [#55](https://github.com/wainwright1000/spem-tools/issues/55) — (closed — completed) lastNote and lastDuration closure state (Spem, Todo) — relates to `lily.ts` usage of these classes, not the classes themselves
