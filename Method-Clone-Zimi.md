```text
clone-zimi
```

Re-create the **Zimi** extension from the currently-installed Kimi Code version.
Zimi runs as a second native Kimi panel in the host window, pointed at the
**spem-zimi** worktree. Because two extensions cannot share an extension id,
command ids, config keys, view ids, or window-global context keys, Zimi is a
*renamed clone* of the Kimi Code extension. The clone is frozen at its build
version, so re-run this whenever Kimi Code updates.

This mirrors `method-clone-vera.md` (Vera is to Claude as Zimi is to Kimi). The
key difference is the rename surface — see "The rename, and its landmines" below.

## When to run

After a Kimi Code extension update (a new `moonshot-ai.kimi-code-<version>`
folder). The previous `zimi.zimi-code-<old>` clone is then stale; this replaces
it. The worktree and ecosystem wiring (steps 6–7) are **one-time** and are
skipped on a re-clone.

## Precondition — patch Kimi first

The clone **inherits Kimi's cwd-patch** (the rename turns it into a read of
`zimi.workDirOverride`). So `patch_kimi_cwd.py` must already be applied to the
current Kimi extension **before** cloning, or Zimi opens in the window's own
folder. An update wipes the patch, so the order after an update is always to
re-patch the new version, then clone from it.

## Steps (per update)

1. **Locate** the current Kimi extension:
   `~/.vscode/extensions/moonshot-ai.kimi-code-*`. Note the `<version>`. If an
   update left two versions, use the one registered in `extensions.json`.

2. **Re-patch** it: `python ~/.local/bin/patch_kimi_cwd.py` (idempotent; derives
   the vscode alias locally from the `workspaceRoot` getter, so it survives the
   minifier renaming the alias; aborts loudly if the getter shape changed).

3. **Clone + rename:** `python ~/.local/bin/clone_zimi_extension.py <src> <dst>`,
   with `dst = …/extensions/zimi.zimi-code-<version>-win32-x64`. The script copies
   the folder (source untouched), renames the allow-listed VS Code ids across
   `package.json`, `dist/extension.js` and `dist/webview.js`, and **aborts** if a
   preserve-landmine count changes or any listed id survives. TDD-covered by
   `test_clone_zimi_extension.py`.

4. **Register** the clone: `python ~/.local/bin/register_zimi.py` — globs the
   installed Kimi and new Zimi folders, backs up `extensions.json`, and appends a
   `Zimi.zimi-code` entry marked `source: "vsix"` (so VS Code never tries to
   "update" it away). Additive and idempotent. **Copying the folder is not enough —
   VS Code ignores unregistered folders.** TDD-covered by `test_register_zimi.py`.

5. **Confirm the host overrides** are set in the host window's
   `spem-copilot/.vscode/settings.json` (both are set once — see One-time setup —
   and persist across re-clones; verify, do not duplicate; they live in the host
   settings, **not** in spem-zimi):
   - `"zimi.workDirOverride": "C:\\Users\\Andrew\\Spem\\spem-zimi"`
   - `"zimi.executablePath": "C:\\Users\\Andrew\\.local\\bin\\kimi.exe"`

6. **Reload Window** on the host window — a reload re-activates the extension and
   re-runs its CLI check; clicking the activity-bar icon only toggles the panel,
   it does not re-launch. Confirm Zimi activates (a second Kimi-style icon in the
   activity bar; the panel boots in spem-zimi, not the host folder). If launch
   fails with "Failed to extract the bundled CLI" (a `tar` error), the CLI-launch
   override is missing — see One-time setup. For other failures, read
   `~/AppData/Roaming/Code/logs/*/window*/exthost/exthost.log`.

7. Remove the previous `zimi.zimi-code-<old>` folder (optional cleanup).

## One-time setup (already done; not part of a re-clone)

These were done when Zimi was first created and persist across updates:

