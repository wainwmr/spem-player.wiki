# Refactor Report — canvaswatcher.test.ts / MusicCanvasWatcher.ts

- **Generated:** 2026-06-12 09:51 UTC
- **Updated:** 2026-06-23 18:10 UTC
- **Commit:** 75a9071
- **Scope:** packages/pwa/src/test/canvaswatcher.test.ts, packages/pwa/src/ts/MusicCanvasWatcher.ts
- **Target file hash:** 6d1305f185b7052319749c2e8a78a858546a4b86cb252684b0d9b2381a1c74e8
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 9
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

`MusicCanvasWatcher.ts` (54 lines) is a custom element that displays hover state (choir, part, bar) in a footer status line. It listens for `music-canvas-hover` events dispatched by `music-canvas` elements and updates three internal `<span>` elements. It auto-hides after 1500 ms via `setTimeout`.

`canvaswatcher.test.ts` (137 lines) is the Vitest unit test file for `MusicCanvasWatcher`. It tests connection, hover display, hide-after-timeout, and timeout-clearing behaviour. It runs in jsdom.

Consumption path: `packages/pwa/index.ts` imports and defines the element. The test file imports it directly for unit testing. Vitest discovers and executes the suite via `pnpm test` / `npm test`.

## Code character

Small, focused module. The source file is straightforward but has two recurring patterns seen elsewhere in the codebase:

1. `.bind(this)` event listeners with no removal mechanism (no `disconnectedCallback`).
2. `const self = this` with inline `function` instead of arrow functions.

The test file deliberately avoids importing or defining `MusicCanvas` to save ~500-700 ms per test, and dispatches synthetic `music-canvas-hover` events whose detail shape is a manual mirror of `MusicElement.fireEvent` in production.

## Markers and attack vectors

No explicit TODO, FIXME, HACK, or XXX markers in either file.

Attack vectors identified:

1. Listener accumulation on reconnect (no `disconnectedCallback`).
2. Stale part text when transitioning from specific part to `"all"` hover.
3. Invalid position values (out-of-bounds `pos.part`, negative `pos.bar`, `NaN`) passed from `MusicCanvas.ts` could display garbage.
4. Manual mirror of event detail shape may drift if `MusicElement.fireEvent` changes.

## Test coverage

Coverage for `MusicCanvasWatcher.ts` when running `canvaswatcher.test.ts`:

- Statements: 96.66%
- Branch: 88.88%
- Functions: 100%
- Lines: 100%

Uncovered line 39: the null-guard return `if (!this.choiroutput || !this.partoutput || !this.baroutput) return;`.

Categorisation:

- **Must**: add a test that exercises the null-guard branch.
- **Should**: add a test for part-to-all transition after a specific part was previously hovered.
- **Should**: add tests for disconnect/reconnect listener accumulation.
- **Should**: add a test with multiple `music-canvas` elements.
- **Skip**: none.

## Call frequency

`handleCanvasHover` is an event listener that fires on every `music-canvas-hover` event dispatched by `music-canvas` mousemove handlers. It is a hot path during user interaction; every hover over the canvas updates the DOM three times (choir, part, bar) plus schedules a `setTimeout`. The element is imported by `packages/pwa/index.ts` and defined once at application startup.

## Static analysis findings

None identified beyond the items listed in Tech Debt.

## Defects

None identified.

## Tech Debt

