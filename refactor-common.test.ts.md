- **Generated:** 2026-05-18 22:10 UTC
- **Updated:** 2026-05-18 22:10 UTC
- **Commit:** c0b846e
- **Scope:** src/test/common.test.ts
- **Target file hash:** d61f4da8c404e2d99b3ef98c5fa819e76c1552698f075da656598365ef79f63c

## File-level summary

`src/test/common.test.ts` (126 lines) contains eight Vitest unit tests for `src/ts/common.ts`: HDSQTIME derivation, `toNum()` conversion, `getBarFromTime()` / `getTimeFromBar()` for both ALC and CotE recordings, and `colors()` CSS custom property reading and caching.

## Code character

Low error proneness. The tests are straightforward assertions against expected values. The dominant risk is missing boundary and edge case coverage for functions on the audio sync hot path.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Boundary gap:** `getBarFromTime()` and `getTimeFromBar()` tests do not exercise exact boundary values (tempo change points, final bar). Attack vector: modify the boundary logic and observe that tests still pass.
- **Inverse gap:** No test verifies that `getTimeFromBar(getBarFromTime(t, v), v)` approximates `t`. Attack vector: introduce an asymmetric bug in one function and observe that tests still pass.
- **Fallback gap:** `colors()` defaultColors fallback branch is uncovered. Attack vector: break the fallback logic and observe that tests still pass.
- **Invalid input gap:** No test exercises invalid recording indices (`v < 0` or `v >= recording.length`). Attack vector: pass an invalid recording index and observe silent failure or NaN propagation.

## Test coverage

- **File:** `src/test/common.test.ts`
- **Status:** 8 tests pass.
- **Coverage of `common.ts`:** 96.15% statements, 95.83% branch, 100% functions, 95.45% lines.
- **Uncovered line:** 57 (`return defaultColors` in `colors()` fallback).

**Must test:**

- `colors()` fallback when CSS custom properties are absent (line 57).
- Exact boundary values for `getBarFromTime()` and `getTimeFromBar()` at tempo change points.
- Final bar boundary (bar 139, time ~512 for ALC).

**Should test:**

- Inverse property: `getTimeFromBar(getBarFromTime(t, v), v)` approximates `t`.
- Invalid recording indices for `getBarFromTime()` and `getTimeFromBar()`.
- `toNum()` with `max = 0` and negative inputs without `max`.

**Skip:**

- Static data values (exact tempo numbers) — validated implicitly.

## Call frequency

- Test suite runs on every `npm test` invocation.
- The functions under test (`getBarFromTime`, `getTimeFromBar`) are called at approximately 60 Hz during audio playback.

## Static analysis findings

None. No lint errors. All TypeScript types resolve correctly.

## Refactor items

### 1. Missing `colors()` defaultColors fallback test

**Location:** `src/ts/common.ts` line 57.

The test for `colors()` always sets CSS custom properties before calling the function. The branch that returns `defaultColors` when properties are absent is never exercised.

**Recommended fix:** add a test that calls `colors(true)` in a clean jsdom environment (or after clearing body styles) and asserts that the result matches `defaultColors`.

### 2. Missing boundary tests for `getBarFromTime` and `getTimeFromBar`

**Location:** Lines 39–105.

The tests use `t = 1000` and `b = 140` to verify "out of range" returns 0. They do not test:

- Exact tempo change boundaries (e.g., `t = 2.2` for ALC).
- The final valid bar (bar 139) or final valid time (~512 for ALC).
- Bar 0 and time 0 (tested but only as generic cases).

**Recommended fix:** add assertions for `getBarFromTime(2.2, 0)`, `getTimeFromBar(139, 0)`, and `getTimeFromBar(139, 1)`.

### 3. Missing inverse property tests

**Location:** Lines 39–105.

No test verifies the round-trip consistency of `getBarFromTime` and `getTimeFromBar`. An asymmetric bug in either function would not be caught.

