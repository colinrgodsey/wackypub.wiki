# D1: `session.jsonl` stores `genai.Content` directly

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d01-session-jsonl-stores-genai-content.md`

---

Each line is a serialized `google.golang.org/genai.Content`
(`{"role": "user"|"model", "parts": [...]}`), not a custom
`{role, content, timestamp}` struct.

**Why**: `genai.Content` already has JSON serialization, already supports
multi-part messages (text, thinking, and eventually images/audio), and is
the type every ADK model adapter natively produces and consumes. A custom
struct would mean writing a lossy conversion in both directions, and losing
information (like reasoning parts) on every round-trip through storage.
