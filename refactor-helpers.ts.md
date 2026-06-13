- **Generated:** 2026-05-25 12:45 UTC
- **Updated:** 2026-05-25 12:45 UTC
- **Commit:** 2bfcfdf
- **Target file hash:** 4912644532864e6495afaa99a28a20dab65125c55dbc5b997e55fedd4c61ddee
- **Scope:** packages/pwa/src/test/helpers.ts

## Summary

- Refactor items: 2
- Investigation items: 0
- Bugs filed: 0
- Audited: 2026-05-25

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

## Refactor items

### 1. Module-level mutable expectations are race-prone

**Location:** Lines 3-5, 19-21.

```typescript
export var expectedBar: any;
export var expectedChoir: any;
export var expectedPart: any;
// ...
expectedChoir = c;
expectedPart = p;
expectedBar = b;
```

Every `waitForEvent` call mutates these vars; the caller's handler reads them. If two `waitForEvent` calls overlap (e.g. nested async tests), the second call's expectations overwrite the first's, silently breaking the first call's assertions. The pattern is fragile; passing expectations through closure or returning a structured object would eliminate the global state.

Tracked as Item [#270](https://github.com/wainwright1000/spem-tools/issues/270). Not resolved by the extraction.

### 2. `any` defeats strict-mode typing

**Location:** Lines 3-5, 15-17.

All three exports and the optional handler parameters (`c`, `p`, `b`) are typed `any`. Strict mode's value is lost on the most fragile code path in the file. A typed interface for the expected-value record (or proper generic parameters on `waitForEvent`'s handler) would catch typos in callers and document the contract.

## Investigation items

None — both refactor items have clear root causes; no open questions.

## Already tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343). Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`.
- Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) — (closed — completed)) `expectedBar/Choir/Part` module-level vars are fragile. Open; not resolved by #115 (vars still exist, just moved here).
