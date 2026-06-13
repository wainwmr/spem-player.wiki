# Refactor Report: packages/pwa/tsconfig.json

- **Generated:** 2026-06-11 00:00 UTC
- **Updated:** 2026-06-11 00:00 UTC
- **Commit:** 8243cfd
- **Scope:** packages/pwa/tsconfig.json
- **Target file hash:** 53eace63ec25210490e141adb838b7003b1f407a23f3056762635bdec880d473

## Summary

- Refactor items: 1
- Investigation items: 0
- Bugs filed: 0
- Audited: 2026-06-11

## File-level summary

TypeScript compiler configuration for the Spem Player project. Defines compilation target (ES2020), module system (ESNext with bundler resolution), strict type-checking rules, and included file paths. Consumed by `tsc --noEmit` (CI typecheck), `typescript-eslint` (via `project: true` in packages/pwa/eslint.config.js), and the VS Code TypeScript language server.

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

`tsc --noEmit` passes cleanly. `npx tsc --showConfig` reveals that `allowJs` and `sourceMap` at the top level are absent from the resolved `compilerOptions`, confirming they are ignored by TypeScript.

**False positive — Playwright types resolution (from `json` group hunt, Investigation A).** `packages/pwa/tsconfig.json` does not declare `@playwright/test` in the `types` array, yet `packages/pwa/playwright.config.ts` type-checks without error. Playwright types are module-scoped and resolved via the package's `index.d.ts` through explicit imports; they do not need to be listed in `types`. Confirmed by `tsc --noEmit` passing cleanly. Workbench Item [#52](https://github.com/wainwright1000/spem-tools/issues/52) closed this question previously.

**False positive — `packages/pwa/index.ts` exclusion (from `json` group hunt, Static error).** The `include` array lists `src`, `packages/pwa/vite.config.ts`, and `packages/pwa/playwright.config.ts` but not `packages/pwa/index.ts`. However, `packages/pwa/index.ts` is included transitively via dynamic imports (`await import("../../index.ts")`) in `packages/pwa/src/test/darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`. Empirical verification (deliberate type error in `packages/pwa/index.ts` fails `tsc --noEmit`) confirms the file is type-checked.

## Refactor items

1. **Misplaced `compilerOptions` properties** (line 2-3)
   - `allowJs: true` and `sourceMap: true` are at the top level of `packages/pwa/tsconfig.json`, outside `compilerOptions`.
   - TypeScript ignores them. The resolved config (from `tsc --showConfig`) does not contain either property.
   - `allowJs` being ignored is currently harmless because the only `.js` file in `src/` (`ly-grammar.ohm-bundle.js`) has a corresponding `.d.ts` declaration, so imports resolve via the declaration file rather than the `.js` file.
   - `sourceMap` being ignored is currently harmless because `noEmit: true` means TypeScript does not emit files (including source maps) anyway. Vite generates its own source maps during the build.
   - **Fix:** Move both properties inside `compilerOptions`.

2. **`packages/scores/test/**` and `packages/scores/build/**` are type-checked by nothing** (line with `include`)
   - `include` covers only `src`, `packages/pwa/vite.config.ts`, and `packages/pwa/playwright.config.ts`, so `tsc --noEmit` never sees the four `packages/scores/test/*.ts` files; vitest transpiles them with esbuild (no checking) and eslint is non-type-aware there.
   - Found during the #555 Vera gate (2026-06-11), which added a fifth unchecked file.
   - **Fix:** add `lilypond` to `include`; expect collateral: `err.code` narrowing in catch clauses (`useUnknownInCatchVariables` under `strict`) and the `import { Document }` → `import type` nit in `packages/scores/build/postprocessSvg.d.mts`.

## Investigation items

None identified.

## Already tracked

- Item [#52](https://github.com/wainwright1000/spem-tools/issues/52) — (closed — completed) Why does tsc fail to resolve @playwright/test?
