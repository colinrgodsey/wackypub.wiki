# WackyPub Architecture Overview

WackyPub is a lightweight multi-agent runtime and workspace management framework built on top of Google Agent Development Kit (ADK) v2.

## Key Design Principles

1. **Folder-as-an-Agent**:
   Every agent is a directory (`<ws_dir>/<agent_id>/`) containing:
   - `runtime.json`: Model provider, endpoint, token context limits, reasoning settings.
   - `AGENTS.md`: Persona, instructions, conventions, rendered via `@` macro includes.
   - `session.jsonl`: Append-only turn history containing `genai.Content` records.
   - `MEMORY.md`: Curated long-term memory buffer.
   - `tools/`: Auto-discovered executable tool binaries.
   - `scratchpad/`: Persistent out-of-band data buffers.

2. **Decoupled Execution & Storage**:
   - `FileSessionService` provides state persistence to disk without remote databases.
   - Subprocesses (`wackyproc`) enable asynchronous detached command execution.

3. **Multi-Agent Swarm (A2A)**:
   - Point-to-point agent communication via `wackypub agent prompt <target>`.
   - Call chains (`WACKYPUB_CALL_CHAIN`) prevent recursion deadlocks.
   - Strict authorization gating via per-agent `WACKYPUB_ALLOWED_AGENTS`.

4. **Context Lifecycle & Compaction**:
   - Compaction recipes in `COMPACT.md` summarize old turns when context limits approach.
   - Bounded scratchpad buffers allow streaming large payloads with zero token overhead.

For full technical specifications, explore the [Decisions Index](Decisions).
