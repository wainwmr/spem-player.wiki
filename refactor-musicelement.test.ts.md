- **Generated:** 2026-05-19 07:22 UTC
- **Updated:** 2026-06-23 05:43 UTC; 2026-07-16 (post-merge #813, a1fa4ae: added compile-time exhaustiveness probe)
- **Commit:** 92d6b37
- **Scope:** packages/pwa/src/test/musicelement.test.ts
- **Target file hash:** 0f2b1ebe5c3393fe2540877b419c47d5e351ba50f6f8d3b157fbe6adbf720efa
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23

## File-level summary

`packages/pwa/src/test/musicelement.test.ts` (126 lines, 5 tests) tests the `MusicElement` base class. It verifies that `adoptedCallback` is callable and mutates no state; that `attributeChangedCallback` ignores unknown attributes and short-circuits on duplicate values; that `define()` catches duplicate custom-element registration and keeps the first class; and (added by #673/#646) that `fireEvent`'s typed `CustomEvent<MusicEventDetail>` contract holds, with a `@ts-expect-error` compile-time guard that `fireEvent` rejects non-`MusicEventType` names. PR #813 added a second `@ts-expect-error` probe (`_ProbeMap`/`_ProbeUnion`/`_ProbeExhaustive`) that pins the `AssertNever<Exclude<...>>` exhaustiveness mechanism used to keep `MusicEventType` and `HTMLElementEventMap` in lockstep in `common.ts`.

## Code character

Minimal and focused, with substantial and largely accurate "why-not-what" comments. Five tests with meaningful assertions (assertions added by PR [#378](https://github.com/wainwmr/spem-player/issues/378); the typed-event test added by [#673](https://github.com/wainwmr/spem-player/issues/673)). No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Investigated false positive:** `setChoir` clamps to `config.choirs[0].length - 1`. `config.choirs` is `[[8 labels],[8 labels]]`, so the bound is 7 = the correct max choir index (0-7), pinned by the config invariant comment. Not a bug.
- **Missing coverage (code-under-test):** `setPart`, `setBar`, `setPlaying`, `setRecording`, `isPlaying`, and 4 of 5 `attributeChangedCallback` dispatch branches (recording/part/bar/playing) are not directly tested. `setChoir` and `fireEvent` are now covered (test 5).

## Test coverage

- **File:** `packages/pwa/src/test/musicelement.test.ts`
- **Status:** 5 tests pass.
- **Coverage of MusicElement.ts (via this file):** 52.77% statements, 35.29% branch, 61.53% functions, 51.42% lines (2026-06-23). Uncovered: lines 42-43, 48-55 (recording/part/bar/playing dispatch), 67-91 (`setPart`/`setBar`/`setPlaying`/`setRecording`/`isPlaying`).

**Must test:** each remaining setter (`setPart`/`setBar`/`setPlaying`/`setRecording`) with valid + boundary/clamp inputs and event emission; `isPlaying()`; `attributeChangedCallback` dispatch for each handled attribute.

**Should test:** the `setPart` `"all"` special-case; `setPlaying` string-vs-boolean coercion; `setRecording` NaN->0 mapping.

**Skip:** `adoptedCallback` (empty in source).

## Call frequency

- Test file executed once per `pnpm test` / `pnpm run coverage` invocation (part of `ci`).
- `MusicElement.ts` is instantiated once per page load via its subclasses (`MusicControls`, `MusicScore`, `MusicCanvas`, `MusicCanvasWatcher`).
- `attributeChangedCallback` fires on every attribute change; `fireEvent` dispatches on every state change and during the playback loop (~60 Hz via `MusicControls`).

## Static analysis findings

None. No lint errors, no TypeScript errors. Windows anti-pattern grep: clean.

## Defects

None identified. 0 defects: nothing produces a wrong result on a path reachable in normal use. Findings below are all real-but-not-broken tech debt (bug-hunt 2026-06-23, per-file HIGH risk, 5 has-vera reviewers, all productive with substantiated clean-lists).

## Tech Debt

### 1. Setter / getter / dispatch coverage gap (Q7) `open`

**Location:** code-under-test `MusicElement.ts:42-43,48-55,67-91`.

`setPart`/`setBar`/`setPlaying`/`setRecording`, `isPlaying()`, and 4 of 5 `attributeChangedCallback` dispatch branches are unverified. A regression in any untested setter (wrong clamp, the `setPlaying` string coercion, `setRecording` NaN mapping, the `setPart` "all" case) ships unflagged. **Reduced** from the 2026-06-17 report (was TD1 setters + TD3 isPlaying): #673 added `setChoir` + `fireEvent` coverage. Q7 (pins production state-mutation behaviour). Kept report-only (was already report-only at larger size; the reduced gap does not earn a standalone ticket).

**Recommended fix:** add per-setter behavioural tests asserting resulting state + the emitted `position`, plus an `isPlaying()` test and per-attribute dispatch tests, mirroring the existing `setChoir` coverage.

### 2. Vacuous no-throw assertions on async methods (Q7) `open`

**Location:** `musicelement.test.ts:59-61` (and the latent twin at `:34`).

`expect(() => elem.attributeChangedCallback(...)).not.toThrow()` cannot catch a thrown error: an `async` method with no `await` returns a rejected promise rather than throwing synchronously, so the assertion passes unconditionally. Confirmed by pr-test-analyzer and silent-failure-hunter; not masking a live throw today (`toNum`/`toRecordingIndex` are total). The `adoptedCallback` no-throw (`:34`) is sound only because that method is sync — but `connectedCallback` is already `async`, so it is a latent twin.

**Recommended fix:** drop the no-throw wrapper (the state/spy assertions carry the test) or `await expect(...).resolves.toBeUndefined()`.

### 3. `@ts-expect-error` typed-event test precision (Q7) `open`

**Location:** `musicelement.test.ts:105-125`.

The #646 compile-guard cluster has four precision gaps (type-design + silent-failure + pr-test): (a) `@ts-expect-error` is statement-scoped, so it pins "a type error on that line", not specifically the event-NAME contract — a future second argument would silently lose the name test (empirically verified: a valid name + bad 2nd arg still satisfies it); (b) the line dispatches a real runtime `CustomEvent("not-a-music-event")` with no assertion — use an unexecuted arrow to keep it type-only; (c) only 1 of 12 event names is exercised (mitigated by the common.ts coverage assertion, see cross-cutting note); (d) the contract is enforced by `check:types`, not by `vitest run` — a green test run does not validate it. The intended "widen `MusicEventType` back to `string` -> tsc TS2578" direction IS still load-bearing.

PR #813 added a separate exhaustiveness probe (`_ProbeMap`/`_ProbeUnion`/`_ProbeExhaustive`, lines 9-17) that validates the `AssertNever<Exclude<...>>` guard in `common.ts`; it does not close the four #646 precision gaps above, but it does pin the mechanism that protects the real `MusicEventType`/`HTMLElementEventMap` lockstep.

**Recommended fix:** keep the bad name the sole argument (comment that no 2nd arg may be added); make the call an unexecuted arrow; note the guard is enforced by `check:types`.

### 4. Assertion and comment precision (Q7) `open`

**Location:** `musicelement.test.ts:53-57, 92-94, 119-121, 76-85`.

(a) `received[0].position.choir).toBe(3)` reads as value-correctness but only proves field copy-through; input 3 exercises neither the clamp nor the `Math.floor(n+HDSQTIME)` rounding, and couples the event-contract test to config data (pr-test M1). (b) Two comments are imprecise: lines 53-57 scope the `fireEvent`-spy guard to "the default branch" when it covers the whole call path (under-claim); the test-4 "would either throw OR replace" comment implies `customElements.define` can replace a registration, which it cannot (comment-analyzer). (c) The short-circuit spy cannot distinguish early-return from switch-fall-through (diagnostic precision only; the test still has teeth).

**Recommended fix:** move value-correctness to the dedicated `setChoir` test (TD1); reword the two comments; optionally assert no event on the equal-value call.

### 5. Test hygiene: global custom-element tag leak (Q7) `open`

**Location:** `musicelement.test.ts:90-103`.

The duplicate-registration test registers the permanent global tag `test-control-duplicate`, which `customElements` cannot unregister. Fine under Vitest per-file isolation, but the tag is a shared worker-global resource; a future same-worker reuse would collide (pr-test L1).

**Recommended fix:** use a collision-proof tag (counter / `randomUUID` suffix) so the test is re-entrant.

### 6. Snapshot-block duplication (below rule-of-three) `open`

**Location:** `musicelement.test.ts:27-39, 46-66`.

Tests 1 and 2 repeat an identical 5-field state-snapshot + paired assertions. Exactly 2 sites; rule of three not met; extraction nets ~flat lines while adding indirection (code-simplifier). Refactor-report-only; not ticketable. Qualifier: none.

**Recommended fix:** extract `snapshotState`/`expectUnchanged` only if a third consumer appears.

### Cross-cutting notes on the code-under-test (recorded in their canonical reports)

Two design-level findings on `MusicElement.ts` / `common.ts` were surfaced by this test-file hunt; both are RR-only tech debt in their own reports:

- `MusicElement.ts` `static define()` empty `catch` swallows all errors, not only the benign duplicate-tag case (invalid-name `SyntaxError`, wrong-constructor) — developer-only reach, so tech debt not a bug. **Confirmed duplicate** of `refactor-MusicElement.ts.md` Tech Debt item 4 (already RR-only per the 2026-06-17 BT-v2 pass); the canary re-surfaced it with the extra wrong-constructor detail, covered by item 4's "re-throw non-duplicate errors" fix. No new entry.
- `common.ts` has no compile-time link between the `MusicEventType` union and the `HTMLElementEventMap` augmentation; a drift makes a "valid" event whose listener loses `.detail` typing representable. Clears Q7 (a compiler-enforced invariant). New RR-TD entry recorded in `refactor-common.ts.md` (item 20), RR-only ride-along consistent with that report's convention.

## Investigations

None identified.

## False Positives

### F1. All four (now five) tests lack assertions (was Tech Debt 1)

No longer real. PR [#378](https://github.com/wainwmr/spem-player/issues/378) added meaningful assertions to all tests; [#673](https://github.com/wainwmr/spem-player/issues/673) added a fifth asserting test. Reclassified 2026-06-17.

### F2. "bad attribute logs warning" misnamed test (was Tech Debt 2 / Investigation I1)

No longer real. The test was renamed to "attributeChangedCallback ignores unknown attribute names" (`musicelement.test.ts:42`). The original name implied logging that `MusicElement.ts` has never performed (the `default` branch is a bare `break`). Reclassified 2026-06-17.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated waitForEvent test helper to `packages/pwa/src/test/helpers.ts`.
- [#378](https://github.com/wainwmr/spem-player/issues/378) — (closed — completed) Add meaningful assertions to `musicelement.test.ts`.
- Item [#134](https://github.com/wainwright1000/spem-tools/issues/134) — (closed — completed) Is 'bad attribute logs warning' test documenting intended or actual behaviour? Test renamed; no missing logging behaviour.
- 2026-06-17 report's **Tech Debt 2 (no `fireEvent` test)** — resolved by [#673](https://github.com/wainwmr/spem-player/issues/673), which added test 5 exercising `setChoir` -> `fireEvent` and the typed `CustomEvent<MusicEventDetail>` contract. Verified live on `main` (`musicelement.test.ts:105-125`, c2ad87f).
