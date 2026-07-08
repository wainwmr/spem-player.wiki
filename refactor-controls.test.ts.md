# Refactor Report — packages/pwa/src/test/controls.test.ts

- **Generated:** 2026-06-23 21:31 UTC
- **Updated:** 2026-06-23 21:31 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/test/controls.test.ts
- **Target file hash:** 9c3de19628444664d571fac000b9098da6ec930d9b4bb0d9e3671c8d26bc62a5
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 10
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23

> 2026-06-23 reviewer pass (file CHANGED since 2026-06-17 via #643/#672 in-house play/pause icons + #634 button; line numbers in older items shifted). All 3 reviewers (pr-test + silent-failure + type-design) productive, 0 false all-clears, **0 production defects** — the suite is mostly sound but carries a test-quality cluster. Items 8-10 are new; item 5 sharpened with the confirmed live wrong-value instance. The two changed/new tests (#634 `<button>`/aria-label assertion, #643 attribution) are sound — the #643 `not-svgrepo` half is a weak, evadable compliance tripwire. The helpers.ts/event cluster (items 1, 5, 8, 9, 10) is a candidate test-hardening ticket (cf. canvas→[#706](https://github.com/wainwmr/spem-player/issues/706)) or a fold into open Item [#270](https://github.com/wainwright1000/spem-tools/issues/270)'s `waitForEvent` redesign.

## 1. File-level summary

`packages/pwa/src/test/controls.test.ts` (639 lines) tests the `MusicControls` custom element. It covers DOM construction, play/pause lifecycle, choir/part/bar changes, `setRecording` label rebuilds, keyboard input validation, rAF loop deduplication, autoplay rejection handling, and audio-ended cleanup. The file is consumed by `pnpm test` and `pnpm run test:unit` (Vitest, jsdom environment).

## 2. Code character

Moderate complexity with async event-driven tests. Uses a custom `waitForEvent` helper and module-level globals to correlate events with expected values. The dominant risks are: a silently passing no-op assertion pattern (now fixed), shared mutable state in the test helper, and coverage gaps in `MusicControls.ts`.

No markers, no console output, no commented-out code.

## 3. Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Global state in test helper:** `waitForEvent` mutates module-level `expectedBar/choir/part`, creating inter-test fragility.
- **Coverage gaps in MusicControls.ts:** `barinput.value` update in the rAF loop remains untested.

## 4. Test coverage

- **File:** `packages/pwa/src/test/controls.test.ts`
- **Status:** 25 tests pass.
- **Coverage of MusicControls.ts:** 95.38% statements, 78.04% branch, 100% functions, 99.45% lines.

### Untested lines in MusicControls.ts

- Line 273: `self.barinput.value = String(intbar)` inside the rAF loop (when bar input needs syncing during playback).

### Untested branches (inferred)

- `setChoir` / `setPart` / `setRecording` when `isPlaying()` is false.
- `#handleControlsChanged` when `barCount <= 0`.
- rAF loop branch where `barinput.value` already equals `intbar`.

### Must test

- `barinput.value` sync during playback loop.

### Should test

- `setChoir` / `setPart` when not playing (no replay branch).
- `#handleControlsChanged` defensive null guard.

### Skip

- Static DOM structure already well covered.

## 5. Call frequency

- Executed once per `pnpm test` or `pnpm run test:unit` invocation.
- `MusicControls.ts` is imported by `packages/pwa/src/ts/index.ts` and instantiated once per page load.

## 6. Static analysis findings

None. No lint errors, no TypeScript errors.

## 7. Defects

None identified.

## 8. Tech Debt

### 1. `waitForEvent` uses module-level mutable globals

**Location:** `packages/pwa/src/test/helpers.ts` lines 5–8 and 11–35; consumed by `controls.test.ts`.

`expectedBar`, `expectedChoir`, and `expectedPart` are declared at module scope and mutated by `waitForEvent`. The `handleChange` callback reads these globals. If two `waitForEvent` calls are in flight concurrently, the later call overwrites the expected values of the earlier one.

**Recommended fix:** pass expected values through closure or return a structured object from `waitForEvent`, eliminating the globals.

**Tracked:** Workbench Item [#270](https://github.com/wainwright1000/spem-tools/issues/270).

### 2. `matchesWildcard` should live in shared helpers

**Location:** `packages/pwa/src/test/controls.test.ts` lines 11–14.

This utility is defined locally in the test file. `waitForEvent` was extracted to `packages/pwa/src/test/helpers.ts` in e660300; `matchesWildcard` remains local.

**Recommended fix:** extract to `packages/pwa/src/test/helpers.ts` alongside `waitForEvent`.

### 3. `getMP3filename` test uses wildcard matching

**Location:** `packages/pwa/src/test/controls.test.ts` lines 343–353.

The test asserts `/audio/*/default.mp3` and `/audio/*/Choir 3-Bass.mp3` using `matchesWildcard`. This masks exact filename formatting issues (for example, spaces, encoding, or path separators).

**Recommended fix:** assert the exact expected string using `config.audio_prefix` and `config.recording` values.

### 4. Missing `max` attribute assertion on bar input

**Location:** `packages/pwa/src/test/controls.test.ts` line 98.

The test checks `min="0"` but never checks `max`. The actual `max` is set from `barCount` (line 110 of `MusicControls.ts`), which may be 138 or 139 depending on the unresolved off-by-one discrepancy (Item #121).

**Recommended fix:** add an assertion for the `max` attribute value.

### 5. Falsy-zero guards in `handleChange` skip assertions when the expected value is 0

**Location:** `packages/pwa/src/test/controls.test.ts` lines 254–256.

```typescript
if (expectedChoir) expect(d.position.choir).toBe(expectedChoir);
if (expectedPart) expect(d.position.part).toBe(expectedPart);
if (expectedBar) expect(d.position.bar).toBe(expectedBar);
```

The `if` guards treat `0` as falsy, so assertions for `choir === 0`, `part === 0` or `bar === 0` are silently skipped. The test passes today because the current cases do not rely on these values, but the guard pattern is the same silent-no-op family as the fixed `toBeNull` issue.

**Recommended fix:** assert only when the expected value is not `undefined`/`null`, e.g. `if (expectedChoir !== undefined) expect(...).toBe(expectedChoir);`, or pass the expected values into a closure-based helper and assert unconditionally.

**Tracked:** Ticket [#545](https://github.com/wainwmr/spem-player/issues/545) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)); the finding is captured in this refactor item.

**Sharpened 2026-06-23 (all 3 reviewers, confirmed live):** the guards are now at lines ~273-275; the canonical live instance is the "Changing choirs" test (~line 240-245), which passes `expectedChoir = 0` for a choir actually set to `2`. So the assertion is both **silently skipped** (0 is falsy) **and carries a wrong expected value** — the named test verifies only that *an* event fires, never the choir. It bites exactly this one assertion today (all other call sites pass truthy/`undefined`), but it is a latent trap for any future `0`-expecting case. Fix: guard `!== undefined` **and** correct that call site to `2`.

### 6. Event-helper tidy-ups (Vera gate finding 541-03, cycle 1)

**Location:** `handleAudioStarted` (~line 146), `handleChange` (~line 247), `packages/pwa/src/test/helpers.ts` `waitForEvent`.

Pre-existing, none load-bearing: (a) the `new Promise((resolve, reject) => { try ... })` executor inside the `async` helpers is redundant — an async function that throws already returns a rejected promise; copy-paste residue from the linked the-koi.com article. (b) `// ... your logic ...` tutorial boilerplate appears twice, and one comment marker is doubled (`// //`). (c) `waitForEvent` hangs on a never-fired event until the Vitest timeout, producing a generic timeout rather than a failure naming the missing event. (d) `handleAudioStarted` could assert `detail.position` is defined for a marginally stronger contract check (the sibling `handleChange` already covers the `fireEvent` contract).

**Recommended fix:** (a), (b) and (d) are largely subsumed by item 1's closure-based redesign (Item [#270](https://github.com/wainwright1000/spem-tools/issues/270)); fold (c) in if that redesign lands. No tickets — Refactor bucket.

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q6/Q7-qualifying in principle, but each sub-item is trivial and subsumed by the `waitForEvent` redesign in item 1.

### 7. Bar input `max` attribute is unasserted (was Investigation I1)

**Location:** `MusicControls.ts`, line 110; `packages/pwa/src/test/controls.test.ts` line 98.

The bar input `max` is set to `String(barCount)`. Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) (bar input clamps to 137 but bar 139 is valid) is now closed-completed, so the underlying barCount question is resolved. The test still does not assert the `max` value, leaving the resolved behaviour unguarded by a regression test.

**Recommended fix:** add an assertion for the `max` attribute value in `controls.test.ts`.

**Tracked:** Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) (closed-completed).

**BT-v2 reclassification 2026-06-17:** Tech Debt (RR-only). Real, not broken. Q7-qualifying (pins the resolved barCount behaviour), but a single attribute assertion is trivial and rides along with item 4.

### 8. `waitForEvent` has no timeout — a dropped-event regression becomes an opaque flake (new 2026-06-23)

**Location:** `packages/pwa/src/test/helpers.ts` `waitForEvent` (~lines 22-34); exercised by every `await waitingfor*` in `controls.test.ts`.

`waitForEvent` returns a promise that settles only inside the event listener — no timeout, no rejection if the event never arrives. If a `MusicControls` regression stops dispatching an awaited event, the `await` blocks until Vitest's generic 5s test timeout and is reported as "test timed out", not "expected `music-controls-changed` to fire, it did not". The named assertion on the next line never runs. Highest-leverage of the cluster: one fix protects every event test. Real, **not broken** today (events fire in normal runs) — a diagnostic-quality footgun on a future regression. Q7. **Recommended fix:** add a `setTimeout` that rejects with a named error (`Timed out waiting for "<event>"`), clearing it in the listener. Part of the Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) redesign. (silent-failure-hunter, 2026-06-23.)

### 9. `expect(d).not.toBeNull()` is structurally vacuous (new 2026-06-23)

**Location:** `packages/pwa/src/test/controls.test.ts` `handleAudioStarted` (~line 170) and `handleChange` (~line 272).

`fireEvent` (`MusicElement.ts:94-108`) always constructs a non-null `detail: { position }`, so `expect(d).not.toBeNull()` can never fail — it reads as a payload-shape check but checks nothing reachable, inflating the apparent assertion count. Real, not broken (a vacuous assertion). Q7. **Recommended fix:** replace with a real shape assertion, e.g. `expect(d.position).toMatchObject({ choir, part, bar })`, which also subsumes item 5's skipped checks. (silent-failure-hunter, 2026-06-23.)

### 10. The event handlers discard the existing `#646` typed event contract (new 2026-06-23)

**Location:** `packages/pwa/src/test/controls.test.ts` (~lines 170, 271) + `helpers.ts:14` (`handler: (event: Event) => Promise<any>`).

`(event as CustomEvent).detail` yields `any`, so `d.position.choir/part/bar` is unchecked. Production already ships a complete typed contract — `Position` / `MusicEventDetail` / `MusicEventType` plus an `HTMLElementEventMap` augmentation (`common.ts:8-67`, added under #646) — so a listener added via `addEventListener("music-controls-changed", …)` receives `CustomEvent<MusicEventDetail>` with no cast. Renaming a `Position` field breaks production consumers (e.g. `MusicCanvasWatcher`) at compile time, but this test keeps passing against the stale shape — a maintainability regression against a deliberately-built type surface. Real, not broken. Q7. **Recommended fix:** type the handler `(event: CustomEvent<MusicEventDetail>)` (import from `../ts/common`) and generic `waitForEvent`'s `handler` param so callers get the narrow type end to end. (type-design-analyzer, 2026-06-23.)

## 9. Investigations

None identified.

## 10. False Positives

None identified.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

### Previously tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
- [#541](https://github.com/wainwmr/spem-player/issues/541) — (closed — completed) No-op `toBeNull` assertion in `handleAudioStarted` (refactor item 1 above; fixed on `andrew/541-fix-tobeNull-assertion`, merged as b22d616).
- [#544](https://github.com/wainwmr/spem-player/issues/544) — (closed — not_planned) eslint: no-op expect guard disabled for test files — the lint barrier whose absence let item 1 survive (Vera 541-01).
- [#545](https://github.com/wainwmr/spem-player/issues/545) — (closed — not_planned) Falsy-zero guards in `handleChange` silently skip choir/part/bar assertions when the expected value is 0. Closed as tech debt under #483 / Epic #481; captured in Tech Debt item 5 above.
- Item [#121](https://github.com/wainwright1000/spem-tools/issues/121) — (closed — completed) Bar input clamps to 137 but bar 139 is valid (Workbench).
- (resolved 2026-06-15) `setRecording()` now has dedicated tests verifying label rebuild, switching back, and selection preservation (`controls.test.ts` lines 77–126). The previous Tech Debt item 6 "No test for `setRecording()`" is addressed.
- (resolved 2026-06-15) Audio-ended handling and rAF loop cancellation now have dedicated tests (`controls.test.ts` lines 592–638), covering Ticket [#402](https://github.com/wainwmr/spem-player/issues/402).
