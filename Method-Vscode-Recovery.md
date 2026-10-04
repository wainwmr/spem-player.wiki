# Method: VS Code recovery (the debugging port is gone)

```text
vscode-recovery
```

Andrew's procedure, dictated 2026-08-29 (his 6870), for the case where VS Code
has restarted itself and its windows no longer expose the debugging port on
9222. Without that port no agent can drive a panel: no restart, no poke, no
monitor re-arm. It happens when VS Code crashes or when Andrew clicks its
update button, and it is invisible until something tries to use the port.

**Andrew may be away from the machine when this is needed, which is why it is
written down.** Everything below can be done without him.

## Establish it is actually this

An agent that will not take a job has three common causes, and this is the
third and most expensive. Rule the cheaper two out first: the agent may simply
have stopped between announcing an action and making the call, which a poke
fixes, or its wake never reached it: a watched agent's Monitor may not be
running (a re-armed Monitor fixes that) or a pushed panel's typed wake was
refused (the record prints the status on stderr).
Both are in `~/.local/bin/method-coordinate.md` § Kimi-family context. Only when
the debugging port itself does not answer is this the right procedure.

## The procedure

1. **Kill every VS Code instance.** All of them, not the one that looks wrong.

2. **Start them from their desktop icons, spem proper FIRST.** That window is
   currently the only one that does the patch checking, so it leads.

3. **Leave about a minute between each start**, then the others (mstp,
   attenuate, sauron). Starting them together means the agents and extensions
   inside them load on top of each other.

4. **Wait for the agents to load, about five minutes.** Do not guess: the
   debugging port answers once they are up, so `panel_drive.py list` is the
   test, and its absence is the answer.

5. **Claude panels reconnect on their own.** Nothing to do for them beyond
   step 6.

6. **Check each agent's wake route.** Read its roster launch kind and wake
   mechanism. Re-arm the wake Monitor only where `wake-via-monitor` is true;
   check the Kimi ACP or panel CDP route where applicable. Run the boot inbox
   check so a missed doorbell is surfaced.

7. **Kimi panels need two extra steps.** Click the Kimi icon in the left-hand
   sidebar to activate the panel, wait about a minute, then open the history
   control and choose the last session. A Kimi panel that has not had this done
   is running, but not in the session that holds its work.

8. **Codex starts a new session rather than reconnecting.** The panel loads by
   itself. Start a new session in it and boot the agent, rather than choosing
   one from the sessions list. That list is shared by every Codex panel in every
   window, so its newest entry can belong to another Codex agent, and resuming
   it puts that agent in this window. A new session opens in the window's own
   folder, so it is the window's own agent. Worked case: on 27 September 2026 the
   newest session in the Spem window's list was ELSA's (Refit), and NORA's test
   job was answered by ELSA (Andrew's ruling, his 9726).

9. **Tell each agent to continue.** An agent that was mid-task when the
   instances were killed has stopped, and it does not restart itself when its
   panel comes back (Andrew, 2026-08-29, his 6872). Telling it to re-arm its
   Monitor is usually enough on its own, because working that out leads it to
   notice it was mid-job and pick the job up. To be safe, send the re-arm AND a
   continue, or simply remind it what its job was. It will work the rest out.

## What this cannot do

It recovers the ability to reach the panels, and the agents' own sessions come
back with them, so this is not a context loss: an agent that was mid-task needs
telling to continue, not rebuilding. Where a session genuinely did not survive,
that is `method-boot` plus `recover`, and this procedure is not it.
