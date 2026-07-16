# Refactor Report: packages/pwa/src/test/helpers.ts

- **Generated:** 2026-07-07 19:34 UTC
- **Updated:** 2026-07-07 19:34 UTC
- **Commit:** b750665
- **Scope:** packages/pwa/src/test/helpers.ts
- **Target file hash:** 0709c23b5824dfe5952de358a4d29e139443b8fce4f59bb695278bab446b6f78
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 15
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 3
- Audited: 2026-07-07

## File-level summary

`packages/pwa/src/test/helpers.ts` (110 lines) is the canonical home for shared
Vitest infrastructure, in two halves. `setupIntegrationFixture(configure?)`
(added by the #740 extraction from four duplicated `beforeAll` blocks) injects
the shared jsdom markup (`BASE_INTEGRATION_FIXTURE`), stubs
`requestAnimationFrame`, `HTMLElement.prototype.scrollTo`, and media
`play`/`pause`, dynamically imports the four custom-element modules and
`index.ts` under `vi.resetModules()`, and dispatches the synthetic `load` event
that bootstraps the app; darkmode, feedback, keyboard, and setbar suites call it
once each in `beforeAll`. `waitForEvent(element, eventName, handler, c?, p?, b?)`
(extracted by ticket [#115](https://github.com/wainwmr/spem-player/issues/115),
PR [#343](https://github.com/wainwmr/spem-player/pull/343)) is a Promise-based
event-wait helper used by `controls.test.ts` and `score.test.ts` (~30-50 call
sites); the three module-level `expectedBar`/`expectedChoir`/`expectedPart`
variables are set as a side-effect of every call and read inside callers' event
handlers.

## Code character

Low surface area but structurally load-bearing for six consuming suites. The
2026-07-07 hunt (universal lenses plus four toolkit reviewers) confirmed the
two long-recorded antipatterns — module-level mutable state and blanket `any`
typing — and established that their practical cost is higher than previously
recorded: the truthiness guards the `expected*` protocol forces on consumers
turn every zero-valued expectation into a dead assertion (item 1). The fixture
half carries fossils inherited through the four-copy lineage (items 5-6) and
one missing stub (item 7).

## Markers and attack vectors

- No TODO / FIXME / HACK / XXX markers found.
- Attack vectors used by the hunt: false-green channels (assertions that pass
  while the guarded behaviour is broken), mock fidelity, listener lifecycle,
  bootstrap re-entrancy, and fixture-vs-production drift.

## Test coverage

- **Direct:** `packages/pwa/src/test/helpers.test.ts` — 1 unit test
  (`waitForEvent` happy path).
- **Measured (2026-07-07, whole suite with coverage-exclude override):**
  96.29% statements, 75% branch, 80% functions; the single uncovered line (103)
  is `waitForEvent`'s `reject(error)` branch — the only channel by which the
  ~50 in-handler assertion sites in `controls.test.ts` and `score.test.ts`
  reach the runner (item 10).
- Note: the file is structurally uninstrumented in normal runs —
  `packages/pwa/vite.config.ts` excludes `**/test/**` from coverage.

## Call frequency

- `setupIntegrationFixture` is invoked once per file by the darkmode, feedback,
  keyboard, and setbar suites (`beforeAll`).
- `waitForEvent` is imported by `controls.test.ts` and `score.test.ts`;
  combined call count is roughly 30-50 per Vitest run.
- The `expectedBar/Choir/Part` exports are read by the consuming files' own
  event handlers, not by `helpers.ts` itself.
- No production code imports this file; it runs via `pnpm test:unit`.

## Static analysis findings

None identified. (Windows anti-pattern grep 2026-07-07: clean; knip and
dependency-cruiser clean via `pnpm run ci` the same day.)

## Defects

None identified.

## Tech Debt

**RR-only note (2026-07-12).** Tickets
[#777](https://github.com/wainwmr/spem-player/issues/777) (items 1, 2, 10, 11,
12) and [#778](https://github.com/wainwmr/spem-player/issues/778) (items 5-9)
were closed not_planned under the cold ticketability judge's ruling (Item
[#1293](https://github.com/wainwright1000/spem-tools/issues/1293): real and
qualifying, but not worth a standalone ticket). All ten items are RR-only; the
ticket citations are kept for traceability.

1. Module-level mutable expectations are race-prone AND force dead assertions
   (lines 5-7, 94-96) [#777](https://github.com/wainwmr/spem-player/issues/777).
   Every `waitForEvent` call mutates `expectedBar/Choir/Part`; the caller's
   handler reads them, and concurrent calls would race. *(Updated 2026-07-07:
   the practical cost is sharper than the race — the protocol cannot represent
   "unset vs zero", so consumers guard with truthiness
   (`if (expectedChoir) expect(...)`, score.test.ts:97-99,
   controls.test.ts:273-275) and every falsy expectation is a dead assertion.
   score.test.ts passes `0, null, 0` at 25-30 call sites, so choir/bar position
   is never asserted in any score test; controls.test.ts:240-245 carries an
   outright wrong expectation (expected choir 0, actual 2) that passes only
   because `if (0)` skips it. Convergent: silent-failure + type-design
   reviewers.)* Ticketed with items 2, 10, 11, and 12 as the waitForEvent
   redesign.

2. `any` defeats strict-mode typing (lines 5-7, 89-93)
   [#777](https://github.com/wainwmr/spem-player/issues/777). *(Updated
   2026-07-07 with the specific shapes: the signature takes and returns
   `Promise<any>` so ~30 call-site result assertions are compile-time unlinked;
   sync handlers must wrap async (helpers.test.ts:6); and the parameter is
   typed `Event` though every consumer immediately casts to `CustomEvent` for
   `.detail` (controls.test.ts:170, 271; score.test.ts:95).)*

3. Listener exceptions are swallowed by jsdom event dispatch (line 79).
   `window.dispatchEvent(new Event("load"))` reports an `init()` throw to the
   virtual console instead of rejecting, so a bootstrap crash leaves
   `setupIntegrationFixture` resolving green and every consuming suite failing
   obscurely per-test or not at all. Mitigated by state assertions. Maintainable,
   sub-#484: consider failing tests on virtual-console errors in a future
   helpers pass. RR-only. silent-failure-hunter via the feedback.test.ts hunt,
   2026-07-04. (Re-verified live 2026-07-07: `init()` is synchronous, so the
   swallow is real and the resolve-green is honest-but-blind.)

4. The `requestAnimationFrame` stub never runs callbacks (line 57).
   `vi.spyOn(window, "requestAnimationFrame").mockReturnValue(0)` silently drops
   any rAF-deferred work in code under test, so an assertion depending on that
   work can only fail confusingly or pass vacuously. Safe today: MusicControls
   gates its loop on `#isLooping`, not the handle, and `cancelAnimationFrame(0)`
   is a no-op. Maintainable, sub-#484. RR-only.

5. Four dead custom-element module imports (lines 64-67)
   [#778](https://github.com/wainwmr/spem-player/issues/778). `index.ts`
   (imported at line 78) imports the same four modules itself (index.ts:18-21)
   and registration happens only there (define() calls, index.ts:29-32).
   Empirically verified removable: five consuming suites 92/92 green without
   them (2026-07-07). The doc comment's ordering clause describes a contract
   that serves nothing.

6. Fossil `HTMLElement.prototype.scrollTo` stub (lines 58-60)
   [#778](https://github.com/wainwmr/spem-player/issues/778). No production
   code calls `scrollTo` (or `scrollIntoView`); scrolling assigns
   `scrollArea.scrollLeft` (MusicScore.ts:184, 396-397). The stub guarded the
   smooth-scrolling era (commit 634d4df) and was copied through four per-suite
   setups into the #740 extraction. Aggravations: a bare function (not a spy),
   unassertable and never restored, which is why score.test.ts:841 re-stubs per
   element. Removal verified green (2026-07-07).

7. Media stubs miss `load` (lines 75-76)
   [#778](https://github.com/wainwmr/spem-player/issues/778).
   `MusicControls.play()` calls `audio.load()` on source change, so every unit
   run prints six "Not implemented: HTMLMediaElement's load() method" errors —
   noise that trains readers to ignore the virtual-console channel item 3's
   mitigation depends on.

8. Divergent media-mock forms across files (helpers.ts:75-76 vs
   controls.test.ts:24-26)
   [#778](https://github.com/wainwmr/spem-player/issues/778). The fixture
   mocks play with `mockResolvedValue(undefined)` (correct Promise shape) while
   controls.test.ts uses `mockReturnThis()` (returns the element, not a
   Promise); the fixture's own pause stub `mockReturnThis()` also lies about
   `pause(): void`.

9. The configure-callback ordering contract is prose-only (docstring lines
   35-45, await at line 70)
   [#778](https://github.com/wainwmr/spem-player/issues/778). Nothing pins
   that configure runs before the `index.ts` import and load dispatch, or that
   an async configure is awaited; feedback.test.ts:7-50 is the load-bearing
   consumer.

10. `waitForEvent`'s rejection path is unpinned (line 103)
    [#777](https://github.com/wainwmr/spem-player/issues/777). The single
    uncovered line in the file, yet it is the only channel by which the ~50
    in-handler assertion sites reach the runner; a regression that resolved in
    the catch would silently invert failures into passes suite-wide
    (pr-test-analyzer: the highest-leverage single test the file can gain).

11. Once-semantics not enforced on the event listener (lines 98-108)
    [#777](https://github.com/wainwmr/spem-player/issues/777). Removal happens
    in `finally` after `await handler(event)`, so a same-name event in that
    microtask window re-runs assertions against an already-settled promise and
    any failure vanishes into a no-op reject. Latent: verified no waiter is
    pending during today's multi-dispatch patterns (controls.test.ts:530/:577
    count events with a plain listener after the wait resolved). Convergent
    4-of-4 reviewers.

12. A never-firing event fails as an anonymous 10s timeout (lines 97-109 with
    vite.config.ts testTimeout)
    [#777](https://github.com/wainwmr/spem-player/issues/777). Masks which of
    several concurrent waits starved; the stranded listener stays attached.
    Fails red, so diagnosis cost only; rides the redesign.

13. `BASE_INTEGRATION_FIXTURE` is hand-maintained replica markup that drifts
    from `index.html` (lines 9-33; design finding). Already missing
    `#feedback-trigger`, the tooltip wrappers, and the title-group; the empty
    `#feedback-modal` stub at line 22 duplicates the id feedback.test.ts
    injects. Same fidelity class as Ticket
    [#752](https://github.com/wainwmr/spem-player/issues/752), which names
    this file explicitly; evidence and a containment-test shape posted there
    (2026-07-07 comment) rather than a second ticket while #752 is In
    Progress. RR-only here; the drift class has bitten before (commit 4b74674).

14. `setupIntegrationFixture` is not re-entrant and its single-call contract is
    un-enforced (lines 49-52, 78-79)
    [#779](https://github.com/wainwmr/spem-player/issues/779). On a second
    call in one jsdom window the surviving registry makes re-`define()` throw —
    swallowed by `MusicElement.define`'s bare catch (stale-class shadowing, see
    refactor-MusicElement.ts.md item 4) — and the prior module's `load`
    listener stacks stale bootstrap onto shared `document`/`window`. Latent:
    all four consumers call once per file and Vitest file isolation holds.
    *(Updated 2026-07-16, Vera gate on
    [#779](https://github.com/wainwmr/spem-player/issues/779) cycle 2: the
    branch removes the swallow, so a second in-file bootstrap now fails loud
    at the first `define()`, the contract is documented in the fixture doc
    comment, and helpers-once.test.ts pins the rejection with a red control.
    Residual TD: the error names a tag, not the fixture; a module-level
    `bootstrapped` guard throwing "setupIntegrationFixture called twice in one
    test file" would aim the error at the actual mistake.)*

15. Typed event-map overload for `waitForEvent` (post-#777 signature; from the
    Vera gate on [#777](https://github.com/wainwmr/spem-player/issues/777),
    cycle 1, type-design lens). `eventName: string` ignores the #646 typed
    event map in common.ts; an overload keyed on `MusicEventType` (with the
    loose `EventTarget`/`string` form retained for synthetic test events)
    would catch event-name typos at compile time — a typo today surfaces only
    as the labelled 8s timeout — and make the internal `CustomEvent` cast
    honest. An options-object form (`{ expected?, timeoutMs? }`) was
    considered in the same review and declined as churn (only two
    `undefined`-placeholder sites, both in the direct tests). Maintainable,
    RR-only.

## Investigations

None identified.

## False Positives

1. The `configure` callback typing (`() => void | Promise<void>`, awaited at
   line 70) — checked and sound: throws propagate through the await; the
   "elements not yet upgraded, plain DOM only" invariant is prose-only but not
   economically enforceable in types for a test helper (type-design reviewer,
   2026-07-07).
2. `setupIntegrationFixture` resolving immediately after the load dispatch —
   honest, not a race: `init()` in index.ts is synchronous
   (darkmode.test.ts's setTimeout flush is defensive per its own comment)
   (type-design reviewer, 2026-07-07).
3. The rAF stub returning handle `0` — safe: MusicControls gates its loop on
   `#isLooping`, not the handle, and `cancelAnimationFrame(0)` is a no-op
   (type-design reviewer, 2026-07-07).

## Known / Yeah-We-Know

None identified.

## Resolved

- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated `waitForEvent` test helper to `packages/pwa/src/test/helpers.ts`. Fixed in PR [#343](https://github.com/wainwmr/spem-player/pull/343).
