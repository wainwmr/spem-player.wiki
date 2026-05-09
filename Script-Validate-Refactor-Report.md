# Script: validate_refactor_report.py

Validate a refactor report against the nine-section template.

## Description

Checks that a refactor report `.md` file conforms to the required structure: header block, all nine sections in order, no empty sections, list items in section 4, call frequency hints in section 6, ticket references in section 9, no pipe tables, and markdownlint cleanliness.

## Usage

```console
python scripts/validate_refactor_report.py <path-to-report.md>
```

## When to Run

After writing or editing a refactor report in `tests-local/`.

## Checks

1. Header block exists (Generated, Commit, Target file hash)
2. All nine sections are present in order
3. No section is empty
4. Section 4 (Markers and attack vectors) contains at least one list item
5. Section 6 (Call frequency) mentions call sites, entry points, or imports
6. Section 9 (Already tracked) references ticket numbers
7. No pipe tables (MD060 guard)
8. Passes markdownlint

## Exit Codes

- `0` — all checks pass
- `1` — one or more checks fail

## Related

- [File-Mappings](File-Mappings) — every file has a canonical refactor report
