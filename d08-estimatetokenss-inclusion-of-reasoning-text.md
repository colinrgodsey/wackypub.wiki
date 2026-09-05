# D8: `EstimateTokens`'s inclusion of reasoning text is gated by `RuntimeConfig.PreserveThinking`, not a fixed choice

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d08-estimatetokenss-inclusion-of-reasoning-text.md`

---

**Why**: whether replayed reasoning actually counts against a model's
context budget depends on the backend. Providers that require it resent
(D5) bill for and consume context on that text every turn; providers that
ignore replayed reasoning (Qwen3-style) don't. A fixed always-count or
never-count policy would be wrong for one side or the other, so the
`preserveThinking` config flag exists to let the agent's own operator state
which behavior applies to their backend.
