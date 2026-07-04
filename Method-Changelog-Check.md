```text
changelog-check
```

Run platform changelog checks at project-startup. Fetches Claude, Kimi, and
VS Code release notes, reports what's new since the last marker, and advances
the marker when new entries are emitted.

## Steps

1. Run the check.

   ```console
   python ~/.local/bin/changelog_check_helper.py check --bump
   ```

   - `--bump` advances the marker only after successful fetch and emission.
   - Offline or fetch-fail warns but never blocks startup.

2. Include any non-empty output in the project-startup briefing.

## Marker files

One JSON per platform under `~/.local/share/agents/changelog-markers/`:
`claude.json`, `kimi.json`, `vscode.json`. Each holds `last_check` (ISO
timestamp) and `last_version` (string).
