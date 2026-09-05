# D28: `CreateScratchpad` server-side macro expansion - out-of-band scratchpad concatenation and templating

- **Area:** `scratchpad`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/scratchpad/d28-createscratchpad-server-side-macro-expansion.md`

---

Implemented in `CreateScratchpad` (`pkg/agent/scratchpad.go`). Automatically expands inline `<SCRATCHPAD_DATA id="X" skip_lines="N" num_lines="M" />` macros server-side before storing a new scratchpad entry payload in `scratchpad.json`.

**Mechanics**:
- `CreateScratchpad` calls `ExpandScratchpadMacros(agentDir, text)` *before* acquiring the per-agent directory mutex (`getScratchpadMutex`), resolving any referenced scratchpad entries (or slices) from disk and substituting their text into the payload before saving under a new 4-character ID.
- Applies uniformly across all creation paths: the ADK `create_scratchpad` tool, the CLI `wackypub agent <id> scratchpad create` subcommand, and `AgentSDK.CreateScratchpad`.
- Thread-safe and deadlock-free: macro resolution reads referenced entries via `GetScratchpad` (which acquires and releases the mutex per read) *before* `CreateScratchpad` locks the mutex for the main write, avoiding recursive/re-entrant mutex lock deadlocks.

**Use Cases**:
- **Out-of-Band Concatenation & Templating**: An agent or CLI script can stitch together multiple scratchpad entries (e.g. `text: "Header:\n<SCRATCHPAD_DATA id=\"hdr1\" />\nBody:\n<SCRATCHPAD_DATA id=\"dat2\" />"`) into a single new scratchpad entry in one tool call, without reading or outputting their text payloads into LLM context turns.
- **Token Efficiency**: Allows agents and multi-agent swarms to combine arbitrary-sized datasets out-of-band with zero LLM generation tokens spent on payload contents.

**Why**: `<SCRATCHPAD_DATA />` macros were originally expanded only inside `run_command` (tool `args` and `stdin`). Extending server-side macro expansion to `CreateScratchpad` brings the same zero-token macro capability to scratchpad creation itself, enabling out-of-band data combination without inventing a separate "combine_scratchpads" tool or forcing data through the model's context window.
