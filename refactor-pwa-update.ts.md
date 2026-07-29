- **Generated:** 2026-06-24 01:26 UTC
- **Updated:** 2026-06-24 01:26 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/ts/pwa-update.ts
- **Target file hash:** 03c5334d9be10ed11f1a394d887169d8001e48f3292ccca1f78662dcae30d286
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 6
- Investigations: 0
- False Positives: 4
- Known / Yeah-We-Know: 1
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24
- BT-v2 reclassified: 2026-06-18
- Bug-hunt (bh 2026-06-24, has-vera, TELE): byte-identical re-hunt; type-design + silent-failure RAN, both productive, 0 false all-clears. 0 new defects, report stands (TD1-3 / FP1-4 / YeahWeKnow1 all re-confirmed; W02 = FP4). +2 RR-TD: TD4 focus-not-restored-on-dismiss (WCAG 2.4.3, companion to #518/#524), TD5 no-log on the updateSW(true) failure path (observability on the YeahWeKnow).

## File-level summary

`packages/pwa/src/ts/pwa-update.ts` (61 lines) implements the PWA update prompt toast.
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
  Refresh button (line 54), and handles `Escape` (lines 35--40). These
  behaviours are pinned by tests since PR #524.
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
  `aria-live="polite"` (lines 14--15). Resolved by [#518](https://github.com/wainwmr/spem-player/issues/518); tested since PR #524.
- **Focus management:** present on `main` — `refreshBtn.focus()` on appearance
  (line 54). Resolved by [#518](https://github.com/wainwmr/spem-player/issues/518); tested since PR #524.
- **`Escape` handler:** present on `main` — `handleKeydown` removes the toast on
  `Escape` (lines 35--40, 51). Resolved by [#518](https://github.com/wainwmr/spem-player/issues/518); tested since PR #524.
- **`document.body` null risk:** `appendChild` assumes body exists. Safe in
  standard Vite builds (module scripts are deferred) but unguarded.
- **Toast removed before update confirmation:** `updateSW(true)` is called,
  then `removeToast()`. If `updateSW` fails, toast is gone with no retry UI.

## Test coverage

- **File:** `packages/pwa/src/test/pwa-update-toast.test.ts`
- **Status:** 9 tests pass. Coverage 100% statements/functions/lines, 75% branch (2026-06-18 hunt); only the line 36 branch (non-Escape keydown) is uncovered.
- **Coverage:** toast display, refresh action, dismiss action, duplicate
  prevention, registerSW called, `role="alert"`/`aria-live` attributes, focus to
  Refresh, `Escape` dismiss, and Escape-listener cleanup (a11y added in PR #524
  for #518).

**Must test:**

- None outstanding. The a11y items (role/aria-live, focus, Escape) were pinned by
  PR #524.

**Should test:**

- Toast is removed after a Refresh click (line 44 `removeToast()` is unpinned; see Tech Debt 2).
- Non-Escape keydown leaves the toast (line 36 false branch, the only coverage gap; trivial).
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

### 2. Refresh-click toast removal is not pinned by a test

**Location:** `pwa-update.ts` line 44; `packages/pwa/src/test/pwa-update-toast.test.ts`.

The refresh handler calls `updateSW(true)` then `removeToast()`. The refresh test
asserts `updateSW(true)` fires but never asserts the toast is gone afterwards, so
the `removeToast()` on line 44 is unverified. A regression dropping it would pass
the suite green.

**Classification (BT-v2):** real, not broken (the code works; the assertion is
missing). It nominally qualifies under the #484 Maintainable test (Q7, Tests),
but the named regression is largely masked in production: `updateSW(true)` reloads
the page, so a leaked toast or listener is reachable only in the mocked test, or
as a momentary pre-reload flash. The fix is one assertion, so this is RR-only tech
debt that rides along with adjacent work. (Surfaced by the pr-test-analyzer
reviewer, 2026-06-18 hunt.)

**Recommended fix:** add `expect(getToast()).toBeNull()` to the refresh-click test. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched maintainable, area weight app; Ticket: Tech Debt, filed as [#887](https://github.com/wainwmr/spem-player/issues/887).

### 3. Toast uses `role="alert"` with explicit `aria-live="polite"`

**Location:** Lines 14--15.

`role="alert"` carries an implicit `aria-live="assertive"` (WAI-ARIA), so pairing
it with an explicit `aria-live="polite"` is contradictory in intent. A conformant
screen reader honours the explicit `polite`, so the toast announces politely,
which is the sensible behaviour for a non-urgent "Update available" prompt; the
role and the politeness simply say opposite things.

**Classification (BT-v2):** real, not broken (it announces politely on a
conformant AT, and the pairing was a deliberate, test-pinned choice in #518/#524).
This is a clarity improvement, not a defect: `role="status"` carries
an implicit `aria-live="polite"` and `aria-atomic`, expressing the intent with one
attribute instead of a contradictory override. The #484 Q6/Q7 benefit is
marginal, so RR-only. Not a harm-floor item. (Surfaced by the type-design
reviewer, 2026-06-18 hunt.)

**Recommended fix:** replace `role="alert"` plus explicit `aria-live="polite"`
with `role="status"`, updating the a11y test to match. Worth doing only if the
toast is next touched, or if the cross-AT announcement-priority risk is judged
user-facing.

### 4. Focus is not restored when the toast is dismissed

**Location:** Lines 30-33 (`removeToast`), with line 54 (`refreshBtn.focus()`).

`showUpdateToast` moves focus into the toast (line 54), but `removeToast` only detaches the keydown
listener and calls `toast.remove()` — it never records or restores the element that held focus before
the toast appeared. After Dismiss or Escape, `document.activeElement` falls back to `<body>`, so a
keyboard / screen-reader user loses their place in the tab order. Reachable in normal use, but a
degradation, not a functional break (WCAG 2.4.3 Focus Order, advisory here). It is the natural
companion to the focus-IN work #518/#524 added (line 54 set focus-in but not focus-out).

**Classification (BT-v2):** real, not broken; same a11y severity tier as Tech Debt 3. RR-only.
(Surfaced by the type-design reviewer, 2026-06-24 hunt.)

**Recommended fix:** capture `const prev = document.activeElement as HTMLElement | null` at the top of
`showUpdateToast`, and call `prev?.focus()` inside `removeToast`. Worth doing when the toast is next touched.

### 5. No logging on the `updateSW(true)` failure path

**Location:** Lines 42-44 (refresh handler).

`updateSW(true)` returns a `Promise<void>`, but line 43 neither awaits it nor attaches `.catch`, so a
rejection (bad SW state / hang) becomes an unhandled rejection swallowed by default — and `removeToast()`
on line 44 has already removed the only feedback. The shipped Known/Yeah-We-Know failure is therefore not
just degraded UX but **undiagnosable**: there is no log. A one-line `.catch(logError)` / `.finally`
converts the silent failure into an observable one without changing the shipped UX, and would reveal
whether the "uncommon" path is actually uncommon in the field.

**Classification (BT-v2):** real, not broken (the success path works); observability gap against the
never-silently-fail charter. Q7 Maintainable, RR-only — a smaller change than the YeahWeKnow UX fix and
independent of it. (Surfaced by the silent-failure reviewer, 2026-06-24 hunt.)

**Recommended fix:** `updateSW(true).catch(logError)` (or `.finally`) before/around `removeToast()`.
Observability only; does not re-open the YeahWeKnow UX decision. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched maintainable, area weight app; Ticket: Tech Debt, filed as [#887](https://github.com/wainwmr/spem-player/issues/887).

### 6. `registerSW` has no `onRegisterError` callback

**Location:** `pwa-update.ts` line 3 (the `registerSW({ onNeedRefresh })` call).

vite-plugin-pwa swallows service-worker registration failures silently when
`onRegisterError` is absent: a production user whose SW fails to register gets
no log and no signal, and the app silently runs without offline support. The
e2e page-error fixture (#775) would surface the error if it were logged, so
the two changes compose.

**Classification (BT-v2):** real but not broken — registration works today;
the missing callback only mutes a future failure. Clears Q7 (a specific
silent-failure channel removed) but is trivial in size, so RR-only tech debt;
rides along with adjacent work. (Surfaced by the silent-failure reviewer in
the #775 Vera gate, 2026-07-07.)

**Recommended fix:** `onRegisterError(e) { console.error("SW registration failed", e); }`
in the `registerSW` options.

## Investigations

None identified.

## False Positives

1. **Dismiss does not suppress future prompts.** By design — `registerType:
   "prompt"` means the user is re-prompted on next visit until they accept. Not a
   real defect.
2. **Missing `onOfflineReady` callback.** Not required by current design; no
   "offline ready" toast is specified. Not a real defect.
3. **PWA-update test coverage allegedly missing ([#657](https://github.com/wainwmr/spem-player/issues/657)).**
   Filed 2026-06-17 from this report's pre-#524 snapshot; closed 2026-06-18 (not
   planned). False Positive by decay: the #518 a11y behaviours were pinned by PR
   #524 (the same PR that added them), and the "graceful-degradation" coverage
   #503 removed had tested `index.ts`'s hand-rolled
   `navigator.serviceWorker.register`, which #503 replaced with vite-plugin-pwa's
   `registerSW` (no app-level `onRegisterError` remains to pin).
4. **Type and cast cluster (2026-06-18 hunt).** The two `querySelector(...) as
   HTMLButtonElement` casts are safe by construction (the buttons are written into
   `innerHTML` two lines above and are always present); the `window as typeof
   window & { __pwaShowUpdateToast?: ... }` augmentation is the standard
   typed-window pattern with no `any` leakage; and the module-level
   `import ... from "virtual:pwa-register"` (anti-pattern W02) is the intended
   vite-plugin-pwa usage, the Vitest-on-Windows hazard already mitigated by the
   global stub in `src/test/setup.ts` (#530/#540). None is a real defect.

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

**Re-ruled at the #861 gate (Andrew, 2026-07-17):** stays a YeahWeKnow. The
[#861](https://github.com/wainwmr/spem-player/issues/861) work added logging on
the failure path (the former TD5), and the surfaced option of a ticket for a
visible failure message or toast re-show was declined; the silent-no-retry
trade stands as shipped.

### Escape with a native dropdown open while a toast is up

**Location:** the toast Escape handler (interaction with native `<select>`
dropdown dismissal).

Escape pressed while a native choir/part dropdown is open AND the update toast
is showing cannot be exercised by automation (no engine synthesises the native
dropdown-open state), and was judged low-risk at the #861 Vera gate. Accepted
without a manual probe (Andrew, 2026-07-17, #861 sign-off rider): the worst
plausible outcome is the dropdown and the toast both closing on one press.

### Screen-reader announcement unverified by ear

The toast's `role="status"` polite live-region announcement is verified at the
markup level only; no automation can hear actual speech. The one-off NVDA
listening pass was offered and declined: accepted on the strength of the
standard pattern (Andrew, 2026-07-17, #861 sign-off rider). If a screen-reader
user ever reports silence, the first check is the live-region population
timing.

## Resolved

### Previously tracked

- [#518](https://github.com/wainwmr/spem-player/issues/518) — (closed — completed) PWA update toast lacks accessibility attributes (filed during
  this hunt, PR #503 follow-up).
