# Session Startup

So this has got complicated.

The basic idea is to auto-run stuff at session startup.  I couldn't find a way to get that to reliably happen.  Kimi tends to sort of skim things sometimes, and that's frustrating.  Skills are ``accessible'' to Kimi at startup, but aren't actually loaded (read).  Still you can get around this very simply if somewhat inelegantly by just telling Kimi to load user skill. (I only named it "user", because I didn't want to have to type "user preferences" each time.)

As soon as you load the user skill, you're in control.  In my case, I get it to do the following:

- set comms style (no compliments or unnecessary suggestions, etc)
- layout working practice (push back if I've missed something, guidelines on code writing style, etc)

## Startup Sequence

The full startup sequence is documented in [Method: Startup](Method-Startup). In brief:

1. Read `temp/HANDOVER.md` if it exists.
2. Read `AGENTS.md`, `AGENTS-LOCAL.md`, and active plans.
3. Confirm skills loaded (user, dev-coach, ai-coach).
4. Check MCP servers and credentials.
5. Check git repo state (branch, remotes, clean/dirty).
6. Run training check and offer a micro-lesson.
7. Delegate to project-specific startup: check git status, sync upstream, report Mark's activity, check open PRs, run board intelligence.
8. Synthesise findings and suggest next steps.

## Related Pages

- [Method: Startup](Method-Startup) — full project-specific startup procedure
- [Agents Local](Agents-Local) — clone-specific instructions and workflows
- [Method: Handover](Method-Handover)
- [Method: Bye](Method-Bye)
