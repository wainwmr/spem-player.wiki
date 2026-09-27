```text
clone-vera
```

Re-create the **Vera** extension from the currently-installed Claude Code
version. Vera runs as a second native Claude panel in the spem-copilot window,
pointed at the **spem-vera** worktree. Because two extensions cannot share an
extension id, command ids, config keys, view ids, or filesystem-provider
schemes, Vera is a *renamed clone* of the Claude Code extension. The clone is
frozen at its build version, so re-run this whenever Claude Code updates.

## When to run

After a Claude Code extension update (a new `anthropic.claude-code-<version>`
folder). The previous `vera.vera-code-<old>` clone is then stale; this replaces
it.

## Precondition — patch Claude first

The clone **inherits Claude's cwd-patch** (the rename turns it into a read of
`veraCode.workDirOverride`). So `patch_claude_cwd.py` must already be applied to
the current Claude extension **before** cloning, or Vera opens in the window's
own folder. An update wipes the patch, so the order after an update is always:
**re-patch the new version, then clone from it.**

## Steps

1. **Locate** the current Claude extension:
   `~/.vscode/extensions/anthropic.claude-code-*`. Note the `<version>`. If an
   update left two versions, use the one registered in `extensions.json`.
2. **Re-patch** it: `python ~/.local/bin/patch_claude_cwd.py` (idempotent;
   patches the new version if the update wiped the patch).
3. **Clone + rename:** `python ~/.local/bin/clone_vera_extension.py <src> <dst>`,
   with `dst = …/extensions/vera.vera-code-<version>-win32-x64`. The script copies
   the folder (source untouched), renames the identity surface, and **aborts** if
   a preserve-landmine count changes or an old id survives. TDD-covered by
   `test_clone_vera_extension.py`.
4. **Register** the clone: `python ~/.local/bin/register_vera.py` — appends an
   `extensions.json` entry (backs up first; marks it `source: "vsix"`). **Copying
   the folder is not enough — VS Code ignores unregistered folders.**
   If the clone already has the intended version and cwd patch but its registry
   entry is missing or points elsewhere after an out-of-order update, rerun
   this register step; rebuilding the clone does not repair that entry.
5. **Set the override:** ensure `spem-copilot/.vscode/settings.json` has
   `"veraCode.workDirOverride": "…\\spem-vera"`.
6. **Reload Window** on the copilot window; confirm Vera activates (a second
   Claude-style icon in the activity bar; boots in spem-vera). On failure, read
   `~/AppData/Roaming/Code/logs/*/window*/exthost/exthost.log` for the error.
7. Remove the previous `vera.vera-code-<old>` folder (optional cleanup).

## The rename, and its landmines

The hazard is telling identity from look-alikes. `clone_vera_extension.py`
encodes the rule; in words:

- **Rename** (extension-only, never in URLs/API): `claudeCode` (config
  namespace), `claude-vscode.` (dotted manifest ids), `claudeVSCode` (view/panel
  ids), `claude-sidebar` / `claude-sessions-sidebar`, and the **global
  fs-provider schemes** `claude_vscode` / `claude_fs` (`_claude_*_fs_*`). The
  schemes *must* be unique or the clone fails to activate with "a provider for
  the scheme … is already registered".
- **Preserve** (runtime / protocol / external identity — renaming breaks auth,
  the CLI protocol, or links): **bare** `claude-vscode` (`CLAUDE_CODE_ENTRYPOINT`,
  `product_surface`, telemetry, MCP names); the `_claude_*` IPC message types
  (`_claude_state` / `_claude_state_response`, …); the `claude_code_*` API
  fields; **bare** `claude-code` (`anthropics/claude-code`, `@anthropic-ai/claude-code`);
  model names (`claude-3-5-…`); `.claude*` config paths; `api.anthropic.com`;
  `code.claude.com`.

## Version drift

If `clone_vera_extension.py` aborts on a changed count, the new bundle
reorganised its identity surface. Re-probe occurrence counts — and re-scan
`register*` calls for new scheme strings — before trusting the rename; extend the
script's families if a new id form appears. The abort is the signal to
re-derive, never to force.

## Tooling

- `~/.local/bin/clone_vera_extension.py` — clone + rename (tested by
  `test_clone_vera_extension.py`).
- `~/.local/bin/register_vera.py` — `extensions.json` registration.
- `~/.local/bin/patch_claude_cwd.py` — the inherited cwd-patch.
