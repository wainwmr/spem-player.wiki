- **Generated:** 2026-05-10 09:18 UTC
- **Updated:** 2026-05-16 22:00 UTC
- **Commit:** 015f411
- **Target file hash:** 266e831e2c180ec4ac85650fb87c71ebefabf6e28538ba64f1042590aa727ddb
- **Scope:** vite.config.ts

## File-level summary

`vite.config.ts` (65 lines) is the Vite build configuration. It exports a single `defineConfig` object with three concerns: asset inclusion (`.ohm`, `.ly` files), Vitest test configuration (jsdom environment, coverage exclusions), and two Vite plugins — a `commonjs` transform for the Ohm grammar bundle and an `html-version` injector that replaces `%VERSION%`, `%YEAR%`, and `data-branch` placeholders in `index.html`.

The file reads `package.json` at module load time and attempts to detect the current git branch via `execSync`. If the git command fails (e.g. not a git repo, shallow CI clone), the branch falls back to an empty string.

## Code character

Low error proneness for a configuration file. The dominant risks are:

- **Filesystem assumptions:** `readFileSync` assumes `package.json` exists in `__dirname`.
- **Command execution:** `execSync` assumes `git` is available and the cwd is a git repository.
- **HTML injection:** Unsanitised branch name is injected directly into HTML attributes.

No markers (TODO, HACK, BUG). No console output. No commented-out code.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** `readFileSync` is called without checking file existence first, while `execSync` is wrapped in try/catch. Attack vector: delete or rename `package.json` and run `npm run build`.

## Test coverage

- **File:** No direct test file exists for `vite.config.ts`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is exercised implicitly on every `npm run dev`, `npm run build`, and `npm run test` invocation.

## Call frequency

- `vite.config.ts` is imported by the Vite CLI on every dev server start (`npm run dev`) and every production build (`npm run build`).
- The `commonjs` plugin is invoked during module resolution for `src/ohmjs/ly-grammar.ohm-bundle.js` only.
- The `transformIndexHtml` plugin runs on every HTML request in dev mode and once during the production build.
- The `defineConfig` object is also imported by Vitest on every test run.

## Static analysis findings

None identified.

## Refactor items

### 1. `readFileSync` assumes package.json exists

**Location:** Lines 7-9.

```typescript
const pkg = JSON.parse(
  readFileSync(resolve(__dirname, "package.json"), "utf-8")
);
```

If `package.json` is missing or unreadable, the build crashes with an unhelpful error. Add a try/catch or existence check with a descriptive error message.

### 2. Branch name is not sanitised before HTML injection

**Location:** Lines 59-61.

```typescript
branch && branch !== "main" ? `data-branch="${branch}"` : ""
```

If a branch name contains quotes (`release/"test"`) or angle brackets, the resulting HTML is malformed. Sanitise or restrict branch name characters.

### 3. Coverage exclusions may hide test utilities

**Location:** Lines 31-40.

The coverage exclude list includes `**/test/**`, which excludes the entire `src/test/` directory. If any test utilities or helpers in `src/test/` are imported by application code, their coverage is hidden. Verify whether `src/test/` contains only test files or also shared helpers.

### 4. Stale comment references non-existent npm script

**Location:** Line 45.

```typescript
// (npm run ohm)
```

The script `npm run ohm` does not exist. The correct command is `npm run build:ohm`. A developer following this comment would get a "missing script" error.

## Investigation items

### A. Does the build work correctly outside a git repository?

`execSync("git branch --show-current")` fails silently and sets `branch = ""`. Verify that the build produces correct version strings and no `data-branch` attribute when run from a tarball or CI checkout without `.git`.

### B. What is the impact of the commonjs plugin on build performance?

The `commonjs` plugin filters only `ly-grammar.ohm-bundle.js`, but Vite still evaluates the filter on every module. On a large dependency tree this is negligible, but it should be confirmed with a build timing benchmark if build times increase.

## Already tracked

- Workbench #45 — Does the build work correctly outside a git repository?
- Workbench #48 — What is the impact of the commonjs plugin on build performance?
