# D6: `reasoning_details` (OpenRouter's structured block format) is captured unconditionally, replayed only when explicitly enabled and only safe with a pinned model

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d06-reasoning-details-openrouters-structured-block.md`

---

Ingest of OpenRouter's `reasoning_details` array (typed blocks, including
opaque encrypted/signed reasoning) always happens, regardless of
`supportsReasoningDetails`. Egress (replaying the array back as history) is
gated by that config flag.

**Why capture is unconditional**: so turning the flag on later still
replays what earlier turns already recorded, instead of losing history that
predates the flag.

**Why egress is gated, and why it needs a pinned model**: encrypted/signed
blocks are cryptographically tied to the exact backend endpoint that
produced them. `"model": "auto"` on OpenRouter can route a later request to
a *different* endpoint, and that endpoint can't decrypt reasoning it didn't
produce - OpenRouter returns a 404 ("Encrypted payloads can only be replayed
to the endpoint that created them"). This was hit and confirmed live, not
just inferred from docs. `supportsReasoningDetails: true` is only safe with
`model` pinned to a specific slug.

**Corollary**: `StripSignatures`/`StripSessionSignatures` exist
specifically to remove stale block metadata (never readable `Thought` text)
when an agent switches away from a backend that emitted encrypted blocks, or
between providers entirely (also covers Gemini's `ThoughtSignature` field,
confirmed live to be rejected outright when replayed to Anthropic) - see the
`strip-signatures` CLI command.
