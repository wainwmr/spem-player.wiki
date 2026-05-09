# Script: _gh_runner.py

Shared subprocess helpers for scripts/.

## Description

Provides safe wrappers around `subprocess.run()` with explicit UTF-8 encoding, avoiding cp1252 default mangling on Windows. Imported by other scripts in `scripts/`.

## Functions

### run(cmd, *, encoding="utf-8", check=True, cwd=None)

Run a command and return stripped stdout. Defaults to repository root as working directory. Raises `RuntimeError` on non-zero exit if `check=True`.

### run_gh_project(args, *, check=True)

Run a `gh project` command with `encoding="utf-8-sig"` to handle the BOM that the `gh` CLI prepends on Windows.

### run_gh_api(args, *, check=True)

Run a `gh api` command with `encoding="utf-8"`.

## Usage

Import in any script in `scripts/`:

```python
from _gh_runner import run, run_gh_project, run_gh_api
```

## When to Change

Only when adding a new category of gh command with different encoding requirements, or when changing the repository root detection logic.

## Related

- [Script-Check-Encoding](Script-Check-Encoding) — validates that scripts use explicit encoding
