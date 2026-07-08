<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-07-08 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-07-08 12:31 UTC
- **Updated:** 2026-07-08 12:42 UTC
- **Second pass:** ZIMI, 2026-07-08 — no new findings, no disputes.
- **Commit:** `110b599`
- **Scope:** `packages/scores/test/buildScores.security.test.ts`
- **Target file hash:** 2ab0c872fbf5b7763883ce91673fc4e07c434d6751798c63a14ba5970845181e
- **Reviewers:** spawned: spem-code-reviewer, spem-pr-test-analyzer, spem-silent-failure-hunter, spem-type-design-analyzer; hand-applied: code-reviewer, pr-test-analyzer, silent-failure-hunter, type-design-analyzer

## Summary

- Defects: 2 (user-facing: 0, internal: 2)
- Tech Debt: 6
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 2
- Tech debt filed: 1
- Audited: 2026-07-08

## 1. File-level summary

`packages/scores/test/buildScores.security.test.ts` is the security regression suite for the LilyPond score build, added by [#624](https://github.com/wainwmr/spem-player/issues/624) (PR [#629](https://github.com/wainwmr/spem-player/pull/629)) alongside the command-injection fix it guards. It makes three claims, one per `describe`: that `validateOptions` whitelists `--version` and `--notation`; that `lilypondCommand` parses `LILYPOND_CMD` safely; and that `buildScore` shells out without a shell. It imports three named exports from `../build/buildScores.mjs` and mocks `child_process`, `fs`, and `../build/postprocessSvg.mjs`. Fifteen tests, all passing.

It runs **only** via the path-filtered scores workflow: `.github/workflows/scores-ci.yml` invokes `pnpm --filter @spem/scores test` → `vitest run`. The root `test` / `test:unit` / `ci` scripts filter to the pwa package, and `test:lilypond` globs only `*.integration.test.ts`. That is correct, not a defect.

## 2. Code character

Tight, deliberate, and unusually well-commented for a test file. Two local helpers (`run`, `call`) own their `process.exit` and `console.error` spies and restore them in `finally`. The author repeatedly writes down *why* an assertion exists, and in the one place it matters most (the `opts.shell` pin at line 169) the comment correctly explains that every other assertion in that test would still pass without it. The suite's weaknesses are all at the seams: what the mocks foreclose, what the environment leaks in, and two comments that promise more than the code delivers.

## 3. Markers and attack vectors

- No `TODO` / `HACK` / `FIXME` / `XXX` markers. `grep_windows_antipatterns.py` reports no Windows-hostile patterns. Changed once, ever: `96cfce4`, the #624 fix that created it.
- **The ambient environment is the attack vector.** The third `describe` reads `process.env.LILYPOND_CMD` and never clears it, while `doc/BUILD.md:80` tells developers to set it. See Defect 1.
- **`process.exit` is spied in two of three `describe` blocks.** The third reaches the real one, and the real `fs.rmSync`, because the `fs` mock overrides only `existsSync` and `mkdirSync`.
- Vitest 4.1.9 **patches `process.exit` to throw** (`Error: process.exit unexpectedly called with "1"`) rather than killing the worker. The obvious guess (a worker crash) is wrong; the residue is that `rmSync` runs first.
- `vi.clearAllMocks()` clears calls but **not implementations**: a throwing `execFileSync` implementation survives into the next test. `packages/scores/vitest.config.ts` sets no `restoreMocks`, `clearMocks` or `setupFiles`.
- Checked and **correct**, recorded so a later pass does not re-flag them. `expect(execSync).not.toHaveBeenCalled()` (lines 172, 188) cannot fail today, because `buildScores.mjs:5` imports only `execFileSync`: that is the point, and it is a sound *forward* guard, since reverting to `execSync(templateString)` binds to the mock and fires it. It survives a `node:child_process` prefix change (vitest normalises the specifier). `expect(opts?.shell).toBeFalsy()` (line 169) fires on `shell: true` or `shell: "/bin/sh"`, and `toBeFalsy` is right, not loose: `false`, `""` and `0` all mean no-shell. `afterEach(vi.clearAllMocks)` is load-bearing, not decorative, because all three tests in the third block read `mock.calls[0]`. The three `LILYPOND_CMD` rejection tests are not overkill: `mjs:133` is a three-way disjunction and each test kills exactly one disjunct.

## 4. Test coverage

Measured in isolation, this suite covers **37.85% of statements and 29.62% of branches** of `buildScores.mjs` (53/140, 24/81, functions 6/14). **That number is not a defect, and a later pass should not re-raise it as one.** The module is guarded by three suites in concert, and every apparent gap was checked against the others: `checkLilypond`'s no-shell property is pinned at `buildScores.integration.test.ts:424-448` (asserting ENOENT rather than a shell "command not found"); `buildScore`'s `catch` at `integration:654-726`; the `needsRebuild` skip branch at `integration:266-297`; and bare `--choir`, `--version`, `--notation` at `integration:605-613` and `:581-603`. The `existsSync: () => false` mock forecloses the "SVG is up to date" branch, which is correct scoping for a security suite.

The genuine residue, three cases, is Tech Debt 4. Must: the amended cases in [#785](https://github.com/wainwmr/spem-player/issues/785). Should: `LILYPOND_CMD=""`. Skip: `checkLilypond`, covered by the sibling.

A caveat that caps how much any of this proves. Every matcher used here is generic in the *expected* type (`@vitest/expect@4.1.9`: `toBe: <E>(expected: E) => void`), so `expect(cmd).toBe(123)` compiles with zero errors. Nothing at the `expect(...)` boundary is type-checked, and fixing the module's declaration file (Tech Debt 6) would not change that. Never read "it typechecks" as "the assertions are sound".

## 5. Call frequency

A self-executing vitest spec, invoked once per CI run of the scores workflow and on demand by `pnpm --filter @spem/scores test`. Not on any hot path. It imports `validateOptions`, `buildScore` and `lilypondCommand`; `buildScore` in turn calls `lilypondCommand`, which is what couples the suite to the ambient environment.

## 6. Static analysis findings

- `buildScores.mjs:5` imports only `execFileSync`; `execSync` is never imported by the module.
- The `child_process` mock factory (lines 5-8) omits `importOriginal`, so the module is wholly replaced by two functions. The `fs` mock (lines 12-16) correctly spreads `importOriginal()`.
- `args[args.indexOf("-o") + 1]` (line 183) returns `args[0]` when `-o` is absent, because `indexOf` returns `-1`.
- `mockImplementation((code?: number) => ...)` mistypes `process.exit`, whose real signature is `(code?: string | number | null | undefined) => never`.
- Module-load side effect: the `POSTPROCESS_SVG_MTIME` IIFE (`mjs:14-20`) runs the **real** `statSync`; `mjs:321` runs the real `realpathSync(process.argv[1])`. Both benign under vitest.

## Defects

1. **internal** [#785](https://github.com/wainwmr/spem-player/issues/785) — **The suite is not hermetic against a documented `LILYPOND_CMD`.** The third `describe` reads `process.env.LILYPOND_CMD` and never clears it; line 160 asserts `expect(cmd).toBe("lilypond")`, which holds only when the variable is unset. `doc/BUILD.md:80` documents that variable as the supported escape hatch for a wrapped LilyPond install, with `'["wsl","lilypond"]'` and `'["flatpak","run","org.lilypond.LilyPond"]'` as the worked examples. Executed, not inferred: with the documented value, `1 failed | 14 passed`, `AssertionError: expected 'wsl' to be 'lilypond'`. With a malformed ambient value (`LILYPOND_CMD=lilypond`, no brackets), `2 failed | 13 passed`, both `Error: process.exit unexpectedly called with "1"` at `mjs:259` — and on that path the **real** `fs.rmSync` executes against `resolve("/out","Hugh Keyte","early","Choir I A.svg")` before the exit. CI never sets the variable, so CI stays green while the documented developer configuration is red. The sibling suite already carries the guard this one lacks, with a comment naming the hazard (`buildScores.integration.test.ts:429-431`). Real, broken now for a contributor following the project's own build doc, not user-facing → Tooling bug. Three of four reviewers converged on it independently.

2. **internal** [#786](https://github.com/wainwmr/spem-player/issues/786) — **`buildScore`'s unguarded `rmSync` destroys the build diagnostic** (`buildScores.mjs:256-260`; outside this file, surfaced while establishing what the suite pins). The build-failure `catch` calls `rmSync(svg, {force: true})` bare, then `console.error(error.message)`, then `process.exit(1)`. Its sibling twelve lines below (`mjs:265-273`) wraps the identical call in `try { ... } catch { /* ignore cleanup failure */ }`. `{force: true}` swallows `ENOENT` but not `EPERM`/`EBUSY`, so when the SVG is locked (open in a viewer on Windows, a read-only mount, a permissions problem) the cleanup throws, the exception escapes `buildScore`, and neither the diagnostic nor the exit runs. The developer loses LilyPond's actual error and gets an `EPERM` stack trace. `spem-silent-failure-hunter` executed it: `console.error` fired zero times, `process.exit(1)` never ran. This suite cannot see it, because the `catch` is unreachable under its mocks (v8 confirms `mjs:256-259` uncovered). Recorded also in `refactor-buildScores.mjs.md`.

## 7. Tech Debt

1. **Two test names and comments assert properties the tests do not establish.** Lines 60-66: `it("accepts a bare --version/--notation flag ...")` asserts the **opposite** of its title (its body is `expect(run({version: true})).toBe("exit:1")`, a rejection), and its comment claims it exists "so a future reorder of the two loops is caught". It cannot catch that reorder: with the whitelist loop first, `mjs:88`'s `if (value === undefined || value === null || value === true) continue` skips `true`, the bare-flag loop then exits 1, and the observable is identical. A pure reorder is behaviourally undetectable. Lines 76-78: `it("rejects a shell-metacharacter injection payload in --version")` exercises the same branch, with the same expectation, as line 68 — `mjs:89` is `!values.includes(value)`, exact string equality, so the metacharacters are inert. `spem-pr-test-analyzer` confirmed by mutation argument that it kills a strict subset of the mutants line 68 kills: the only genuinely dead test in the file. The module's own comment (`mjs:79-84`) says the whitelist "is NOT the shell-injection defence — execFileSync (no shell) is". A maintainer grepping this suite for where injection is pinned is sent to the wrong place; the genuine pins are line 169 and lines 175-189. Fix: retitle, delete the unachievable reorder claim, and fold the payload into line 68 with a comment naming `execFileSync`. Q7 (replace a misleading comment with a clear one).

2. **`process.exit` is unspied in the third `describe`, and `rmSync` is real.** The `fs` mock overrides only `existsSync` and `mkdirSync`, so `buildScore`'s `catch` reaches the real `fs.rmSync`. `spem-silent-failure-hunter` installed the natural next test (`execFileSync.mockImplementation(() => { throw })`) and **a real file was deleted from disk**. Today's path normally does not exist and `force:true` swallows `ENOENT`, so it is a silent no-op — and that silence is the hazard, because it conceals a live destructive filesystem call. Fix: `rmSync: vi.fn()` in the `fs` mock, and hoist the `process.exit` spy to file level. Folded into [#785](https://github.com/wainwmr/spem-player/issues/785). Q7 (a fragile structure made robust).

3. **Both helpers swallow every exception.** `run` (lines 32-48) returns any error's `.message`; `call`'s bare `catch {` (line 105) returns `{result: null, exited: true, errMsg}`. So `exited: true` records "something threw", not "process.exit was called". Sound today, and rescued rather than designed: every rejection test pairs the flag with an `errMsg`-content assertion, and the two branch messages are verified non-substrings of each other. The latency is the first `.toBeTruthy()` anyone writes on `exited` alone. Fix: bind the caught error and assert it is the exit sentinel. Q7.

4. **Three genuinely unpinned cases.** (a) `LILYPOND_CMD=""` (set-but-empty) silently returns the `["lilypond"]` default via `mjs:125`'s `!raw`; untested. Named regression: tightening the guard to `raw === undefined` or `"LILYPOND_CMD" in process.env` sends `""` to `JSON.parse`, which throws and exits 1, so any CI job or `.env` with an empty default hard-fails the build instead of using the default binary. (b) `LILYPOND_CMD='[""]'` is **accepted verbatim** — `every(s => typeof s === "string")` admits the empty string — so `bin` becomes `""`; `execFileSync("")` throws `ERR_INVALID_ARG_VALUE`, which `checkLilypond` misreports as "lilypond is not installed or not on PATH". Fails closed; a diagnostic-quality wart, not a vulnerability. Add the module guard (`&& s.length > 0`) and the test in one commit; do not pin the wart with a test alone. (c) Bare `--outDir` and `--srcDir` are tested nowhere in any suite; they belong in `buildScores.test.ts`, not here, since bare-flag handling is not a security property. Q7.

5. **The mocks discard the evidence they exist to provide, and one assertion retargets silently.** `mkdirSync: () => undefined` and `postprocessSvg: vi.fn()` are never asserted: delete `mjs:250` (the `mkdirSync` that #318 made load-bearing for clean checkouts) or `mjs:264`, and all fifteen tests still pass. Separately, `args[args.indexOf("-o") + 1]` (line 183) returns `args[0]` when `-o` is absent; `spem-silent-failure-hunter` simulated a `-o` → `--output=<dir>` refactor and **all three assertions still passed while reading a different element than the test names**. It survives only because a *different* test (line 161) pins `expect(args).toContain("-o")`. Fix: `const i = args.indexOf("-o"); expect(i).toBeGreaterThanOrEqual(0);` before indexing. Also add `expect(execFileSync).toHaveBeenCalledTimes(1)` before the `mock.calls[0]` reads at lines 182 and 196 (only line 158 guards its read). Q7.

6. **Type-level ride-alongs, blocked on the module's declaration file** [#787](https://github.com/wainwmr/spem-player/issues/787). `mockImplementation((code?: number) => ...)` mistypes `process.exit` (real signature `(code?: string | number | null | undefined) => never`; a `TS2345` under `strictFunctionTypes`). The casts at lines 169 and 182 destroy information the compiler already had: `opts` is `ExecFileSyncOptions | undefined`, which already declares `shell?: boolean | string`, so `expect(opts?.shell).toBeFalsy()` needs no cast, and `as string[]` strips both `readonly` and `undefined` from `readonly string[] | undefined`. `call()`'s return type can represent the illegal state `{result, exited: true}`; a discriminated union makes it unrepresentable. The `console.error` mock takes `(m?: unknown)` and would drop extra arguments, though all nineteen module call sites pass exactly one, so nothing is dropped today. Finally, the comment at line 55 ("defaults are applied later") is backwards, as is its twin at `mjs:83-84`: defaults are applied *earlier*, in `parseArgs`. Q7.

## 8. Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
