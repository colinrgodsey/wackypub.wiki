# D88: Unified auto-continuation turns for deferred images and post-compaction resume; lifecycle and cold-start compaction

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d88-auto-continuation-turns.md`

---

**Status.** Completed (Merged in 7983cd4 (PR #6) & wackydiscord a983212 (PR #1)) (Workshopped 2026-09-04 by Dranbo, Claude Opus, and agy Gemini). Touches `pkg/agent/agent_folder.go`, `pkg/agent/adk_agent.go`, `pkg/agent/compaction.go`, `pkg/agent/sdk.go`, `tools/wackydiscord`.

**Problem.**
Two separate mechanisms in WackyPub currently stall out waiting for an unnecessary human user prompt:
1. **Deferred image queueing (D49/D70)**: When an agent calls `get_scratchpad` on an image, the tool returns `deferred: true`. The harness queues the image and post-turn appends a new user turn with `<IMAGE>` to `session.jsonl`. However, the harness then immediately halts. The agent cannot inspect or analyze the image until a human manually types a follow-up message to trigger the next turn.
2. **Mid-turn context bail (D68/D77)**: When an agent's tool loop crosses the context budget threshold, `BeforeModelCallbacks` intercepts the call, sets `StoppedEarlyForCompaction = true`, and returns a synthetic stopping message. D77 skipped post-turn compaction to avoid compacting an unresolved task at the interruption point. The turn halts and waits for the human to send "continue".
3. **Pre-turn compaction estimator gap**: When the human sends "continue", the subsequent turn attempts unforced pre-turn compaction. However, pre-turn compaction has no provider token usage yet, so it falls back to `EstimateTokens(turns)` (a naive ~4 chars/token heuristic ignoring system instructions, tool schemas, and BPE inflation). The estimate frequently falls below threshold, skips compaction, and re-trips the bail or fails with context length errors.
4. **Cold-start vulnerability**: Deleting pre-turn compaction entirely would leave cold-started sessions (from external edits or lowered context budgets) vulnerable to immediate HTTP 400 Context Length Exceeded errors on their very first call before any post-turn check can run.

**Fix.**
A unified multi-turn lifecycle overhaul:

1. **Compaction Engine Rules**:
   - **Runtime compaction is strictly post-turn**: Driven by real provider token counts (`UsageMetadata`) from the LLM response.
     - When a turn completes normally and real tokens $\ge$ threshold, compact post-turn.
     - When a turn bails mid-turn (`StoppedEarlyForCompaction = true`), post-turn compaction executes immediately in the turn's cleanup block using the real `LastPromptTokens` that triggered the bail (superseding D77's skip).
     - *Fail-safe abort*: If a mid-turn bail occurs but compaction fails or produces no reduction, auto-continuation aborts with an incomplete status rather than re-tripping the context budget in an infinite loop.
   - **Emergency Cold-Start Pre-Turn Guard**: Retain a pre-turn check in `GenerateTurnStream` *only* as a defensive valve before call 1 for uncompacted cold-start sessions. When `EstimateTokens(turns) >= threshold`, it calls `CheckAndCompactSession(..., force: true)` so it forcefully shrinks the oversized session rather than undercounting and no-oping.

2. **Sequential Turn Loop (No Defer Trap)**:
   - Inside `GenerateTurnStream`, turn execution runs in an explicit loop (`for continuationCount <= maxContinuations`).
   - Post-turn actions (compaction, image injection, workspace commits) run **sequentially per turn iteration**, NOT in an outer Go `defer` (which fails to run between continuation turns in an iterator).
   - `fa.UsageTracker.Reset()` runs at the start of each iteration so continuations do not inherit stale call counts or flags.
   - Each continuation turn instantiates a fresh `runner.New` so it re-reads clean, freshly-compacted disk state from `FileSessionService`.
   - `CommitWorkspaceEvent` is emitted per turn boundary (`"assistant"`, `"user"`) so causal swarm tracing (`wackypub trace`, D35/D36) reflects accurate history.
   - The session lock (`AcquireSessionLock`) and cancellation context (`turnCtx`, D85) are held continuously across the entire multi-turn stream.

3. **Generic Auto-Continuation Pattern (`needsContinuation`)**:
   At the end of each turn iteration, evaluate:
   - **`ContinuationDeferredImage`**: An image was deferred. The `<IMAGE>` user turn is appended to `session.jsonl`; the harness immediately triggers the continuation turn to analyze the image.
   - **`ContinuationCompactedBail`**: A mid-turn bail occurred and post-turn compaction completed. The harness appends an imperative sentinel user turn:
     `<CONTINUATION reason="post-compaction">Session context was compacted. Resume and complete your task from where you left off, referencing any updated persistent memory.</CONTINUATION>`
     and immediately triggers the continuation turn. The sentinel is compaction-eligible (archived on subsequent passes).
   - **Coincidence Ordering (Image + Bail in same turn)**:
     If both conditions occur in the same turn:
     1. Post-turn compaction runs **first** on the text/tool results to free headroom.
     2. The deferred `<IMAGE>` user turn is appended **second**.
     3. Exactly **one** continuation is triggered (`ContinuationDeferredImage`), allowing the image turn to drive the resumption with maximum context headroom (no redundant compaction marker).
   - *Image Re-inflation Edge Case*: If an image blob re-inflates context past budget on the continuation turn, the continuation bails and reports an explicit incomplete status rather than looping.

4. **Prompt & Memory Freshness**:
   - If post-turn compaction rewrote `MEMORY.md`, the continuation turn re-renders the system prompt before building the runner so the model sees updated memory immediately.

5. **Guards & Client Continuity**:
   - **Budget Guard**: `MaxAutoContinuations = 2` for standard sessions. For A2A-context turns (`A2AMeta != nil`), `MaxAutoContinuations = 1` to prevent caller turn timeouts. Resets on every external user message.
   - **Stream Continuity**: Output chunks stream seamlessly through `iter.Seq2[string, error]`. Callers (CLI, wackydiscord, A2A) experience a continuous response.
   - **Wackydiscord**: Update verbose tool diffing to use content-hash matching (`DiffUnsyncedTurns`) rather than raw array index offsets that break across mid-stream compactions.

**Rejected.**
- Deleting pre-turn compaction entirely without a cold-start safety valve (risks unrecoverable session wedges).
- Relying on outer Go `defer` across continuation iterations (execution order bug).
- Passive continuation prompts ("resuming...") that cause conversational amnesia.
- Competing multiple user turns appended for simultaneous image + compaction events.
