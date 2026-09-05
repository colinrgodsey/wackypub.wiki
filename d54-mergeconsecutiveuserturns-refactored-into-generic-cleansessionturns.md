# D54: `MergeConsecutiveUserTurns` refactored into generic `CleanSessionTurns` with dangling function response removal

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d54-mergeconsecutiveuserturns-refactored-into-generic-cleansessionturns.md`

---

Implemented in `pkg/agent/session_store.go`.

**Why**: Backends across the board (Anthropic, OpenAI, OpenRouter, Google Gemini) enforce strict role and tool invocation invariants on multi-turn history. If a `FunctionResponse` (or `tool_result` block) appears without a matching `FunctionCall` (`tool_use` / `tool_call_id`) in the immediately preceding assistant message, providers reject the request with a hard 400 Bad Request error. Such dangling responses naturally accumulate in real-world use:
1. **Compaction boundary truncation**: Compacting the oldest turns can slice a session between a `model` turn's `FunctionCall` and the subsequent `user` turn's `FunctionResponse`, leaving an orphaned response at the start of surviving history.
2. **Crashed / interrupted runs**: Partial tool turns or manual session file edits can orphan tool responses.

**Pipeline Structure**: `CleanSessionTurns(contents []*genai.Content) []*genai.Content` replaces and extends `MergeConsecutiveUserTurns`:
1. **Dangling `FunctionResponse` Stripping**: Iterates through each turn. Any `FunctionResponse` part is checked against the immediately preceding kept turn. If the previous turn is not a `model` turn or does not have a matching, unconsumed `FunctionCall` (matched by `ID` if set, otherwise by `Name`), the `FunctionResponse` is stripped. Mixed turns (e.g. text + dangling tool response) have only the dangling response removed.
2. **Empty Turn Pruning**: If stripping dangling responses leaves a turn with 0 parts, the entire turn is dropped.
3. **Consecutive User Turn Merging**: Collapses runs of consecutive `user` turns into single `user` turns, preserving part order (text, blobs/images, and valid tool responses). Pruning an empty turn between two user turns allows them to merge cleanly.
4. **Backwards Compatibility**: `MergeConsecutiveUserTurns` is retained as a thin wrapper delegating to `CleanSessionTurns`.
