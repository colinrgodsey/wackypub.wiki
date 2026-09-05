# D57: Deterministic tool slice ordering for prompt cache stability

- **Area:** `tools`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/tools/d57-deterministic-tool-slice-ordering-for.md`

---

Implemented in `pkg/agent/agent_folder.go`.

**Root cause**: In `LoadFolderAgent`, ADK tools were extracted from `adkToolsMap` (a `map[string]tool.Tool`) via `for _, t := range adkToolsMap { toolsList = append(toolsList, t) }`. Because Go map iteration order is randomized by the Go runtime on every execution, `toolsList` was shuffled into a pseudo-random order on every turn generation. This caused Google ADK and downstream LLM wire adapters (OpenAI, Anthropic, OpenRouter, Gemini) to emit the `tools: [...]` schema array in an arbitrary order from turn to turn, completely invalidating the prompt cache prefix on every single request.

**Fix**:
1. Sort `toolsList` deterministically by tool name (`sort.Slice(toolsList, func(i, j int) bool { return toolsList[i].Name() < toolsList[j].Name() })`) before passing to `BuildADKAgentWithConfig`.
2. Ensure `BuildFolderAgentTools` and all prompt/tool assembly paths remain 100% deterministic.
3. Regression test asserting that repeated calls to `LoadFolderAgent` produce identical, stably-sorted tool lists and request tool declarations.

**Why**: Fixes a critical prompt-caching regression where multi-turn agent sessions suffered ~0% prompt cache hit rates due to shuffled tool schemas, restoring full prefix prompt caching across all supported LLM backends (OpenAI, Anthropic, DeepSeek, Minimax, OpenRouter, Gemini).
