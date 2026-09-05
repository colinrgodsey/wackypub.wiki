# D19: Folder agents migrate to Google ADK `runner.Runner` backed by `FileSessionService`

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d19-folder-agents-migrate-to-google.md`

---

Agent generation turns migrate from manual `model.LLMRequest` construction to Google ADK's `runner.Runner` engine, backed by a custom `FileSessionService` (`pkg/agent/file_session_service.go`).

**FileSessionService & Storage Compatibility**:
- Implements ADK's `session.Service` interface (`Create`, `Get`, `List`, `Delete`, `AppendEvent`).
- Reads and writes serialized `genai.Content` objects directly from/to `<agent_dir>/session.jsonl` under the session lock, preserving 100% backward compatibility with existing agent sessions and file formats.

**In-Memory Event List Synchronization**:
- `FileSessionService.AppendEvent` appends new events (`evt`) directly to the in-memory `fileSession.events` list in addition to writing to `session.jsonl` on disk.
- Ensures subsequent iterations within a multi-turn tool execution loop read live assistant tool calls and user tool response events from `sess.Events()` rather than a frozen snapshot.

**Event Author**:
- `FileSessionService.Get()` sets `evt.Author` to the actual agent id for model-role turns and `"user"` for user-role turns, not the raw `genai.Content.Role` string. ADK's runner expects `Author` to be a real participant identifier and logs "Event from an unknown agent" warnings (spamming the console on every turn of loaded history) if it's just handed the literal string `"model"`.

**System Prompt & Persistent Memory Layout**:
- Rendered `AGENTS.md` is passed directly as `Instruction` on `llmagent.Config` (ADK's native system prompt).
- `FileSessionService.Get()` formats `MEMORY.md` (`<PERSISTENT_MEMORY>`) as User Turn 1 without prepending `AGENTS.md`, eliminating duplicate system prompt messages.
- Consecutive user turns are merged (`MergeConsecutiveUserTurns`) to ensure prompt cache consistency and model template compatibility.

**Runner Execution & User Turn Handling**:
- `GenerateTurn` passes `msg = nil` into `r.Run(ctx, "user", agentID, nil, ...)` because user turns are already loaded from disk via `SessionService.Get()`. This prevents duplicate user turn appending.

**Tool Loop Termination & `--max-tool-turns` Cap**:
- `LoadFolderAgent` accepts `maxToolTurns int` (defaulting to 10 if <= 0) and threads it to `BuildADKAgent` at agent construction time.
- `AgentSDK` passes `s.MaxToolTurns` into `LoadFolderAgent`, binding the CLI flag `--max-tool-turns` directly to `llmagent.Config`'s `BeforeModelCallbacks`.
- When consecutive tool loop requests exceed `maxToolTurns`, `BeforeModelCallback` skips the model call and returns `"exceeded maximum tool turns limit (%d)"`.

**Compaction**:
- Compaction remains single-shot via `CheckAndCompactSession` before generation runs.

**Why**: Using ADK's `runner.Runner` and `session.Service` standardizes agent execution on official Google ADK primitives while preserving full filesystem control, multi-turn tool loop fidelity, and `session.jsonl` compatibility.
