# D59: Elimination of `os.Setenv` process-global mutation for `AGENT2AGENT` / `WACKYPUB_CALL_CHAIN`

- **Area:** `a2a`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/a2a/d59-elimination-of-os-setenv-process.md`

---

Implemented in `pkg/agent/workspace.go`, `pkg/agent/agent_folder.go`, `pkg/agent/sdk.go`.

**The problem**: `ValidateAgentTarget` historically used `os.Setenv(Agent2AgentEnvVar, ...)` and `os.Setenv(CallChainEnvVar, ...)` to mutate the process-global environment during turn execution, returning a `cleanup` callback that attempted to restore previous values via `os.Setenv(..., orig)`. This caused severe issues in long-lived or multi-threaded environments (such as `wackydiscord`, background session watchers, and concurrent SDK consumers):
1. `os.Setenv` is process-global in the Go runtime. Concurrent goroutines handling turns for different agents or watching sessions collided on the shared environment variables.
2. If `orig` was empty, `os.Setenv(key, "")` left empty environment variables rather than calling `os.Unsetenv`.
3. Read-only SDK methods (`ReadSession`, `ReadMemory`, `RenderSystemPrompt`, `GetScratchpad`, `ListScratchpads`, `SearchScratchpad`) were erroneously calling `ValidateAgentTarget`, causing background reads (such as `wackydiscord`'s file watcher checking turn counts) to mutate the process environment and fail with false-positive deadlock errors if an agent was already in the call chain.

**Core insight**: `AGENT2AGENT` / `WACKYPUB_CALL_CHAIN` only ever needs to exist in the environment of child subprocesses spawned via `run_command` (`cmd := exec.Command(...)`). The host Go process does not need to mutate its own OS environment at all.

**Fix**:
1. **Refactored `ValidateAgentTarget(targetAgentID string) (*A2AMetadata, error)`**:
   - Reads incoming `AGENT2AGENT` (or fallback `WACKYPUB_CALL_CHAIN`) from the process environment to inspect the parent caller chain.
   - Enforces authorization (`WACKYPUB_ALLOWED_AGENTS`) and deadlock cycle prevention (`targetAgentID` in `meta.CallChain`).
   - Calculates and returns the updated `*A2AMetadata` (appending `targetAgentID` to `CallChain`, computing `workspace_revision`, etc.).
   - Performs **zero `os.Setenv` / `os.Unsetenv` calls** and requires no cleanup callback.
2. **Subprocess Scoping in `FolderAgent.executeTool`**:
   - `FolderAgent` stores the computed `A2AMeta *A2AMetadata`.
   - When `executeTool` builds `cmd.Env`, it explicitly injects `AGENT2AGENT=<denseJSON>` and `WACKYPUB_CALL_CHAIN=<csv>` directly into the child process environment slice.
3. **Exempted Read-Only SDK Methods**:
   - Removed `ValidateAgentTarget` from all read-only inspection methods in `AgentSDK`, aligning strictly with D16 (which established that read-only inspection carries neither side effects nor deadlock risk).
4. **Data Deduplication**:
   - Clarified that `WACKYPUB_CALL_CHAIN` is a legacy subset of `AGENT2AGENT.call_chain`, exported only to `cmd.Env` for backward compatibility with external scripts.

**Why**: Guarantees 100% goroutine-safe, stateless in-process execution across multi-agent daemons (`wackydiscord`) and SDK consumers without mutexes, environment pollution, or false-positive deadlock errors.
