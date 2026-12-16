# Architectural Decisions Record (ADR)

All design decisions in WackyPub are managed canonically in **GitKB** and mirrored here.

| Decision | Area | Status | Problem Summary |
|---|---|---|---|
| [D1: `session.jsonl` stores `genai.Content` directly](d01-session-jsonl-stores-genai-content) | `session` | **completed** |  |
| [D2: The system prompt is folded into the first user turn, not sent as a `system`-role message](d02-the-system-prompt-is-folded) | `session` | **completed** |  |
| [D3: The OpenAI adapter is `achetronic/adk-utils-go` (upstream tracking)](d03-the-openai-adapter-is-achetronic) | `runtime` | **completed** |  |
| [D4: Migrated from ADK v1 to `google.golang.org/adk/v2`](d04-migrated-from-adk-v1-to) | `runtime` | **completed** |  |
| [D5: Reasoning is replayed as history by default (native egress), never stripped](d05-reasoning-is-replayed-as-history) | `runtime` | **completed** |  |
| [D6: `reasoning_details` (OpenRouter's structured block format) is captured unconditionally, replayed only when explicitly enabled and only safe with a pinned model](d06-reasoning-details-openrouters-structured-block) | `runtime` | **completed** |  |
| [D7: `ContentText` always excludes `Thought`-marked parts](d07-contenttext-always-excludes-thought-marked) | `session` | **completed** |  |
| [D8: `EstimateTokens`'s inclusion of reasoning text is gated by `RuntimeConfig.PreserveThinking`, not a fixed choice](d08-estimatetokenss-inclusion-of-reasoning-text) | `runtime` | **completed** |  |
| [D9: Consecutive `user` turns are merged only at request-build time, never in storage](d09-consecutive-user-turns-are-merged) | `session` | **completed** |  |
| [D10: `runtime.json`'s API key field is `apiKey`, not `api_key`](d10-runtime-jsons-api-key-field) | `runtime` | **completed** |  |
| [D11: The CLI is a thin wrapper over `AgentSDK`; every subsystem gets its own `pkg/<name>` + `<Name>SDK` + `wackypub <name>` triple](d11-the-cli-is-a-thin) | `cli` | **completed** |  |
| [D12: `workspace` is a top-level command, and is read-only with no scaffolding](d12-workspace-is-a-top-level) | `workspace` | **completed** |  |
| [D13: An agent's tool for using WackyPub is single `wackypub` command execution, not a shell and not a hand-authored tool schema](d13-an-agents-tool-for-using) | `tools` | **completed** |  |
| [D14: Agent tools are executables discovered under `tools/`, not a hand-authored registry](d14-agent-tools-are-executables-discovered) | `tools` | **completed** |  |
| [D15: Workspace root is marked by a `WACKYPUB_ROOT` file, discovered by walking up from CWD only when `--ws` isn't explicit](d15-workspace-root-is-marked-by) | `workspace` | **completed** |  |
| [D16: Cross-agent tool invocation is governed by two separate mechanisms - `WACKYPUB_ALLOWED_AGENTS` for authorization, `WACKYPUB_CALL_CHAIN` for deadlock safety](d16-cross-agent-tool-invocation-is) | `a2a` | **completed** |  |
| [D17: Tool execution loop and self-describing tool protocol](d17-tool-execution-loop-and-self) | `tools` | **completed** |  |
| [D18: Scratchpad system - collision-safe IDs, bounded retention, and inline macro expansion for command I/O](d18-scratchpad-system-collision-safe-ids) | `scratchpad` | **completed** |  |
| [D19: Folder agents migrate to Google ADK `runner.Runner` backed by `FileSessionService`](d19-folder-agents-migrate-to-google) | `runtime` | **completed** |  |
| [D20: Skills system - distilled, discoverable knowledge for agents](d20-skills-system-distilled-discoverable-knowledge) | `skills` | **completed** |  |
| [D21: Explicit model provider selection (`\"openai\"`, `\"gemini\"`, `\"anthropic\"`) and Anthropic ADK model adapter](d21-explicit-model-provider-selection-openai) | `runtime` | **completed** |  |
| [D22: `files-rw` - standalone read/write/edit/patch/list tool gated by a per-directory access file](d22-files-rw-standalone-read-write) | `files-rw` | **completed** |  |
| [D23: `files-rw` round two - `copy`/`move`/`delete`, `read` defaults to raw (no numbering), `patch` restricted to unified diffs, hard read size cap](d23-files-rw-round-two-copy) | `files-rw` | **completed** |  |
| [D24: `files-rw`'s path-based access model has two real, unfixed gaps - hardlink read bypass (including cross-agent) and a TOCTOU race - accepted for now, not fixed in code](d24-files-rws-path-based-access) | `files-rw` | **completed** |  |
| [D25: `search_scratchpad` - a fifth built-in scratchpad tool, search as an index into pagination, not a replacement for it](d25-search-scratchpad-a-fifth-built) | `scratchpad` | **completed** |  |
| [D26: `files-rw` D24 fix, revised before a swarm re-test - `go-gitdiff` replaces the `patch` subprocess, O(1) `Nlink>1` replaces the O(N) directory-walk hardlink check](d26-files-rw-d24-fix-revised) | `files-rw` | **completed** |  |
| [D27: `wackypub agent <id> scratchpad {create,read,list,search}` - CLI-level scratchpad access](d27-wackypub-agent-id-scratchpad-create) | `scratchpad` | **completed** |  |
| [D28: `CreateScratchpad` server-side macro expansion - out-of-band scratchpad concatenation and templating](d28-createscratchpad-server-side-macro-expansion) | `scratchpad` | **completed** |  |
| [D29: `files-rw` gets `tail` and `append`; \"replace the last line\" is a composition, not a new primitive](d29-files-rw-gets-tail-and) | `files-rw` | **completed** |  |
| [D30: Scratchpad storage moves from a single `scratchpad.json` blob to one file per entry](d30-scratchpad-storage-moves-from-a) | `scratchpad` | **completed** |  |
| [D31: `a2a-announce-self` skill - agents self-identify by convention, not by injected metadata](d31-a2a-announce-self-skill-agents) | `skills` | **completed** |  |
| [D32: `.env` file support in agent workspaces for tool execution](d32-env-file-support-in-agent) | `workspace` | **completed** |  |
| [D33: Standardize agent-to-agent metadata via `AGENT2AGENT` JSON environment variable](d33-standardize-agent-to-agent-metadata) | `a2a` | **completed** |  |
| [D34: Bundled `wackypub-a2a` and `wackypub-ws` Skills via `go:embed` and `wackypub skill`](d34-bundled-wackypub-a2a-and-wackypub) | `skills` | **completed** |  |
| [D35: Per-Agent Git Repositories and Workspace Manifest Coordination](d35-per-agent-git-repositories-and) | `workspace` | **completed** |  |
| [D36: Causal Swarm Tracing (`wackypub trace`)](d36-causal-swarm-tracing-wackypub-trace) | `a2a` | **completed** |  |
| [D37: `json_escape` attribute for `<SCRATCHPAD_DATA />` macros](d37-json-escape-attribute-for-scratchpad) | `scratchpad` | **completed** |  |
| [D38: `sessionCompactPct` moves out of `runtime.json`; per-agent `COMPACT.md` for custom compaction](d38-sessioncompactpct-moves-out-of-runtime) | `compaction` | **completed** |  |
| [D39: Line counts on auto-captured scratchpad output and `list_scratchpads`](d39-line-counts-on-auto-captured) | `scratchpad` | **completed** |  |
| [D40: `wackypub skill` drops the `--skill` flag; no-argument form lists instead of defaulting](d40-wackypub-skill-drops-the-skill) | `skills` | **completed** |  |
| [D41: `wackypub workspace` self-identifies from CWD; `trace`/`workspace snapshot`/`tag`/`push` blocked from agent context](d41-wackypub-workspace-self-identifies-from) | `a2a` | **completed** |  |
| [D42: `files-rw access` - report an agent's own granted permissions](d42-files-rw-access-report-an) | `files-rw` | **completed** |  |
| [D43: Identifying HTTP headers on every OpenAI-compatible request](d43-identifying-http-headers-on-every) | `runtime` | **completed** |  |
| [D44: Default compaction prompt moves into an embedded `COMPACT.md`; skill loads no longer get condensed; `--force` for testing](d44-default-compaction-prompt-moves-into) | `compaction` | **completed** |  |
| [D45: Compaction routes through the real runner/`llmagent` pipeline instead of a hand-built request](d45-compaction-routes-through-the-real) | `compaction` | **completed** |  |
| [D46: `<COMPACTION_NOTICE>` turn injected right after a compaction, so the continuing agent knows a discontinuity just happened](d46-compaction-notice-turn-injected-right) | `compaction` | **completed** |  |
| [D47: `wackypub agent <id> add-media` - stdin-only image attachments, resized and normalized to JPEG](d47-wackypub-agent-id-add-media) | `media` | **completed** |  |
| [D48: Binary scratchpad entries (`.dat`) - detection, clean stdin piping into `run_command`, `delete_scratchpad`](d48-binary-scratchpad-entries-dat-detection) | `scratchpad` | **completed** |  |
| [D49: Deferred-to-next-turn image reads - `get_scratchpad` on an image entry queues it instead of rejecting](d49-deferred-to-next-turn-image) | `media` | **completed** |  |
| [D50: `wackypub agent <id> repl` replaces `scripts/repl.sh`; blocked from agent context](d50-wackypub-agent-id-repl-replaces) | `cli` | **completed** |  |
| [D51: `wackyproc` - a zero-daemon background process manager, companion tool like `files-rw`](d51-wackyproc-a-zero-daemon-background) | `wackyproc` | **completed** |  |
| [D52: `run_command` gets process-group isolation and a configurable, disable-able timeout](d52-run-command-gets-process-group) | `tools` | **completed** |  |
| [D53: `run_command` no longer echoes raw call args into a tool's stdin / `WACKYPUB_TOOL_ARGS`](d53-run-command-no-longer-echoes) | `tools` | **completed** |  |
| [D54: `MergeConsecutiveUserTurns` refactored into generic `CleanSessionTurns` with dangling function response removal](d54-mergeconsecutiveuserturns-refactored-into-generic-cleansessionturns) | `session` | **completed** |  |
| [D55: `wackydiscord` — Workspace-driven Discord REPL & multi-agent channel bridge](d55-wackydiscord-workspace-driven-discord-repl) | `wackydiscord` | **completed** |  |
| [D56: `run_command`'s `args` gets an explicit, hand-written schema override - not global env var, not just `omitempty` removal](d56-run-commands-args-gets-an) | `tools` | **completed** |  |
| [D57: Deterministic tool slice ordering for prompt cache stability](d57-deterministic-tool-slice-ordering-for) | `tools` | **completed** |  |
| [D58: `wackyproc` adopts D14 recursive tool discovery & symlink resolution](d58-wackyproc-adopts-d14-recursive-tool) | `wackyproc` | **completed** |  |
| [D59: Elimination of `os.Setenv` process-global mutation for `AGENT2AGENT` / `WACKYPUB_CALL_CHAIN`](d59-elimination-of-os-setenv-process) | `a2a` | **completed** |  |
| [D60: Distinction between Cross-Agent Authorization (`WACKYPUB_ALLOWED_AGENTS`) and Deadlock Cycle Prevention (`CallChain`)](d60-distinction-between-cross-agent-authorization) | `a2a` | **completed** |  |
| [D61: `<SCRATCHPAD_EXPAND id=\"X\" />` - an output-side, `wackydiscord`-only display-expansion sentinel](d61-scratchpad-expand-id-x-an) | `wackydiscord` | **completed** |  |
| [D62: `files-rw cat <path>` - raw binary read, completing the image-read pipeline](d62-files-rw-cat-path-raw) | `files-rw` | **completed** |  |
| [D63: `get_scratchpad` size cap, mid-turn context short-circuit, and token-weighted compaction](d63-get-scratchpad-size-cap-mid) | `scratchpad` | **completed** |  |
| [D64: `wackydiscord`: Session Pruning Sync Resets & Webhook Self-Trigger Loop Prevention](d64-wackydiscord-session-pruning-sync-resets) | `wackydiscord` | **completed** |  |
| [D65: Self-driving \"director\" bootstrap container](d65-self-driving-director-bootstrap-container) | `ops` | **completed** |  |
| [D66: One master container - retire the `main`/`sub1`/`sub2` demo, streamline the quick start, scoped `sudo` for the director](d66-one-master-container-retire-the) | `ops` | **completed** |  |
| [D67: `docs/SWARM_TESTING.md` reconciled with D66's single container - privilege level becomes an explicit test parameter (\"access bands\")](d67-docs-swarm-testing-md-reconciled) | `ops` | **completed** |  |
| [D68: Real-usage-based compaction (post-turn + mid-turn), configurable trigger overhead, `compact` CLI always forces](d68-real-usage-based-compaction-post) | `compaction` | **completed** |  |
| [D69: Turn generation becomes iterator-first (`iter.Seq2[string, error]`) - fixes silently-dropped multi-part text, adds real streaming to CLI and `wackydiscord`](d69-turn-generation-becomes-iterator-first) | `session` | **completed** |  |
| [D70: Deferred scratchpad-image queueing surfaces its own failures instead of silently swallowing them](d70-deferred-scratchpad-image-queueing-surfaces) | `media` | **completed** |  |
| [D71: `files-rw write` refuses empty stdin content unless `--allow-empty` is passed](d71-files-rw-write-refuses-empty) | `files-rw` | **completed** |  |
| [D72: Skill reference files and bundled scripts - `load_skill_extra`, `list_skill_extra`, `run_skill_script`](d72-skill-reference-files-and-bundled) | `skills` | **completed** |  |
| [D73: A second git commit right after `MEMORY.md` is updated during compaction, before `session.jsonl` is pruned](d73-a-second-git-commit-right) | `compaction` | **completed** |  |
| [D74: Bundled `openrouter-auto` becomes the default `runtime.json` when an agent has none](d74-bundled-openrouter-auto-becomes-the) | `runtime` | **completed** |  |
| [D75: `AppendSessionContent` heals a missing trailing newline before appending](d75-appendsessioncontent-heals-a-missing-trailing) | `session` | **completed** |  |
| [D76: A per-channel mutex in `wackydiscord` serializes `ChannelBinding` mutations across `HandleMessageCreate`/`autoFillUnsyncedTurns`/`SyncAgentToChannels`](d76-a-per-channel-mutex-in) | `wackydiscord` | **completed** |  |
| [D77: Mid-turn short-circuit no longer forces an immediate compaction pass on the turn it just interrupted](d77-mid-turn-short-circuit-no) | `compaction` | **completed** |  |
| [D78: `wackyproc wait` can target a process ID and ignores processes already terminal when the call began](d78-wackyproc-wait-can-target-a) | `wackyproc` | **completed** |  |
| [D79: `wackyproc` disposes of process records by consumption order, never by wall clock](d79-wackyproc-disposes-of-process-records) | `wackyproc` | **completed** |  |
| [D80: `run_command` preserves captured output when a tool fails, and never macro-expands captured output](d80-run-command-preserves-captured-output) | `scratchpad` | **completed** |  |
| [D81: Scratchpad entry ids are validated before they are ever used as a path](d81-scratchpad-entry-ids-are-validated) | `scratchpad` | **completed** |  |
| [D82: `wackyproc peek` reads process output without consuming it](d82-wackyproc-peek-reads-process-output) | `wackyproc` | **completed** | `wackyproc get <id>` is the only way to inspect a process record's captured output, and under D79's consumption-order disposal,... |
| [D83: `wackypub agent compact` accepts an alternate COMPACT.md](d83-wackypub-agent-compact-accepts-an) | `compaction` | **completed** | `CheckAndCompactSession` (`compaction.go:176`) loads compaction config internally via `LoadCompactConfig(agentDir)` (`compactio... |
| [D84: `wackypub agent compact` accepts a runtime override to target a smaller model](d84-wackypub-agent-compact-accepts-a) | `compaction` | **completed** | Compacting a session normally run on a large-context model down to a summary sized and priced for a smaller model, without chan... |
| [D85: cancellable turns via context at the SDK level, used by the CLI and wackydiscord `/stop`](d85-cancellable-turns-via-context-at) | `session` | **completed** | Nothing can cancel an in-flight agent generation. The SDK turn entry points already take a `context.Context` (`GenerateTurnStre... |
| [D86: `files-rw` gains a `symlink` command and `list` shows symlinks](d86-files-rw-gains-a-symlink) | `files-rw` | **completed** | Agent workspaces are built on symlinks (runtime.json -> ../runtimes/<name>.json, symlinked tools/ and skills/), but the primary... |
| [D87: Run-parts hook scripts on user-message transform env and turn text (date, RAG)](d87-run-parts-hook-scripts-on) | `hooks` | **completed** | No operator extension point between "user message arrives" and "model request is built." Anything dynamic must be hand-edited b... |
| [D88: Unified auto-continuation turns for deferred images and post-compaction resume; lifecycle and cold-start compaction](d88-auto-continuation-turns) | `session` | **completed** | Two separate mechanisms in WackyPub currently stall out waiting for an unnecessary human user prompt: 1. **Deferred image queue... |
| [D89: wackydiscord renders verbose output from the session.jsonl watch (single source of truth)](d89-session-watch-rendering) | `wackydiscord` | **completed** | Verbose mode in `wackydiscord` appends tool calls after the turn ended instead of interleaving them as they happen; the push-ba... |
| [D90: Macro expansion only fires for entries that exist; literal otherwise (escape hatch for authoring)](d90-macro-expansion-only-fires-for) | `scratchpad` | **completed** | D80 stopped expanding captured tool output on ingest, but `run_command` still expands macro-reference tags the AGENT authored i... |
| [D91: Safe @ file-include macro expansion with workspace containment, boundary preservation, and stack-scoped cycles](d91-at-macro-include-mangling) | `runtime` | **completed** | `ExpandMacros` in `pkg/agent/macro.go` matches `@([a-zA-Z0-9_\-./]+)` to include referenced workspace files during `RenderAgent... |
| [D92: Explicit mkdir command in files-rw with ACL gating and parent directory creation](d92-files-rw-mkdir) | `files-rw` | **completed** | `files-rw` creates parent directories implicitly when writing a file (`os.MkdirAll` in `WriteFile`), but has no explicit `mkdir... |
| [D93: Session context inspection CLI command and SDK method](d93-session-context-inspection) | `cli` | **completed** | There is currently no way for an operator or an agent to determine how full an agent's context window is without manually readi... |
| [D94: Workspace root snapshot commits route cleanly to root git repo](d94-workspace-snapshot-commit) | `workspace` | **completed** | In Decision D35, `CreateWorkspaceSnapshot` was designed to snapshot the workspace manifest and root files by calling `CommitWor... |
| [D95: wackydiscord supports non-image file attachments via text inclusion and scratchpad](d95-discord-non-image-attachments) | `wackydiscord` | **completed** | `wackydiscord` currently only processes attachments that pass image MIME validation (`image/*`). Non-image files (.txt, .py, .g... |
| [D96: wackyproc wait rejects negative timeouts with an explicit validation error](d96-negative-wait-timeout-validation) | `wackyproc` | **completed** | tools/wackyproc wait -5` fails inside pflag with the misleading message `Error: unknown shorthand flag: 5 in -5`. The user aske... |
| [D97: wackyproc persists CRASHED state in a dedicated crash marker file](d97-crashed-status-persistence) | `wackyproc` | **completed** | `CheckLiveness` (liveness.go:60-69) reads the on-disk `exit_code` file before any crash logic and reports any non-zero value as... |
| [D98: bundled wackyproc skill documents both wait modes and terminal-invisibility contract](d98-bundled-skill-doc-wait-modes) | `wackyproc` | **completed** | The bundled always_load skill (tools/wackyproc/skills/wackyproc/SKILL.md) still teaches only bare wait <seconds>. D78 added `wa... |
| [D99: always_load skills render their description in the SKILL block](d99-autoloaded-skill-descriptions) | `skills` | **completed** | RenderAutoloadedSkills (pkg/agent/skill.go) renders always-loaded skills as `<SKILL name="X">body</SKILL>` - name and body only... |
| [D100: examples/ holds example hooks; a2a-announce-self becomes a hook instead of an always_load skill](d100-examples-dir-and-a2a-announce-hook) | `repo-layout` | **completed** | 1. The repo-root hooks/on-user-message/ directory (00-date) is example content living where real workspace hooks belong. 2. The... |
| [D101: bail-turn size guards - persist cap, retry breaker, error transparency, seed clamp](d101-bail-turn-size-guards) | `continuation` | **completed** |  |
| [D102: wackydiscord interaction allowlist (/claim + /unclaim)](d102-wackydiscord-interaction-allowlist) | `architecture` | **completed** |  |
| [D104: Delete unused FolderAgent.RunWithRunner method](d104-cleanup-unused-runwithrunner) | `continuation` | **completed** |  |
| [D105: Document AGENTS.md state-injection gotcha in skill pack or examples/](d105-document-agentsmd-state-injection-gotcha) | `continuation` | **completed** |  |
| [D106: Update wackypub-a2a skill to prefer tool-linked wackypub over wackyproc-wrapped bash](d106-a2a-skill-prefer-tool-linked-wackypub) | `continuation` | **completed** |  |
| [D107: Rename wackyproc and create an embedded skill if we keep it as a separate binary](d107-wackyproc-rename-and-skill) | `continuation` | **completed** |  |
| [D112: Protobuf Service Implementation Replaces the SDK Facade; CLI Becomes an In-Process Client](d112-protobuf-service-implementation-replaces-the) | `architecture` | **completed** |  |
| [D116: REMOTE_MANIFEST dispatch layer for wackypub agent backends](d116-remote-manifest-dispatch-layer-for-wackypub-agent-backends) | `architecture` | **completed** |  |
| [D117: wackyacp — producer-side ACP bridge binary](d117-wackyacp-producer-side-acp-bridge-binary) | `architecture` | **completed** |  |
| [D118: session watch protocol — seq-stamped event stream over the shared log, no daemon](d118-session-watch-protocol-seq-cursors) | `session` | **completed** |  |
| [D119: wackydiscord over a stdio boundary — per-call spawn, bot-local state, seq cursor](d119-wackydiscord-stdio-boundary-per-call-spawn) | `wackydiscord` | **completed** |  |
| [D120: SessionTurn.content_json delivers genai.Content 1:1 over the protocol](d120-sessionturn-content-json-1to1) | `architecture` | **completed** |  |
| [D121: Keep downstream things downstream - the wackypub protocol is the contract, wackypub is its reference implementation](d121-keep-downstream-things-downstream) | `architecture` | **completed** |  |
| [D123: wackyproc stays zero-daemon - rearm is explicit, no auto-rearm, no restart policy](d123-wackyproc-rearm-is-explicit-no-restart-policy) | `wackyproc` | **completed** |  |
| [D124: nothing specific to our workspace goes into any repo](d124-nothing-workspace-specific-in-repos) | `architecture` | **completed** |  |
