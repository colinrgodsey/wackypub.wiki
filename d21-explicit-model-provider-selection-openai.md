# D21: Explicit model provider selection (`\"openai\"`, `\"gemini\"`, `\"anthropic\"`) and Anthropic ADK model adapter

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d21-explicit-model-provider-selection-openai.md`

---

Agent runtime configurations (`runtime.json`) support explicit model provider selection via a `provider` field (`"openai"` | `"gemini"` | `"anthropic"`), eliminating implicit fallback ambiguity and enabling native Anthropic Claude models via `github.com/achetronic/adk-utils-go/genai/anthropic` (resolved to the `colinrgodsey` fork - see D3).

**Provider Resolution (`runtime.json`)**:
- `"openai"` (or `"openai-compatible"`): instantiates `NewOpenAIModel` (`pkg/agent/openai_model.go`).
- `"anthropic"`: instantiates `NewAnthropicModel` (`pkg/agent/anthropic_model.go`), backed by `github.com/achetronic/adk-utils-go/genai/anthropic`.
- `"gemini"`: instantiates `CreateGeminiModel` (`pkg/agent/adk_agent.go`), backed by native `google.golang.org/adk/v2/model/gemini`.
- **Defaulting & Backwards Compatibility**: If `provider` is empty or unset, `LoadRuntimeConfig` defaults to `"openai"` if `endpoint` is set, or `"gemini"` if `endpoint` is empty.

**Anthropic Thinking Knobs**:
`RuntimeConfig` exposes native Anthropic thinking/reasoning configuration:
- `thinkingBudgetTokens`: Sets classic token budget for Anthropic thinking (`"enabled"` mode, e.g. 1024).
- `thinkingEffort`: Sets reasoning effort (`"low"`, `"medium"`, `"high"`) for adaptive thinking mode.
- `thinkingMode`: Sets thinking mode (`"enabled"`, `"adaptive"`, or empty for auto-detection).

**Why**: Explicit provider selection removes provider ambiguity and gives every LLM backend (OpenAI-compatible gateways, native Gemini ADK models, and native Anthropic Claude models) first-class runtime config support with dedicated thinking/reasoning controls.
