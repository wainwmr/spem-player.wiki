# refactor-canvas.test.ts.md

- **Generated:** 2026-06-23 09:54 UTC
- **Updated:** 2026-07-16 16:04 UTC (PR [#819](https://github.com/wainwmr/spem-player/pull/819), commit 3bce7e6)
- **Commit:** 92d6b37
- **Scope:** packages/pwa/src/test/canvas.test.ts
- **Target file hash:** 098a2a4153ed2213d1227cd89bba38fd297c5795fc7b12fcea7d2352fad3ddf6
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 14
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17
- Ticketed/merged tech debt: items 10/11/12 were bundled into [#676](https://github.com/wainwmr/spem-player/issues/676) (#484 Maintainable, Tests) — **now MERGED**, the tests exist (canvas.test.ts:1434/1408/1448); item 7 into [#677](https://github.com/wainwmr/spem-player/issues/677) (#484 Performance) — **MERGED** (PR #687); items 13/15 resolved by [#706](https://github.com/wainwmr/spem-player/issues/706) (PR [#819](https://github.com/wainwmr/spem-player/pull/819), commit 3bce7e6). All resolved.

## File-level summary

`packages/pwa/src/test/canvas.test.ts` contains Vitest unit tests for `packages/pwa/src/ts/MusicCanvas.ts`, the Canvas 2D overview custom element. It tests DOM lifecycle, `draw()` rendering, playback state, `seek()` navigation, mouse/touch event handling, and false-relation shimmer initialisation. The test file is 1,473 lines with 45 tests. Consumed via `npm test`, `npm run test:unit`, `npm run coverage`, and CI.

## Code character

Verbose but readable. Heavy use of `getBoundingClientRect` mocking duplicated across many tests. Mixes `const`, `let`, and `var` inconsistently. Test names are descriptive. Several tests assert broad bounds rather than precise behaviour. A small typo survives in one test name.

## Markers and attack vectors

No HACK/TODO/FIXME/XXX markers in the test file. The three mapped `MusicCanvas.ts` HACK markers recorded in the previous audit (dict/ranges data types, processLilypond return) have been resolved.

Attack vectors:

- Shared global `canvas` instance mutated across tests with no per-test reset.
- Residual `setTimeout` waits in disconnect/reconnect tests (removed in [#677](https://github.com/wainwmr/spem-player/issues/677)).
- Broad range assertions in `seek()` and padding tests that do not pin exact behaviour.
- Missing coverage for `setChoir`/`setPart`, `#preventVerticalScroll`, and the `play()` loop stop branch.

## Test coverage

Coverage from isolated run (`pnpm --filter @spem/pwa exec vitest run --coverage src/test/canvas.test.ts`, 2026-06-23):

- `MusicCanvas.ts`: 98.93% statements, 86.6% branch, 100% functions, 100% lines.
- The 2026-06-19 Must gaps are now CLOSED: `setChoir`/`setPart`, `#preventVerticalScroll`, and the `play()` loop-stop branch are covered (the #676 tests merged — canvas.test.ts:1434/1408/1448). 100% line coverage.
- Remaining uncovered branches (source): 273-291, 372-377, 396, 410-411, 493, 551-558, 654.

Coverage gap that matters (Must) — **covered-but-unasserted band now asserted by [#706](https://github.com/wainwmr/spem-player/issues/706) (PR [#819](https://github.com/wainwmr/spem-player/pull/819), commit 3bce7e6).** The rendering/pulse/colour assertions in `canvas.test.ts` (`describe("rendering/pulse/colour pins (#706)")`) now pin `#updatePulses` quant + envelope, false-relation pulse `sqrt(1-t)`, `#drawVoiceParts` colour branches, light/dark constants, `#getHotspotLightness` wrap, highlight geometry, and `#getMousePos` part derivation. The #704 pulse-quant subset remains deferred to [#704](https://github.com/wainwmr/spem-player/issues/704).

- Skip: `getBoundingClientRect` null/undefined defensives (jsdom always returns a value).

## Call frequency

Test file is invoked by `npm test`, `npm run coverage`, and the CI pipeline. The `beforeAll` hook creates one shared `music-canvas` element; the former 500 ms `setTimeout` wait was removed in [#517](https://github.com/wainwmr/spem-player/issues/517). The disconnect/reconnect tests' residual 500 ms and 100 ms `setTimeout` waits were removed in [#677](https://github.com/wainwmr/spem-player/issues/677) (merged via PR #687), each cycle now yielding with a single `await Promise.resolve()`.

## Static analysis findings

None. File parses cleanly.

`grep_windows_antipatterns.py` reported W07 (case-sensitive Map membership) for `new Map()` assignments at lines 35-36. This is an overbroad signature: the Maps are in-memory data stores, not filesystem-name lookups. Recorded as a false positive.

## Defects

None identified.

## Tech Debt

1. canvas.test.ts:6 `var canvas` — uses `var` instead of `let`/`const` at module scope. (Style; RR-only. Re-judged 2026-07-21 (Item #1411): qualifies under none of Q5-Q7; test-scaffolding tidying.)
2. canvas.test.ts:20 `Check that the canvasent contains a canvas` — typo in test name (`canvasent`). (Clarity; RR-only. Re-judged 2026-07-21 (Item #1411): qualifies under none of Q5-Q7; a test-name typo guards nothing.)
3. canvas.test.ts:31-38 `draw() early returns when dict/ranges are empty` — test name is misleading. The comment correctly notes it exercises the `!this.canvas` guard (element not in DOM), not the `ranges.size === 0` guard. Rename the test or add a dedicated test that exercises the empty-ranges branch with a canvas present. (Clarity; RR-only. Re-judged 2026-07-21 (Item #1411): ordinary test rename; a clarifying comment already exists; qualifies under none of Q5-Q7.)
4. canvas.test.ts:35-37 `dict.splice(0)` / `push(...savedDict)` pattern removed; the current code assigns fresh Maps to `freshCanvas.notesByQuant` / `freshCanvas.ranges`. The global `canvas` instance is still mutated directly in `seek()` tests (delete/restore `notesByQuant` entries). This relies on Vitest module isolation and can leak state between tests. *Verified 2026-06-17:* `beforeEach`/`afterEach` now snapshot and restore `ranges`, which mitigates but does not remove the shared-instance risk. (Test hygiene; RR-only — the snapshot already guards the worst case.)
5. canvas.test.ts:217-235 `seek()` forward/backward tests — weak assertions (`>= 0`, `<= barCount`) do not verify the seek actually finds a section change. Assert the exact expected bar where the data is known. (Test precision; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q7 and is app-weighted (the test guards user-visible seek navigation and cannot fail on a wrong-but-in-range return), but rides along, the file is actively churned (13 commits/90d).)
6. canvas.test.ts:473-609 `getMousePos` / `getTouchPos` padding tests — broad range assertions for `part`, `choir`, and `bar`. Pin exact expected values for the fixture dimensions. (Test precision; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q7, app-weighted (guards the click/touch coordinate transform), rides along on an actively-churned file.)
7. canvas.test.ts:1101-1195 residual timer waits in disconnect/reconnect tests. **Resolved / Fixed in [#677](https://github.com/wainwmr/spem-player/issues/677) (merged via PR #687, 2026-06-20):** the six waits (three 500 ms first-connect, three 100 ms reconnect) were removed, each disconnect/reconnect cycle now yielding with a single `await Promise.resolve()`. (Suite speed; #484 Performance.)
8. Extract duplicated `getBoundingClientRect` mock into a test helper. It is repeated across click, mousemove, touch, and padding tests. (DRY; RR-only. Re-judged 2026-07-21 (Item #1411): test-infrastructure tidying, qualifies under none of Q5-Q7.)
9. Inconsistent assertion style (`toBeNull()` vs `not.toBe(null)`) at lines 21-22. Standardise on `toBeNull()`. (Style; RR-only. Re-judged 2026-07-21 (Item #1411): assertion-style standardisation, qualifies under none of Q5-Q7.)
10. Missing test: `setChoir` and `setPart` trigger `draw()`. **RESOLVED — [#676](https://github.com/wainwmr/spem-player/issues/676) merged; test exists at canvas.test.ts:1434 ("setChoir and setPart redraw the overview"); live coverage 2026-06-23 confirms covered.**
11. Missing test: `#preventVerticalScroll` calls `preventDefault()` on wheel events with non-zero `deltaY`. **RESOLVED — [#676](https://github.com/wainwmr/spem-player/issues/676) merged; test exists at canvas.test.ts:1408 ("prevents default on vertical wheel events…"); covered.**
12. Missing test: the `play()` loop sets `playLoopId = 0` when `playing` becomes false during the rAF callback. **RESOLVED — [#676](https://github.com/wainwmr/spem-player/issues/676) merged; test exists at canvas.test.ts:1448 ("play() rAF loop stops itself…"); covered.**
13. **RESOLVED — [#706](https://github.com/wainwmr/spem-player/issues/706) merged (PR [#819](https://github.com/wainwmr/spem-player/pull/819), commit 3bce7e6):** MusicCanvas rendering/pulse/colour pins now exist in `canvas.test.ts` (`describe("rendering/pulse/colour pins (#706)")`) covering the easing envelope, false-relation `sqrt(1-t)` envelope, `#drawVoiceParts` four-branch colour, light/dark constants, `#getHotspotLightness` wrap, `#drawBarHighlight` guard, `#drawSelectionHighlight` geometry, and `#getMousePos` part derivation. Cited merge commit/PR above. The #704 pulse-quant subset remains deferred to [#704](https://github.com/wainwmr/spem-player/issues/704).
14. canvas.test.ts:312 — dead `setTimeout(r, 500)` wait in the #649 empty-frLocations test. `#init` is synchronous (sibling throttle test at 250-259 reads `frLocations` immediately after `appendChild`; beforeAll comment 11-13), so the wait does nothing but add 500ms per suite run. Sole remaining `setTimeout` in the file — a residual the [#677](https://github.com/wainwmr/spem-player/issues/677) suite-speed sweep missed. Replace with `await Promise.resolve()` or drop. (Q5 Performance; RR-TD trivial — ride along.)
15. **RESOLVED for the rendering/pulse/colour band — [#706](https://github.com/wainwmr/spem-player/issues/706) merged (PR [#819](https://github.com/wainwmr/spem-player/pull/819), commit 3bce7e6):** the new pins assert `ctx`-spy output, not just no-throw. The three pre-existing smoke tests themselves are untouched per ticket scope; the behaviours they exercised are now separately asserted. canvas.test.ts:42-49 (`draw() early returns when dict/ranges are empty`) remains a live finding: it asserts nothing and tests the wrong guard (`!this.canvas` rather than `ranges.size===0` at MusicCanvas.ts:372), so it stays open outside the #706 band. (Test precision/false confidence, Q7; RR-TD per #630.)
16. canvas.test.ts:359-365 (`seek() finds next section change forward from bar 1`) asserts only `result >= 0 && result <= barCount` — a tautology against `seek()`'s own clamp, so it cannot fail on a wrong-but-in-range return. Assert an exact expected edge (the 388-441 tests show the pattern). (Test precision, Q7; RR-TD.)
17. canvas.test.ts:668/712/756/853/896/940/984/1031/1080 — bare `as CustomEvent` casts on event-listener params widen `detail` to `any`, discarding the `CustomEvent<MusicEventDetail>` typing the global `HTMLElementEventMap` augmentation (common.ts:54-67) already provides; `event.detail.position` becomes unchecked (a `positon` typo would compile). Drop the casts and let the map type the param — strictly safer and shorter. (Q7 Maintainable; RR-TD. From type-design-analyzer.) **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight build-tooling; Ticket: Tech Debt, filed as [#891](https://github.com/wainwmr/spem-player/issues/891).
18. canvas.test.ts:443-477/479-513/515-582 — click/hover/touch "fires the event" tests await the CustomEvent and assert nothing about the position payload; redundant-but-weaker than the exact-value math tests (661-1121). And canvas.test.ts:1333-1406 asserts listener REMOVAL by event name via `expect.any(Function)`, not by bound-reference identity, so a regression passing a fresh `.bind(this)` to `removeEventListener` (the leak the `#bound*` fields guard against) would pass — strengthen to a post-disconnect dispatch-sees-no-handler assertion. (Q7 Maintainable; RR-TD. From silent-failure-hunter and pr-test-analyzer.) **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched maintainable, area weight app; Ticket: Tech Debt, folded into [#867](https://github.com/wainwmr/spem-player/issues/867).

19. canvas.test.ts:66 `beforeAll` inherits the 10s default `hookTimeout`; on a loaded Windows machine (2026-07-28 probe, `unit-idle-2.log`) the hook exceeded it and vitest skipped the file's 74 tests with no defect present. Same class at setbar.test.ts:8 and splitter.test.ts:5 (explicit 30s hooks, also crossed) and at the vitest forks worker-start timeout under extreme load. Fixed wall-clock thresholds bounding variable-cost work. (Q7 Maintainable, app weight; cold gates: defect-verifier `refactor`, smell-weigher `ticketable`.) Filed as [#905](https://github.com/wainwmr/spem-player/issues/905).

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#598](https://github.com/wainwmr/spem-player/issues/598) — (closed — completed) `MusicCanvas.seek()` skips section boundaries at fractional bar positions
- [#570](https://github.com/wainwmr/spem-player/issues/570) — (closed — not_planned) Canvas tap triggers duplicate state updates from touchstart + touchend
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) `disconnectedCallback` leaves canvas listeners and breaks reconnect
- [#204](https://github.com/wainwmr/spem-player/issues/204) — (closed — completed) Canvas click and touch return wrong bar on narrow viewports
- [#245](https://github.com/wainwmr/spem-player/issues/245) — (closed — completed) Duplicate animation loops waste CPU and shimmer fails to restart on reconnect
- [#326](https://github.com/wainwmr/spem-player/issues/326) — (closed — completed) touchmove commits canvas state during drag
- [#388](https://github.com/wainwmr/spem-player/issues/388) — (closed — completed) getTouchPos reads empty targetTouches and throws
- [#400](https://github.com/wainwmr/spem-player/issues/400) — (open (not on board)) touchstart/touchmove fixture coordination
- [#517](https://github.com/wainwmr/spem-player/issues/517) — (closed — completed) remove dead setTimeout and console.log from canvas.test.ts
- [#554](https://github.com/wainwmr/spem-player/issues/554) — (closed — completed) remove wall-clock draw throttle that dropped frames on 120Hz displays
- Item [#416](https://github.com/wainwright1000/spem-tools/issues/416) — (closed — completed) zero-added-LOC refactor sweep
