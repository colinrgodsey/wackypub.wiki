# D60: Distinction between Cross-Agent Authorization (`WACKYPUB_ALLOWED_AGENTS`) and Deadlock Cycle Prevention (`CallChain`)

- **Area:** `a2a`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/a2a/d60-distinction-between-cross-agent-authorization.md`

---

Implemented in `pkg/agent/workspace.go`, `pkg/agent/sdk.go`.

**Context**: D16 established two safety boundaries for cross-agent calls:
1. Authorization: `WACKYPUB_ALLOWED_AGENTS` gates which peer agents an agent is allowed to invoke.
2. Deadlock cycle prevention: `WACKYPUB_CALL_CHAIN` / `AGENT2AGENT.call_chain` rejects recursive re-entry (A -> B -> A).
D16 explicitly exempted `InspectAgent` (and `wackypub workspace`) because diagnostic introspection only returns high-level structural metadata (turn count, tool list, model name, parse status), carrying no side effects or deadlock risks.

**The problem**: D59 inadvertently exempted all read-only methods (`ReadSession`, `ReadMemory`, `RenderSystemPrompt`, `GetScratchpad`, `ListScratchpads`, `SearchScratchpad`) from `ValidateAgentTarget` in order to prevent background watchers from tripping `CallChain` cycle errors. However, doing so eliminated the `WACKYPUB_ALLOWED_AGENTS` authorization check entirely for read-only content operations. This created a severe cross-agent exfiltration vulnerability: an untrusted or prompt-injected agent could execute `run_command command="wackypub" args=["agent", "victim", "read-session"]` or `read-memory` to read any peer agent's private session history, long-term memory, or scratchpad files without authorization.

**Fix**:
1. Decoupled the checks into two distinct functions in `pkg/agent/workspace.go`:
   - `AuthorizeAgentTarget(targetAgentID string) error`: Enforces `WACKYPUB_ALLOWED_AGENTS` against the caller's CWD (denies if caller is an agent directory and `targetAgentID` is not in its allowlist).
   - `ValidateAgentTarget(targetAgentID string) (*A2AMetadata, error)`: Calls `AuthorizeAgentTarget`, enforces `CallChain` cycle prevention, and computes updated `*A2AMetadata`.
2. Gated all private content read operations in `AgentSDK` with `AuthorizeAgentTarget(agentID)`:
   - `ReadSession`, `ReadMemory`, `RenderSystemPrompt`, `GetScratchpad`, `ListScratchpads`, `SearchScratchpad` enforce `WACKYPUB_ALLOWED_AGENTS` authorization, while skipping `CallChain` checks.
   - Background file watchers and non-agent daemons (like `wackydiscord`) running from the workspace root remain authorized and will never trip cycle errors.
3. Gated all mutating and turn-generating operations in `AgentSDK` with `ValidateAgentTarget(agentID)`:
   - `GenerateTurn`, `AddAndGenerateTurn`, `Prompt`, `CompactSession`, `AddUserTurn`, `AddMedia`, `CreateScratchpad`, `DeleteScratchpad`, `StripSignatures`.
4. Kept `InspectAgent` and `ListAgents` as the sole exemptions, preserving D16's narrow exemption for structural workspace health diagnostics.

**Why**: Restores complete cross-agent boundary security against unauthorized session/memory/scratchpad reads via `run_command`, while preserving full goroutine safety and zero-deadlock background reading.
