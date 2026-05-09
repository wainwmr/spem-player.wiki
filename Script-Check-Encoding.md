# Script: check_encoding.py

Check that all subprocess calls in scripts/ specify an explicit encoding.

## Description

Scans `scripts/*.py` for `subprocess.run()` or `subprocess.check_output()` calls that use `text=True` without an accompanying `encoding=` parameter. On Windows, the default encoding is cp1252, which mangles non-ASCII characters.

## Usage

```console
python scripts/check_encoding.py
```

## When to Run

- After adding a new script.
- Before publishing a PR that modifies scripts.

## Exit Codes

- `0` — all calls specify encoding
- `1` — one or more calls missing encoding

## Related

- [Script-Gh-Runner](Script-Gh-Runner) — the shared helper this script validates usage of
