# Refactor Report: packages/pwa/src/test/helpers.ts

- **Generated:** 2026-05-25 12:45 UTC
- **Updated:** 2026-07-04
- **Commit:** 2bfcfdf
- **Target file hash:** 4912644532864e6495afaa99a28a20dab65125c55dbc5b997e55fedd4c61ddee
- **Scope:** packages/pwa/src/test/helpers.ts

## Summary

- Defects: 0
- Tech Debt: 2
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/src/test/helpers.ts` (35 lines) is the canonical home for shared Vitest infrastructure. It exports `waitForEvent` (a Promise-based event-wait helper used by `controls.test.ts` and `score.test.ts`) plus three module-level `expectedBar`, `expectedChoir`, `expectedPart` variables that callers set as side-effects of calling `waitForEvent` and read inside the event handler. The file was created by ticket [#115](https://github.com/wainwmr/spem-player/issues/115) (PR [#343](https://github.com/wainwmr/spem-player/pull/343)) to consolidate two duplicated copies that previously lived in the two consuming test files.

## Code character

Low surface area, but inherits two known antipatterns from the pre-extraction code:

- **Module-level mutable state** — the three `expected*` vars are set by every `waitForEvent` call and read inside callers' handlers. Two concurrent `waitForEvent` calls would race; the second call's expectations would overwrite the first's.
- **`any` typing** — all three vars and the optional `c`/`p`/`b` parameters are typed `any`, defeating the strict-mode benefit.

The extraction preserved the behaviour exactly. A clean redesign would pass expectations via closure and return a structured result rather than mutating globals, but that is out of scope for the extraction itself.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** None — no error paths.

No TODO, HACK, or BUG markers in the file.

## Test coverage

- **File:** `packages/pwa/src/test/helpers.test.ts` — 1 unit test for `waitForEvent` (event-fires-and-resolves path).
- **Indirect coverage:** Every call from `controls.test.ts` and `score.test.ts` exercises `waitForEvent` (19+ call sites in `score.test.ts` alone), so the happy path is heavily exercised.
- **Gap:** No direct test for rejection-on-handler-throw, removeEventListener cleanup, or the three module-level vars' behaviour under concurrent calls.

## Call frequency

- `waitForEvent` is imported by `controls.test.ts` and `score.test.ts`. Combined call count is roughly 30+ per Vitest run.
- The `expectedBar/Choir/Part` exports are read by the consuming files' own event handlers, not by `helpers.ts` itself.
- No production code imports this file (it lives under `packages/pwa/src/test/`).

## Defects

None identified.

## Tech Debt

1. Module-level mutable expectations are race-prone (lines 3–5, 19–21). Every `waitForEvent` call mutates `expectedBar`, `expectedChoir`, and `expectedPart`; the caller's handler reads them. Concurrent calls would race. Passing expectations through closure or returning a structured object would remove the global state. Workbench Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) closed completed after extracting the helper, but the module-level vars were preserved, so the fragility remains. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — fragile test helper; fixing the API is a breaking change for callers).

2. `any` defeats strict-mode typing (lines 3–5, 15–17). The three exports and the optional handler parameters are typed `any`. A typed interface or generic parameters on `waitForEvent` would catch typos and document the contract. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

3. Listener exceptions are swallowed by jsdom event dispatch (line 79). `window.dispatchEvent(new Event("load"))` reports an `init()` throw to the virtual console instead of rejecting, so a bootstrap crash leaves `setupIntegrationFixture` resolving green and every consuming suite (darkmode, feedback, keyboard, setbar) failing obscurely per-test or not at all; the same property applies to every `dispatchEvent`-driven interaction test. Mitigated by state assertions. Maintainable, sub-#484: consider failing tests on virtual-console errors in a future helpers pass. RR-only. silent-failure-hunter via the feedback.test.ts hunt, 2026-07-04.

4. The `requestAnimationFrame` stub never runs callbacks (line 57). `vi.spyOn(window, "requestAnimationFrame").mockReturnValue(0)` silently drops any rAF-deferred work in code under test (not currently exercised by the consuming suites' assertions), so an assertion depending on that work can only fail confusingly or pass vacuously. Maintainable, sub-#484. RR-only. (Note 2026-07-04: this report's header hash predates the #740 `setupIntegrationFixture` extraction — the file has grown from 35 to ~111 lines; a re-hunt is queued in the bug-hunt list at priority 6.)

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
