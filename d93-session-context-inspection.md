# D93: Session context inspection CLI command and SDK method

- **Area:** `cli`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/cli/d93-session-context-inspection.md`

---

**Status.** Completed (Merged in 7efbce1 (PR #9)) (Workshopped 2026-09-04 by Claude Opus and Dranbo). Touches `cmd/agent.go`, `pkg/agent/sdk.go`, `pkg/agent/session_store.go`, `pkg/agent/agent_folder.go`.

**Problem.**
There is currently no way for an operator or an agent to determine how full an agent's context window is without manually reading `session.jsonl` and calculating token estimates.
Furthermore, real provider token counts (`LastPromptTokens`, `LastCandidatesTokens`, `LastTotalTokens`) live only in-memory on `TurnUsageTracker` and are permanently 0 when queried from fresh CLI subprocesses or cold starts.

**Fix.**
1. **Turn Usage Persistence (`<agentDir>/.last_usage.json`):**
   - At the conclusion of every model turn, serialize `UsageMetadata` to `<agentDir>/.last_usage.json`:
     ```json
     {
       "prompt_tokens": 142350,
       "candidates_tokens": 3930,
       "total_tokens": 146280,
       "timestamp": "2026-09-05T02:00:00Z"
     }
     ```
   - *Dual Benefit:* Closes D88's cold-start estimation gap by providing real provider tokens to the emergency compaction valve before call 1, while powering D93's reporting across separate subprocesses.
2. **Honest Footprint Estimation:**
   - Report `estimated_total_tokens = EstimateTokens(turns) + EstimateTokens(renderedSystemPrompt) + toolSchemaTokens`, preventing operators from being misled by session-turns-only undercounts.
   - Report `memory_estimated_tokens` for `MEMORY.md`.
3. **SDK Interface & CLI Command:**
   - `AgentSDK.InspectSessionContext(agentID string) (*SessionContextReport, error)`
   - `wackypub agent <agent_id> context [--json]` displaying context limit, compaction threshold, estimated tokens, memory footprint, and last call provider counts.


## Round 2 Final Sign-Off Amendments (agy & Claude Opus)
1. **Compaction Invalidation of `.last_usage.json`:** When session compaction executes (in D88), it writes `{"compacted": true, "timestamp": "..."}` or clears `.last_usage.json` so cold-start emergency valves never read stale pre-compaction usage and trigger false-positive compactions.
2. **Atomic Sidecar Writes:** `.last_usage.json` is written via temporary file + atomic `os.Rename` under session lock to prevent partial-read corruption.
3. **Total Request Footprint:** `estimated_total_tokens` includes `EstimateTokens(turns) + EstimateTokens(renderedPrompt) + toolSchemaTokens`, and reports `memory_estimated_tokens`.
