- **Generated:** 2026-05-18 23:23 UTC
- **Updated:** 2026-06-12
- **Commit:** b22d616
- **Scope:** packages/pwa/src/test/controls.test.ts
- **Target file hash:** dd5e6b57642bcca797a464c172313c6b879a78aeab0f89f2b2fab87087a40ada

## Summary

- Defects: 0
- Tech Debt: 10
- Investigations: 1
- False Positives: 0
- Dispositions: open 11, fixed 0, accepted 0, resolved 0
- Bugs filed: 1
- Audited: 2026-05-18

## File-level summary

`packages/pwa/src/test/controls.test.ts` (563 lines) tests the `MusicControls` custom element. It covers DOM construction, play/pause lifecycle, choir/part/bar changes, keyboard input validation, rAF loop deduplication, and autoplay rejection handling. The file is consumed by `npm run test` (Vitest, jsdom environment).

## Code character

Moderate complexity with async event-driven tests. Uses a custom `waitForEvent` helper and module-level globals to correlate events with expected values. The dominant risks are: a silently passing no-op assertion, shared mutable state in the test helper, and coverage gaps in `MusicControls.ts`.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **No-op assertion:** `expect(...).not.toBeNull` without call parentheses always passes.
- **Global state in test helper:** `waitForEvent` mutates module-level `expectedBar/choir/part`, creating inter-test fragility.
- **Coverage gaps in MusicControls.ts:** `setRecording()` and `barinput.value` update in the rAF loop are untested.

## Test coverage

- **File:** `packages/pwa/src/test/controls.test.ts`
- **Status:** 20 tests pass.
- **Coverage of MusicControls.ts:** 94.05% statements, 77.5% branch, 93.33% functions, 97.7% lines.

**Untested lines in MusicControls.ts:**

- Line 257: `self.barinput.value = String(intbar)` inside the rAF loop (when bar input needs syncing during playback).
- Lines 291–293: `setRecording()` method (changes recording, seeks audio, replays if playing).

**Untested branches (inferred):**

- `setChoir` / `setPart` / `setRecording` when `isPlaying()` is false.
- `#handleControlsChanged` when `barCount <= 0`.
- rAF loop branch where `barinput.value` already equals `intbar`.

**Must test:**

- `setRecording()` behaviour (seek, replay, audio source change).
- `barinput.value` sync during playback loop.
- `max` attribute on the bar input field.
- Recording dropdown change via UI.

**Should test:**

- `setChoir` / `setPart` when not playing (no replay branch).
- `#handleControlsChanged` defensive null guard.

**Skip:**

- Static DOM structure already well covered.

## Call frequency

- Executed once per `npm run test` or `npm run coverage` invocation.
- `MusicControls.ts` is imported by `packages/pwa/index.ts` and instantiated once per page load.

## Static analysis findings

None. No lint errors, no TypeScript errors.

## Defects

None identified.

## Tech Debt

### 1. No-op assertion in `handleAudioStarted` `open`

**Location:** Line 123.

```typescript
expect((event as CustomEvent).detail).not.toBeNull;
```

Missing call parentheses `()`. The expression evaluates the function reference, which is always truthy, so the assertion never fails regardless of the `detail` value.

