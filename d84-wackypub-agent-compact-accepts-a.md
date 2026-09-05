# D84: `wackypub agent compact` accepts a runtime override to target a smaller model

- **Area:** `compaction`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/compaction/d84-wackypub-agent-compact-accepts-a.md`

---

Implemented in `pkg/agent/runtime.go` (`LoadRuntimeConfigFile`, `NewModelForRuntime` extracted from the live load path) and `pkg/agent/sdk.go` (`CompactSessionOptions`, `CompactSessionWithOptions` building the no-tools disposable agent; `CompactSession`/`CompactSessionWithConfig` delegate), with `--runtime` on `cmd/agent.go`'s `agentCompactCmd`. Commit `9dd2a19`.

**Problem.** Compacting a session normally run on a large-context model down to a summary sized and priced for a smaller model, without changing the agent's live runtime.json. The naive reading is that `CheckAndCompactSession`'s `runtimeCfg` parameter controls this; it does only the threshold and token-estimate math (`ContextWindow`, `PreserveThinking` at `compaction.go:191-218`). The model that actually writes the compaction summary is the `model.LLM` baked into the `adkAgent` at load time from the agent's own runtime.json, so swapping only `runtimeCfg` changes the math but not the summarizer.

**Fix.** `--runtime <path.json>` on `agentCompactCmd` builds a second, disposable `agent.Agent` from the override via `BuildADKAgentWithConfig` (same rendered system instruction, no tools, since compaction's disposable session never invokes tools per D45) and passes both that agent and its `RuntimeConfig` into `CheckAndCompactSession` in place of the live ones. Touches `AgentSDK.CompactSession` (`sdk.go:404`) or a new sibling method, plus `cmd/agent.go`. Independent of `--md-file` (D83); both may be given together.

**Rejected.** Swapping only `runtimeCfg`, which changes thresholds but leaves the summarizer on the expensive model; and mutating the agent's runtime.json for the run then restoring it, the same race/leave-mutated risk rejected in D83.
