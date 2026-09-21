# D116: REMOTE_MANIFEST dispatch layer for wackypub agent backends

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d116-remote-manifest-dispatch-layer-for-wackypub-agent-backends.md`

---

## Problem

wackypub today dispatches every `wackypub agent <id>` call in-process — the CLI's call goes directly to `*AgentSDK` (which satisfies `agentv1.AgentServiceServer` after D112). That's the only model. Adding non-native agent backends (local ACP agents via Claude/AGY/Codex, remote wackypub workspaces on other machines) requires a way to route a dispatch to a different implementation while keeping the CLI's call sites uniform.

## Decision

Adopt a **REMOTE_MANIFEST dispatch layer** in wackypub core:

- A workspace-root file `REMOTE_MANIFEST`, one explicit `<agent_id>: <command> [args...]` line per agent that should be dispatched non-natively. Absence of a line = native. No regex, no wildcards, no fallback.
- When dispatching a turn, wackypub looks up the agent_id in the manifest. If matched, spawn the command as a child process; wrap stdin+stdout in a `net.Conn`; speak D112 proto (`agentv1.AgentServiceServer`) over gRPC framing on that conn. All 23 RPC methods forwarded by default.
- Per-turn lifecycle: subprocess spawned per dispatch, killed on conn close or context cancel. Reuse `wackyproc`'s process-group discipline for SIGTERM/SIGKILL propagation.
- Two command classes in scope:
  - **`wackybridge`** — bridges to a remote wackypub instance via gRPC or Unix socket. Future, milestone 2.
  - **`wackyacp`** — local ACP-backed agent. Walks up to find `WACKYPUB_ROOT`, references the agent folder, reads/writes `acp-session.json` + `acp-session.lock`, speaks ACP to the harness. Milestone 1.
- Milestone 1 auth is a documented non-issue (same user, same machine). Remote-bridge auth is a separate project, must not gate local progress.
- Cost observability (Q5) flows over the wire as a dedicated `TurnUsage` proto message, not gRPC trailers.

## Why

- **Uniform dispatch surface.** wackydiscord and any other consumer keeps calling `wackypub agent <id>` without knowing whether the agent is native, ACP-bridged, or remote-bridged. The dispatch layer is invisible to consumers.
- **wackypub does not import ACP.** The ACP-side concerns (harness, session.json, MCP) live entirely inside `wackyacp`. Keeps ACP out of wackypub's module graph.
- **No daemon, no TTL, no persistent subprocess.** Per-turn spawn is bounded in failure modes; session state lives on disk (`acp-session.json` for ACP, `session.jsonl` for native). Cold restart on next turn is fine as long as `session/resume` is fast (which Claude Agent SDK supports).
- **Any binary that speaks our protocol over stdio can serve as a backend.** Same machinery serves ACP, remote-wackypub, and any future non-native backend. The dispatch layer is a routing abstraction, not an ACP-specific mechanism.
- **Manifest-as-file beats per-folder config and code-level registries** on inspectability, diffability, and review-surface. Routing decisions are visible in code review.

## Alternatives considered

- **acpx-mediated integration** (rejected): acpx does too much (queue-owner IPC, agent registry, MCP, model selection). Bespoke tool is simpler and only does what we need.
- **Native Go ACP client inside wackypub** (rejected): would import ACP into wackypub's module graph. The dispatch-layer abstraction makes that unnecessary.
- **Per-folder bridge.json** (rejected): scatters routing across N folders with no single view. Manifest at workspace root wins on every axis.
- **Code-level registry** (rejected): routing changes would need redeploys. Manifest is editable without rebuild.

## Implications

- `wackydiscord-over-a-stdio-cli-boundary-evaluation` (the previously-deferred note) is now in scope as a sub-piece of this dispatch layer. The MVP sketch (~350 lines, length-prefixed framing, narrow read-only slice) refactors into the conn-wrapping layer here. The trigger landed in a different form than predicted (uniform backend dispatch, not crash isolation).
- D112 codegen-only is unchanged — the dispatch layer is a runtime concern, not a codegen concern. The proto types `agentv1.AgentServiceServer` is what flows over the conn.
- Q5 (cost observability) gets its data source from this layer. The `TurnUsage` proto message is the conduit.

## Implementation status

Spec drafted by claude (scratchpad entry `jn7k` at `/home/moltbot/workspace/claude/scratchpad/jn7k-609-cli.txt`, 609 lines). Reviewed by agy (scratchpad entry `k9zq`, 252 lines, verdict APPROVE-WITH-NOTES with 5 concrete implementation defects to address before coding):

1. `inProcessStreamClient.Recv()` deadlock on repeated calls — cache terminal error.
2. Nil `grpc.ClientStream` interface embedding panics — implement concrete no-op methods.
3. Stdio pipe deadline propagation broken — delegate `SetReadDeadline` to underlying FDs.
4. Concurrent `cmd.Wait()` race — use Go 1.20+ `exec.Cmd.Cancel`/`cmd.WaitDelay`.
5. `WithContextDialer` reconnection loop on dead pipes — atomic flag returning error on redial.

Implementation work to follow once these fixes are applied.

## Related

- Task card: `tasks/wackypub/acpx-bridge-hook` (will be slimmed to a stub after this decision is recorded).
- Architecture note: `note/wackypub/wackydiscord-over-a-stdio-cli-boundary-evaluation` (now in scope, see implications).
- D112 (proto service interface): the contract this dispatch layer speaks.
- D89 (session.jsonl as single source of truth): the on-disk record pattern this layer relies on for native and ACP agent persistence.
- D103 (detached A2A turn execution): the process-group discipline this layer reuses.

## Workshop history

This decision was workshopped through 10 iterations before landing. Iterations 1-5 explored and rejected alternative shapes (hook-as-proxy, native Go ACP client, acpx-mediated integration). Iteration 6 introduced REMOTE_MANIFEST as the breakthrough. Iteration 9 collapsed multiple open decisions via gRPC-over-net.Conn. Iteration 10 added the implementation spec and review. The full iteration history is preserved in `tasks/wackypub/acpx-bridge-hook` for traceability.
