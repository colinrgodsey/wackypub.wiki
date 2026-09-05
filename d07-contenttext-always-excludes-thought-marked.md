# D7: `ContentText` always excludes `Thought`-marked parts

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d07-contenttext-always-excludes-thought-marked.md`

---

The helper used for the CLI's printed/returned response and for
`MEMORY.md` addenda strips `Thought` parts before joining text; full
`genai.Content` (with `Thought` parts intact) is what gets persisted to
`session.jsonl`.

**Why**: reasoning is internal monologue, not something the character said
out loud. Showing it as if it were dialogue, or letting it leak into a
compacted memory summary, breaks the fiction and pollutes memory with
scratch reasoning instead of actual events/decisions.
