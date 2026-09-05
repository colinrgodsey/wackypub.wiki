# D2: The system prompt is folded into the first user turn, not sent as a `system`-role message

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d02-the-system-prompt-is-folded.md`

---

`FolderAgent.GenerateTurn` and `CheckAndCompactSession` both build a single
first turn combining the rendered `AGENTS.md` system prompt and the
`<PERSISTENT_MEMORY>` block, sent with `role: "user"`. `LLMRequest.Config`
never sets `SystemInstruction`.

**Why**: some local-model chat templates (llama.cpp-served Gemma, in
particular) mishandle or reject a `system`-role turn. An earlier version of
this code had a `systemRole` config knob (`"system"`/`"developer"`/`"user"`)
to make this configurable per-agent. That knob was removed: folding the
system prompt into the first user turn works uniformly across every backend
tested so far, and the configurability wasn't buying anything a fixed
behavior didn't already cover.

**Consequence**: `llmagent.Config.Instruction` (set in `BuildADKAgent`) is
never read by the primary generation path - it only matters for the
alternate `RunWithRunner` path. Don't assume setting `Instruction` affects
`generate`/`prompt` output.
