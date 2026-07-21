```text
clone-kimi <name> [--display <Display>]
```

Re-create a **Kimi-family panel clone** — Jackie, Yasmin, or a new one —
from the currently-installed Kimi Code version. The clone runs as a native Kimi
panel in the host window, pointed at the **spem-`<name>`** worktree. Because two
extensions cannot share an extension id, command ids, config keys, view ids, or
window-global context keys, the clone is a *renamed clone* of Kimi Code. The clone
is frozen at its build version, so re-run this whenever Kimi Code updates.

This is the generic, identity-parameterised method: the clone engine
(`clone_kimi_extension.py --target/--display`) and the registration
(`register_clone.py`) take the identity as arguments, so a new kimi-family agent
needs **no per-identity script**. It mirrors `method-clone-vera.md` (Vera is to
Claude as the kimi-family panels are to Kimi). Zimi was the first such clone,
but KIMI and ZIMI now run headless as ACP workers (#1181), so `clone-zimi` is
retired; this method covers only the interactive Kimi-family panels.

`<name>` is the lowercase identity token (e.g. `jackie`); `<Display>` is the
capitalised display name (defaults to `<name>` capitalised).

## When to run

After a Kimi Code extension update (a new `moonshot-ai.kimi-code-<version>`
folder), for each kimi-family clone — the previous `<name>.<name>-code-<old>`
clone is then stale and this replaces it. Or once, to stand up a brand-new
kimi-family agent (the worktree + junction + wiring half is the runbook,
`tests-local/runbook-add-worktree-agent.md`; the steps below are the clone half
only). The launcher (`spem-launch.ps1`) does this **automatically** per clone on
every launch, re-cloning only when the source has moved past the existing clone;
run by hand only to force a re-clone or recover from a failed launcher run.

## Precondition — patch Kimi first

The clone **inherits Kimi's cwd-patch** (the rename turns it into a read of
`<name>.workDirOverride`). So `patch_kimi_cwd.py` must already be applied to the
current Kimi extension **before** cloning, or the clone opens in the window's own
folder; `patch_kimi_timeout.py` raises the hard-coded 300s shell cap. An update
wipes both patches, so after an update always re-patch the new version, then clone
from it.

## Steps (per clone, per update)

1. **Locate** the current Kimi extension:
   `~/.vscode/extensions/moonshot-ai.kimi-code-*`. Note the `<version>`. If an
   update left two versions, use the one registered in `extensions.json`.

2. **Re-patch** it: `python ~/.local/bin/patch_kimi_cwd.py` and
   `python ~/.local/bin/patch_kimi_timeout.py` (both idempotent; each derives its
   target locally and aborts loudly if the getter/timeout shape changed). The
   launcher re-asserts `patch_kimi_cwd.py`, `patch_kimi_timeout.py`,
   `patch_kimi_resume.py` and `patch_kimi_doorbell.py` (the list lives at
   `spem-launch.ps1` line 204), so a clone the next launch picks up needs no
   hand-run for those four. Apply a patch by hand when you are patching between
   launches, or when it is not on that list; each wipes on update or re-clone.

3. **Clone + rename:**
   `python ~/.local/bin/clone_kimi_extension.py --target <name> --display <Display> <src> <dst>`,
   with `dst = …/extensions/<name>.<name>-code-<version>-win32-x64`. The script
   copies the folder (source untouched), renames the allow-listed VS Code ids
   across `package.json`, `dist/extension.js` and `dist/webview.js`, and **aborts**
   if a preserve-landmine count changes or any listed id survives. TDD-covered by
   `test_clone_kimi_extension.py`.

4. **Register the clone:**

   ```console
   python ~/.local/bin/register_clone.py \
     --source-prefix moonshot-ai.kimi-code- \
     --clone-prefix <name>.<name>-code- \
     --source-id moonshot-ai.kimi-code \
     --clone-id <Display>.<name>-code \
     --publisher-display <Display>
   ```

   Globs the installed Kimi and new clone folders, backs up `extensions.json`, and
   appends the clone entry marked `source: "vsix"` (so VS Code never tries to
   "update" it away). Additive and idempotent. **Copying the folder is not enough —
   VS Code ignores unregistered folders.** TDD-covered by `test_register_clone.py`.

