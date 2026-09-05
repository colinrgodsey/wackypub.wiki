# D43: Identifying HTTP headers on every OpenAI-compatible request

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d43-identifying-http-headers-on-every.md`

---

Implemented in `pkg/agent/openai_model.go` and `pkg/agent/runtime.go`. Surfaced live: on OpenRouter, every request from `wackypub` showed up as "unknown" - no app name, no attribution - because nothing was ever setting the headers OpenRouter's own dashboard/rankings key off (`X-Title`, `HTTP-Referer`).

**The capability already existed one layer down and was just never wired up.** `adk-utils-go`'s `Config.HTTPOptions.Headers` (a plain `http.Header`) is already threaded through to every request via `option.WithHeaderAdd` - `pkg/agent/openai_model.go` just never populated it. No fork changes needed for the actual fix.

**Defaults**: `X-Title: WackyPub`, `HTTP-Referer: https://github.com/colinrgodsey/wackypub`, sent unconditionally on every request regardless of provider - harmless no-ops on providers that don't recognize them, and specifically what fixes "unknown" on OpenRouter. **Overridable per agent** via a new `runtime.json` field, `extraHeaders map[string]string`, mirroring the existing `extraBody` pattern exactly - a key present there replaces the default of the same name, for anyone embedding wackypub under their own product name rather than "WackyPub."

**`User-Agent` is deliberately not part of this** - tried it, confirmed live it doesn't work. `openai-go`'s own `requestconfig.getDefaultHeaders()` sets `User-Agent: OpenAI/Go <version>` on the request's header map before our options ever apply, and regardless of `adk-utils-go` using append-semantics (`WithHeaderAdd`) for every header we pass, the actual received request only ever has one `User-Agent` value - the SDK's own. Making that overridable would mean patching the `adk-utils-go` fork to use replace-semantics (`option.WithHeader`) for at least that one key, which isn't worth it for a header that isn't the one actually driving the "unknown" problem this was about.

**OpenRouter-specific headers, gated on detection, not sent unconditionally like the two above.** `X-OpenRouter-Categories` (marketplace category assignment - set to `creative-writing,personal-agent`, the two categories that apply) has no non-prefixed alias and no meaning to any other provider, so it's only sent when `isOpenRouter` (the same endpoint-substring check the existing `extraBody` reasoning-effort logic already used - hoisted to the top of `NewOpenAIModel` and shared rather than computed twice). `X-OpenRouter-Title` is also set alongside it for explicitness even though `X-Title` above already covers app naming (OpenRouter documents `X-Title` as an accepted alias for `X-OpenRouter-Title`) - redundant by design, not a mistake. Verified live for both the positive case (endpoint string containing `openrouter.ai`) and the negative case (plain endpoint, headers absent), covered by a permanent test.

**Why**: real, live-observed problem (not hypothetical), fixed by wiring up a capability that already existed rather than adding new plumbing - and the `User-Agent` dead end is recorded here specifically so nobody re-discovers the same wall from scratch later.
