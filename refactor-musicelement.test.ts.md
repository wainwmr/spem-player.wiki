- **Generated:** 2026-05-19 07:22 UTC
- **Updated:** 2026-05-19 07:22 UTC
- **Commit:** c0b846e
- **Scope:** packages/pwa/src/test/musicelement.test.ts
- **Target file hash:** 5bb3842d7c7af588a53b260b3c25454c505ff6d3160203c8510b94b5ec8ba55b

## Summary

- Defects: 0
- Tech Debt: 5
- Investigations: 1
- False Positives: 0
- Dispositions: open 6, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-05-19

## File-level summary

`packages/pwa/src/test/musicelement.test.ts` (39 lines) tests the `MusicElement` base class. It verifies that `adoptedCallback` is callable, that `attributeChangedCallback` handles unknown attributes and duplicate values, and that `define()` catches duplicate custom element registration.

## Code character

Minimal and shallow. Four tests, zero assertions originally. Every test called code but never verified the outcome — the file read like a smoke test suite that confirmed methods were callable without throwing. **Resolved by PR [#378](https://github.com/wainwmr/spem-player/issues/378):** all four tests now have meaningful assertions (no-throw boundary, observable-state absence-of-mutation, `fireEvent` no-dispatch, first-class-wins for the duplicate-define case).

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Assertion-free tests:** All four tests lack assertions. They verify absence of exceptions but not correctness of behaviour.
- **Misnamed test:** "bad attribute logs warning" describes behaviour that does not exist in the source.

## Test coverage

- **File:** `packages/pwa/src/test/musicelement.test.ts`
- **Status:** 4 tests pass.
- **Coverage of MusicElement.ts:** 33.33% statements, 23.52% branch, 46.15% functions, 31.42% lines.

**Untested in MusicElement.ts:**

- Lines 34–47: all five `attributeChangedCallback` cases (`recording`, `choir`, `part`, `bar`, `playing`).
- Lines 54–100: `setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`, `isPlaying`, `fireEvent`.

**Must test:**

- Every setter method (`setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`) with valid and boundary inputs.
- `attributeChangedCallback` for each known attribute, verifying the correct setter is invoked.
- `fireEvent` dispatches a `CustomEvent` with the correct `detail.position`.
- `isPlaying()` returns the current `playing` state.

**Should test:**

- `toNum` integration in setters (clamping, out-of-range values).
- `connectedCallback` and `disconnectedCallback` lifecycle hooks.

**Skip:**

- `adoptedCallback` — empty in source, no behaviour to test.

## Call frequency

- Test file executed once per `npm run test` or `npm run coverage` invocation.
- `MusicElement.ts` is instantiated once per page load via its subclasses (`MusicControls`, `MusicScore`, `MusicCanvas`, `MusicCanvasWatcher`).
- `attributeChangedCallback` fires on every attribute change during component lifecycle and user interaction.
- `fireEvent` dispatches events on every state change (choir, part, bar, playing, recording) and during playback loop updates (~60 Hz via `MusicControls`).

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Defects

None identified.

## Tech Debt

### 1. All four tests lack assertions — RESOLVED `open`

**Resolved by PR [#378](https://github.com/wainwmr/spem-player/issues/378).** All four tests now carry meaningful assertions:

- `adoptedCallback` — no-throw boundary assertion.
- `attributeChangedCallback` "bad attribute" — observable-state absence-of-mutation (no setter invoked).
- `attributeChangedCallback` short-circuit — `fireEvent` no-dispatch on duplicate value.
- `define()` duplicate — first-class-wins (the original constructor remains registered).

### 2. Misnamed test: "bad attribute logs warning" `open`

**Location:** Lines 17–23.

The test name claims a warning is logged, but `MusicElement.ts` line 48–49 shows `default: break;` with no logging. The test does not assert that a warning was logged, so the name is doubly misleading.

**Recommended fix:** rename to "unknown attribute is ignored" or implement warning logging in the source and add an assertion.

### 3. No tests for any setter method `open`

**Location:** `MusicElement.ts`, lines 53–80.

`setChoir`, `setPart`, `setBar`, `setPlaying`, and `setRecording` are entirely untested. These are the core state-mutation methods of the base class.

**Recommended fix:** add tests for each setter:

- Valid input updates the property.
- Out-of-range input is clamped by `toNum`.
- Each setter fires a `music-controls-changed` event.

### 4. No test for `fireEvent` `open`

**Location:** `MusicElement.ts`, lines 86–101.

The event dispatch mechanism is untested. There is no verification that `CustomEvent` is created with the correct `detail.position` or that it bubbles.

**Recommended fix:** add a test that listens for the event, calls `fireEvent`, and asserts the event detail matches the element's current state.

### 5. No test for `isPlaying()` `open`

**Location:** `MusicElement.ts`, lines 82–84.

This trivial getter is untested.

**Recommended fix:** add a test that sets `playing` to true and asserts `isPlaying()` returns true.

## Investigations

### I1. Is "bad attribute logs warning" documenting intended or actual behaviour? `open`

**Location:** `packages/pwa/src/test/musicelement.test.ts`, line 17; `packages/pwa/src/ts/MusicElement.ts`, line 48–49.

The test name describes logging that does not exist in the source. Either the logging was never implemented, or the test name was copied from a different project. The test itself does not assert logging, so the mismatch went unnoticed.

**Evidence needed:** check git history for when this test was added and whether a `console.warn` or similar was removed subsequently.

**Resolved 2026-05-19:** Not a bug — `console.log` removed intentionally by #154; test name stale. Rename to "unknown attribute is ignored".

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated waitForEvent test helper to `packages/pwa/src/test/helpers.ts`.
- Item [#134](https://github.com/wainwright1000/spem-tools/issues/134) — (closed — completed) Is 'bad attribute logs warning' test documenting intended or actual behaviour?
