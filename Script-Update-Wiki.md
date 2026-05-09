# Script: update_wiki.py

Sync method files to the wiki repository.

## Description

Discovers method files in `tests-local/` and `~/.local/bin/`, compares them with their counterparts in `wiki/`, copies changed files, runs `markdownlint-cli2`, commits, and pushes.

## Usage

```console
python scripts/update_wiki.py [--dry-run]
```

## When to Run

After editing any method file, or periodically to ensure the wiki is current.

## Flags

- `--dry-run` — show what would change without applying

## Behaviour

- Skips unchanged files
- Handles non-fast-forward by rebasing
- Reports orphaned wiki files (no source)
- Reports unreachable wiki files (not linked from Home.md)

## Exit Codes

- `0` — success, or no changes
- `1` — lint errors or git failure

## Related

- [Commands](Commands) — human-facing command reference
