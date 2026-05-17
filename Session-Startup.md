So this has got complicated.

The basic idea is to auto-run stuff at session startup.  I couldn't find a way to get that to reliably happen.  Kimi tends to sort of skim things sometimes, and that's frustrating.  Skills are ``accessible'' to Kimi at startup, but aren't actually loaded (read).  Still you can get around this very simply if somewhat inelegantly by just telling Kimi to load user skill. (I only named it "user", because I didn't want to have to type "user preferences" each time.)

As soon as you load the user skill, you're in control.  In my case, I get it to do the following:

- set comms style (no compliments or unnecessary suggestions, etc)
- layout working practice (push back if I've missed something, guidelines on code writing style, etc)

## Startup Sequence

The boot method is documented in [Method: Boot](Method-Boot). In brief:

1. Read `AGENTS.md`, `AGENTS-LOCAL.md`, and active plans.
2. Read skills in full (user, dev-coach/Bob, ai-coach/Clive).
3. Check MCP servers and credentials.
4. Check git repo state (branch, remotes, clean/dirty).
5. Report briefly.
6. Read and delete the agent's handover file if it exists.

Project-specific checks (sync, ticket-status, Workbench items, branch tidy) are in
[Method: Project Startup](Method-Project-Startup), run manually when needed.

## Related Pages

- [Method: Boot](Method-Boot) — global session boot sequence
- [Method: Project Startup](Method-Project-Startup) — project-specific checks
- [Agents Local](Agents-Local) — clone-specific instructions and workflows
- [Method: Handover](Method-Handover)
- [Method: Bye](Method-Bye)
