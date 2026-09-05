# D44: Default compaction prompt moves into an embedded `COMPACT.md`; skill loads no longer get condensed; `--force` for testing

- **Area:** `compaction`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/compaction/d44-default-compaction-prompt-moves-into.md`

---

Implemented in `pkg/agent/compaction.go`, `pkg/agent/default_compact.md`, `pkg/agent/sdk.go`, `pkg/agent/agent_folder.go`, and `cmd/agent.go`. Verified live end-to-end against a real mock LLM backend - default embedded prompt (including the new SKILL LOADS guideline) genuinely reaches the model, --force correctly bypasses the threshold check and a plain compact still no-ops without it.

**The hardcoded `CompactionDirectivePrompt` Go constant moves into a real `COMPACT.md`, embedded into the binary, parsed through the exact same code path a user's own `<agentDir>/COMPACT.md` already goes through.** `LoadCompactConfig`'s parsing logic gets factored into a shared `ParseCompactConfig(content string)` (mirrors D40's `ParseSkillFile`/`ParseSkillContent` split) - used for both an on-disk `COMPACT.md` and the embedded default, so there's exactly one parser, not one for real files and a second implicit one baked into Go constants.

**Canonical file location corrected in D45** (see below) to `examples/COMPACT.md`, embedded from `main.go` like the two skills, rather than the `pkg/agent/default_compact.md` + symlink arrangement this decision originally shipped.

**New guideline in the prompt: don't condense loaded skills.** Resolves the previously-open "How compaction should treat loaded skills" TODO - the memory addendum notes that a skill was loaded and that its content wasn't preserved (reload via `load_skill` if still needed) rather than trying to summarize what the skill actually said. Matches how compaction already treats everything else as re-derivable rather than something worth spending addendum space on.

**`wackypub agent compact --force`**: `CheckAndCompactSession` gains a `force bool` parameter that skips the `contextWindow`/token-estimate gate checks (still refuses on a genuinely empty session - forcing compaction with nothing to compact isn't a testing use case, it's a no-op either way). Threaded through `AgentSDK.CompactSession(ctx, agentID, force)`. The automatic pre-generation call site (`GenerateTurn` in `agent_folder.go`) always passes `force=false` - only the manual CLI/SDK path can force it. For testing COMPACT.md changes without needing to actually blow past a real context window first.

**Why**: closes a real TODO (skill-load condensation), removes a Go-constant/on-disk-format split that had no reason to exist once `COMPACT.md`'s shape already existed, and `--force` turns "does my custom compaction prompt actually work" from "wait until a session grows huge enough" into a one-command check.
