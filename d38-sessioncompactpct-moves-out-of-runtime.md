# D38: `sessionCompactPct` moves out of `runtime.json`; per-agent `COMPACT.md` for custom compaction

- **Area:** `compaction`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/compaction/d38-sessioncompactpct-moves-out-of-runtime.md`

---

Implemented in `pkg/agent/compaction.go` and `pkg/agent/runtime.go`. One real bug caught in review: the implementation's edit to `compaction_test.go` left `TestCompactionEndsOnModelTurn` with an empty `if remaining[0].Role != "user" { }` block (assertion body deleted, empty shell left behind - syntactically valid, so nothing caught it) while also deleting a separate, still-correct turn-count assertion that didn't need to change (the default compaction percentage is unchanged at 50%, just sourced from a different place). Both restored and verified passing. Real, permanent test coverage for the new behavior (`TestLoadCompactConfig_Defaults`, `TestLoadCompactConfig_CustomFrontmatterAndBody`, `TestCompactionWithCustomCompactMD`) was initially missing and added after review - all three verified: custom prompt body actually reaches the model and the default doesn't leak through, `append-only: false` genuinely replaces `MEMORY.md`, `compact-pct` overrides are honored.

**`sessionCompactPct` leaves `RuntimeConfig` entirely.** It was never a model/provider/backend-connection setting - it's a compaction-process knob, and `runtime.json` is specifically model backend config (endpoint, model, apiKey, contextWindow). Default compaction percentage becomes a fixed internal constant (50%, same value `RuntimeConfig`'s own default already was) when nothing overrides it. Existing `runtime.json` files that still set `sessionCompactPct` aren't migrated - the field is just gone from the struct, and Go's JSON unmarshal silently drops unrecognized fields, same non-migration already used for `scratchpad.json` post-D30.

**New: `<agentDir>/COMPACT.md`, optional, per-agent only** (not a workspace-root fallback like `.env`'s - deliberately simpler, one location, no dual-lookup merge logic). Same shape as `SKILL.md`: YAML frontmatter for parameters, Markdown body for the actual payload.

```yaml
---
append-only: true   # default true
compact-pct: 50      # default 50
---
<compaction directive prompt - replaces CompactionDirectivePrompt entirely if this file exists>
```

- **`append-only`** (bool, default `true`): `true` keeps current behavior - the addendum is appended to `MEMORY.md`. `false` replaces `MEMORY.md` wholesale with the addendum instead.
- **`compact-pct`** (default 50): replaces `sessionCompactPct` - how much of the session gets included in a compaction run and stripped out after. Same validation as today (invalid/out-of-range falls back to 50).
- **Body, if the file exists, fully replaces `CompactionDirectivePrompt`** - not supplemented, not merged, a straight swap of which text becomes the "Compaction Directive" user turn in `CheckAndCompactSession`'s request. Everything else about how that request gets built (system prompt + `<PERSISTENT_MEMORY>` first turn, turn-merging, etc.) is unchanged regardless of which prompt is in use.
- **No format enforced on custom bodies.** The default prompt's output is a bullet list meant to be appended; a custom body in `append-only: false` mode is presumably producing something meant to stand alone as a full `MEMORY.md`. Wackypub doesn't validate or reshape either - whoever writes a custom `COMPACT.md` body is responsible for producing output that matches the `append-only` mode they picked.
- **When `COMPACT.md` doesn't exist**: identical behavior to today, just sourced from fixed defaults instead of `runtime.json` - `compact-pct` 50, `append-only` true, built-in `CompactionDirectivePrompt`.

**`use-memory-md` explicitly dropped, not deferred with a flag.** Discussed alongside `append-only`/`compact-pct` as a way to redirect compaction output somewhere other than `MEMORY.md` entirely, but cut once it became clear it wasn't fully thought through yet and, more importantly, wouldn't currently do anything real: `CheckAndCompactSession` calls `llmModel.GenerateContent` directly, not through the runner/tool pipeline (see the existing "compaction bypasses the runner pipeline" TODO) - there's no tool-calling available during compaction, so "the compaction instructions do something else instead" has nowhere to actually execute. Revisit if a real use case shows up, likely bundled with actually fixing that pipeline gap rather than before it.

**Why**: `sessionCompactPct` living in `runtime.json` was a category error from the start - a process-tuning knob sitting next to backend connection details. `COMPACT.md` gives per-agent control over both the mechanical parameters and, if needed, the entire compaction prompt, using a shape (`SKILL.md`-style frontmatter + body) the codebase and its documentation already teach rather than inventing a new config convention.

**Scope includes cleanup, not just new code**: `examples/runtimes/openrouter-haiku.json`, `anthropic-sonnet.json`, `openrouter-auto.json`, `gemini-flash.json`, and `llamacpp.json` all currently set `sessionCompactPct` and need it removed as part of this change, not left as dead fields in the shipped examples. Also add a new example `COMPACT.md` (`examples/` alongside `examples/runtimes/`, exact location TBD) showing the frontmatter shape and a minimal custom body, so the feature has a working reference the same way `examples/runtimes/` already does for backend config.
