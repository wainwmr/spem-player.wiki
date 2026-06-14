- **Generated:** 2026-05-24 13:50 UTC
- **Updated:** 2026-06-10
- **Commit:** a0f2516
- **Target file hash:** b683bd6906a0d2d795ab2ed2587adbf2cf0701718660bad30a628279dc4ddd56
- **Scope:** packages/pwa/vite.config.ts

## Summary

- Defects: 0
- Tech Debt: 12
- Investigations: 3
- False Positives: 0
- Dispositions: open 15, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-05-24

## File-level summary

`packages/pwa/vite.config.ts` (153 lines) is the Vite build configuration. It exports a single `defineConfig` object with five concerns: asset inclusion (`.ohm`, `.ly` files), Vitest test configuration (jsdom environment, coverage exclusions, timeouts, and worker caps), development and preview server ports, three custom Vite plugins (`commonjs` transform for the Ohm grammar bundle, `html-version` injector, `manifest-version` patcher), and the PWA/service-worker configuration via `vite-plugin-pwa`.

**Note:** PR #489 (commit 7e6c331) added `.github/**` to the Vitest `exclude` array so that `node:test`-style `.mjs` test files in `.github/scripts/` are not picked up by `npm run test:unit`.

The file reads `package.json` at module load time and attempts to detect the current git branch via `execSync`. If the git command fails (e.g. not a git repo, shallow CI clone), the branch falls back to an empty string.

## Code character

Low error proneness for a configuration file. The dominant risks are:

- **Filesystem assumptions:** `readFileSync` assumes `package.json` and `dist/site.webmanifest` exist.
- **Command execution:** `execSync` assumes `git` is available and the cwd is a git repository.
- **Regex fragility:** Multiple regex-based replacements assume strict formatting.
- **Hardcoded paths:** `manifest-version` assumes the output directory is always `dist/`.

No markers (TODO, HACK, BUG). No console output. No commented-out code.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** `readFileSync` is called without checking file existence first, while `execSync` is wrapped in try/catch. Attack vector: delete or rename `package.json` and run `npm run build`.

## Test coverage

- **File:** No direct test file exists for `packages/pwa/vite.config.ts`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is exercised implicitly on every `npm run dev`, `npm run build`, and `npm run test` invocation.
- **Gap:** Zero automated test coverage for the `html-version` plugin logic, branch detection, or error handling paths.

## Call frequency

- `packages/pwa/vite.config.ts` is imported by the Vite CLI on every dev server start (`npm run dev`) and every production build (`npm run build`).
- The `commonjs` plugin is invoked during module resolution for `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js` only.
- The `transformIndexHtml` plugin runs on every HTML request in dev mode and once during the production build.
- The `defineConfig` object is also imported by Vitest on every test run.

## Static analysis findings

1. The `commonjs` plugin filter regex (`/[/]src[/]ohmjs[/]ly-grammar.ohm-bundle.js/`) uses forward-slash path separators only. While Vite normalises paths internally, the regex is fragile against any platform or version that passes native backslash paths. Probe (2026-05-21): 7/11 passed; failures on Windows backslash paths, bare relative paths, and null/undefined inputs.

2. The `html-version` plugin uses three independent regex replacements. None handle formatting variations (single quotes, whitespace around `=`, missing placeholders).

3. `new Date().getFullYear()` uses the system local timezone. A build near the year boundary in a negative-offset timezone could produce the wrong copyright year.

## Defects

None identified.

## Tech Debt

### 1. `readFileSync` assumes package.json exists `open`

**Location:** Lines 14-16.

```typescript
const pkg = JSON.parse(
  readFileSync(resolve(__dirname, "package.json"), "utf-8")
);
```

If `package.json` is missing or unreadable, the build crashes with an unhelpful error. Add a try/catch or existence check with a descriptive error message.

### 2. Branch name is not sanitised before HTML injection `open`

**Location:** Lines 84-89.

```typescript
branch && branch !== "main"
  ? `data-branch="${escapeHtml(branch)}"`
  : ""
```

