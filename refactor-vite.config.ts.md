- **Generated:** 2026-05-10 09:18 local time
- **Commit:** 97a6aa2
- **Target file hash:** 8c3d0b45e6b08e6d338a2df59cd22a726b117ec9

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

## Refactor items

### 1. `readFileSync` assumes package.json exists

**Location:** Lines 7–9.

```typescript
const pkg = JSON.parse(
  readFileSync(resolve(__dirname, "package.json"), "utf-8")
);
```

If `package.json` is missing or unreadable, the build crashes with an unhelpful error. Add a try/catch or existence check with a descriptive error message.

### 2. Branch name is not sanitised before HTML injection

**Location:** Lines 59–61.

```typescript
branch && branch !== "main" ? `data-branch="${branch}"` : ""
```

If a branch name contains quotes (`release/"test"`) or angle brackets, the resulting HTML is malformed. Sanitise or restrict branch name characters.

### 3. Coverage exclusions may hide test utilities

**Location:** Lines 31–40.

The coverage exclude list includes `**/test/**`, which excludes the entire `src/test/` directory. If any test utilities or helpers in `src/test/` are imported by application code, their coverage is hidden. Verify whether `src/test/` contains only test files or also shared helpers.

## Investigation items

### A. Does the build work correctly outside a git repository?

**Investigation document:** `scripts/investigations/vite.config.ts-does-the-build-work-correctly-outside-a-git-repository.md` (status: unprocessed)

`execSync("git branch --show-current")` fails silently and sets `branch = ""`. Verify that the build produces correct version strings and no `data-branch` attribute when run from a tarball or CI checkout without `.git`.

### B. What is the impact of the commonjs plugin on build performance?

**Investigation document:** `scripts/investigations/vite.config.ts-what-is-the-impact-of-the-commonjs-plugin-on-build-performan.md` (status: unprocessed)

The `commonjs` plugin filters only `ly-grammar.ohm-bundle.js`, but Vite still evaluates the filter on every module. On a large dependency tree this is negligible, but it should be confirmed with a build timing benchmark if build times increase.

## Already tracked

None.