- **Worktree:** `git worktree add ~/Spem/spem-zimi -b zimi origin/main`, then the
  five **native** symlinks into the bare repo — `scripts`, `tests-local`,
  `probes`, `wiki`, `.markdownlint-cli2.jsonc` — created with
  `MSYS=winsymlinks:nativestrict ln -s` (plain `ln -s` in Git Bash silently
  copies instead; verify each with `test -L`). Plus `.worktree-offset` = `50`
  (offsets 0/10/20/30/40 are claude/copilot/kimi/tele/vera) and a
  `.markdownlint.json` extends-stub copied from a sibling worktree.

- **Override:** add `zimi.workDirOverride` to the host
  `spem-copilot/.vscode/settings.json` (step 5).

- **CLI-launch override:** add `zimi.executablePath` to the host settings,
  pointing at the uv-installed Kimi CLI on PATH
  (`C:\Users\Andrew\.local\bin\kimi.exe`). Kimi's bundled-CLI extractor shells
  `tar`, which in VS Code's PATH resolves to Git's MSYS tar and misparses the
  `c:` drive-letter as a remote host, so first launch fails with "Failed to
  extract the bundled CLI". Kimi sidesteps this by spawning the PATH CLI; setting
  `executablePath` makes the extension's `ensureCLI` return early and never run
  the extraction. Without it, every fresh clone's empty globalStorage
  re-triggers the failure.

- **Capability matrix:** a `ZIMI` entry in
  `~/.local/share/agents/capabilities.json` mirroring `KIMI`, with
  `actual-agent: KIMI` so the session-log tooling treats Zimi as Kimi-format.
  `session_parse.py` is matrix-driven and prefix-globs `spem-`, so
  `resolve_format("ZIMI") → kimi` and `spem-zimi` joins the family with no code
  change.

## The rename, and its landmines

The hazard, sharper than for Vera, is that the bare brand string `kimi` is used
for BOTH VS Code identity (rename) AND things that must be preserved
byte-for-byte. `clone_zimi_extension.py` encodes the split as an **explicit
allow-list** (`_RENAME`) plus a preserve tripwire (`_PRESERVE`); in words:

- **Rename** (VS Code identity, must be unique per extension): the config
  section (`getConfiguration("kimi")`, `affectsConfiguration("kimi")`,
  `openSettings","kimi"`), the dotted command ids (`kimi.openInTab`, …), the view
  id `kimi.webview`, the container `kimi-sidebar`, the window-global context key
  `kimi.isLoggedIn`, the config property keys (`kimi.yoloMode`, …), and (for
  uniformity) the per-extension storage keys (`kimi.config`, `kimi.mcpServers`,
  `kimi.mcpEnabled`, `kimi.inputHistory`).

- **Preserve** (renaming breaks the CLI, auth, links, or launch): the filenames
  `kimi.json` / `kimi.exe` / `kimi.bat`; the URL/CDN host `kimi.com`; the
  backend/telemetry identity `kimi-vscode` / `kimi-sdk` / `kimi-baseline`; the
  binary/process identity `exe:"kimi"` / `wrapper:"kimi"` / the `"bin","kimi"`
  path / the `??"kimi"` PATH fallback / the provider `enum(["kimi"`; and the bare
  `"kimi"` shown as terminal-command text. The whole `bin/` tree (the PyInstaller
  CLI, which holds all the Moonshot-API / `kimi_cli` / `~/.kimi` / model identity)
  is copied untouched.

Unlike Claude, Kimi registers **no** `registerFileSystemProvider` schemes, so the
Vera scheme-collision failure mode does not apply.

## Version drift

If `clone_zimi_extension.py` aborts on a changed preserve count or a surviving
id, the new bundle reorganised its identity surface. Re-extract the `kimi` token
inventory from the new `extension.js` / `webview.js` / `package.json` (which
quoted ids are commands/views/config vs filenames/URLs/binary names) and extend
`_RENAME` / `_PRESERVE` before trusting the rename. The abort is the signal to
re-derive, never to force.

## Tooling

- `~/.local/bin/clone_zimi_extension.py` — clone + rename (tested by
  `test_clone_zimi_extension.py`).

- `~/.local/bin/register_zimi.py` — `extensions.json` registration (tested by
  `test_register_zimi.py`).

- `~/.local/bin/patch_kimi_cwd.py` — the inherited cwd-patch (tested by
  `test_patch_kimi_cwd.py`).