**Recommended fix:** add a test that asserts `getTimeFromBar(getBarFromTime(t, v), v)` is close to `t` for several values of `t` and `v`.

### 4. Missing invalid recording index tests

**Location:** Lines 39–105.

`getBarFromTime` and `getTimeFromBar` accept a recording index `v`. No test exercises `v = -1`, `v = 2`, or other out-of-range values.

**Recommended fix:** add tests that assert graceful behaviour (return 0 or throw) for invalid recording indices.

### 5. `toNum(-1)` returns -1 when `max` is absent

**Location:** Line 30.

The test `expect(toNum(-1, true)).toBe(-1)` documents that negative values pass through `toNum()` when no `max` is provided. This is the behaviour that allows `MusicElement.setBar()` to accept negative bar values (see Item #61).

**Recommended fix:** if negative bars are not intended, add a `min` parameter to `toNum()` or clamp in `setBar()`. If they are intended, document the rationale in a comment.

### 6. `colors()` tests share the `loadedColors` module cache across runs

**Location:** the two `colors()` tests (CSS-present, CSS-absent fallback).

`loadedColors` is module-scoped in `common.ts` and persists across the
file's vitest cases. The CSS-present test warms the cache; the
fallback test relies on `reload=true` to re-enter the branch. The
arrangement works today but is order-fragile — if Vitest's
`sequence.shuffle` is ever enabled, or a new `colors()` test runs
between them, the cache may carry stale state that hides a regression.

**Recommended fix:** add a `beforeEach` that clears the relevant
`document.body.style` properties and forces a `colors(true)` reset,
so any `colors()` test is independent of test order. Surfaced by
Vera 101-09.

### 7. Length assertion on `config.choirHues` uses literal `8` rather than `config.choirs[0].length`

**Location:** New "config.choirHues defines 8 hue values" test.

The test pins length to the literal `8`. The real domain invariant is
"one hue per choir" — i.e. `config.choirHues.length ===
config.choirs[0].length`. Replacing the literal with the derived
length keeps the assertion connected to the rule it expresses.
Surfaced by Vera 101-10.

## Investigation items

### I1. `toNum()` without `max` allows negative values to propagate

**Status:** resolved — code smell, not bug. Tracked as Item [#125](https://github.com/wainwright1000/spem-tools/issues/125).

**Location:** `src/ts/common.ts` lines 84–92; `src/ts/MusicElement.ts` line 67.

`MusicElement.setBar()` calls `toNum(b, false)` with no `max` parameter. Negative bar values are not clamped. Three consumers read the negative value before clamping occurs elsewhere:

- `MusicControls.setBar()` calls `getTimeFromBar(this.bar, ...)` with the negative value, which returns 0 (audio jumps to start).
- `MusicControls.setBar()` sets `barinput.value` to the negative string.
- `MusicScore.scrollSmooth()` uses `this.bar` in `barcurrentpct` before `intbar` is clamped, producing a negative scroll percentage.

However, all user-facing entry points clamp before reaching `setBar()`: `index.ts setBar()` wraps negatives to 139; `#handleControlsChanged()` clamps input to `[0, barCount-1]`; and the bar input keydown handler rejects non-digit keys. The negative path is only reachable via direct programmatic calls bypassing `index.ts`.

**Related:** Item #61 (setBar() accepts out-of-range bar values) — same class of problem: programmatic paths lack validation that user-facing paths already have.

## Already tracked

- [#104](https://github.com/wainwmr/spem-player/issues/104) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at boundary values.
- [#176](https://github.com/wainwmr/spem-player/issues/176) — (closed — completed) `getBarFromTime` and `getTimeFromBar` return 0 at final boundary, breaking audio sync at end of piece.
- Item [#125](https://github.com/wainwright1000/spem-tools/issues/125) — (closed — completed) toNum() without max allows negative bar values to propagate before clamping
