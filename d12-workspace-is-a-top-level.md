# D12: `workspace` is a top-level command, and is read-only with no scaffolding

- **Area:** `workspace`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/workspace/d12-workspace-is-a-top-level.md`

---

`wackypub workspace [agent_id]` sits at the root (`wackypub workspace ...`),
not under `agent` (`wackypub agent ... workspace`), and it never creates or
modifies a file - not even the agent directory itself when inspecting an
agent that doesn't exist yet, which every other `AgentSDK` method does via
`os.MkdirAll` as a side effect of acquiring the session lock.

**Why top-level**: it reports on the workspace and on agents within it, but
it isn't itself an agent-session operation the way `add`/`generate`/`prompt`
are - it doesn't touch any particular agent's conversation. Nesting it under
`agent` would suggest it belongs to the same category of operation as those.

**Why read-only, no scaffolding**: the goal is to replace a prose
description of "how to structure a workspace" (in a skill file or doc that
can drift from what the code actually checks for) with something an agent
platform can run against its own directory and get a truthful, current
answer from. Mixing that in with "and also let me create the missing files
for you" would conflate two different concerns - what "correct" starter
content for `AGENTS.md` or `runtime.json` should look like is a separate,
underspecified design question, and answering it wrong as a side effect of
a diagnostic command is worse than not answering it. If scaffolding is
wanted later, it should be its own explicitly-named operation (e.g.
`agent <id> init`), not something `workspace` does implicitly.
