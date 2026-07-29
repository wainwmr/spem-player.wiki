# Refactor Report: version-check.mjs

- **Generated:** 2026-07-16 16:00 UTC
- **Updated:** 2026-07-16 (post-merge documentation for [#810](https://github.com/wainwmr/spem-player/issues/810), merge commit 1f7be55; Item [#1312](https://github.com/wainwright1000/spem-tools/issues/1312))
- **Commit:** 92d6b37
- **Scope:** `.github/scripts/version-check.mjs`
- **Target file hash:** af6bb83d7025dc0392d58afefcea032bbe6e1104574355199f4506c570189447
- **Reviewers:** unrecorded (post-merge documentation, not a bug hunt; no reviewer passes run)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 0
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-16 (post-merge documentation of the new CI version guard; first-contact read, no bug hunt)
- This report adds the guard to the CI workflow coverage (Item [#1312](https://github.com/wainwright1000/spem-tools/issues/1312)). The sibling report `refactor-ci-workflows.md` scopes the workflow inventory.

## 1. File-level summary

Pure decision module for the CI app-version guard added by [#810](https://github.com/wainwmr/spem-player/issues/810) (merged PR #814, commit 1f7be55). It answers one question: does a pull request owe a version bump, and if so, is the declared version strictly above `main`'s and unique among open PRs? The rule it implements is path-driven, not type-driven, because a type-only classifier falsely demanded bumps on 11 of 21 user-facing-typed commits that correctly shipped without one.

`decideVersion` is the pure core: it takes the PR title and branch commit subjects, the changed paths, the PR head and `origin/main` versions, and the full list of open PR versions including the PR under test. It returns `{pass, code, message}`. `owesBump` combines `isAppSource` (what ships in the bundle) with `classify` (whether any subject is not plainly internal). `readOpenPrVersions`, `versionAtRef`, and the semver helpers are thin, injectable I/O wrappers so the decision itself is unit-testable. `main` wires the module to the CI environment and exits `0` for pass, `1` for a real version violation, and `2` for an infrastructure failure (the guard fails closed).

The module header documents two deliberate residuals, both tracked on the Workbench as Item [#1310](https://github.com/wainwright1000/spem-tools/issues/1310): an internally-typed change to app source owes no bump, and a Dependabot dev-dependency bump owes no bump even though the lockfile counts as app source.

## 2. Code character

- Small single-purpose Node/ESM module (~587 lines): pure exported decision functions plus injectable I/O wrappers and a small CLI entry point in `version-check-cli.mjs`.
- Fail-closed by design: every lookup that could hide a problem returns a failure code rather than a silent pass. The tests assert this on malformed versions, unreadable open-PR lists, missing self in the list, unparseable peer versions, and unreachable git refs.
- Explicit boundaries: `isAppSource` enumerates non-shipping paths under `packages/pwa/` rather than pattern-matching, so new files default to "ships" and cannot slip through a stale glob.
- The classifier treats `unrecognised` types (for example `bugfix:`) as user-facing when they touch app source, closing the gap where a non-conventional type could ship a change with no bump.

## 3. Markers and attack vectors

- No unmapped markers identified in this first-contact read.
- Attack vector considered and covered by tests: a PR titled `feat:` over `chore:` branch commits (the #804 shape), a single-commit PR whose branch subject ships instead of the title, a retitle after green (`edited` trigger), a peer PR declaring the same version, a version below `main`, a malformed version string, an unreadable open-PR list, and a fork PR whose head cannot be fetched.
- Residual vector, by design: an internally-typed (`refactor:`, `chore:`, `test:`) change that genuinely alters the bundle owes no bump under the current rule, and a Dependabot dev-dependency bump changes the lockfile but is exempted so auto-merge keeps working. Both are tracked as Item [#1310](https://github.com/wainwright1000/spem-tools/issues/1310).

## 4. Test coverage

`.github/scripts/version-check.test.mjs` (added in the same PR) carries 62 `node --test` cases over `decideVersion` and its helpers: owes-bump logic, semver comparison, classification of conventional and unconventional subjects, Dependabot dev-dependency exemption, open-PR collision detection, malformed-version handling, and failure-code mapping. The pure-function coverage is comprehensive; the live `gh` and `git` I/O paths are exercised only in CI.

## 5. Call frequency

- Invoked by GitHub Actions through `version-check-cli.mjs` on every pull request to `main` (`opened`, `synchronize`, `reopened`, `edited`).
- Imported by its test file (`decideVersion`, `owesBump`, `classify`, `isAppSource`, `readOpenPrVersions`, `exitCodeFor`); no production importer exists.
- The `push-helper-test.yml` workflow runs `node --test .github/scripts/version-check.test.mjs` when the guard or its helper changes.

## 6. Static analysis findings

- Not separately screened; the file shipped under the existing CI lint gate in PR #814.

## 7. Defects

None identified.

## 8. Tech Debt

None identified. The two known residuals are tracked as Item [#1310](https://github.com/wainwright1000/spem-tools/issues/1310) rather than as new findings here.

## 9. Investigations

None identified.

## 10. Known / Yeah-We-Know

None identified.

## 11. Cross-references

- [#810](https://github.com/wainwmr/spem-player/issues/810) — (closed — completed) the ticket that introduced the guard.
- Item [#1307](https://github.com/wainwright1000/spem-tools/issues/1307) — (closed — completed) make the `version` check required in the "Main should be golden" ruleset.
- Item [#1308](https://github.com/wainwright1000/spem-tools/issues/1308) — (Todo) the version rule lives in three unsynced places.
- Item [#1310](https://github.com/wainwright1000/spem-tools/issues/1310) — (closed — completed) the residuals: should a bundle-altering but behaviour-neutral change bump the version?
- Item [#1311](https://github.com/wainwright1000/spem-tools/issues/1311) — (Todo) verify the guard against a fork PR.
