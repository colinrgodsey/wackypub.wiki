# D3: The OpenAI adapter is `achetronic/adk-utils-go` (upstream tracking)

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d03-the-openai-adapter-is-achetronic.md`

---

`pkg/agent/openai_model.go` wraps `achetronic/adk-utils-go`'s `genai/openai`
package (which wraps the official `openai-go/v3` SDK).

**Why**: a hand-rolled HTTP client adapter previously lived directly in this
repo. It worked, but only covered plain-text `content`/`reasoning_content`
and had to be extended by hand for every new provider quirk (tool calls,
images, OpenRouter's block format, etc.). Switching to the official SDK via
`adk-utils-go` gets that coverage for free. Upstream `achetronic/adk-utils-go`
incorporated dialect-based reasoning handling (`Dialect` interface, OpenRouter, DeepSeek, TextDialect) in commit `1f0a646bcdfd07ad5f09363d6cbca3b5c58bd764`, allowing `go.mod` to track upstream directly without a fork `replace` directive.
