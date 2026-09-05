# D16: Cross-agent tool invocation is governed by two separate mechanisms - `WACKYPUB_ALLOWED_AGENTS` for authorization, `WACKYPUB_CALL_CHAIN` for deadlock safety

- **Area:** `a2a`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/a2a/d16-cross-agent-tool-invocation-is.md`

---

Agents can invoke `wackypub` itself as a discovered tool (e.g. to message
another agent - see D17). Two failure modes need independent guards: an
agent reaching an agent nobody authorized it to reach, and an agent
reaching (directly or transitively) back to itself mid-generation.

**`WACKYPUB_ALLOWED_AGENTS`** is a file in an agent's own folder listing
which other agent IDs it's permitted to target via a `wackypub`-as-tool
invocation. It's checked against CWD *before* the `WACKYPUB_ROOT` walk-up
(D15) - a cheap, local check that can reject before even resolving the
workspace root. **If the file doesn't exist, the default is deny-all**: no
cross-agent access without an explicit opt-in allowlist. This also covers
self-targeting for free - an agent's own ID simply isn't in its own
allowlist unless someone deliberately puts it there, so no separate
self-check is needed.

Whether this check applies to *any* invocation with a matching CWD
(including a human manually running `wackypub agent <id> ...` from inside
another agent's folder for debugging) or only to invocations actually
happening as a tool call from a live generation is an open question - see
TODOS.md. Until it's resolved, assume the simpler CWD-only check.

**Why authorization alone doesn't prevent deadlocks**: session locking
(`session.lock`, see `.agents/AGENTS.md`'s gotchas) does not provide cycle
protection - it produces a *deadlock*, not a clean rejection. If agent X's
live generation (process A, holding X's session lock) spawns a tool call
that invokes `wackypub agent X ...` again (process B), process B blocks
trying to acquire the same lock, and process A can't release it until B's
tool call returns - both hang forever. Worse, `WACKYPUB_ALLOWED_AGENTS`
alone doesn't close this either: if X's allowlist includes Y and Y's
allowlist includes X, that authorizes exactly the X -> Y -> X cycle that
deadlocks, just deliberately instead of accidentally. Authorization and
cycle-safety are different concerns and need different mechanisms.

**`WACKYPUB_CALL_CHAIN`** is the cycle-safety mechanism: an environment
variable carrying the list of agent IDs already active in the current call
stack (e.g. `bob,jax`), which each `wackypub`-as-tool invocation appends its
own agent ID to before spawning a further tool subprocess (env vars
propagate to child processes for free). Before targeting an agent, refuse
immediately if that agent ID is already present in the chain - regardless
of what any `WACKYPUB_ALLOWED_AGENTS` file permits. This is a structural
guarantee (catches a cycle of any length, doesn't depend on anyone
configuring allowlists acyclically), not a policy one, and it's cheap (no
filesystem access, just an inherited env var).

**Division of responsibility**: `WACKYPUB_ALLOWED_AGENTS` decides who's
authorized to talk to whom. `WACKYPUB_CALL_CHAIN` guarantees that no
authorized configuration can still produce a deadlock. Neither is a
substitute for the other.

**Concurrency Scope Note**: `WACKYPUB_CALL_CHAIN` environment variable propagation is designed for subprocess CLI calls (where each spawned tool process inherits its own environment snapshot). For multi-threaded Go SDK consumers calling `AgentSDK` directly across concurrent goroutines in the same process, `os.Setenv` is process-global; if concurrent in-process Goroutine SDK calls targeting different agents are required in the future, `context.Context` key propagation can supplement env var checks.

**Read-only inspection is deliberately exempt**: `AgentSDK.InspectAgent` (and therefore `wackypub workspace`) does *not* go through `ValidateAgentTarget`. This authorization boundary exists to gate cross-agent tool invocation/generation - something that can cause a side effect or a deadlock risk - not read-only diagnostic visibility, which has neither. Gating it the same way was a real bug in practice: an agent inspecting the workspace (including inspecting *itself*, since an agent's own ID isn't automatically in its own allowlist) would get an authorization failure that `wackypub workspace`'s summary table rendered as a generic `"error"` in the RUNTIME.JSON column - indistinguishable from an actually-broken config file, and actively misleading. This exemption is scoped narrowly to inspection; mutating/generating SDK methods still go through the full check, and the open question in TODOS.md about whether CWD-based *mutating* invocations should be scoped differently remains unresolved.
