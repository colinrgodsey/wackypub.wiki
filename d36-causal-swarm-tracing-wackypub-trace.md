# D36: Causal Swarm Tracing (`wackypub trace`)

- **Area:** `a2a`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/a2a/d36-causal-swarm-tracing-wackypub-trace.md`

---

Implemented in `pkg/agent/trace.go` and `cmd/trace.go`. Provides multi-turn, backward causal graph traversal across per-agent git repositories and correlation IDs. First pass rendered only the bare git commit message (no real turn content, at any verbosity level) - caught in review, fixed by diffing `session.jsonl` against the parent commit to isolate what each commit actually added, verified live. One known gap logged as a TODO rather than blocking: a compaction commit shrinks `session.jsonl` instead of growing it, so the count-based diff shows misleading content specifically at `compact` steps - narrow, doesn't affect hop logic or the normal turn-by-turn case.

**1. Invocation Syntax**:
- `wackypub trace [flags] <agent_id> <commit>`: Backward trace from a specific commit ref in `<agent_id>`.
- `wackypub trace [flags] <trace_id>`: Global trace matching `<trace_id>` across all workspace agent repositories.

**2. Commit Specifier Resolution**:
- Supports full 40-character SHAs, short SHA prefixes/suffixes, relative refs (`HEAD`, `HEAD~1`), branch names, and git tags (`v1.0.0`, `tag-<agent_id>`).

**3. Intra-Turn & Inter-Agent Traversal**:
- **Intra-Agent Walking**: Within an agent's repository, `trace` steps backward commit-by-commit through the agent's turn history (showing tool calls, tool responses, and intermediate sub-agent dispatches).
- **Inter-Agent Boundary Hop**: When `trace` encounters a turn origin (`user` commit) or an outgoing A2A tool call, it reads `metadata.workspace_revision` from the `AGENT2AGENT` payload and hops to the parent agent's git repository.
- **Termination**: Stops when it reaches $N$ steps (`-n 20`), a root user input, an unresolvable commit, or an external non-local workspace boundary.

**4. Verbosity Levels (`-v / --verbosity 0..4`)**:
- `0` (Minimal): Event type, `functionCall` names, user prompt text (no assistant text, no `functionResponse`).
- `1` (Compact — Default): Event type, tool names (plus `command` string for `run_command`), user text, assistant text.
- `2` (Clean Full): User, assistant, tool call, and tool response text, stripped of reasoning/thinking blocks and signatures.
- `3` (Full with Thinking): Complete content including thinking/reasoning blocks (stripped of provider signatures).
- `4` (Raw JSONL): Dumps raw `genai.Content` JSON lines and `AGENT2AGENT` payloads as-is.

**Why**: Gives swarm operators and LLM debuggers standard debugger-like step-by-step causal tracing across multi-agent execution graphs, linking failures, tool calls, and responses back to the originating prompt across isolated git commit histories.

*Note*: `skills/wackypub-ws/SKILL.md` holds a reference section for `wackypub trace` and will be updated with full command usage options upon completion of D36 implementation.
