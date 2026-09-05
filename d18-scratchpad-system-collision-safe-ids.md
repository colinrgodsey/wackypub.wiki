# D18: Scratchpad system - collision-safe IDs, bounded retention, and inline macro expansion for command I/O

- **Area:** `scratchpad`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/scratchpad/d18-scratchpad-system-collision-safe-ids.md`

---

Agents can store text payloads and intermediate command output in a persistent, session-level scratchpad (`<agent_dir>/scratchpad.json`) instead of paying to regenerate or re-read that data through the model on every turn it's needed.

**Why a scratchpad at all**: three distinct token-economics wins, not just "big output goes somewhere else." (1) An agent can pipe one agent's response directly into another tool call without ever entering those tokens into its own context. (2) One write can be reused across multiple downstream calls (send the same text to three peer agents) without re-entering it each time. (3) Even reading a scratchpad back is comparatively cheap - it's tokens the model consumes, not tokens it has to *generate*, and generation is the expensive side of that trade.

**Tools**:
- `create_scratchpad(text: string) -> id`: stores `text` under a freshly generated ID and returns it. Replaces the old `set_scratchpad(id, text)` - the caller never chooses an ID, which is what makes the concurrency race below structurally impossible rather than just discouraged.
- `get_scratchpad(id: string, skip_lines?: int, num_lines?: int)`: retrieves the stored text, optionally paginated by line range.
- `list_scratchpads() -> [{id, seq, size, created_by}]`: metadata-only forensic listing of every currently-live entry (plus live-count/cap), described below.

**ID shape and eviction**:
- IDs are a randomly generated 4-character string from `[0-9a-z]` (~1.68M possible values), collision-checked against currently-*live* entries only - a since-evicted ID is fair game to reuse, since nothing is stored there anymore.
- Each entry also stores a monotonically increasing `seq` integer (`max(existing seq) + 1` at creation), used purely for FIFO ordering - it's never shown as the entry's identity, only used internally to decide what to evict.
- The scratchpad holds a bounded number of live entries (default 50). When a new entry would exceed that cap, the entry with the lowest `seq` is evicted - its data is actually deleted, not just marked stale.
- Because eviction deletes rather than tombstones, a lookup miss on `get_scratchpad` is **structurally indistinguishable** between "this ID was evicted" and "this ID never existed" - there's no surviving record to tell the difference. `list_scratchpads` exists specifically to give a confused agent a way to check current reality directly, rather than trying (and failing) to explain history we no longer have.

**Concurrent Same-Turn Race - now closed by construction**: Google ADK dispatches every `FunctionCall` in a single model response concurrently (`handleFunctionCalls` spawns one goroutine per call, no ordering guarantee), which previously meant a model calling `set_scratchpad` and something consuming that slot in the *same* turn could have the read execute before the write landed. Since `create_scratchpad` always returns a freshly generated ID in its response, a model cannot reference a slot before seeing the response that creates it - it has no way to know the ID in advance. The race isn't mitigated anymore, it's impossible to trigger.

**`run_command` I/O integration** (see D17 for `run_command` itself):
- `args[]` entries and a new `stdin` template string both support inline `<SCRATCHPAD_DATA id="X" skip_lines="N" num_lines="M" />` macro expansion, resolved server-side against stored scratchpad content *before* the subprocess is built - never round-tripping the data through model-generated tokens. This replaces the old bare `stdin_scratchpad_id` integer field: `stdin` is now a template (which can be just the macro alone, or the macro embedded in a larger string with a prefix/suffix).
- Any single argument, after macro expansion, that exceeds 500,000 bytes fails with an explicit internal error before `exec` is ever called (`"expanded argument exceeds 500000 bytes (was N) - use stdin/stdout scratchpad redirection instead"`) rather than surfacing a raw OS `E2BIG`.
- `run_command` is the only tool that auto-creates scratchpad entries from its own output, since it's the only unbounded-output producer in the system (`create_scratchpad`/`get_scratchpad`/`list_scratchpads` all have naturally small, self-limiting output). Past a size threshold (`ScratchpadOutputThreshold`), stdout/stderr are each captured into a fresh scratchpad entry instead of being inlined; the response is tagged either way so the shape is uniform and self-documenting (including the payload `size` in bytes):
  - `<STDOUT><SCRATCHPAD_DATA id="k3p1" size="4500" /></STDOUT><STDERR><SCRATCHPAD_DATA id="k3p2" size="4100" /></STDERR>` (both large)
  - `<STDOUT><SCRATCHPAD_DATA id="k3p1" size="4500" /></STDOUT>` (only stdout was large; nothing on stderr)
  - `<STDOUT><SCRATCHPAD_DATA id="k3p1" size="4500" /></STDOUT><STDERR>low memory</STDERR>` (stdout large, stderr small enough to inline)
  - `<STDOUT>operation complete</STDOUT>` (both small enough to inline directly)
- `env` map values are explicitly **not** macro-expanded - env vars are expected to stay small, and adding a second expansion surface for something that doesn't need it isn't worth the complexity.
