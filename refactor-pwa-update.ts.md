- **Generated:** 2026-06-09 17:55 UTC
- **Updated:** 2026-06-16
- **Commit:** 4a9c2d6
- **Scope:** packages/pwa/src/ts/pwa-update.ts
- **Target file hash:** 07d8aa1fa2b0c7b5156382c3f732e75b6f3e3b8646f0a10d22984bbf56e53d00

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 1
- Bugs filed: 1
- Audited: 2026-06-16
- BT-v2 reclassified: 2026-06-16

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

- **Accessibility:** addressed on `main` by [#518](https://github.com/wainwmr/spem-player/issues/518) — the toast now sets
  `role="alert"` and `aria-live="polite"` (lines 14--15), moves focus to the
  Refresh button (line 54), and handles `Escape` (lines 35--40). The remaining
  gap is that these behaviours are not pinned by tests (Tech Debt 2).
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
- **ARIA attributes:** present on `main` — `role="alert"` and
  `aria-live="polite"` (lines 14--15). Resolved by [#518](https://github.com/wainwmr/spem-player/issues/518); not yet tested.
- **Focus management:** present on `main` — `refreshBtn.focus()` on appearance
  (line 54). Resolved by [#518](https://github.com/wainwmr/spem-player/issues/518); not yet tested.
- **`Escape` handler:** present on `main` — `handleKeydown` removes the toast on
  `Escape` (lines 35--40, 51). Resolved by [#518](https://github.com/wainwmr/spem-player/issues/518); not yet tested.
- **`document.body` null risk:** `appendChild` assumes body exists. Safe in
  standard Vite builds (module scripts are deferred) but unguarded.
- **Toast removed before update confirmation:** `updateSW(true)` is called,
  then `removeToast()`. If `updateSW` fails, toast is gone with no retry UI.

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

None identified beyond the items in the Tech Debt and False Positives sections below.

## Defects

None identified.

## Tech Debt

### 1. `document.body.appendChild` lacks null guard

**Location:** Line 53.

`showUpdateToast` calls `document.body.appendChild(toast)` without verifying
`document.body` is non-null. In standard Vite builds the module script is
deferred so the body exists; the risk is only if script placement changes.

**Classification (BT-v2):** real but not broken — the null path is not reachable
in normal use (deferred module scripts guarantee `document.body`), and a guard
clears none of the #484 categories (Performance / Simplify / Maintainable).
RR-only tech debt; rides along with adjacent work.

**Recommended fix:** add `if (!document.body) return;` or queue the append
until DOMContentLoaded.

### 2. Registration-failure and a11y behaviours untested after PR #503

**Location:** `packages/pwa/src/test/pwa-update-toast.test.ts`.

PR #503 deleted `packages/pwa/src/test/pwa.test.ts`, which tested SW registration
on load, the registration-failure warning, the unsupported-browser no-op, and the
new-version-waiting log. The current test file mocks `virtual:pwa-register`
entirely (and `src/test/setup.ts` stubs it globally), so the application's
graceful degradation is no longer verified — a breaking change in the plugin or
our config would not be caught. The `role`/`aria-live`/focus/`Escape` behaviours
added by [#518](https://github.com/wainwmr/spem-player/issues/518) are also unpinned.

**Classification (BT-v2):** real, not broken (the code works; the safety net is
thinner). Qualifies under the #484 Maintainable test (Q7, Tests): a fast test of
the `onRegisterError` path, and of the a11y attributes, pins currently-unverified
behaviour and names the regression each would catch. **Ticketable tech debt** —
surfaced for the coherent-unit gate, not filed in this reclassification. **Filed:** [#657](https://github.com/wainwmr/spem-player/issues/657).

**Recommended fix:** add tests for the `registerSW` error callback
(`onRegisterError`), that the module does not throw without service-worker
support, and that the toast carries its a11y attributes and moves focus.

## Investigations

None identified.

## False Positives

1. **Dismiss does not suppress future prompts.** By design — `registerType:
   "prompt"` means the user is re-prompted on next visit until they accept. Not a
   real defect.
2. **Missing `onOfflineReady` callback.** Not required by current design; no
   "offline ready" toast is specified. Not a real defect.

## Known / Yeah-We-Know

### Toast removed before `updateSW(true)` confirms

**Location:** Lines 42--45.

```typescript
refreshBtn.addEventListener("click", () => {
  updateSW(true);
  removeToast();
});
```

`updateSW(true)` triggers the service-worker `skipWaiting` + reload; the toast is
removed immediately, before the reload is confirmed. On the rare-but-real path
where `updateSW` fails or hangs (a bad SW state), the page does not reload and the
toast is gone, leaving the user no feedback or retry — they must refresh manually.

**Classification (BT-v2):** real + broken (a wrong result on a reachable, if
uncommon, path) + not worth fixing (a minor degradation; the user can reload) +
clears the harm-floor (no data loss, security exposure, or crash on a common
path). A known defect we ship. If the cost ever rises, await `updateSW` before
removing the toast, or keep it until `beforeunload`.

## Resolved

### Previously tracked

- Ticket [#518](https://github.com/wainwmr/spem-player/issues/518) — PWA update toast lacks accessibility attributes (filed during
  this hunt, PR #503 follow-up).
