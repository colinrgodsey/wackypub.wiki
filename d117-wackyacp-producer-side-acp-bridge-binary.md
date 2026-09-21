# D117: wackyacp — producer-side ACP bridge binary

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d117-wackyacp-producer-side-acp-bridge-binary.md`

---

## Problem

`wackypub agent <id>` (per D116) dispatches turns to bridge binaries that speak wackypub protocol on stdin/stdout. The dispatch layer (wackypub core) is generic and protocol-agnostic about what's on the other side. For local ACP-backed agents (claude/agy/codex/etc), one of those bridge binaries is `wackyacp`. The shape of `wackyacp` — what it does, where it lives, how it persists state — is its own architectural decision worth recording.

## Decision

Adopt `wackyacp` as a separate Go binary at `github.com/colinrgodsey/wackyacp` (its own repo, separate release cadence from wackypub):

- **Wire-in / wire-out**: receives D112 proto (`agentv1.AgentServiceServer`) on stdin/stdout from wackypub dispatch; speaks ACP over stdio to a harness subprocess.
- **Per-turn lifecycle**: spawned per dispatch by wackypub, dies when stdin EOFs (turn complete). Same philosophy as the harness subprocess.
- **File-driven session persistence** (in the agent folder):
  - `acp-session.json` — sessionId. Read on entry, written on `session/new` response.
  - `acp-session.lock` — flock-style lock. Acquired before any other action (including reading sessionId), held through the whole turn. Per-agent, not global.
- **CLI shape** (from REMOTE_MANIFEST line):
  ```
  agy: wackyacp --harness-cmd=agy --harness-args='--prompt' --agent-folder=/abs/path/to/agy
  claude-review: wackyacp --harness-cmd=npx --harness-args='-y @agentclientprotocol/claude-agent-acp' --agent-folder=/abs/path/to/claude-review
  ```
- **Agent folder discovery**: absolute path via `--agent-folder` flag. wackypub dispatch passes the absolute path; **no CWD-based fallback**.
- **Harness resolution**: `exec.LookPath` at startup, fail fast with clear error. Configuration error, don't retry.
- **Session resumption chain**: capability-driven (read `session/new` capability negotiation, not trial-and-error error frames). On resume/load, verify the session's `agent_folder` metadata matches `--agent-folder` before treating it as ours. Cross-agent leak prevention.
- **Harness process lifecycle**: per-turn spawn; `Setsid: true` + negative-PID process-group kill on cancel/EOF (mirrors D116's `teardownBridge`). Bare `exec.Cmd.Cancel` orphans grandchildren because `npx → node → ACP server` is a multi-process tree.
- **Permission-request posture**: auto-deny-with-warning. Send a real ACP `permission_request` deny response back over ACP, surface a warning chunk over D112. Keeps turn latency bounded without silently granting permissions. (Pass-through-as-warning is insufficient — the harness is still blocked waiting for an ACP response.)
- **Read-only + turn-generation only for v1**: wackyacp embeds `agentv1.UnimplementedAgentServiceServer`. Write methods (AddMedia, StripSignatures, CompactSession) return `codes.Unimplemented` naturally. Bridges the gap when a real remote-write requirement lands.
- **Proto import**: `replace github.com/colinrgodsey/wackypub => /home/moltbot/workspace/projects/wackypub` in go.mod. Bloats build graph with grpc/runner deps wackyacp doesn't directly use. **Named trigger for splitting `agentv1` into its own module**: when (a) a second external consumer needs it without the runner/grpc dependency graph, or (b) wackypub ships a wire-incompatible D112 change (the "clean break, separate RPC service" scenario D116 §12 anticipates).
- **Test fixture**: `testdata/acpshimbin/` — a tiny ACP-over-stdio server with scripted failure modes (`--script=resume-ok`, `--script=fail-resume`, `--script=emit-usage`, `--script=hang-on-permission`). Same pattern as D116's `wackyshimbin`. Build first.
- **Auth for milestone 1**: documented non-issue (same user, same machine, pipes aren't network-reachable). Same reasoning as D116 §8.

## Why

- **Symmetric with D116.** D116's philosophy is "no daemon, no persistent process, cold resume on next turn, file-driven state." wackyacp applies the same philosophy one level down. The two halves of the bridge are designed against the same constraints.
- **Separate repo = clean module boundary.** wackypub does not import ACP. ACP concerns (harness, session.json, MCP, model negotiation) live entirely inside `wackyacp`. If we ever need to swap ACP for something else (e.g. a custom non-ACP harness protocol), we change one bridge binary, not wackypub core.
- **Per-turn spawn is simpler than persistent subprocess management.** No daemon, no TTL, no idle reaping. Session state lives on disk in `acp-session.json`. Cold restart on next turn is fine as long as `session/resume` is fast (which Claude Agent SDK supports).
- **Permission auto-deny is the only bounded-latency option.** Anything else either grants permissions silently (worse than pass-through — actively dangerous) or lets the harness hang on a prompt (worse than deny — turn never completes).
- **Capability-driven resumption saves real cost.** Trial-and-error error frames burn a `session/new` on every second call. With many turns per session, that adds up.

## Alternatives considered

- **acpx-mediated integration** (rejected): acpx does too much (queue-owner IPC, agent registry, MCP, model selection). Bespoke is simpler for our scope.
- **wackypub-native Go ACP client** (rejected): imports ACP into wackypub's module graph. D116's dispatch abstraction is the cleaner boundary.
- **Persistent harness subprocess per agent folder** (rejected): adds lifecycle management, idle reaping, crash recovery. Per-turn is simpler and the cost is bounded.
- **Persistent `acpx`-style queue-owner in wackyacp** (rejected): adds Unix-socket IPC, TTL management. Per-turn is simpler.
- **Pass-through-as-warning for permission_request** (rejected): doesn't unblock the harness; the turn hangs.
- **CWD-based agent folder discovery** (rejected): unreliable for spawned children. Silent activation trap on misconfigured invocation.
- **Hand-copied D112 proto into wackyacp repo** (rejected): second-source drift, defeats D112's purpose.

## Implications

- **wackypub's own `session.lock` does NOT participate in bridged dispatch** (per D116, jn7k §11 point 10). Turn-serialization for a bridged agent is `wackyacp`'s job (`acp-session.lock`).
- **The D116 dispatch layer forwards all 23 RPCs uniformly.** wackyacp's `UnimplementedAgentServiceServer` returns `codes.Unimplemented` for non-v1 RPCs naturally — the dispatch layer doesn't need to know which methods wackyacp implements.
- **D116 §9's `TurnUsage usage` field in `GenerateTurnStreamResponse`** (a flat optional field in the actual proto schema, not a `oneof event`) is the wire contract for cost observability. wackyacp accumulates ACP `usage_update` notifications and emits `TurnUsage` at end-of-turn. No bespoke terminal marker.
- **D116 §6's process-group kill discipline** is the precedent for wackyacp's harness lifecycle. Both layers handle the same process-tree-orphan risk.
- **The `replace`-directive build-graph bloat** is the cost of not duplicating generated proto. Trigger conditions for splitting `agentv1` into its own module are named (see Decision).

## Implementation status

Spec drafted through phil + claude reviews:
- phil: scratchpad entry `109n` (49 lines, APPROVE-WITH-NOTES) — grounded in the dispatch-layer source files
- claude: scratchpad entry `h5rb` (195 lines, PASS-WITH-NOTES) — sharpened phil's notes and added three concrete landmines (process-group kill, permission wire contract, Unimplemented embedding)

Workshop artifacts:
- Task card: `tasks/wackypub/wackyacp-bridge-binary`
- phil review: `/home/moltbot/workspace/phil/scratchpad/109n-49-create_scratchpad.txt`
- claude review: `/home/moltbot/workspace/claude/scratchpad/h5rb-195-cli.txt`

Top 3 to build first (per phil + claude):
1. `acpshimbin` fixture + D112↔ACP framing plumbing (`internal/d112`, `internal/acp`, `testdata/acpshimbin/`)
2. Session file + resume/load/new fallback chain with scripted shimbin failure modes
3. Agent-folder discovery (absolute path contract) + harness resolution + lock discipline

## Related

- D116 — REMOTE_MANIFEST dispatch layer (the consumer side this bridges to)
- D112 — D112 proto schema (the wire format)
- jn7k — claude's D116 implementation spec (the patterns wackyacp reuses)
- phil `109n` and claude `h5rb` — the workshop reviews
