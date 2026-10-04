# Method: Kimi wake adapter

```text
kimi-wake
```

Start, stop, and inspect the long-lived ACP wake adapters for
headless Kimi Code agents selected from the roster. This is the Kimi consumer side of the D1
wake/push channel (Item #1099).

## Why

Kimi has no equivalent of Claude's Monitor. An external dispatcher must watch
the per-agent doorbell file and inject a prompt into a warm ACP session.

## What it does

- `~/.local/bin/kimi_acp_adapter.py` keeps one warm ACP session open for a
  single agent, watches `~/.local/share/agents/wake/<AGENT>`, and sends
  `session/prompt` when the doorbell counter increases.
- `~/.local/bin/kimi_wake_launcher.py` starts/stops adapters for the configured
  Kimi-family agents and is called by `spem-launch.ps1` at boot.
- `spem-launch.ps1` starts the launcher in `watchdog` mode, so dead adapters are
  restarted automatically without waiting for the next boot.

## Commands

```console
# Start adapters for roster-selected headless Kimi Code agents
python ~/.local/bin/kimi_wake_launcher.py start

# Start a single adapter manually
python ~/.local/bin/kimi_acp_adapter.py --agent ZIMI run

# Stop all adapters
python ~/.local/bin/kimi_wake_launcher.py stop

# Stop one adapter
python ~/.local/bin/kimi_acp_adapter.py --agent ZIMI stop

# Status
python ~/.local/bin/kimi_wake_launcher.py status
python ~/.local/bin/kimi_acp_adapter.py --agent ZIMI status
```

## Doorbell contract

The core channel bumps a monotonic integer in `~/.local/share/agents/wake/<AGENT>`.
The adapter polls the file (default 0.5 s) and fires on a counter increase.

## Logs and state

- Logs: `~/.local/share/agents/wake/<AGENT>.log`
- Pid files: `~/.local/share/agents/wake/<AGENT>.pid`

## Troubleshooting

- If the adapter is running but the agent never wakes, check the log for ACP
  errors (e.g. `protocolVersion` mismatch, `session/prompt` field name) and
  confirm the agent's Kimi Code home is authenticated.
- If the adapter dies, the watchdog restarts it automatically. A manual restart
  is `python ~/.local/bin/kimi_wake_launcher.py start`.
