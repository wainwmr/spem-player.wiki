# Refactor report: packages/scores/test/postprocessSvg.cli.integration.test.ts

- **Generated:** 2026-07-18 10:55 UTC
- **Updated:** 2026-07-18 10:55 UTC
- **Commit:** f5e7a74
- **Scope:** packages/scores/test/postprocessSvg.cli.integration.test.ts
- **Target file hash:** be064c092ea1991d9f5de0cf8cec04dd29dcd18275bb5f8f244a5d16354b43ea
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter, spem-domain, spem-performance, spem-comment-analyzer, spem-pr-test-analyzer

## Summary

- Defects: 1 (user-facing: 0, internal: 1)
- Tech Debt: 13
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 1 ([#868](https://github.com/wainwmr/spem-player/issues/868), tooling bug)
- Tech debt filed: 0
- Audited: 2026-07-18

## 1. File-level summary

`postprocessSvg.cli.integration.test.ts` is the Vitest integration suite for the `postprocessSvg.mjs` CLI (#555): five in-process `isMainModule` guard tests and seven spawn-CLI tests (one happy-path repro, six argument-parser rejections), running via `pnpm --filter @spem/scores test:integration` and the scores CI workflow. Its subject's refactor report is `wiki/refactor-postprocessSvg.mjs.md` (16 tracked items, all subject-side; nothing there duplicates this hunt's test-side findings).

## 2. Code character

Disciplined and unusually well-commented: the block comments at lines 9-10, 35-42 and 94-95 state precisely what each test can and cannot discriminate (a rarity — the file documents its own limits). Deterministic fixtures, module-relative paths, and a shared `runCli` helper with a guarded spawn trap. The systematic blind spot is everything after argument parsing: the default-derivation and runtime-failure shapes have no CLI-level coverage, and several guards half-guard.

## 3. Markers and attack vectors

- No unmapped markers from the architecture page.
- No open board tickets or Workbench items targeting this file.
- Attack vectors considered: vacuous-pass traps (tests that cannot fail when their named behaviour breaks), guard-shape gaps (null-status, signal termination), fixture lifecycle at collection time, misleading labels, platform-dependent coverage.

## 4. Test coverage

The target is a test suite; the measure is what it pins in the subject. Baseline green 12/12 (2026-07-18). Coverage of the spec itself is not meaningful (subprocess-driven integration spec).

Pinned well: guard match/mismatch/undefined/ENOENT fail-safes; every parser rejection (paired status + stderr); the unknown-option no-side-effect assertion.

Weak or absent (per Tech Debt items): success-path stderr (item 5); rejection no-side-effect invariant (item 4); runtime missing-input failure (item 8); non-ENOENT rethrow (item 10); default-derivation as a *focused* case (item 7; the production shape is covered by the sibling integration suite — see False Positives).

## 5. Call frequency

The suite is invoked by `vitest run test/*.integration.test.ts` via `pnpm --filter @spem/scores test:integration` and `pnpm --filter @spem/scores test`, and in CI by `.github/workflows/scores-ci.yml`, path-filtered to `packages/scores/**`. Its subject is imported by `buildScores.mjs` and called once per SVG (~16 times per build) at line 436.

## 6. Static analysis findings

- `python scripts/grep_windows_antipatterns.py <target>`: 3 hits, all false positives (a comment quoting the retired `new URL(process.argv[1])` guard; the canonical `fileURLToPath(import.meta.url)` usage).
- `pnpm exec vitest run test/postprocessSvg.cli.integration.test.ts`: 12/12 green at hunt time.

## 7. Defects

None identified. (The one defect-verdict finding of the hunt — the collection-time `mkdtempSync` leak, internal/contributor-facing — is filed as Tooling bug [#868](https://github.com/wainwmr/spem-player/issues/868).)

## 8. Tech Debt

1. **The "#555 regression input" test degenerates silently on a cross-drive Windows cwd** (`:50-53`). `relative(process.cwd(), POSTPROCESS_SCRIPT)` returns the absolute target across drives, duplicating the absolute-path test with no signal. Use `POSTPROCESS_SCRIPT_RELATIVE` (`:19`, relative by construction), or assert the premise (`expect(isAbsolute(rel)).toBe(false)`). (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
2. **The spawn guard misses the signal-termination shape** (`:88-97`). A signal-killed child yields `status: null` with `error: undefined`, which the guard passes and `not.toBe(0)` accepts. Add `expect(result.signal).toBeNull()`; also name the invocation in the error message. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
3. **The `15000` timeout annotation is inert and inverted** (`:92,112`). `spawnSync` blocks the event loop, so no vitest timer can fire; the only real ceiling is `runCli`'s 10s, and the annotation (from the #555 era) now sits below the 60s suite config, misleading the reader. Per-call timeout in `runCli` for the repro; delete or comment the annotation. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
4. **Four rejection tests never assert the SVG was left untouched** (`:114-163`; the unknown-option test does, the no-args test needs none). A validate-after-processing regression would mutate the input and still exit 1 with the right stderr. Hoist the untouched-file assertion into `runCli` for the rejection cases. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
5. **The success-path repro never gates on stderr** (`:99-112`). xmldom routes non-fatal parse errors to `console.error` and continues (the subject's TD5 paired hazard), so a degraded parse can exit 0 and pass the output regexes. Add `expect(result.stderr).toBe("")` — the assertion belongs bundled with TD5/TD8's fix as its pinning test. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
6. **The `--words` flag wiring is never load-bearing** (`:99-112`). `tmpWords` is byte-identical to the derived default, so deleting the parser's assignment keeps all 12 tests green. Use a non-default fixture name; note words *classification* is pinned in the sibling suite — only the CLI wiring is unverified. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
7. **No runtime missing-input failure case** (`:114-163`). Every rejection covers parsing; none covers a missing SVG/`--spem`/`--words` target (uncaught ENOENT, exit 1). One spawn test pinning non-zero exit with the path on stderr scaffolds the module rr's TD2 message. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
8. **The non-ENOENT rethrow of `isMainModule` is untested** (`:65-69`; rethrow at `postprocessSvg.mjs:338`). A catch-widening refactor would silently invert the fail-safe direction. `expect(() => isMainModule("bad\0path.mjs", scriptUrl)).toThrow()` — NUL byte throws `ERR_INVALID_ARG_VALUE` on every platform. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
9. **`"(ticket repro)"` overclaims** (`:99`). The file's own block comment states the spawns are smoke; verified against the pre-#555 guard (`2b675e6^`) the test passes on Linux with the old guard restored — only Windows fails it. Retitle to match the comment. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: RR: Tech Debt, matched none of Q5-Q7 (retitling a test is ordinary tidying))
10. **Two undocumented fixture chains** (`:29-33,76,80,111`). The `data-part="0"` chain (href line 1 → `notesIASoprano` → index 0) and `WORDS_LY`'s existence-only load-bearing (the subject unconditionally `statSync`s it) are stated nowhere; each is a one-line comment. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: RR: Tech Debt, matched none of Q5-Q7 (documenting a fixture enforces no invariant))
11. **The drive-letter half of the guard comment is intentionally untested** (`:35-53`). Deliberately scoped, and partially covered incidentally (test 1's absolute path is drive-lettered on Windows); a Linux pin is impossible without mocking fs. State the scope explicitly in the comment, or add a Windows-gated case. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))
12. **Bare `rmSync` cleanup, one of the six-file Windows-lock class** (`:84-86`; class documented in `tests-local/architecture-test.md:147`). `force: true` suppresses only ENOENT; a transient lock still throws and fails a passed test. Mirror the production guard (`buildScores.mjs:419-424`). (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, folded into [#868](https://github.com/wainwmr/spem-player/issues/868))
13. **The symlink `argv[1]` input class is untested** (`:43-70`). It is the one input the dual `realpathSync` exists to normalise (a symlink test would discriminate `realpathSync` from `resolve`). Optional; nothing in the repo invokes the script through a symlink. (Maintainability / Q7; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, filed as [#879](https://github.com/wainwmr/spem-player/issues/879))

## 9. Investigations

None identified.

## 10. False Positives

- **"The default-derivation invocation is untested"** (hunt finding F9). Falsified by `buildScores.integration.test.ts` (lines 193-277), which drives the subject through the production caller with paths left to default — one argument, `buildScores.mjs:436` — against the real Hugh Keyte files, 16 times per build. A broken `DEFAULT_SPEM_PATH` or words derivation would fail that suite.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.