1. `MusicCanvasWatcher.ts:31` — `.bind(this)` listener without removal; no `disconnectedCallback`. Same systematic gap as `MusicControls.ts` (no `disconnectedCallback`) and `MusicCanvas.ts` (incomplete `disconnectedCallback`). See ticket [#203](https://github.com/wainwmr/spem-player/issues/203) for the canvas variant. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — listener leak on reconnect; not user-facing in normal use). **2026-06-23 (pr-test):** `MusicElement.disconnectedCallback` is a no-op and this class does not override it, so a reconnect (connect → `remove()` → re-append) appends duplicate spans and binds a second hover listener — a reconnect test (`querySelectorAll("#choir-output").length === 1`) would currently **fail**. Reachable only if the footer element is moved in the DOM, which the app does not do (so still not user-facing).

2. `MusicCanvasWatcher.ts:49` — `const self = this` can be replaced with an arrow function: `setTimeout(() => this.classList.add("hide"), 1500)`. BT-v2: real, not broken, RR-only Tech Debt (style; no countable simplification).

3. `MusicCanvasWatcher.ts:43` — loose equality `!=` instead of `!==` when checking `pos.part !== "all"`. BT-v2: real, not broken, RR-only Tech Debt (style).

4. `canvaswatcher.test.ts` — the existing `"all"` test (lines 59-73) is **vacuous/misleading**, not merely incomplete. It asserts `partOutput.textContent === ""` on a span that was never written to (choir 0 / part `"all"` is the first event, so the span holds its default empty value). **2026-06-23 (pr-test, deletion-survival):** delete the source's `partoutput` write at lines 44-46 (or set it unconditionally) and the test stays green — it cannot detect the behaviour its name ("hides part output for 'all' parts") claims. Because the stale-label path is unreachable (#190, `not_planned`), the fix is to **correct the misleading test** — rename to "leaves part output empty when first position is 'all'" or drop the `toBe("")` assertion and cite #190 — not to add a clear-assertion the source deliberately omits. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

5. `canvaswatcher.test.ts` — missing tests for disconnect/reconnect listener accumulation and for multiple `music-canvas` elements. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

6. `canvaswatcher.test.ts` — line 39/40 null-guard branch in `MusicCanvasWatcher.handleCanvasHover` is uncovered. **2026-06-23 (type-design + silent-failure):** the guard is dead — the three span fields are always set in `connectedCallback` before the hover listener binds, so they are never null at hover time, and the nullability is dishonest. The better fix is **non-null typing** (definite-assignment `choiroutput!: HTMLSpanElement` ×3) and deleting the guard, not adding a test for an unreachable branch. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

7. `canvaswatcher.test.ts` — synthetic event detail objects are a manual mirror of `MusicElement.fireEvent` shape, not derived from a shared helper. If the production shape changes, the tests may pass while production breaks. Add a shared helper or a type-level contract. BT-v2: real, not broken, RR-only Tech Debt (Maintainable).

8. `MusicCanvas.ts:#getMousePos` lacks defensive clamping for `pos.part` and `pos.bar`. Item [#142](https://github.com/wainwright1000/spem-tools/issues/142) concluded on 2026-05-28 that invalid values require degenerate canvas dimensions and do not manifest during normal use; the recommended disposition was to add clamping to match the existing choir guard. Verified on `main`: only `choir` is clamped at lines 659-660; `part` and `bar` remain unclamped. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — defensive clamping). **2026-06-23 (silent-failure + type-design):** the watcher-side symptom of the unclamped `part` is at `MusicCanvasWatcher.ts:45` — `config.parts[pos.part]` returns `undefined` for an out-of-range index, rendering the literal string `"undefined"` in the footer (`config.parts` is `string[]` with `noUncheckedIndexedAccess` off, so the compiler hides it). Latent (the canvas hit-tests against the same `config`), but a cheap local mitigation is `config.parts[pos.part] ?? ""`. Same root as this item; not a separate finding.

9. `canvaswatcher.test.ts:75-104` — the two `clearTimeout` tests assert the **spy call-count**, not the behavioural effect, so they couple to the `clearTimeout` implementation choice (an interval/`AbortController` rewrite would break the tests without breaking behaviour). The behavioural assertion is: re-hover before 1500 ms, advance 1500 ms from the first hover, assert the element is still visible (the first timer was cancelled). BT-v2: real, not broken, RR-only Tech Debt (Maintainable — implementation-coupling; pr-test, 2026-06-23).

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

- [#190](https://github.com/wainwmr/spem-player/issues/190) — (closed — not_planned) Dead code in `MusicCanvasWatcher.ts` `handleCanvasHover` (stale part text on "all" hover) — unreachable branch in production; `music-canvas-hover` never carries `part = "all"`.
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed) `disconnectedCallback` leaves canvas listeners and breaks reconnect — covers `MusicCanvas.ts` only, not `MusicCanvasWatcher.ts`.
- [#142](https://github.com/wainwright1000/spem-tools/issues/142) — (closed — completed) Investigation into out-of-bounds hover position values. Conclusion: degenerate dimensions required; not a bug. Reclassified to Tech Debt item 8 above.
