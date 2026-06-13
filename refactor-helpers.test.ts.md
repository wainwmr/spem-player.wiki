- **Generated:** 2026-05-25 12:45 UTC
- **Updated:** 2026-05-25 12:45 UTC
- **Commit:** 2bfcfdf
- **Target file hash:** 59c8bc84599f2378639c515e6b12f7f33a8200e404a6a2ca785b536b4b5fe00e
- **Scope:** packages/pwa/src/test/helpers.test.ts

## Summary

- Refactor items: 1
- Investigation items: 0
- Bugs filed: 0
- Audited: 2026-05-25

## File-level summary

`packages/pwa/src/test/helpers.test.ts` (11 lines) is the direct unit test for `packages/pwa/src/test/helpers.ts`. It contains a single test asserting that `waitForEvent` resolves when the target event fires with the handler's return value. Created by ticket [#115](https://github.com/wainwmr/spem-player/issues/115) (PR [#343](https://github.com/wainwmr/spem-player/pull/343)) at the same time as the helpers extraction.

## Code character

Minimal. One `describe`, one `it`, one happy-path assertion. No setup, teardown, mocks, or shared state.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** None — there are no error paths to be inconsistent about.

## Test coverage

- **File:** N/A — this *is* the test file.
- **Coverage of `helpers.ts`:** Exercises the happy path of `waitForEvent` (event fires, handler resolves). Does not cover handler rejection, listener cleanup on rejection, or concurrent calls.

## Call frequency

Runs once per Vitest invocation as part of the full test suite. Not imported by other test files.

## Refactor items

### 1. Coverage gaps for handler-throws and concurrent-calls paths

**Location:** Entire file.

The single test covers the success path only. `waitForEvent` has three branches not exercised here:

- Handler throws → promise rejects with the error.
- Event fires → listener is removed afterwards (verify via a second dispatch that does not trigger the handler again).
- Two `waitForEvent` calls in flight concurrently — documents the module-level-globals race highlighted in Item [#270](https://github.com/wainwright1000/spem-tools/issues/270).

Adding these tests would lift coverage from one branch to four and would surface the race as a failing test, sharpening the case for fixing Item #270.

## Investigation items

None.

## Already tracked

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343). Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`.
- Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) — (closed — completed)) related: the race highlighted above is the same issue.