*(Fixed in [#487](https://github.com/wainwmr/spem-player/pull/345).)* Both `data-branch` and `%VERSION%` injections now use `escapeHtml`. The original unsanitised code was exploitable XSS (see Investigation C and Ticket [#397](https://github.com/wainwmr/spem-player/issues/397)).

### 3. Coverage exclusions may hide test utilities `open`

**Location:** Lines 57-66.

The coverage exclude list includes `**/test/**`, which excludes the entire `packages/pwa/src/test/` directory. If any test utilities or helpers in `packages/pwa/src/test/` are imported by application code, their coverage is hidden. Verify whether `packages/pwa/src/test/` contains only test files or also shared helpers.

### 4. Stale comment references non-existent npm script `open`

**Location:** Lines 69-71.

```typescript
// (npm run ohm)
```

The script `npm run ohm` does not exist. The correct command is `npm run build:ohm`. A developer following this comment would get a "missing script" error.

### 5. commonjs filter regex relies on Vite path normalisation `open`

**Location:** Lines 74-76.

```typescript
return id.match(/[/]src[/]ohmjs[/]ly-grammar.ohm-bundle.js/) !== null;
```

The regex hardcodes forward-slash separators. While Vite currently normalises paths to POSIX style, this is an implicit dependency. Use `path.normalize` or a separator-agnostic pattern for robustness.

### 6. html-version regex is fragile against HTML formatting variations `open`

**Location:** Lines 82-89.

The regex `/data-branch="%BRANCH%"/g` requires double quotes and no whitespace around `=`. Single quotes or `data-branch = "%BRANCH%"` would fail to match. Consider parsing the HTML with a lightweight parser or using a more permissive regex.

### 7. `new Date().getFullYear()` uses local time `open`

**Location:** Line 83.

```typescript
.replace(/%YEAR%/g, new Date().getFullYear().toString())
```

Use `new Date().getUTCFullYear()` to avoid year-boundary timezone issues.

### 8. No automated tests for packages/pwa/vite.config.ts `open`

**Location:** Entire file.

The config file has zero unit tests. Consider adding tests for the `html-version` transform, branch detection logic, and error handling paths.

### 9. `execSync` stderr leaks into build log on git failure `open`

**Location:** Lines 21-24.

```typescript
branch = execSync("git branch --show-current", {
  encoding: "utf-8",
  cwd: __dirname,
}).trim();
```

`execSync` inherits the parent process's stderr by default. When git fails (for example, no `.git` directory), the error message `fatal: not a git repository` is printed to the build log even though the catch block handles the failure gracefully. Add `stdio: "pipe"` to suppress the leak.

### 10. `maxWorkers` and `testTimeout` accidentally reverted in PR #175 `open`

**Location:** Lines 51-56 (test config block).

Commit `5789502` added `maxWorkers: 4` and `testTimeout: 10000` to fix DOM-heavy test timeouts under parallel load ([#215](https://github.com/wainwmr/spem-player/issues/215)). Commit `451ee0e` (PR #175) accidentally removed both lines. With 8 logical cores and no cap, Vitest spawns 8 fork workers; `score.test.ts` and `setbar.test.ts` now time out non-deterministically under full-suite load. Restore the two settings.

**Fixed 2026-05-25 in [#345](https://github.com/wainwmr/spem-player/pull/345):** both lines restored. Ticket [#322](https://github.com/wainwmr/spem-player/issues/322) tracked the regression. Cross-reference: [#307](https://github.com/wainwmr/spem-player/issues/307) (score.test.ts all-bars test timeout) was a symptom of the same revert and may now be closable — re-test before deciding.

### 11. `manifest-version` plugin lacks error handling for missing manifest `open`

**Location:** Lines 94-99.

```typescript
{
  name: "manifest-version",
  writeBundle() {
    const manifestPath = resolve(__dirname, "dist", "site.webmanifest");
    const manifest = JSON.parse(readFileSync(manifestPath, "utf-8"));
    manifest.version = versionWithBranch;
    writeFileSync(manifestPath, JSON.stringify(manifest, null, 2) + "\n");
  },
}
```

`readFileSync` throws if `dist/site.webmanifest` is missing or unreadable. While Vite normally copies `packages/pwa/public/site.webmanifest` before `writeBundle` runs, an interrupted build, deleted source file, or custom pipeline would crash the build with an unhandled exception. Add a try/catch with a descriptive warning so the failure mode is explicit rather than a stack trace.

### 12. `manifest-version` plugin hardcodes the output directory `open`

**Location:** Line 95.

```typescript
const manifestPath = resolve(__dirname, "dist", "site.webmanifest");
```

The plugin assumes the output directory is always `dist/`. If `build.outDir` is ever changed in this config or overridden by the CLI, the plugin reads from or writes to the wrong path. Use the `dir` argument supplied to the `writeBundle` hook (`writeBundle(options) { const manifestPath = resolve(options.dir, "site.webmanifest"); ... }`) so the plugin tracks the actual build output directory.

## Investigations

### A. Does the build work correctly outside a git repository? `open`

`execSync("git branch --show-current")` fails silently and sets `branch = ""`. Verify that the build produces correct version strings and no `data-branch` attribute when run from a tarball or CI checkout without `.git`.

**Resolved 2026-05-21:** Not a bug. Probe confirmed all three behaviours are correct when git fails: (1) `branch = ""` via catch block, (2) `versionWithBranch` falls back to plain `pkg.version`, (3) `data-branch="%BRANCH%"` is replaced with empty string, removing the attribute. Minor cosmetic issue: git stderr leaks to the build log (`fatal: not a git repository`), but this does not affect output.

Item #45.

### B. What is the impact of the commonjs plugin on build performance? `open`

The `commonjs` plugin filters only `ly-grammar.ohm-bundle.js`, but Vite still evaluates the filter on every module. On a large dependency tree this is negligible, but it should be confirmed with a build timing benchmark if build times increase.

**Resolved 2026-05-21:** Not a bug. Instrumented production build (`npx vite build`) shows the filter is called **2 times** and takes **0.136 ms total** — negligible. The plugin as a whole accounts for **19%** of build time, but this is the required CommonJS-to-ESM transformation work, not filter overhead. The suspicion that the filter is evaluated on every module is incorrect; esbuild's `onLoad` only fires for modules the plugin actually processes.

Item #48.

### C. Branch name HTML injection — XSS exploitability `open`

A branch name containing `"` or `>` could break the generated HTML attribute syntax. Assess whether this is exploitable as XSS if a malicious branch name is built and deployed. Probe (2026-05-21): normal branch names work correctly; branch names with quotes produce malformed HTML attributes.

**Resolved 2026-05-28:** Bug — exploitable XSS. Both `data-branch` attribute injection (line 62) and `%VERSION%` text injection (line 58) are vulnerable. Branch name `xss"><script>alert(1)</script>` injects executable script tags. Filed as board ticket [#397](https://github.com/wainwmr/spem-player/issues/397).

Item #148.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- Item [#45](https://github.com/wainwright1000/spem-tools/issues/45) — (closed — completed) Does the build work correctly outside a git repository?
- Item [#48](https://github.com/wainwright1000/spem-tools/issues/48) — (closed — completed) What is the impact of the commonjs plugin on build performance?
- Item [#148](https://github.com/wainwright1000/spem-tools/issues/148) — (closed — completed) Branch name HTML injection via html-version plugin
