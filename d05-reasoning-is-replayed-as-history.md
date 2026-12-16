# D5: Reasoning is replayed as history by default (native egress), never stripped

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d05-reasoning-is-replayed-as-history.md`

---

The OpenAI adapter's default (`reasoningEgress: "native"`, or field left
unset) sends captured reasoning back to the provider as its own field on the
next request, rather than omitting it or merging it into `content`.

**Why**: several providers *require* this. DeepSeek V4 in thinking mode
returns a 400 if `reasoning_content` is missing from a prior assistant
message once thinking mode has been used in the conversation. Kimi K2
Thinking expects prior reasoning resent to continue its chain of thought
across tool calls. Dropping reasoning by default (an earlier, mistaken
assumption) breaks both outright; Qwen3 is the only tested provider that
ignores replayed reasoning by default, and ignoring extra data is harmless.

Manual override (2026-12-13): `wackypub agent <agent_id> strip-thinking` removes reasoning from a single session on operator demand (e.g. a session whose thinking has looped). D5's default is unchanged - reasoning is still replayed and never auto-stripped. Operators who strip a session accept the provider risk this decision exists to prevent (DeepSeek V4 thinking, Kimi K2). See tasks/wackypub/strip-thinking-from-session.
