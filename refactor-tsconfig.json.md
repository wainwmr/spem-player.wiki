# Refactor Report: packages/pwa/tsconfig.json

- **Generated:** 2026-06-11 00:00 UTC
- **Updated:** 2026-06-23 17:55 UTC
- **Commit:** 8243cfd
- **Scope:** packages/pwa/tsconfig.json
- **Target file hash:** 53eace63ec25210490e141adb838b7003b1f407a23f3056762635bdec880d473
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 2
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

TypeScript compiler configuration for the Spem Player project. Defines compilation target (ES2020), module system (ESNext with bundler resolution), strict type-checking rules, and included file paths. Consumed by `tsc --noEmit` (CI typecheck), `typescript-eslint` (via `project: true` in packages/pwa/eslint.config.js), and the VS Code TypeScript language server.

As of [#647](https://github.com/wainwmr/spem-player/issues/647) the Playwright e2e specs are type-checked by a sibling `packages/pwa/tsconfig.e2e.json` (extends this config, `types` restricted to `@playwright/test`, `include: ["e2e"]`), run by `check:types:e2e` in the `check` gate. `playwright.config.ts` stays in this base program; the two `include` sets are disjoint by design.

## Code character

Standard Vite-project tsconfig. Small (29 lines, 705 bytes), stable (7 commits since inception), no inline markers or TODOs. Two properties (`allowJs`, `sourceMap`) are misplaced at the top level rather than inside `compilerOptions`.

## Markers and attack vectors

- None identified.

## Test coverage

- No dedicated tests for tsconfig.json.
- Indirect coverage via `tsc --noEmit` in CI and `npm run lint` (typescript-eslint).
- All source files compile cleanly.
- Untested branches: N/A (configuration file).

## Call frequency

Read on every CI build (`npm run typecheck`), every ESLint run (`npm run lint`), and continuously by the IDE language server. Not invoked at runtime.

## Static analysis findings

`tsc --noEmit` passes cleanly. `npx tsc --showConfig` reveals that `allowJs` and `sourceMap` at the top level are absent from the resolved `compilerOptions`, confirming they are ignored by TypeScript. (Two prior static-analysis notes were confirmed false positives and moved to the False Positives section below.)

## Defects

None identified.

## Tech Debt

1. **Misplaced `compilerOptions` properties** (lines 2-3)
   - `allowJs: true` and `sourceMap: true` are at the top level of `packages/pwa/tsconfig.json`, outside `compilerOptions`.
   - TypeScript ignores them. The resolved config (from `tsc --showConfig`) does not contain either property.
   - `allowJs` being ignored is currently harmless because the only `.js` file in `src/` (`ly-grammar.ohm-bundle.js`) has a corresponding `.d.ts` declaration, so imports resolve via the declaration file rather than the `.js` file.
   - `sourceMap` being ignored is currently harmless because `noEmit: true` means TypeScript does not emit files (including source maps) anyway. Vite generates its own source maps during the build.
   - **Fix:** move both properties inside `compilerOptions` (or delete them — both are inert either way: `sourceMap` is moot under `noEmit`, and `allowJs` is moot while the only `.js` carries a `.d.ts`).
   - **Classification (BT-v2):** real but not broken (the misplaced keys are silently ignored, no wrong result on any reachable path); a trivial tidy that does not clear the worth-the-cost bar under #484. **RR-only Tech Debt** — rides along with adjacent work.

2. **`packages/scores/test/**` and `packages/scores/build/**` are type-checked by nothing** (line 28, `include`)
   - `include` is `["src", "vite.config.ts", "playwright.config.ts"]` (verified on `main`), so `tsc --noEmit` never sees the `packages/scores/test/*.ts` and `build/*` files; vitest transpiles them with esbuild (no checking) and eslint is non-type-aware there.
   - Found during the #555 Vera gate (2026-06-11), which added a fifth unchecked file.
   - **Fix:** extend type-checking to the scores test/build files; expect collateral — `err.code` narrowing in catch clauses (`useUnknownInCatchVariables` under `strict`) and the `import { Document }` → `import type` nit in `packages/scores/build/postprocessSvg.d.mts`. The approach needs deciding at work time: a dedicated `packages/scores` tsconfig is cleaner than extending this pwa tsconfig's `include` across package boundaries (the report's earlier "add `lilypond` to `include`" predates the #604 monorepo split and is imprecise).
   - **Classification (BT-v2):** real, not broken (a latent type-safety gap, no current wrong result). Qualifies under the #484 Maintainable test (Q7): extending the type-check net to currently-unchecked files is a specific, named safety improvement, and it is non-trivial (collateral fixes + a fix-approach decision), so it clears worth-the-cost. **Ticketable Tech Debt** — surfaced for the coherent-unit gate. **Already adjudicated, do not re-file:** this was filed as question ticket [#630](https://github.com/wainwmr/spem-player/issues/630) and Mark closed it `not_planned` on 2026-06-18 (`.WS9`). The classification stands (a defensible improvement), but Mark declined the cost; re-filing re-litigates his call. (Recorded 2026-06-21, under-filed-#484 sweep.)

## Investigations

None identified.

## False Positives

1. **Playwright types resolution.** `packages/pwa/tsconfig.json` does not declare `@playwright/test` in the `types` array, yet `packages/pwa/playwright.config.ts` type-checks without error. Playwright types are module-scoped and resolved via the package's `index.d.ts` through explicit imports; they need not be listed in `types`. Confirmed by `tsc --noEmit` passing cleanly; Workbench Item [#52](https://github.com/wainwright1000/spem-tools/issues/52) closed this previously. Not a real defect.
2. **`packages/pwa/index.ts` exclusion.** The `include` array does not list `index.ts`, but it is type-checked transitively via the dynamic imports (`await import("../../index.ts")`) in `darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`. Empirical check (a deliberate type error in `index.ts` fails `tsc --noEmit`) confirms it. Not a real defect.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- Item [#52](https://github.com/wainwright1000/spem-tools/issues/52) — (closed — completed) Why does tsc fail to resolve @playwright/test?
