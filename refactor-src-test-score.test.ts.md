- **Generated:** 2026-06-10 09:45 UTC
- **Updated:** 2026-06-10
- **Commit:** 456b032
- **Scope:** src/test/score.test.ts
- **Target file hash:** 05636ced26a8e359c89e162c7b6cde4bafe63d12c2919c0de787e8e5ced1cdcd

## Summary

- Refactor items: 2
- Investigation items: 2
- Bugs filed: 0
- Tooling bugs filed: 1
- Audited: 2026-06-10

## File-level summary

`src/test/score.test.ts` (691 lines, 19.8 KB) tests the `music-score` custom element
(`MusicScore.ts`). It covers DOM lifecycle, SVG loading, bar highlighting,
score-type switching, click-to-seek, clef overlay, and part dimming.

**Architecture:**

- Vitest unit test with jsdom environment.
- Uses `MusicScore.define("music-score")` in `beforeAll`.
- Uses `waitForEvent` helper from `src/test/helpers.ts` to await custom events.
- Uses `globalThis.__SPEM_TEST_SVG_LOADER` (installed by `src/test/setup.ts`) to
  load fixture SVGs instead of real LilyPond-generated files.
- `handleScoreLoaded` is a local helper that asserts against module-level mutable
  globals (`expectedBar`, `expectedChoir`, `expectedPart`) set by `waitForEvent`.

**Consumption path:** Run via `npm run test:unit` or `npx vitest run src/test/score.test.ts`.

## Code character

Low error proneness but moderate maintenance friction. The dominant risk
categories are:

- **Repetitive setup:** `elem.scrollTo = vi.fn()` is duplicated in every test.
- **Mutable globals dependency:** `handleScoreLoaded` relies on `expectedBar`,
  `expectedChoir`, `expectedPart` module-level variables set by `waitForEvent`.
  Concurrent or overlapping event handlers would race on these globals (known
  issue, Item [#270](https://github.com/wainwright1000/spem-tools/issues/270)).
- **Fixture masking:** `makeFixtureSvg` silently falls back to `"modern"` for
  unknown score types, so the test for invalid score types does not exercise
  production error handling.

## Markers and attack vectors

- **Mapped markers:** #307 (closed, timeout under full suite load).
- **Unmapped markers:** None new.
- **Defensive gap:** no test for `getBars()` when `tspan` lacks `parentElement`
  or `parentElement.parentElement` (MusicScore.ts:502--503, uncovered branch).
- **Defensive gap:** no test for `#updatePartHighlight()` when `clusters.length`
  !== 5 (MusicScore.ts:422--425, uncovered branch).
- **Defensive gap:** no test for `#updatePartHighlight()` when `!cluster`
  (MusicScore.ts:431--433, uncovered branch).

## Test coverage

- **File:** `src/test/score.test.ts`
- **Status:** 24 tests pass (individual run). All-bars test times out under full
  Vitest suite load.
- **Coverage (2026-06-10):** MusicScore.ts statements 87.95%, branches 65.38%,
  functions 89.28%, lines 90.15%.
- **Uncovered MusicScore.ts lines:** 425 (clusters.length !== 5 early return),
  432--433 (!cluster early return), 503 (tspan missing grandparent).

**Must test:**

- `getBars()` with malformed SVG where `tspan` has no `parentElement`.
- `#updatePartHighlight()` when `clusters.length !== 5` or `!cluster`.

**Should test:**

- `setScoreType()` with an invalid score type under production import path
  (not fixture fallback).
- Rapid consecutive `setChoir()` calls (race condition, ticket #391).

**Skip:**

- `DOMPoint` polyfill removal — jsdom does not yet provide native DOMPoint
  (probe `probe-dompoint.cjs` confirmed).

## Call frequency

N/A — test file, not production code.

## Static analysis findings

None identified beyond the items in Refactor and Investigation sections below.

## Refactor items

### 1. Duplicated `scrollTo` mock in every test

**Location:** Every `it()` block (24 occurrences across the suite).

Each test repeats `elem.scrollTo = vi.fn()` because jsdom does not implement
`HTMLElement.scrollTo()`. The `beforeEach` block only sets `innerHTML`;
it does not install the mock.

**Recommended fix:** add `elem.scrollTo = vi.fn()` to `beforeEach` and remove
individual assignments.

### 2. `handleScoreLoaded` contains a placeholder comment

**Location:** Lines 40--41.

```typescript
const handleScoreLoaded = async (event: Event) => {
  // ... your logic ...
  return new Promise((resolve, reject) => {
```

The `// ... your logic ...` comment is a template remnant.

**Recommended fix:** remove the comment or replace with a brief description
("assert event detail against expected globals").

## Investigation items

### A. Test fixture masks invalid score-type behaviour

**Status:** unprocessed.

`fixtureScore.ts:27--34` falls back to `"modern"` for any unknown score type.
The test `"Changing score type to a bad one works"` passes because the fixture
returns a valid SVG; in production `#loadSvg()` would catch the import error,
return null, and leave the old SVG in the DOM.

**What would confirm this:** run the test against the real `import()` path
(temporarily bypass `__SPEM_TEST_SVG_LOADER`) and observe that the event does
not fire and the old SVG remains.

### B. Uncovered defensive branches in MusicScore.ts

**Status:** unprocessed.

Three defensive branches in MusicScore.ts are uncovered by `score.test.ts`:

1. `clusters.length !== 5` (line 422--425) — triggered by SVGs with fewer or
   more than 5 staves (e.g., OUP scores or corrupted files).
2. `!cluster` (line 431--433) — triggered by an invalid `partIndex`.
3. `!tspan.parentElement || !tspan.parentElement.parentElement` (line 502--503)
   — triggered by malformed SVG where `tspan` is not nested inside `g > text`.

**What would confirm this:** construct SVG fixtures that trigger each branch
and verify MusicScore handles them gracefully (no throw, highlight hidden,
bars array incomplete but not crashing).

## Already tracked

- **[#307](https://github.com/wainwmr/spem-player/issues/307)** —
  `score.test.ts` all-bars test times out under full Vitest suite load.
  *(Closed; workaround insufficient.)*
- **[#529](https://github.com/wainwmr/spem-player/issues/529)** —
  `test: score all-bars test times out under full Vitest suite load`.
  *(Todo, tooling bug)*
- Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) — (closed — completed)
  (open) Redesign `waitForEvent` to closure-based expectations.
