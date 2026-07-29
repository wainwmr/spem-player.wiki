# Testing a New Script

Checklist to consult before writing the first test for any new script in `scripts/` or `build/`.

## 1. Argparse `sys.argv` leak

Scripts that call `argparse.parse_args()` with no arguments read `sys.argv`. When tests invoke `main()` directly, pytest's own arguments leak into the parser and cause `SystemExit: 2`.

**Prevention:** Monkeypatch `sys.argv` to `["prog"]` (or include required positional args) before calling `main()` in tests.

## 2. Windows path passing to bash

Passing a Windows `pathlib.Path` to a bash script via `subprocess.run(["bash", path])` fails because bash sees backslashes as escape characters.

**Prevention:** Use `.as_posix()` when passing `pathlib.Path` objects to bash or any Unix-oriented tool.

## 3. `ast.walk` node types

`ast.walk(tree)` yields all nodes, including `ast.Expr` wrappers around `ast.Call`. Code that expects `ast.Call` directly must filter or index.

**Prevention:** Verify node types with `isinstance()` or filter `ast.walk` results. Do not assume the first matching node is the target type.

## 4. GraphQL mock shape

Mock data for scripts that call `gh api graphql` must match the exact field selection of the real query. Omitting a field that the real query requests causes `KeyError` or assertion failures.

**Prevention:** Copy the exact field selection from the real query into mock data. When in doubt, run the real query and snapshot the shape.

## 5. Markdownlint blank lines

Test markdown strings that lack blank lines around headings or fenced code blocks trigger MD022/MD032 errors when processed by `validate_refactor_report.py` or similar tools.

**Prevention:** Include blank lines around all headings and fenced code blocks in test markdown strings.

## 6. Registry semantics

Functions named `prune_*` or `cleanup_*` may return more than just stale entries. Asserting on return values without reading the docstring or implementation leads to false test failures.

**Prevention:** Read the docstring or implementation of registry and cleanup functions before asserting on return values. Do not assume names imply behaviour.

## 7. GitHub API defensive parsing

GitHub API fields like `assignees` have unstable shapes: `str`, `list[dict]`, `list[str]`, or `None`. Tests that assume a uniform shape crash on real data.

**Prevention:** Defensively parse `assignees` and similar polymorphic fields. Handle `str | list[dict] | list[str] | None` explicitly.

## 8. Argparse subparsers on Windows

Subparsers that rely on required arguments defined on the parent parser fail on Windows. (Moved from the user skill, batch three, 2026-07-10.)

**Prevention:** Duplicate required arguments in each subparser rather than relying on the parent parser.

## 9. pytest fd-capture in harness shells (Windows)

Under a Claude-family agent's Bash-tool shell, pytest's default fd-level capture collides with the shell's Windows std handles: collection-time imports that spawn a subprocess, and tests whose code does, fail with `OSError: [WinError 6] The handle is invalid`, deterministically, while each file alone may pass. These are phantom failures, not code defects (Item #1444, verified 2026-07-29).

**Prevention:** From a harness shell run `pytest --capture=sys`; re-run any `capfd`-fixture tests under default capture (they need fd capture). The union of the two runs is the verdict. Normal terminals are unaffected.
