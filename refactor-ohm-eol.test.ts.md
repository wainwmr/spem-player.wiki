# Refactor report — ohm-eol.test.ts

- **Generated:** 2026-07-07 08:43 UTC
- **Updated:** 2026-07-07 20:51 UTC
- **Commit:** b750665
- **Scope:** packages/pwa/src/test/ohm-eol.test.ts
- **Target file hash:** cf81b3defb96490d7740a04f1c45417cea7574ff54e4c1c2ed120f425976c091
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 4
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-07

## 1. File-level summary

A 43-line Vitest test guarding the cross-platform line-ending hygiene of the Ohm grammar (#611). Two cases: case 1 asserts `.gitattributes` pins `*.ohm` to `eol=lf` (the root-cause rule that stops a Windows checkout writing CRLF into `ly-grammar.ohm`); case 2 asserts the committed grammar bundle `src/ohmjs/ly-grammar.ohm-bundle.js` carries no baked-in `\r\n` escape (the post-commit backstop). It is the complementary detector to `ohm-build-normalise.test.ts` (#648), which owns the proactive build-time coverage. Consumption: collected by the `@spem/pwa` Vitest glob `src/test/*.test.ts`; runs in `test:unit` and full CI.

## 2. Code character

Small, clear, and well-commented: the docstring explains the #611 history and why the bundle backstop searches for the escaped `\r\n` sequence rather than a raw CR byte. Reads are relative to the pwa package cwd, matching the sibling ohm hygiene tests.

## 3. Markers and attack vectors

- No TODO/FIXME/HACK/XXX markers, no skip/only, no eslint-disable.

## 4. Test coverage

This file is itself test code guarding two invariants. Both are exercised and meaningful against the current tree (case 1 fails on rule deletion or `eol=lf` removal; case 2 fails on a committed CRLF-baked bundle). Untested boundaries are the latent gaps recorded under Tech Debt (last-match rule precedence, lone-CR bake, serialiser change). Must: none. Should: the Tech Debt hardenings. Skip: building from a CRLF fixture (owned by the #648 sibling).

## 5. Call frequency

Invoked by the Vitest runner on every `test:unit` and full-CI run; not imported by production code.

## 6. Static analysis findings

Windows anti-pattern grep (`grep_windows_antipatterns.py`) clean — no matches.

## 7. Defects

None identified.

## 8. Tech Debt

- **F1 — case 1 reads the first `*.ohm` rule; git applies last-match-wins, and the `\b` anchor over-matches (internal).** `case 1` finds the rule with `.split(/\r?\n/).find(line => /^\s*\*\.ohm\b/.test(line))` and asserts it contains `eol=lf`. Two latent weaknesses: git resolves `.gitattributes` last-match-wins, not first, so a later `*.ohm -text` or `*.ohm eol=crlf` line would unpin LF while the test still greens on the first rule; and `\b` after `ohm` also matches a `*.ohm-bundle.js ...` line (verified: the regex returns true for `*.ohm-bundle.js text eol=lf`). Not broken now — the live `.gitattributes` has exactly one matching line (`*.ohm text eol=lf`) and no `*.ohm-bundle` rule. Q7 (a guard that could go green while the guarded rule is gone). Fix: select the last matching rule and tighten the anchor, e.g. `.filter(line => /^\s*\*\.ohm(\s|$)/.test(line)).at(-1)`. One line; converged on by all four hunt reviewers.

- **F2 — case 2's CR check is narrower than the invariant it guards (internal).** `case 2` asserts `bundle.includes("\r\n")` is false. This misses a lone-CR bake (serialises as escaped `\r` alone, not `\r\n`) and is coupled to Ohm's current `JSON.stringify` embedding (a future raw-string embedding would surface a CRLF as a raw CR byte). Not broken now — the `.ohm` source is LF-pinned and the committed bundle has zero CR in any form. The sibling `toLf` in `build-ohm.mjs` explicitly normalises lone CR, so lone CR is in the codebase's own threat model but not case 2's. Q7. Fix: widen the escaped check to `bundle.includes("\r")` and add a raw-CR belt-and-braces `expect(bundle.includes("\r")).toBe(false)`; drop the "never a raw CR byte" comment clause.

- **F3 — no cross-reference to the build-time sibling (internal).** Nothing in the file records that proactive `build:ohm` CRLF-regression coverage lives in `ohm-build-normalise.test.ts` (#648) and that this file is only the post-commit backstop, so a future reader could over-trust case 2 or duplicate #648. Q7 (comment accuracy). Fix: one-line docstring cross-reference to the sibling test. Trivial; rides along.

- **F4 — relative reads assume the pwa package cwd (internal).** Both reads (`../../.gitattributes`, `src/ohmjs/...`) assume the pwa cwd, a pattern shared with `grammar-consistency.test.ts` and `ohm-build-normalise.test.ts` and documented in each docstring. Fails safe (a wrong cwd throws, never a false green), so non-qualifying. Fix: leave as is; if the three-file pattern is ever touched, hoist a shared `pwaRoot`/`repoRoot` resolver.

## 9. Investigations

None identified.

## 10. False Positives

None identified.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.
