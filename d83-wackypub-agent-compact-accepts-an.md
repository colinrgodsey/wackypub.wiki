# D83: `wackypub agent compact` accepts an alternate COMPACT.md

- **Area:** `compaction`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/compaction/d83-wackypub-agent-compact-accepts-an.md`

---

Implemented in `pkg/agent/compaction.go` (`CheckAndCompactSession` trailing `cfgOverride *CompactConfig`), `pkg/agent/sdk.go` (`CompactSessionWithConfig`), and `cmd/agent.go` (`--md-file` on `agentCompactCmd`, parsed via `ParseCompactConfig` before agent resolution). Commit `fada78a`.

**Problem.** `CheckAndCompactSession` (`compaction.go:176`) loads compaction config internally via `LoadCompactConfig(agentDir)` (`compaction.go:186`), always from `<agentDir>/COMPACT.md`. A one-off compaction with a different recipe (different compact-pct, different frontmatter, different body directives) currently requires mutating the agent's real COMPACT.md, then restoring it.

**Fix.** Thread an optional `*CompactConfig` override through `CheckAndCompactSession` and `AgentSDK.CompactSession`; when present, it replaces the internal load. The CLI gets `--md-file <path>` on `agentCompactCmd` (`cmd/agent.go:382`), which parses the given file through the existing `ParseCompactConfig` and passes it down. The agent's own COMPACT.md is never written. Independent of `--runtime` (D84); both flags may be supplied together.

**Rejected.** Writing a temporary COMPACT.md into the agent dir and restoring it, because it races with a concurrent compaction and risks leaving the file mutated on error.
