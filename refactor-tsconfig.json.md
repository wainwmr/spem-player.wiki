# Refactor Report: tsconfig.json

- **Generated:** 2026-05-18 07:30 UTC
- **Updated:** 2026-05-18 07:30 UTC
- **Commit:** 60350ba
- **Scope:** tsconfig.json
- **Target file hash:** b43414c6cf638f0fc37e4a8dad64f32d3c75e20abf4fa5771fb59b6dfaa3750c

## File-level summary

TypeScript compiler configuration for the Spem Player project. Defines compilation target (ES2020), module system (ESNext with bundler resolution), strict type-checking rules, and included file paths. Consumed by `tsc --noEmit` (CI typecheck), `typescript-eslint` (via `project: true` in eslint.config.js), and the VS Code TypeScript language server.

## Code character

Standard Vite-project tsconfig. Small (29 lines, 707 bytes), stable (6 commits since inception), no inline markers or TODOs. Two properties (`allowJs`, `sourceMap`) are misplaced at the top level rather than inside `compilerOptions`.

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

## Refactor items

1. **Misplaced `compilerOptions` properties** (line 2-3)
   - `allowJs: true` and `sourceMap: true` are at the top level of `tsconfig.json`, outside `compilerOptions`.
   - TypeScript ignores them. The resolved config (from `tsc --showConfig`) does not contain either property.
   - `allowJs` being ignored is currently harmless because the only `.js` file in `src/` (`ly-grammar.ohm-bundle.js`) has a corresponding `.d.ts` declaration, so imports resolve via the declaration file rather than the `.js` file.
   - `sourceMap` being ignored is currently harmless because `noEmit: true` means TypeScript does not emit files (including source maps) anyway. Vite generates its own source maps during the build.
   - **Fix:** Move both properties inside `compilerOptions`.

## Investigation items

None identified.

## Already tracked

None identified.
