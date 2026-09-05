# D10: `runtime.json`'s API key field is `apiKey`, not `api_key`

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d10-runtime-jsons-api-key-field.md`

---

**Why**: every other field in `RuntimeConfig` is camelCase
(`sessionCompactPct`, `contextWindow`, `reasoningEgress`, ...). `api_key`
was a snake_case holdover; renamed for consistency. No backward-compatible
alias was kept - this is a config file under active development, not a
public API with external consumers to avoid breaking.
