```text
clone-zimi
```

`clone-zimi` is `clone-kimi zimi` — Zimi is a Kimi-family panel clone like Jackie
and Yasmin. The canonical, identity-parameterised procedure (precondition patch,
clone, register, host overrides, capability matrix, the rename landmines) lives in
**`~/.local/bin/method-clone-kimi.md`**. To refresh Zimi by hand:

```console
clone-kimi zimi --display Zimi
```

The one Zimi-specific detail: the launcher (`spem-launch.ps1`) still invokes the
`clone_zimi_extension.py` / `register_zimi.py` **wrappers** for Zimi (historical),
not the generic scripts directly. The wrappers import and call the generic engine
(`clone_kimi_extension.py` / `register_clone.py`), so the output is identical to
the generic path. Newer kimi-family agents (Jackie, Yasmin) call the generic
scripts directly from the launcher.