5. **Confirm the overrides** are set (set once — see One-time setup — and
   persist across re-clones; verify, do not duplicate):
   - `"<name>.workDirOverride": "C:\\Users\\Andrew\\Spem\\spem-<name>"` in the
     host window's `spem-copilot/.vscode/settings.json` (per-host; the clone's
     cwd override).
   - `"<name>.executablePath": "C:\\Users\\Andrew\\.local\\bin\\kimi.exe"` in
     VS Code **user** settings (`%APPDATA%/Code/User/settings.json`), not the
     workspace file: a workspace-only key resolves in one window and dies in
     every other (the Item #1390 trap), and the clone engine's post-clone
     `verify_executable_path` requires a user-level scope.

6. **Seed the worktree's Kimi subagent set** (idempotent; Item #1366):
   `python scripts/seed_kimi_agents.py spem-<name>`, run from any Spem
   worktree. Copies the canonical reviewer/verifier yamls
   (`tests-local/reviewers/kimi/`) into `spem-<name>/.kimi/agents/`, so the
   panel is born with the full set; the launcher re-syncs it on every launch.

7. **Reload Window** on the host window — a reload re-activates the extension and
   re-runs its CLI check; clicking the activity-bar icon only toggles the panel, it
   does not re-launch. Confirm the clone activates (a second Kimi-style icon in the
   activity bar; the panel boots in spem-`<name>`, not the host folder). If launch
   fails with "Failed to extract the bundled CLI" (a `tar` error), the
   `executablePath` override is missing (step 5). For other failures, read
   `~/AppData/Roaming/Code/logs/*/window*/exthost/exthost.log`.

8. Remove the previous `<name>.<name>-code-<old>` folder (optional cleanup).

## One-time setup (per new identity; not part of a re-clone)

The worktree, the shared-tooling junctions, the capability-matrix entry, and the
launcher/wake wiring are the **runbook** half
(`tests-local/runbook-add-worktree-agent.md`), done once per identity. The
clone-specific pieces:

- **Override:** add `<name>.workDirOverride` to the host
  `spem-copilot/.vscode/settings.json` and `<name>.executablePath` to VS Code
  **user** settings (`%APPDATA%/Code/User/settings.json`) (step 5).
  `executablePath` points at
  the uv-installed Kimi CLI on PATH (`C:\Users\Andrew\.local\bin\kimi.exe`): Kimi's
  bundled-CLI extractor shells `tar`, which in VS Code's PATH resolves to Git's
  MSYS tar and misparses the `c:` drive-letter, so first launch fails with "Failed
  to extract the bundled CLI". Setting `executablePath` makes the extension's
  `ensureCLI` return early and never run the extraction.

- **Capability matrix:** a `<NAME>` entry in
  `~/.local/share/agents/capabilities.json` mirroring `KIMI`, with
  `actual-agent: KIMI` so the session-log tooling treats the clone as Kimi-format.
  `session_parse.py` is matrix-driven and prefix-globs `spem-`, so
  `resolve_format("<NAME>") → kimi` and `spem-<name>` joins the family with no code
  change.

- **Launcher call:** a `Refresh-Clone` line per clone in `spem-launch.ps1`,
  forwarding the `clone_kimi_extension.py --target/--display` and
  `register_clone.py` arguments.

## The rename, and its landmines

The hazard, sharper than for Vera, is that the bare brand string `kimi` is used
for BOTH VS Code identity (rename) AND things that must be preserved
byte-for-byte. `clone_kimi_extension.py` encodes the split as an **explicit
allow-list** (`_RENAME_SOURCES`) plus a preserve tripwire (`_PRESERVE`); in words:

- **Rename** (VS Code identity, must be unique per extension): the config section
  (`getConfiguration("kimi")`, `affectsConfiguration("kimi")`,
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

If `clone_kimi_extension.py` aborts on a changed preserve count or a surviving id,
the new bundle reorganised its identity surface. Re-extract the `kimi` token
inventory from the new `extension.js` / `webview.js` / `package.json` (which quoted
ids are commands/views/config vs filenames/URLs/binary names) and extend
`_RENAME_SOURCES` / `_PRESERVE` before trusting the rename. The abort is the signal to
re-derive, never to force.

## Tooling

- `~/.local/bin/clone_kimi_extension.py` — generic clone + rename
  (`--target/--display`), tested by `test_clone_kimi_extension.py`.
  The Zimi-specific wrapper has been deleted (#1181 follow-on).

- `~/.local/bin/register_clone.py` — generic `extensions.json` registration,
  tested by `test_register_clone.py`. `register_vera.py` wraps it for Vera;
  Kimi-family panels call it directly with the target identity.

- `~/.local/bin/patch_kimi_cwd.py` — the inherited cwd-patch (tested by
  `test_patch_kimi_cwd.py`); `patch_kimi_timeout.py` — the shell-timeout patch.