**Recommended fix:** add parentheses: `expect(...).not.toBeNull()`. **Fixed in [#541](https://github.com/wainwmr/spem-player/issues/541)** — parentheses added; the assertion now genuinely checks `detail`.

### 2. `waitForEvent` uses module-level mutable globals `open`

**Location:** Lines 5–8 and 11–35.

`expectedBar`, `expectedChoir`, and `expectedPart` are declared at module scope and mutated by `waitForEvent`. The `handleChange` callback reads these globals. If two `waitForEvent` calls are in flight concurrently, the later call overwrites the expected values of the earlier one.

**Recommended fix:** pass expected values through closure or return a structured object from `waitForEvent`, eliminating the globals.

### 3. `matchesWildcard` should live in shared helpers `open`

**Location:** Lines 37–40.

This utility is defined locally in the test file. `waitForEvent` was extracted to `packages/pwa/src/test/helpers.ts` in e660300; `matchesWildcard` remains local.

**Recommended fix:** extract to `packages/pwa/src/test/helpers.ts` alongside `waitForEvent`.

### 4. `getMP3filename` test uses wildcard matching `open`

**Location:** Lines 315–325.

The test asserts `/audio/*/default.mp3` and `/audio/*/Choir 3-Bass.mp3` using `matchesWildcard`. This masks exact filename formatting issues (for example, spaces, encoding, or path separators).

**Recommended fix:** assert the exact expected string using `config.audio_prefix` and `config.recording` values.

### 5. Missing `max` attribute assertion on bar input `open`

**Location:** Line 98.

The test checks `min="0"` but never checks `max`. The actual `max` is set from `barCount` (line 110 of `MusicControls.ts`), which may be 138 or 139 depending on the unresolved off-by-one discrepancy (Item #121).

**Recommended fix:** add an assertion for the `max` attribute value.

### 6. No test for `setRecording()` `open`

**Location:** `MusicControls.ts`, lines 290–294.

Changing the recording attribute is untested. This method seeks the audio to the correct time for the new recording and restarts playback if currently playing.

**Recommended fix:** add a test that sets `recording`, verifies the audio source changes, and checks that playback continues.

### 7. No test for `barinput.value` update during playback `open`

**Location:** `MusicControls.ts`, line 257.

During the rAF loop, if the current bar differs from the input field value, the input is updated. The existing rAF tests mock `requestAnimationFrame` but do not verify this sync path.

**Recommended fix:** in the rAF test, set `barinput.value` to a different bar before running the captured callback, then assert it updates.

### 8. No test for recording dropdown UI changes `open`

**Location:** General.

The test covers choir, part, and bar dropdown changes but not recording selection. The `MusicControls` constructor builds a recording dropdown (not visible in the test's HTML comment but present in `connectedCallback`).

**Recommended fix:** add a test that changes the recording select and verifies the `music-controls-changed` event fires with the correct recording.

### 9. Event-helper tidy-ups (Vera gate finding 541-03, cycle 1) `open`

**Location:** `handleAudioStarted` (~line 146), `handleChange` (~line 247), `packages/pwa/src/test/helpers.ts` `waitForEvent`.

Pre-existing, none load-bearing: (a) the `new Promise((resolve, reject) => { try ... })` executor inside the `async` helpers is redundant — an async function that throws already returns a rejected promise; copy-paste residue from the linked the-koi.com article. (b) `// ... your logic ...` tutorial boilerplate appears twice, and one comment marker is doubled (`// //`). (c) `waitForEvent` hangs on a never-fired event until the Vitest timeout, producing a generic timeout rather than a failure naming the missing event. (d) `handleAudioStarted` could assert `detail.position` is defined for a marginally stronger contract check (the sibling `handleChange` already covers the `fireEvent` contract).

**Recommended fix:** (a), (b) and (d) are largely subsumed by item 2's closure-based redesign (Item [#270](https://github.com/wainwright1000/spem-tools/issues/270)); fold (c) in if that redesign lands. No tickets — Refactor bucket.

### 10. Falsy-zero guards in `handleChange` skip assertions when the expected value is 0 `open`

**Location:** Lines 254–256.

```typescript
if (expectedChoir) expect(d.position.choir).toBe(expectedChoir);
if (expectedPart) expect(d.position.part).toBe(expectedPart);
if (expectedBar) expect(d.position.bar).toBe(expectedBar);
```

The `if` guards treat `0` as falsy, so assertions for `choir === 0`, `part === 0` or `bar === 0` are silently skipped. The test passes today because the current cases do not rely on these values, but the guard pattern is the same silent-no-op family as item 1.

**Recommended fix:** assert only when the expected value is not `undefined`/`null`, e.g. `if (expectedChoir !== undefined) expect(...).toBe(expectedChoir);`, or pass the expected values into a closure-based helper and assert unconditionally.

**Tracked:** Ticket [#545](https://github.com/wainwmr/spem-player/issues/545) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)); the finding is captured in this refactor item.

## Investigations

### I1. Bar input `max` attribute may reflect barCount off-by-one `open`

**Location:** `MusicControls.ts`, line 110.

The bar input `max` is set to `String(barCount)`. If `barCount` is 138 (as `lily.ts` calculates), the max is 138. However, Item #121 notes that bar 139 is valid. The test does not assert the max value, so this discrepancy is not guarded.

**Evidence needed:** determine whether `barCount` should be 139 and whether the input max should match. If so, update both `MusicControls.ts` and the test.

**Related Workbench item:** #121 (Bar input clamps to 137 but bar 139 is valid).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
- Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) — (closed — completed) Bar input clamps to 137 but bar 139 is valid (Workbench).
- [#541](https://github.com/wainwmr/spem-player/issues/541) — (closed — completed) No-op `toBeNull` assertion in `handleAudioStarted` (refactor item 1 above; fixed on `andrew/541-fix-tobeNull-assertion`, merged as b22d616).
- [#544](https://github.com/wainwmr/spem-player/issues/544) — (closed — not_planned) eslint: no-op expect guard disabled for test files — the lint barrier whose absence let item 1 survive (Vera 541-01).
- [#545](https://github.com/wainwmr/spem-player/issues/545) — (closed — not_planned) Falsy-zero guards in `handleChange` silently skip choir/part/bar assertions when the expected value is 0. Closed as tech debt under #483 / Epic #481; captured in refactor item 10 above.
