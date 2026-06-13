- **Generated:** 2026-05-10 09:18 local time
- **Commit:** 9b6bc37
- **Target file hash:** 1ce466085534997bd6e9e58222af230ac69df0d6

## Summary

- Refactor items: 1
- Investigation items: 0
- Bugs filed: N/A
- Audited: 2026-05-10

## File-level summary

`packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.d.ts` (68 lines) is an auto-generated TypeScript declaration file produced by `ohm generateBundles` from `ly-grammar.ohm`. It defines the `LilypondActionDict`, `LilypondSemantics`, and `LilypondGrammar` interfaces used by `lily.ts`.

## Code character

No error proneness. The file is generated and should not be hand-edited.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Stale generated file:** If `ly-grammar.ohm` is edited but `npm run build:ohm` is not run, this declaration file becomes out of sync with the grammar. Attack vector: modify `ly-grammar.ohm`, do not regenerate bundles, and observe TypeScript compilation errors or runtime parse failures.

## Test coverage

- **File:** No direct test file exists.
- **Coverage:** N/A.
- **Status:** The declarations are validated implicitly by TypeScript compilation of `lily.ts`.

## Call frequency

- Imported once by `lily.ts` at module load time.
- Regenerated on every `npm run build:ohm`.

## Refactor items

### 1. No automated check that generated file is up to date

**Location:** Entire file.

There is no CI step or pre-commit hook that verifies `ly-grammar.ohm-bundle.d.ts` matches the source `.ohm` file.

**Recommended fix:** add a build script that hashes `ly-grammar.ohm` and compares it to a stored hash, failing the build if the generated file is stale.

## Investigation items

None identified.

## Already tracked

None.
