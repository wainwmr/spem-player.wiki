- **Generated:** 2026-05-18 02:03 UTC
- **Updated:** 2026-06-13
- **Commit:** c29df49
- **Target file hash:** 5a6f952db4396a75b82b027a0b7f6fbb86768594d41af899779a400d36df602d
- **Scope:** packages/pwa/eslint.config.js

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 1
- False Positives: 0
- Dispositions: open 5, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-05-18

## File-level summary

`packages/pwa/eslint.config.js` (69 lines, 1716 bytes) is the ESLint flat configuration for the Spem Player codebase. It composes four base configs (`@eslint/js` recommended, `typescript-eslint` recommended, `eslint-config-prettier`) with project-specific overrides for two file groups: application source (`src/**/*.ts`, `*.ts`) and unit tests (`src/**/*.test.ts`). A final config object honours `.gitignore` via `includeIgnoreFile` (imported from the bundled `eslint/config`, not a separate dependency), so the manual `ignores` array lists only the non-gitignored paths (`packages/scores/build/` and `.dependency-cruiser.cjs`, both tracked; `tests-local/` and `probes/`, local-only via `.git/info/exclude`); the redundant `dist/`/`node_modules/`/`coverage/`/`.netlify/` and `*.ohm-bundle.*` entries were removed (#509).

The file is consumed by `eslint . --max-warnings 0` (via `npm run lint`) and is invoked as step 2 of the production build pipeline (`npm run build`). It is also read by the VS Code ESLint extension for real-time diagnostics.

## Code character

Low complexity but high change frequency. The dominant risks are:

- **Pattern fragility:** The `files` array uses narrow glob patterns that do not cover all TypeScript files in the project, creating an implicit two-tier lint regime.
- **Performance waste:** `parserOptions: { project: true }` enables type-aware parsing, yet no type-aware rules are configured.
- **Version drift:** `ecmaVersion: 'latest'` tracks the newest ECMAScript version automatically, making lint behaviour unstable across ESLint upgrades.

No markers (TODO, HACK, BUG). Comments acknowledge technical debt explicitly ("codebase predates these conventions").

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Pattern gap:** `files: ['src/**/*.ts', '*.ts']` only matches root-level `.ts` files outside `src/`. Files in `packages/pwa/e2e/` and other subdirectories receive the default recommended rules without the project's custom relaxations. Attack vector: add `var` or `any` to an e2e test and watch `npm run lint` fail while equivalent src code passes.
- **Performance attack vector:** `parserOptions: { project: true }` forces the TypeScript compiler to build a program for every linted file, even though no rules consume type information. This adds overhead to every developer lint run and CI build.

## Test coverage

- **File:** No direct test file exists for `packages/pwa/eslint.config.js`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is validated implicitly by `npm run lint` passing and by `eslint --print-config` probes. There is no automated test that asserts rule values for specific file paths.

## Call frequency

- `packages/pwa/eslint.config.js` is read by the ESLint engine on every `npm run lint` invocation.
- It is invoked on every CI build via `npm run build`.
- It is read by the VS Code ESLint extension on every file open and edit.
- It is never invoked at application runtime.

## Static analysis findings

### 1. Inconsistent rule application across file locations

The config object at lines 10-35 applies custom rule overrides only to `src/**/*.ts` and `*.ts`. Files in `packages/pwa/e2e/` match the global recommended configs but not this overrides block. Probe result:

- `packages/pwa/src/ts/common.ts`: `no-var: [0]` (off)
- `packages/pwa/e2e/smoke.spec.ts`: `no-var: [2]` (error)

The same inconsistency affects `@typescript-eslint/no-explicit-any`, `@typescript-eslint/no-this-alias`, and `@typescript-eslint/no-unused-vars`.

### 2. Unnecessary type-aware parsing

`parserOptions: { project: true }` at line 20 enables type-aware parsing. However, the config uses `typescript-eslint.configs.recommended` (type-unaware) and enables no type-aware rules manually. The performance cost is incurred with no benefit.

### 3. Unstable ECMAScript target

`ecmaVersion: 'latest'` at line 13 defers the ECMAScript version to the installed ESLint version. An ESLint upgrade could change parser behaviour or introduce new recommended rules without any code change in this repository.

## Defects

None identified.

## Tech Debt

### 1. Unify rule overrides across all TypeScript files `open`

**Location:** Lines 11, 23-35.

Either expand `files` to cover `packages/pwa/e2e/**/*.ts` and any other TypeScript directories, or add an explicit `packages/pwa/e2e/` config object that applies the same relaxations. Current pattern:

```javascript
files: ['src/**/*.ts', '*.ts'],
```

Consider:

```javascript
files: ['src/**/*.ts', 'packages/pwa/e2e/**/*.ts', '*.ts'],
```

Or, if e2e files are intentionally stricter, document the rationale in a comment.

### 2. Remove or justify `parserOptions: { project: true }` `open`

**Location:** Lines 19-21.

If type-aware rules are not planned, remove `parserOptions.project` to eliminate the TypeScript program overhead. If type-aware rules are desired, add them (for example, `recommendedTypeChecked`) and verify the performance impact.

### 3. Pin `ecmaVersion` to a fixed version `open`

**Location:** Lines 13 and 47.

`ecmaVersion: 'latest'` appears in both the TypeScript config block (line 13) and the `.mjs` config block (line 47). Replace both with `'2022'` or `'2023'` to make lint behaviour predictable across ESLint updates. Update the value intentionally when the project adopts new language features.

*(Updated 2026-06-10: second occurrence at line 47 identified during re-audit.)*

### 4. `@typescript-eslint/no-unused-expressions` is disabled for test files `open`

**Location:** Lines 46–51.

```javascript
{
  files: ['src/**/*.test.ts'],
  rules: {
    '@typescript-eslint/no-unused-expressions': 'off',
    ...
  },
}
```

Turning this rule off for test files removes the lint barrier that would catch no-op `expect(...).not.toBeNull` expressions (without call parentheses) and similar unused-expression mistakes. The no-op assertion in `packages/pwa/src/test/controls.test.ts` survived because the test-file override disables the rule that would have flagged it.

**Recommended fix:** keep the rule on in test files, or use `allowTaggedTemplates` / `enforceForJSX` options if specific patterns need exemption. A targeted override is preferable to disabling the whole rule.

**Tracked:** Ticket [#544](https://github.com/wainwmr/spem-player/issues/544) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)); the finding is captured in this refactor item.

## Investigations

### A. Build scripts excluded from linting `open`

`ignores` (lines 68-73, after #509) includes `packages/scores/build/`, excluding `buildScores.mjs` (relocated there by #474) from all lint coverage. This was added intentionally in commit 4c507ee ("fix: Add build/ to eslint ignores, clean up buildScores.mjs"). Given recent build-script tickets (#300-#303), the rationale may be stale. Re-evaluate whether `buildScores.mjs` should be linted after those tickets resolve.

**Resolved 2026-05-27:** Refactor. Rationale is stale. Tickets #301, #302, #303 have all closed; PR #336 rewrote the Python build scripts as
JavaScript; `buildScores.mjs` and `postprocessSvg.mjs` have both gone
through Vera gates. Force-linting confirms:

```console
$ npx eslint --no-warn-ignored build/buildScores.mjs build/postprocessSvg.mjs
(exit 0; 0 errors, 0 warnings)
```

Both files are lint-clean. The exclusion is functionally unnecessary.
**Update 2026-06-13 (#509):** #509 rewrote the `ignores` array to honour `.gitignore` via `includeIgnoreFile`, listing only the non-gitignored paths (`packages/scores/build/`, `tests-local/`, `probes/`, `.dependency-cruiser.cjs`). The relocated `packages/scores/build/` (tracked) is intentionally retained, so `buildScores.mjs` stays excluded. Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) is **closed** — the exclusion stands as the settled decision, not a pending fix; the line and path references above predate #474/#509.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#509](https://github.com/wainwmr/spem-player/issues/509) — (closed — completed) packages/pwa/eslint.config.js: honour .gitignore via includeIgnoreFile
- [#544](https://github.com/wainwmr/spem-player/issues/544) — (closed — not_planned) eslint: no-op expect guard disabled for test files. Closed as tech debt under #483 / Epic #481; captured in refactor item 4 above.

- Kimi
- Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) — (closed — completed) Build scripts in build/ are excluded from ESLint
