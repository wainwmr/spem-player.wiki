- **Generated:** 2026-07-08 09:59 UTC
- **Updated:** 2026-07-08 09:59 UTC
- **Commit:** 110b599
- **Scope:** packages/pwa/src/test/worktree-ports.test.ts
- **Target file hash:** 5ca7ef421047dd1842a408e5a5ea6cc49890d4a36fc0e29d4176a818df1ebe50
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 7
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-08

## File-level summary

`packages/pwa/src/test/worktree-ports.test.ts` (176 lines) is the unit-test suite for `packages/pwa/worktree-ports.ts`. It pins the pure `parseOffset` value cases, the `readWorktreeOffset` file-walk behavior, and the `portOffset` env/file composition. The suite runs under Vitest as part of `pnpm test:unit` and `pnpm run ci`.

## Code character

Small, focused, hermetic tests with explicit temporary-directory setup and teardown. Tests separate pure logic (`parseOffset`) from I/O (`readWorktreeOffset`) from composition (`portOffset`). No shared mutable state.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** None.

## Test coverage

- **File:** N/A — this is the test file.
- **Coverage of `worktree-ports.ts`:** 95% statements, 92.85% branches, 100% functions, 100% lines. The only uncovered branch is line 67, the filesystem-root backstop, which the source explicitly calls unit-untested.
- **Coverage gaps in the test file itself:** Several behavioral contracts are not pinned (see Tech Debt).

## Call frequency

Runs once per Vitest invocation as part of the full PWA unit suite. Not imported by other files.

## Static analysis findings

No Windows-hostile anti-patterns detected. No lint or type errors.

## Defects

None identified.

## Tech Debt

### 1. Pin the nullish-coalescing contract for an empty `SPEM_PORT_OFFSET`

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:161-176`

`portOffset` defaults to `process.env.SPEM_PORT_OFFSET ?? readWorktreeOffset()`. `??` only falls back on `null`/`undefined`, not an empty string. There is no test that sets `SPEM_PORT_OFFSET=""` (or whitespace) with a `.worktree-offset` file present, so a future refactor to `||` or to `.trim()` before parsing could silently change whether the file fallback is honored. Add a test that pins the current contract or documents the intended behavior explicitly.

### 2. Verify `.worktree-offset` precedence over the `.git` ceiling at the worktree root

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:105-122`

`readWorktreeOffset` checks for `.worktree-offset` before `.git` in each directory. The existing root-ceiling test writes `.git` and an offset above the root, but does not place a `.worktree-offset` in the same directory as `.git`. Swapping the two `existsSync` checks would break the documented convention without failing any existing test. Add a test that writes both files at the worktree root and asserts the offset is read.

### 3. Make the env-precedence test actually exercise precedence

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:167-170`

The test name claims `SPEM_PORT_OFFSET` is preferred over the `.worktree-offset` file, but the setup creates no offset file. The test only proves the env path works in isolation. Create a `.worktree-offset` file with a different value and assert env still wins.

### 4. Make the ancestor-directory walk test hermetic

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:70-85`

The ancestor walk test creates `root/packages/pwa` but no `.git` marker inside `root`. If a `.git` directory exists between the temp root and the filesystem root, the walk stops early. Add `writeFileSync(join(root, ".git"), "gitdir: /elsewhere\n")` to bound the test.

### 5. Cover a whitespace-only `.worktree-offset` file

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:140-151`

`readWorktreeOffset` trims the file content and `parseOffset` turns whitespace into `0`, but no test writes whitespace-only content into `.worktree-offset` and exercises both functions together. Add such a test.

### 6. Cover `parseOffset` with leading/trailing whitespace

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:40-55`

Raw environment values may arrive untrimmed. The current `parseOffset` tests cover empty string and valid integers, but not `" 100 "`. Add an assertion for this boundary.

### 7. Pin the contract for non-decimal number strings in `parseOffset`

**Location:** `packages/pwa/src/test/worktree-ports.test.ts:40-55`

`Number("0x10")` returns 16 and `Number("1e3")` returns 1000. If the intended contract is decimal integer offsets, these should return `0`. Add tests that document the accepted contract.

## Investigations

None.

## False Positives

None.

## Known / Yeah-We-Know

None.

## Resolved

None.
