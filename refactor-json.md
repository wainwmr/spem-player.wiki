# Refactor Report — JSON Configuration Files

- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-06-11 17:01 local time
- **Commit:** f72f115
- **Scope:** packages/pwa/public/spem.json, .postcssrc.json, packages/pwa/tsconfig.json, package.json, pnpm-lock.yaml, packages/pwa/knip.json, .markdownlint.json

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 0
- False Positives: 0
- Dispositions: open 4, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-05-10

## Group-level summary

The repository contains seven JSON configuration files in two categories.

**Application configuration** (5 files). These control build, type checking, runtime behaviour, and tool configuration:

- `packages/pwa/public/spem.json` — runtime config served by Vite; dead data, never consumed by application
- `.postcssrc.json` — PostCSS plugin configuration
- `packages/pwa/tsconfig.json` — TypeScript compiler options
- `package.json` — dependency manifest and pnpm scripts
- `packages/pwa/knip.json` — Knip unused-code detection configuration

**Tooling configuration** (2 files). These support linting and formatting:

- `.markdownlint.json` — extends the canonical config from `~/Spem`

**Lock file** (1 file):

- `pnpm-lock.yaml` — pnpm dependency lockfile (package-lock.json removed during pnpm migration)

**Key relationship.** `packages/pwa/public/spem.json` duplicates hardcoded configuration in `packages/pwa/src/ts/config.ts` but is never imported or fetched by the application. It is dead data. The previous hunt also tracked `scripts/board_baseline.json`, `scripts/marker_registry.json`, and four UTF-16 data dumps in `temp/` and `probes/`; these files no longer exist in the tree.

## File inventory

### Application configuration

- `packages/pwa/public/spem.json`
  - Size: 240 bytes
  - Encoding: UTF-8 (no BOM)
  - Last modified: 2026-04-29
  - Consumption path: Served by Vite; not imported or fetched by application source
  - Git tracked: yes (last commit 5eabce6)

- `.postcssrc.json`
  - Size: 70 bytes
  - Encoding: UTF-8 (no BOM)
  - Last modified: 2026-04-29
  - Consumption path: Read by Vite during build
  - Git tracked: yes (last commit a624e38)

- `packages/pwa/tsconfig.json`
  - Size: 705 bytes
  - Encoding: UTF-8 (no BOM)
  - Last modified: 2026-05-03
  - Consumption path: Consumed by `tsc` and by VS Code language server
  - Git tracked: yes (last commit 787a7c4)

- `package.json`
  - Size: 2337 bytes
  - Encoding: UTF-8 (no BOM)
  - Last modified: 2026-05-16
  - Consumption path: Consumed by pnpm, Vite (`packages/pwa/vite.config.ts` reads it for version injection)
  - Git tracked: yes (last commit db79b26)

- `packages/pwa/knip.json`
  - Size: 220 bytes
  - Encoding: UTF-8 (no BOM)
  - Last modified: 2026-05-16
  - Consumption path: Consumed by Knip
  - Git tracked: yes (last commit db79b26)

### Tooling configuration

- `.markdownlint.json`
  - Size: 58 bytes
  - Encoding: UTF-8 (no BOM)
  - Last modified: 2026-04-29
  - Consumption path: Consumed by markdownlint-cli2
  - Git tracked: yes (extends canonical config via absolute path)

### Lock file

- `pnpm-lock.yaml`
  - Consumption path: Consumed by pnpm install
  - Git tracked: yes

## Static errors

- `packages/pwa/tsconfig.json` excludes the main entry point. It includes `"src"`,
  `"packages/pwa/vite.config.ts"`, and `"packages/pwa/playwright.config.ts"`, but
  not `packages/pwa/index.ts`. Running `tsc --noEmit` therefore skips type checking
  the application's main entry point. Unfixed since prior audit.

## Cross-file inconsistencies

### spem.json duplicates config.ts but is never consumed

`packages/pwa/public/spem.json` and `packages/pwa/src/ts/config.ts` define identical values for `parts`, `scores`, `audio_prefix`, and `svg_prefix`. However, no TypeScript source file imports or fetches `spem.json`. The application uses the hardcoded `packages/pwa/src/ts/config.ts` module instead. The JSON file is served into the void. Confirmed dead by prior investigation (Item #53).

### @types/jest remains in devDependencies despite Vitest usage

`devDependencies` includes `@types/jest@30.0.0`. The test suite uses Vitest (globals enabled, no Jest runner). This is a dead dependency with no consumer. Unfixed since prior audit.

### package.json "ci" script shadows pnpm builtin

The script `"ci": "pnpm run check && pnpm run build && pnpm run test:unit"` collides with the `pnpm ci` command (equivalent to `pnpm install --frozen-lockfile`). Running `pnpm ci` in this repository executes the npm-script wrapper instead of the pnpm builtin. This is a W08 anti-pattern.

## Defects

None identified.

## Tech Debt

### 1. Add packages/pwa/index.ts to packages/pwa/tsconfig.json include `open`

**File:** `packages/pwa/tsconfig.json`

Change `"include": ["src", "packages/pwa/vite.config.ts", "packages/pwa/playwright.config.ts"]` to include the root entry point:

```json
"include": ["src", "packages/pwa/index.ts", "packages/pwa/vite.config.ts", "packages/pwa/playwright.config.ts"]
```

Or change `"src"` to `"."` and exclude `node_modules` and `dist`.

### 2. Remove @types/jest dead dependency `open`

**File:** `package.json`

Delete the `@types/jest` line from `devDependencies` and run `pnpm install` to update the lockfile.

### 3. Delete or repurpose spem.json `open`

**File:** `packages/pwa/public/spem.json`

The file is genuinely unused. If there is a future plan to make the app configurable without rebuild, replace the hardcoded `packages/pwa/src/ts/config.ts` with a dynamic `fetch("/spem.json")` and keep the JSON file as the single source of truth. Otherwise delete it.

### 4. Rename or restructure package.json "ci" script to avoid pnpm builtin collision `open`

**File:** `package.json`

Rename the `"ci"` script to `"ci:run"` or `"validate"` so it does not shadow `pnpm ci`. Update any documentation and CI references that depend on the old name. Tracked as Item [#286](https://github.com/wainwright1000/spem-tools/issues/286).

## Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

No board tickets for JSON files, encoding, or configuration drift.

- Item [#52](https://github.com/wainwright1000/spem-tools/issues/52) — (closed — completed) Why does tsc fail to resolve @playwright/test?
- Item [#53](https://github.com/wainwright1000/spem-tools/issues/53) — (closed — completed) Does any built bundle or service worker fetch spem.json? **Resolved 2026-05-27:** Refactor. No source file, built bundle, service worker, CI step, or Netlify function references `spem.json`.
- Item [#161](https://github.com/wainwright1000/spem-tools/issues/161) — (closed — completed) `spem.json` and `Config` type appear unused. **Resolved 2026-05-28:** Refactor. `spem.json` is dead data (confirmed by #53). `Config` type in `common.ts` is exported but never imported; it also does not match the actual `config.ts` shape. Both should be removed. See refactor-common.ts.md item 10 for the `Config` type finding.
- Item [#286](https://github.com/wainwright1000/spem-tools/issues/286) — (closed — completed) Synchronise `package.json` `ci` script with GitHub Actions workflow steps.
