# Architecture — Contracts

- **Area(s):** Agent Infrastructure
- **Related files:** `~/.local/bin/drivers/**`, `~/.local/bin/wake_adapters/**`, `~/.local/bin/test_driver_contract.py`, `~/.local/bin/test_wake_contract.py`
- **Verified against:** origin/main@69dbc1c8c890f7f7521181db588e892c107bab69 (2026-06-28)

This page is the registry of agent-agnostic capability contracts. The pattern and the reflex ("about to add a per-format branch outside a Driver or Adapter -> stop, extend the contract") live in [`tests-local/ARCH.md`](tests-local/ARCH.md) section "Capabilities live behind a Driver Contract"; this page is the catalogue of concrete instances.

## Pattern recap

A capability that must work across agent formats (Claude, Kimi, Copilot) is built as one **Agent-Agnostic Surface** backed by one **Driver** or **Adapter** per format. Every per-format implementation conforms to a shared **Protocol** (the Contract), and a parametrised **Conformance Test** refuses any non-conforming format. Consumers call the Surface and never branch on format; all format knowledge lives in the adapters. A new format is a new adapter the Conformance Test rejects until it satisfies the Surface.

## Instance 1 — Driver Contract (read side)

The session-log reading substrate (#1086).

- **Surface:** agent-agnostic session-log reading.
- **Protocol:** `Driver` in `~/.local/bin/drivers/base.py` (`@runtime_checkable`).
- **Typed capability:** `FormatCaps` in `~/.local/bin/drivers/base.py`.
- **Registry:** `~/.local/bin/drivers/__init__.py` maps `claude`, `kimi`, `copilot` to their driver modules.
- **Conformance test:** `~/.local/bin/test_driver_contract.py` (parametrised over every registered format; asserts required members, correct arity, `isinstance(drv, Driver)`, and that declared capabilities match behaviour).
- **Formats:** `claude`, `kimi`, `copilot`.
- **Status:** done.

The Driver Contract covers **reading** a session log. It explicitly excludes live wake concerns (the "read, not react" boundary).

## Instance 2 — Wake-consumer Contract (react side)

Being woken to act on a dispatched job (#1110).

- **Surface:** the D1 wake doorbell: an agent is roused when its counter increases.
- **Protocol:** `WakeAdapter` in `~/.local/bin/wake_adapters/base.py` (`@runtime_checkable`).
- **Typed capability:** `WakeCaps` in `~/.local/bin/wake_adapters/base.py`; mechanism is one of `monitor`, `acp`, `none`. The legacy `wake-via-monitor` capability is kept as a mapped alias of `wake-mechanism == "monitor"`.
- **Registry:** `~/.local/bin/wake_adapters/__init__.py` maps `monitor`, `acp`, `none` to their adapter modules.
- **Conformance test:** `~/.local/bin/test_wake_contract.py` (parametrised over every registered mechanism; asserts required members, CAPS-match-reality, coverage of every dispatchable agent, the `wake-via-monitor` alias, and the wake-blindness failure mode).
- **Mechanisms:**
  - `monitor` — Claude-family agents; self-arms at `method-boot` step 15 via a persistent `Monitor` content-watching the doorbell.
  - `acp` — Kimi-family agents; armed externally by the `kimi acp` launcher (#1099/#1102).
  - `none` — agents with no live watcher today (Copilot; #1106 will add a consumer).
- **Status:** done (#1110).
- **Follow-on:** Item #1129 moves `method-boot` step 15 and the ACP launcher onto the adapter contract.

The Wake-consumer Contract covers **being woken to act**. It deliberately does not read logs; that stays in the Driver Contract.

## Read / react boundary

The two contracts are siblings, not overlaps:

- **Driver Contract** = reading the session log.
- **Wake-consumer Contract** = being woken to act on it.

No adapter does both. Keeping them separate is the P4 line from the Driver Contract.

## How to contract a new capability

1. Define the **Surface**: the agent-agnostic call consumers will make.
2. Write the **Protocol** plus a typed per-format capability declaration.
3. Write one **adapter per format**, registered in a central registry.
4. Write a **parametrised conformance test** covering every registered format and asserting both required members and declared-versus-reality; include the failure mode the contract is designed to prevent.
5. Document the instance here and in `tests-local/ARCH.md`, and add any new capability keys to the agent capability matrix.
