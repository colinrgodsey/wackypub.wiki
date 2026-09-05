# D85: cancellable turns via context at the SDK level, used by the CLI and wackydiscord `/stop`

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d85-cancellable-turns-via-context-at.md`

---

Implemented in `pkg/agent/sdk.go` (`inFlightTurns` registry, `registerInFlightTurn`, `AgentSDK.CancelTurn`; `GenerateTurnStream`/`AddAndGenerateTurnStream` wrap the caller context with `context.WithCancel` and yield `turnCtx.Err()`), `cmd/agent.go` (`signalCtx` from `signal.NotifyContext` at the turn commands), and `tools/wackydiscord` (the `stop` slash command; `HandleMessageCreate` renders `context.Canceled` as a clean stop instead of an error). Commits `527e150` (nested repo) and `01fb5a5` (parent).

**Problem.** Nothing can cancel an in-flight agent generation. The SDK turn entry points already take a `context.Context` (`GenerateTurnStream` at `sdk.go:134`, `AddAndGenerateTurnStream` at `sdk.go:191`, plus the non-streaming variants), but callers pass a fixed, non-cancellable context: wackydiscord's Discord handler uses `context.Background()` (`tools/wackydiscord/bot/handlers.go:134/139`), and the CLI has no cancel path either. The only `WithCancel` in the package is an unrelated per-tool-call timeout (`agent_folder.go:553`), which cancels a single subprocess, not the generation. So a runaway or unwanted turn runs to completion with no way to stop it from the CLI or a Discord channel.

**Fix.** Make cancellation a first-class SDK concern, context-based, so every consumer benefits without per-surface plumbing:
- Verify and, where missing, wire `ctx` cancellation through the generation path (SDK stream methods to `FolderAgent.GenerateTurnStream` to the model call), so cancelling the context stops the turn.
- Expose a way to cancel an in-flight generation by id: on the SDK side, a `CancelTurn(agentID)` (or a returned `context.CancelFunc` per turn when the SDK owns the context) so callers can associate an in-flight generation with a handle.
- CLI: drive `GenerateTurnStream`/`AddAndGenerateTurnStream` with a signal-derived context (e.g. SIGINT), so Ctrl-C cancels the turn.
- wackydiscord: `/stop` on the bound channel calls through to the SDK cancel handle for that agent; the existing binding model (per-channel agent) makes the mapping straightforward.
- The tool-timeout cancel at `agent_folder.go:553` stays as-is (subprocess-level); this is the turn-level cancel.

This is the general "No way to cancel an in-flight agent task" TODO brought forward as a decision, and it unblocks `wackydiscord /**stop**` (current slash commands: bind, unbind, status, fill).

**Rejected.** Scoping `/stop` to wackydiscord alone with surface-specific plumbing, which leaves the CLI and every future consumer without the same capability; and polling/flags to "request" cancellation, which cannot interrupt a blocked model call. Context is the existing idiomatic transport and the SDK already parses it.
