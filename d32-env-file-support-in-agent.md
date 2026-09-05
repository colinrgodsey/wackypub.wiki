# D32: `.env` file support in agent workspaces for tool execution

- **Area:** `workspace`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/workspace/d32-env-file-support-in-agent.md`

---

Implemented in `pkg/agent/dotenv.go` and `pkg/agent/agent_folder.go`. Allows agent directories (`<ws_dir>/<agent_id>/.env`) to define environment variables that are automatically loaded into `exec.Cmd.Env` when executing discovered tools via `run_command`.

**Location & Format**:
- `.env` file at `<ws_dir>/<agent_id>/.env` (parsed via `ParseDotEnv` helper in `pkg/agent/dotenv.go`).
- Supports standard `.env` line formats: `KEY=VAL`, `export KEY=VAL`, double-quoted strings (`"..."` with unescaping), single-quoted strings (`'...'`), blank lines, and `#` comments. Missing file (`os.IsNotExist`) is handled silently (returns empty map, no error).

**Environment Precedence & Isolation**:
- **Precedence Order**: Host process environment (`os.Environ()`) < Agent `.env` (`<agentDir>/.env`) < Invocation `args.Env` (from LLM tool call).
- **Execution Isolation**: Variables from `.env` are loaded per-agent into `FolderAgent` (and `LoadAgentDotEnv`) and passed to `executeTool` during `run_command` invocation. The global process environment (`os.Setenv`) is **never** mutated, preserving thread-safety for concurrent `AgentSDK` callers.

**Deferred**:
- Workspace-level fallback (`<ws_dir>/.env`) and using `.env` for LLM model adapter API keys are explicitly deferred. `.env` is strictly scoped to tool execution environment.

**Why**: Tool binaries in `tools/` often require credentials, database URIs, or execution flags. Stashing these in `.env` avoids hardcoding secrets in `runtime.json` or forcing the LLM to supply sensitive values in `args.Env` on every turn.
