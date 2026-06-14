- **Generated:** 2026-06-09 17:55 UTC
- **Updated:** 2026-06-10
- **Commit:** 4a9c2d6
- **Scope:** packages/pwa/src/ts/pwa-update.ts
- **Target file hash:** 07d8aa1fa2b0c7b5156382c3f732e75b6f3e3b8646f0a10d22984bbf56e53d00

## Summary

- Defects: 0
- Tech Debt: 3
- Investigations: 0
- False Positives: 2
- Dispositions: open 3, fixed 0, accepted 0, resolved 2
- Bugs filed: 1
- Audited: 2026-06-09

## File-level summary

`packages/pwa/src/ts/pwa-update.ts` (37 lines) implements the PWA update prompt toast.
It imports `registerSW` from `virtual:pwa-register` (vite-plugin-pwa) and
displays a dismissible toast when a new service worker is available.

**Architecture:**

- Side-effect module imported by `packages/pwa/index.ts`.
- Uses `registerSW` with `registerType: "prompt"` (configured in `packages/pwa/vite.config.ts`).
- `showUpdateToast()` creates a DOM element with Refresh and Dismiss buttons.
- Refresh calls `updateSW(true)` to accept the update and reload the page.
- Dismiss removes the toast from the DOM; the user will be re-prompted on next
  `onNeedRefresh` or next visit.

**Consumption path:**

- `packages/pwa/index.ts` → `import "./src/ts/pwa-update"` (side-effect import, evaluated
  at module load time).
- `registerSW` runs immediately; `onNeedRefresh` may fire asynchronously when
  the service worker check completes.

**Test-time note:** the build-time-only `virtual:pwa-register` import is now
globally stubbed in the shared Vitest setup (`packages/pwa/src/test/setup.ts`, PR
[#540](https://github.com/wainwmr/spem-player/pull/540) for ticket
[#530](https://github.com/wainwmr/spem-player/issues/530)), so suites that
transitively import this module no longer crash under Vitest on Windows.
`pwa-update-toast.test.ts` keeps its own hoisted `vi.mock`, which takes
precedence where the registration callbacks are needed.

## Code character

Low error proneness. The dominant risk categories are:

- **Accessibility gaps:** the toast is invisible to screen readers and not
  discoverable by keyboard users.
- **Defensive coding gaps:** no null guard on `document.body`, no error
  handling for `updateSW` failure.
- **Test coverage regression:** PR [#503](https://github.com/wainwmr/spem-player/pull/503) deleted `packages/pwa/src/test/pwa.test.ts` (169
  lines, 4 tests covering SW registration failure and unsupported browsers)
  and added `packages/pwa/src/test/pwa-update-toast.test.ts` (68 lines, 5 tests covering
  toast UI only). Graceful degradation paths are no longer tested at the
  application level.

Emotional indicators: none.

## Markers and attack vectors

- No TODO / FIXME / HACK markers.
- **Multiple `onNeedRefresh` calls:** guard prevents duplicate toasts
  (`document.querySelector(".pwa-update-toast")`). Tested.
- **Missing ARIA attributes:** toast is a bare `<div>` with no `role="alert"`
  or `aria-live`. Screen readers do not announce it.
- **Missing focus management:** toast does not receive focus on appearance.
  Keyboard users may not discover it.
- **No `Escape` handler:** toast can only be dismissed via click.
- **`document.body` null risk:** `appendChild` assumes body exists. Safe in
  standard Vite builds (module scripts are deferred) but unguarded.
- **Toast removed before update confirmation:** `updateSW(true)` is called,
  then `toast.remove()`. If `updateSW` fails, toast is gone with no retry UI.

## Test coverage

- **File:** `packages/pwa/src/test/pwa-update-toast.test.ts`
- **Status:** 5 tests pass.
- **Coverage:** toast display, refresh action, dismiss action, duplicate
  prevention, registerSW called.

**Must test:**

- Toast has `role="alert"` and `aria-live` attributes.
- Focus moves to toast on appearance.
- `Escape` key dismisses toast.

**Should test:**

- `updateSW` failure path (toast remains or error state shown).
- `document.body` null guard behavior.
- Sequential `onNeedRefresh` calls with different update contents.

**Skip:**

- `registerSW` internal error handling — covered by `virtual:pwa-register`.
- Unsupported browser paths — covered by `virtual:pwa-register` internals.

## Call frequency

- Module import — once per page load.
- `registerSW` — once per page load.
- `onNeedRefresh` — when vite-plugin-pwa detects a new service worker.
- `showUpdateToast` — once per detected update (guarded against duplicates).
- Refresh click — user-initiated.
- Dismiss click — user-initiated.

## Static analysis findings

None identified beyond the items in Refactor and False positive sections below.

## Defects

None identified.

## Tech Debt

### 1. `document.body.appendChild` lacks null guard `open`

**Location:** Line 37.

`showUpdateToast` calls `document.body.appendChild(toast)` without verifying
`document.body` is non-null. In standard Vite builds the module script is
deferred so the body exists; the risk is only if script placement changes.

**Recommended fix:** add `if (!document.body) return;` or queue the append
until DOMContentLoaded.

### 2. Toast removed before `updateSW` confirms success `open`

**Location:** Lines 29--32.

```typescript
refreshBtn.addEventListener("click", () => {
  updateSW(true);
  toast.remove();
});
```

If `updateSW(true)` fails or hangs (rare, but possible in bad SW state), the
toast is gone and the user has no retry UI. They must manually refresh.

**Recommended fix:** remove the toast inside a `.then()` or `setTimeout`
after `updateSW`, or keep the toast until the page actually unloads.

### 3. Test coverage regression from PR #503 `open`

**Location:** `packages/pwa/src/test/pwa-update-toast.test.ts`.

PR #503 deleted `packages/pwa/src/test/pwa.test.ts` which tested:

- SW registration on load when supported.
- Warning on registration failure.
- No-op when SW is not supported.
- New version installed and waiting log.

The new test file mocks `virtual:pwa-register` entirely, so the application's
graceful degradation is no longer verified. `virtual:pwa-register` handles
these paths internally, but the test gap means a breaking change in the
plugin or our config would not be caught.

**Recommended fix:** add tests for the `registerSW` error callback path
(`onRegisterError`) and verify the module does not throw when imported in
a browser without service worker support.

## Investigations

None identified.

## False Positives

1. **Dismiss does not suppress future prompts.** By design — `registerType: "prompt"` means the user is re-prompted on next visit until they accept. `resolved`
2. **Missing `onOfflineReady` callback.** Not required by current design; no `resolved`
   "offline ready" toast is specified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- Ticket [#518](https://github.com/wainwmr/spem-player/issues/518) — PWA update toast lacks accessibility attributes (filed during
  this hunt, PR #503 follow-up).
