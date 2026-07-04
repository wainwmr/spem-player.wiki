```text
clone-zimi
```

**Retired 2026-07-04 (Item #1181).** ZIMI is a headless ACP worker like KIMI,
started by `kimi_wake_launcher.py` — not a panel, so there is no Zimi panel
clone to create or refresh, and the launcher no longer refreshes one. The
interactive Kimi-family panels are Jackie and Yasmin; their procedure is
`~/.local/bin/method-clone-kimi.md`.

History: Zimi was the first Kimi-family panel clone, before the #1121 roster
split moved KIMI and ZIMI headless. The wrapper scripts
(`clone_zimi_extension.py`, `register_zimi.py`) remain on disk as caller-less
thin shims over the generic engine.
