# D17: Tool execution loop and self-describing tool protocol

- **Area:** `tools`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/tools/d17-tool-execution-loop-and-self.md`

---

`<agent_dir>/tools/` executables discovered per D14 are registered as LLM function declarations on each generation request.

**Tool Schema Registration**:
- Built-in tools (`create_scratchpad`, `get_scratchpad`, `list_scratchpads` - see D18) and a single generic `run_command` tool covering every discovered executable are constructed as Google ADK `tool.Tool` instances using `google.golang.org/adk/v2/tool/functiontool.New`.
- Strongly typed Go structs automatically generate their `genai.FunctionDeclaration` schemas and handle JSON argument unmarshaling and type validation.
- Discovered executables under `tools/` are **not** individually registered as separate function declarations - they're dispatched through the one `run_command` tool's `command` argument. `run_command`'s description is built dynamically at agent-load time from the discovered command names, plus general usage guidance (see below), so an agent gets both "what commands exist" and "how command invocation works in general" from a single tool description instead of N near-duplicate `"Command <Name>"` descriptions with no shared context.
- The command list embedded in the description is always alphabetically sorted (`DiscoverAgentToolsMap` already sorts before returning) - filesystem readdir order is not guaranteed stable across runs, and an unsorted list would change the description's bytes between generations for no reason, defeating prompt caching on every single request.

**`run_command` Usage Guidance** (baked into its description, not repeated per-agent in AGENTS.md):
- The working directory is always the agent's own directory - there's no way to `cd` elsewhere, since commands don't chain (see TODOS.md for the deliberately-deferred question of whether that's ever needed).
- `args` entries are passed as literal argv elements, not shell-parsed - no quoting or escaping needed for spaces/special characters.
- The agent's scratchpad may already contain the data it needs - check before running a command to regenerate something already available.
- Running a command with no arguments or `--help` is a legitimate way to learn what it is, how to use it, and what arguments it takes.

**Tool Execution Protocol**:
- When the model returns a `FunctionCall` part for `run_command` naming a command `X`:
  - The handler validates `X` against the discovered command map first and returns a real error for an unrecognized command (ADK's own dispatch can no longer catch this, since `run_command` itself is always a valid, registered tool).
  - `wackypub` executes `<agent_dir>/tools/X` (or its discovered path) with the positional `args` list.
  - Any key-value entries in `env` are added to the subprocess environment (along with inheriting process environment including `WACKYPUB_CALL_CHAIN`).
  - ~~Full raw JSON arguments are also passed to the tool's stdin and as `WACKYPUB_TOOL_ARGS`.~~ Removed in D53 - no recorded rationale ever existed for this, and it turned out to have a real, surprising downstream effect on `wackyproc`.
  - `wackypub` captures stdout (and stderr on failure) from the subprocess.
  - A `FunctionResponse` part is constructed with the response output and appended to the session log.

**Loop Termination & Max Tool Turns**:
- `GenerateTurn` executes in a loop: after receiving tool calls and appending tool responses, it invokes the model again until the model returns a text response (no function calls) or the maximum tool turns limit is reached.
- Default max tool turns is 10 per `GenerateTurn` invocation, configurable via the persistent `--max-tool-turns` CLI flag.

**Tool Error Signaling**:
- `executeTool` returns `(string, error)`, not just a formatted string. A non-zero exit, a missing binary, or a scratchpad read/write failure surfaces as a real Go `error`.
- Every `functiontool.New` handler (`create_scratchpad`, `get_scratchpad`, `list_scratchpads`, and `run_command`) propagates that error as its own return value instead of packing failure text into a normal-looking result and always returning `nil`.
- Google ADK's own tool dispatch (`internal/llminternal/base_flow.go`) turns a non-nil handler error into a `FunctionResponse.Response` shaped as `{"error": "<message>"}`, structurally distinct from the `{"output": "..."}` shape a successful call produces - no extra callback wiring required on our side.

**Why**: A uniform `{args: []string, env: map[string]string}` schema allows arbitrary CLI tool binaries under `tools/` to be invoked natively as subprocesses without requiring every tool to author custom schema metadata parser extensions, keeping discovery fast and compatible with any shell command. Error signaling matters because a model can only react differently to a tool failure if the failure looks different on the wire - previously, `"Error executing tool X: ..."` was just prose living in the same `output` field a successful call would use, so recognizing a failure depended entirely on the model reading it as English rather than on any structural signal. Collapsing per-discovered-tool declarations into one `run_command` mirrors how most modern coding agents actually work (a single shell/command-execution tool, not one declaration per binary) - it lets general operating guidance (working directory behavior, argv conventions, "check your scratchpad first," "use `--help` to explore") live in exactly one place instead of being absent or repeated per tool, at the cost of the model no longer seeing each command as its own named function in the schema.
