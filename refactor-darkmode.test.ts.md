# Refactor Report: packages/pwa/src/test/darkmode.test.ts

- **Generated:** 2026-06-10 22:33 UTC
- **Updated:** 2026-06-24 02:55 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/src/test/darkmode.test.ts
- **Target file hash:** 74b2e5571ab20b90724cdb380a890b9c7351689d2df76e920813db16ebf244cb
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 6
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24

## File-level summary

Vitest+jsdom integration test for dark/light mode toggling. Four tests exercise the default theme, click toggling on `#darkswitch`, and moon/sun icon visibility. `beforeAll` builds the DOM fixture, imports the custom elements and `packages/pwa/index.ts`, dispatches `load`, and captures the load-time theme. `beforeEach` resets to dark state behind a fixture-drift guard (#542). The dead `matchMedia` mock was removed in #683.

## Code character

- Small surface area: 136 lines, 4 tests (was 110 before the #683 / #542 changes).
- Order-independent: `beforeEach` resets the body class and icon display; test 1 reads the load-time snapshot `defaultHadLightTheme` rather than the live DOM (#542).
- Shared `beforeAll`/mock setup near-identical to three sibling integration test files (`feedback`/`keyboard`/`setbar`) — see Tech Debt 4 note and [#694](https://github.com/wainwmr/spem-player/issues/694).

## Markers and attack vectors

- No TODO/HACK/BUG/FIXME markers.
- Attack vectors considered: shared mutable DOM state between tests; covered-but-unasserted side effects of `toggleDark`; misleading type casts; null-handling in fixture lookups; async-flush sufficiency.

## Test coverage

Coverage run 2026-06-24 (MEDIUM risk): darkmode.test.ts 4/4 pass. The test drives `toggleDark()` / `updateDarkIcon()` (index.ts) and asserts the `light-theme` body class and the moon/sun `display` attributes.

Unasserted / untested:

- `toggleDark` also calls `colors(true)` (index.ts:498) and `canvas.draw()` (index.ts:499) — neither asserted (Tech Debt 2); `canvas.draw()` is additionally a jsdom no-op (early-return at MusicCanvas.ts:377, `getContext("2d")` null).
- Under jsdom, `colors()` always takes the fallback branch (style.scss custom properties uncomputed), so the live read branch (common.ts:123-141) is never exercised by this suite (Tech Debt 3).
- The `?dark=false` / `?dark=0` URL-to-body-class application path (index.ts:188-197 `parseURL`) is not covered here (the test loads an empty search). The parser itself is covered in url.test.ts:53-62 (Tech Debt 6).

## Call frequency

Invoked by `pnpm test:unit` and the full `pnpm test` suite. One of four integration-style files that transitively import `packages/pwa/index.ts`. Builds the DOM fixture once per file (`beforeAll`) and dispatches click events per test.

## Static analysis findings

Windows anti-pattern screen: clean (no W0x signatures). No syntax or encoding issues (UTF-8).

## Defects

None identified. The dark/light toggle path is consistent (class toggle, then `viewmode`, `colors(true)`, `canvas.draw()`, `updateDarkIcon()`); `updateDarkIcon` uses safe optional-chaining; no broken behaviour on any reachable path. All "could fail silently" production paths (the `updateDarkIcon` `?.`, the `--color-cN` NaN read) were verified latent/unreachable in normal use (static SVG asset, single complete stylesheet).

## Tech Debt

1. **Misleading `as HTMLMediaElement` cast** (afterAll, line 79). `document.querySelector("music-controls")` is a `MusicControls` (`extends MusicElement extends HTMLElement`), not an `HTMLMediaElement`; the cast compiles and runs only by structural luck (both define a zero-arg `pause()`). It grants the full media-element surface in a teardown block, so a later edit reaching for `.play()` / `.currentTime` type-checks clean but fails at runtime. Fix: `as MusicControls` (already imported in index.ts:43). Q7 maintainability; test-only (weak ticketability per [#630](https://github.com/wainwmr/spem-player/issues/630)) so RR-only. (Was Tech Debt 2.)

2. **Covered-but-unasserted `toggleDark` side-effects.** `toggleDark` calls `colors(true)` (498) and `canvas.draw()` (499); the tests assert only the class and the icon display. Deleting either line leaves all four tests green. `canvas.draw()` is additionally unreachable under jsdom (MusicCanvas.draw early-returns when `getContext` is null). Fix: `vi.spyOn(canvas, "draw")` / spy `colors`, asserting once per click. Q7. Same covered-but-unasserted class as [#706](https://github.com/wainwmr/spem-player/issues/706).

3. **`colors()` live branch never exercised under jsdom.** jsdom does not compute the style.scss custom properties, so `colors(true)` always takes the fallback branch (common.ts:118-122) in this suite; the live read branch (123-141) never runs. A regression in the live read (renamed `--color-*`, wrong key, NaN parse) would pass this suite green — the dark-mode test proves the class and icon flip, and nothing about colour. Fix: seed `--color-*` on the fixture before `colors(true)`, or a direct `colors()` unit test asserting the dark set differs from light. Q7.

4. **Null-handling asymmetry in the `it` blocks.** The `it` blocks cast away null (`as HTMLElement`, `as SVGPathElement`, lines 92/100/114/115-116) and dereference without a guard, while `beforeEach` (64-71) probes with optional-chaining and throws a named "fixture drift" error. A missing fixture element gives an opaque null-deref in the `it` blocks instead of the legible drift error. Fix: a shared typed `getRequired(id)` helper reused across `beforeEach` and the `it` blocks (also removes duplication). Q7.

5. **`setTimeout(0)` flush is load-bearing only against a hypothetical.** `toggleDark` is synchronous (called by a synchronous click listener), so the class/icon assertions pass with no flush. Latent risks: (a) a future deferral of the effects to a microtask / rAF (rAF mocked to a no-op, line 11) would make assert-before-effect pass vacuously; (b) a synchronous throw inside the click listener is reported by jsdom via `window.onerror`, not propagated, so tests 2 and 3 (class-only) would stay green on a real throw in `colors()` / `draw()` (test 4 has incidental protection — the icon would not flip). Fix: a `window.addEventListener("error", ...)` fail-guard in `beforeAll`, or drop the `await` to make the synchronous contract explicit. Q7.

6. **`?dark=false` URL-to-body-class application path uncovered.** The wiring from `parsed.dark` to the `light-theme` class, `viewmode`, and `colors(true)` (index.ts:188-197) is untested; darkmode.test.ts loads an empty search, exercising only the default (dark) branch. The parser is covered in url.test.ts:53-62; the application is not. Fix: a describe block setting `window.location.search = "?dark=false"` before the load event (needs its own module-load). Q7. (Previously noted as a coverage gap, categorised Skip.)

## Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

- [#683](https://github.com/wainwmr/spem-player/issues/683) — (closed — completed) dead `window.matchMedia` mock removed from this and three sibling integration test files (commit c8b6b0f). Verified on `main`: 0 `matchMedia` references in `packages/pwa` source. (Was Tech Debt 1.)
- [#542](https://github.com/wainwmr/spem-player/issues/542) — (closed — completed) test ordering dependency (merged c1ba558). Verified on `main`: `beforeEach` resets body class and icon state; test 1 captures `defaultHadLightTheme` at load time.

## Related (cross-referenced elsewhere)

- A production finding surfaced during this hunt — `colors()` reads `--color-c1..c8` via `Number(getPropertyValue(...))` with no NaN/empty guard (common.ts:130-139), unlike the NaN discipline on `toRecordingIndex` — is latent (single complete stylesheet defines all eight hues) and belongs to the choir-hue fail-fast family tracked in `refactor-common.ts.md`, not here.
