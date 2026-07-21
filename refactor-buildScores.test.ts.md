- **Generated:** 2026-07-17 08:10 UTC
- **Updated:** 2026-07-17 08:10 UTC
- **Commit:** ac2daa9
- **Scope:** packages/scores/test/buildScores.test.ts
- **Target file hash:** 62f66f9646bacb98519e51e581c0b3c4f34a8634755d10e6c02d7b2c739f78f9
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-pr-test-analyzer, spem-silent-failure-hunter

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-17

## 1. File-level summary

`packages/scores/test/buildScores.test.ts` is the Vitest unit suite for
`packages/scores/build/buildScores.mjs` (160 lines, 18 tests in 4 describes). It
pins the four pure exports: `parseArgs`, `buildPattern`, `rawNeedsRender`, and
`finalNeedsRebuild` (the rebuild-invalidation gates split by #760). The sibling
suites own the rest of the module: `buildScores.security.test.ts` pins
`validateOptions`, `buildScore`, and `lilypondCommand` against a mocked fs, and
`buildScores.integration.test.ts` pins end-to-end subprocess behaviour.

Consumption paths:

- `pnpm --filter @spem/scores test` (`packages/scores/package.json`: `"test": "vitest run"`), which collects this file.
- `.github/workflows/scores-ci.yml` (path-filtered to `packages/scores/**`), per `doc/TESTING.md` § CI Behaviour.
- The root `test` / `test:unit` / `ci` scripts filter to `@spem/pwa`, so this suite runs only in the scores lane (see Architecture-Test.md).

## 2. Code character

Small declarative suite with no mocks: real filesystem fixtures in per-test
`mkdtempSync` directories, cleaned in `afterEach`. Assertions are
behaviour-based and discriminating (the tie tests fail under a `>`-instead-of-`>=`
implementation; the `finalNeedsRebuild` cases isolate each disjunct by pinning
the irrelevant input to `1`). mtime fixture values are whole seconds, immune to
FAT 2-second and 1-second filesystem rounding. First hunt of this file
("Never hunted", priority 1, 2026-07-17).

## 3. Markers and attack vectors

- No markers found (grep for TODO / FIXME / HACK / BUG / XXX / WORKAROUND, 2026-07-17).
- Attack vectors were taken from the Architecture-Test.md fragility blocks and
  the four step-9 reviewers: tmpdir fixture isolation, `afterEach` cleanup under
  a Windows file lock, and contract-pinning gaps (the Infinity fail-safe
  sentinel, empty-string flag states, duplicate-flag precedence, positional
  args).

## 4. Test coverage

The file is itself a test suite, so the coverage question is what it pins of
`buildScores.mjs`. Every branch of both rebuild gates is pinned, including both
`>=` tie cases and both disjuncts of the `||`; `parseArgs` covers the three flag
syntaxes plus the `--`-never-consumed-as-value guard; `buildPattern` covers the
wildcard and single-choir forms. Coverage percentages were not collected (hunt
risk Low; the analyse gate runs coverage at risk >= medium).

Untested branches (unit perspective):

- The `POSTPROCESS_SVG_MTIME` Infinity fail-safe and the default third parameter of `finalNeedsRebuild`: Should (Tech Debt item 2).
- Empty-string flag states (`--choir=` wildcard fate, `--outDir=` / `--srcDir=` default fallback, `--version=` / `--notation=` whitelist rejection): Should (Tech Debt item 5).
- Duplicate-flag last-wins precedence: Should (Tech Debt item 6).
- Bare positional args ignored (the JSDoc contract): Skip (Tech Debt item 7).

## 5. Call frequency

Invoked by `pnpm --filter @spem/scores test` in local development and called in
CI by `scores-ci.yml` on any `packages/scores/**` change. It imports
`../build/buildScores.mjs` directly; no other suite imports it. Not a hot path:
the suite runs in milliseconds and never invokes LilyPond.

## 6. Static analysis findings

None. The Windows anti-pattern grep (W01-W11) came back clean on 2026-07-17,
and the file has no static errors. All hunt findings are classified below as
Tech Debt.

## Defects

None identified. The cold defect-verifier (DV1) returned `refactor` for all
seven findings; the two defect-shaped candidates (Tech Debt items 1 and 3) fail
Q2 under the tooling reachability rule (`what-is-a-bug.md` Q2, #786: a failure
manifesting only under an incidental OS state, a stray file or a held file
lock, is not broken).

## 7. Tech Debt

Seven findings, all real-but-not-broken. Re-judged 2026-07-21 under the corrected
Q5-Q7 test (Item [#1414](https://github.com/wainwright1000/spem-tools/issues/1414)):
items 1, 2, 5, 6 and 7 are Ticket: Tech Debt, filed as [#878](https://github.com/wainwmr/spem-player/issues/878); item 3 is
Ticket: Tech Debt, folded into [#868](https://github.com/wainwmr/spem-player/issues/868); item 4 remains RR: Tech Debt. The
#630 area weighting still applies to the Q7 matches, but weighting the argument
does not negate the match, so it no longer withholds a ticket.

1. **The two "missing" tests address fixed names in the shared OS temp dir** (`:94`, `:132`). "renders when the raw SVG is missing" and "rebuilds when the final SVG is missing" assert a file-is-missing precondition they never establish: `does-not-exist-760.svg` and `no-final-760.svg` in world-writable `tmpdir()`. A stray file of that name flips the test to a spurious failure pointing at the rebuild logic; an old-mtime leftover can even pass vacuously. Probe-verified by spem-silent-failure-hunter (a leftover at the fixed path makes `rawNeedsRender(1000, path)` return false). Q7. Fix: name the missing path inside a fresh `mkdtempSync` dir, reusing the suite's own helper shape. (re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#878](https://github.com/wainwmr/spem-player/issues/878))

2. **The `POSTPROCESS_SVG_MTIME` Infinity fail-safe is unpinned** (whole file; sentinel at `buildScores.mjs:93-105`, default parameter at `:336`). When the module-scope `statSync` of `postprocessSvg.mjs` fails, the constant becomes `Infinity` ("fail safe, not open", Vera 760) so `finalNeedsRebuild` forces a rebuild rather than shipping stale finals. Every call here passes an explicit finite third argument, and the default-parameter path is never called, so a regression of the sentinel (for example back to a `0` default) turns the fail-safe into a silent skip with no test going red. The JSDoc marks the parameter "Injectable for unit testing"; the seam exists for this pin. Q7. Fix: one fast test reusing `finalAt`: `finalNeedsRebuild(1, final, Infinity)` is true; optionally pin the default path with a future-dated final expecting false. (re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#878](https://github.com/wainwmr/spem-player/issues/878))

3. **The `afterEach` cleanup `rmSync` is unguarded** (`:80-82`, `:117-119`). `force: true` swallows only `ENOENT`; a transient lock on a fixture file (antivirus, Windows Search indexing a just-written SVG, a parallel process) throws `EPERM`/`EBUSY`, and an `afterEach` throw then fails an otherwise-green test, burying the suite's signal under environmental flake. Probe-verified on Windows: `rmSync` threw `EPERM` with the fixture held by another process, and an `afterEach` throw marked a passed test FAILED under Vitest 4.1.10. The module under test guards the identical cleanup (`buildScores.mjs:419-424`). Cross-cutting: the same unguarded cleanup runs in five other test files across both packages, now recorded in Architecture-Test.md (Vitest harness facts). The production-code twin of this class is the #786 audit-downgrade entry in `refactor-buildScores.mjs.md`. Q7. Fix: mirror the production guard (try/catch + warn, optionally `maxRetries`/`retryDelay`). (re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, folded into [#868](https://github.com/wainwmr/spem-player/issues/868))

4. **Fixture-dir state is managed by convention only** (`:79-91`, `:116-128`). `dir` is never reset to `undefined` after removal, so the `if (dir)` guard is order-dependent (the no-dir tests pass only because they run first); a future test creating two fixture dirs would silently leak the first; the file's one type annotation, `let dir: string`, states the wrong type at the guard read (`string | undefined`) in a file no compiler checks; `svgAt`/`finalAt` are near-verbatim duplicates. Every invariant holds today only by inspection. Fix: one shared helper taking prefix + filename, `let dir: string | undefined`, and reset-before-remove in `afterEach`. Cold: refactor / rr-only (test-internal housekeeping; Q7 down-weighted to nothing here).

5. **The empty-string flag state (`--key=`) is unpinned and diverges downstream** (`:12-57`; producer `buildScores.mjs:134-135`). `parseArgs(["--choir="])` yields `""`, which is falsy, so `buildPattern(dir, "")` returns the wildcard and an explicitly passed `--choir=` silently builds all 40 parts; `--outDir=` / `--srcDir=` fall back to defaults (`:453-455`); `--version=` / `--notation=` are whitelist-rejected (`:170-179`). Three undocumented fates for one parse state, none pinned, so a parser refactor can flip any of them with the suite green. Distinct from the security-hunt's `--choir` glob item in `refactor-buildScores.mjs.md` (unbounded metacharacters): this is the empty-string state and its missing pin. Q7. Fix: pin the three-way distinction for the flags whose empty value is observable, `--choir` above all. (re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#878](https://github.com/wainwmr/spem-player/issues/878))

6. **Duplicate-flag precedence (last-wins) is unpinned** (`:12-57`; mechanism `buildScores.mjs:135,137`). `parseArgs(["--version", "OUP", "--version", "X"])` yields `"X"` by plain overwrite; duplicates are routine via npm pass-through, and no test locks the ordering, so a rewrite to first-wins or array-collect silently inverts CLI behaviour. Q7. Fix: one last-wins test. (re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#878](https://github.com/wainwmr/spem-player/issues/878))

7. **The "bare positional args are ignored" JSDoc contract is untested** (`:12-57`; contract `buildScores.mjs:121`). Probed behaviour: `parseArgs(["stray", "--version", "OUP"])` ignores the positional correctly. Low stakes (the behaviour shares already-tested branches); pin it or decline. Q7. (re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#878](https://github.com/wainwmr/spem-player/issues/878))

## 8. Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
