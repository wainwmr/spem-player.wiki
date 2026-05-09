# Script: audit_markers.py

Audit codebase markers against the GitHub Project board.

## Description

Scans tracked source files for TODO, FIXME, HACK, BUG, ARGH, and other markers, compares them against `scripts/marker_registry.json`, and reports unmatched markers for human judgment.

## Usage

```console
python scripts/audit_markers.py [--interactive] [--prune] [--strict]
```

## When to Run

- Periodically, or when you suspect new markers have been introduced without corresponding tickets.
- Before publishing a PR, run with `--strict` as a local gate.

## Flags

- `--interactive` — prompts for action on each unmapped marker (map to ticket / new ticket / ok no ticket / skip)
- `--prune` — removes registry entries for markers no longer in the codebase
- `--strict` — exits with error if any marker is unmapped or pending

## Exit Codes

- `0` — all markers are mapped or explicitly marked as ok
- `1` — unmapped markers found (or `--strict` is set and pending markers exist)

## Related

- [Script-Verify-Headers](Script-Verify-Headers) — complementary code-quality check
- [Commands](Commands) — human-facing commands
