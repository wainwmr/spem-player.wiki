# Script: verify_headers.py

Verify copyright headers are present in source files and absent in generated files.

## Description

Checks that core source files contain both "Copyright (c)" and "SPDX-License-Identifier: MIT", and that generated files (e.g. Ohm bundles) do not contain these lines.

## Usage

```console
python scripts/verify_headers.py
```

## When to Run

After adding new source files, or before publishing a PR that touches copyright or licensing.

## Exit Codes

- `0` — all checks pass
- `1` — missing or unexpected headers found

## Related

- [Script-Audit-Markers](Script-Audit-Markers) — complementary code-quality check
