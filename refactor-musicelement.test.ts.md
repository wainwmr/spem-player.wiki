- **Generated:** 2026-05-19 07:22 UTC
- **Updated:** 2026-06-17
- **Commit:** c0b846e
- **Scope:** packages/pwa/src/test/musicelement.test.ts
- **Target file hash:** 5bb3842d7c7af588a53b260b3c25454c505ff6d3160203c8510b94b5ec8ba55b

## Summary

- Defects: 0
- Tech Debt: 3
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/musicelement.test.ts` (103 lines) tests the `MusicElement` base class. It verifies that `adoptedCallback` is callable, that `attributeChangedCallback` ignores unknown attributes and short-circuits on duplicate values, and that `define()` catches duplicate custom element registration.

## Code character

Minimal and focused. Four tests with meaningful assertions added by PR [#378](https://github.com/wainwmr/spem-player/issues/378). No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Missing coverage:** `setChoir`, `setPart`, `setBar`, `setPlaying`, `setRecording`, `fireEvent`, and `isPlaying()` are not directly unit-tested.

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

The three items below are a coherent unit of missing unit tests for the `MusicElement` base class. Each qualifies under Q7 (Maintainable) because it pins a specific currently-unverified behaviour with a fast test. Bundled together they are ticketable Tech Debt; split apart each is too trivial for a standalone ticket.

### 1. No tests for setter methods `open`

**Location:** `MusicElement.ts`, lines 59–86.

`setChoir`, `setPart`, `setBar`, `setPlaying`, and `setRecording` are not directly tested. These are the core state-mutation methods of the base class.

**Recommended fix:** add tests for each setter:

- Valid input updates the property.
- Out-of-range input is clamped by `toNum`.
- Each setter fires a `music-controls-changed` event.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 2–3). Q7-qualifying (pins specific setter behaviour), but not worth a standalone ticket on its own.

### 2. No test for `fireEvent` `open`

**Location:** `MusicElement.ts`, lines 92–107.

The event dispatch mechanism is not directly tested. There is no verification that `CustomEvent` is created with the correct `detail.position` or that it bubbles.

**Recommended fix:** add a test that listens for the event, calls `fireEvent`, and asserts the event detail matches the element's current state.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 1 and 3). Q7-qualifying (pins event-dispatch contract), but not worth a standalone ticket on its own.

### 3. No test for `isPlaying()` `open`

**Location:** `MusicElement.ts`, lines 88–90.

This getter is not directly tested.

**Recommended fix:** add a test that sets `playing` to true and asserts `isPlaying()` returns true.

**BT-v2 reclassification 2026-06-17:** Tech Debt (ticketable as a coherent unit with items 1–2). Q7-qualifying (pins getter contract), but too trivial for a standalone ticket.

## Investigations

None identified.

## False Positives

### F1. All four tests lack assertions (was Tech Debt 1)

The claim is no longer real. PR [#378](https://github.com/wainwmr/spem-player/issues/378) added meaningful assertions to all four tests: no-throw boundary, observable-state absence-of-mutation on unknown attributes, `fireEvent` no-dispatch on duplicate values, and first-class-wins for duplicate `define()`. Verified against `main` (`musicelement.test.ts`, lines 20–102). Reclassified 2026-06-17.

### F2. "bad attribute logs warning" misnamed test (was Tech Debt 2 / Investigation I1)

The claim is no longer real. The test was renamed to "attributeChangedCallback ignores unknown attribute names" (`musicelement.test.ts`, line 41). The original name implied logging that `MusicElement.ts` has never performed (the `default` branch is a bare `break`). Reclassified 2026-06-17.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated waitForEvent test helper to `packages/pwa/src/test/helpers.ts`.
- [#378](https://github.com/wainwmr/spem-player/issues/378) — (closed — completed) Add meaningful assertions to `musicelement.test.ts`. Resolved all four previously assertion-free tests.
- Item [#134](https://github.com/wainwright1000/spem-tools/issues/134) — (closed — completed) Is 'bad attribute logs warning' test documenting intended or actual behaviour? Test renamed; no missing logging behaviour.
