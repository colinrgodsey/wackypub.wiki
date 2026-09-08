# D101: bail-turn size guards - persist cap, retry breaker, error transparency, seed clamp

- **Area:** `continuation`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d101-bail-turn-size-guards.md`

---

## Status
Completed. P0 merged (PR #13, c444b2a); P1 merged (PR #14, 15b58ed) after dual-APPROVE review loop (agy + rusty, one fix pass). P2 items optional/deferred - tracked in the incident task as backlog candidates. (design workshop 2026-09-06: agy + claude-opus proposals, mutual cross-review, converged recommendation). Canonical incident record: tasks/wackypub/bailed-continuation-turns-persist-megabyte-scale-raw-output (includes both proposals, both cross-reviews, and research appendices with file:line citations).

## Problem
A degenerate model turn (411 identical DSML tool-call attempts, 1.55M chars) was persisted raw into session.jsonl at the D88 continuation bail; the 1MB scanner cap then made the agent permanently unreadable, and the compaction failure that should have surfaced the problem was swallowed ("no reduction").

## Converged recommendation (both reviewers, no unresolved conflicts)
Key correction: the circuit breaker does NOT prevent this incident - the 1.7MB persist was ONE model completion. The persist-time cap is the load-bearing fix.

### P0 - ship now
1. **Error transparency** (agent_folder.go): unswallow the four yield/error sites (incl. lines 1293 and 1323); emit explicit per-cause warnings for ReadSessionTurns errors, compaction failures, and abort reasons.
2. **Persist-time size cap in AppendSessionContent** (session_store.go:62): TEXT parts over ~256KB truncated to head(8KB) + banner(original size) + tail(8KB); ~512KB hard cap on whole marshaled Content; structured/binary parts left to the existing D48 path. Makes the brick physically impossible.

### P1 - next
3. **Egress cap in AfterModelCallback** (adk_agent.go:150): byte-length cap only, rune-safe, no regex-collapse. GATE RESOLVED (2026-09-06 workshop, see incident task): ADK base_flow.go:811 swaps in a non-nil callback response; wackypub uses non-streaming generate so the response arrives as one aggregated non-partial event - per-event cap in the existing callback is sufficient. UsageMetadata captured first from provider real counts, never recomputed.
4. **Consecutive-identical-FAILURE breaker** (adk_agent.go:165): K=3 for identical failing calls, K=1 fast-abort for schema-validation errors (detect missing properties/required in the FunctionResponse error snippet); detection in the callback, not executeTool.
5. **Pre-compaction seed cap** (CheckAndCompactSession): seeded tokens never exceed ~50% of ContextWindow; stub oversized historical turns (verify exact symbol names first).

### P2 - defense in depth (optional)
6. Inline tool-arg cap at the existing MaxExpandedArgBytes site (did not catch this incident; useful for parse-succeeds-but-huge).
7. Rolling-window dedup - deferred until an oscillating A->B->A loop is observed.

### Explicitly dropped
AfterModelCallback mutation as primary fix; .dat scratchpad spillover; bail-time disk rewriting; inline arg caps as primary.

## Acceptance
- P0.2: a >256KB text part cannot be persisted as-is (test with 1.5MB line); head/tail/banner present.
- P0.1: a scanner failure surfaces in stderr as its own cause, not "no reduction".
- P1.4: K consecutive identical failing calls abort the turn with a synthetic response.
- P1.5: compaction seed never exceeds the clamp.
- All: go test -race green; no regression in D88 continuation tests.
