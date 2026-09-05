# D25: `search_scratchpad` - a fifth built-in scratchpad tool, search as an index into pagination, not a replacement for it

- **Area:** `scratchpad`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/scratchpad/d25-search-scratchpad-a-fifth-built.md`

---

Implemented in `pkg/agent/scratchpad.go` (`SearchScratchpad`), `cmd/agent.go` (`scratchpadSearchCmd`), `pkg/agent/sdk.go` (`AgentSDK.SearchScratchpad`).

A large scratchpad entry (a big file dump, a long command output) is currently only navigable by paginating blind through `get_scratchpad`'s `skip_lines`/`num_lines` - fine once you know roughly where the interesting part is, tedious to locate it in the first place. `search_scratchpad` closes that gap as a fourth-ish built-in alongside `create_scratchpad`/`get_scratchpad`/`list_scratchpads`.

**Signature**: `search_scratchpad(id, query, case_sensitive=true, regex=false, max_results=50)`.
- `id` required - scoped to one entry, not a search-everything-live mode. A "search across all live entries" tool would be a different feature (more like "which entry has X") - not ruled out for later, just not conflated with this one, which matches the concrete use case (an agent already holding a big entry, looking for where in it something is).
- `query` is a literal substring by default; `regex` is an opt-in escape hatch, off by default. Mirrors the pattern already used twice in `files-rw` (`read -n` opt-in numbering, `patch` unified-diff-only default): the safe/predictable primitive is the default, power is available but never assumed.
- `case_sensitive` defaults `true`, matching real `grep`'s own default rather than a more "forgiving" case-insensitive-by-default some tools use - avoids surprising a model that already has `grep` conventions baked into its training.
- `max_results` hard-caps the returned list (default ~50), same reasoning as `files-rw read`'s 200KB cap: a pathological query (searching for `"the"` in a large log) shouldn't be able to blow up the response. Total match count is reported separately from the capped list, same shape as `list_scratchpads`' count/cap fields, so the agent knows whether it's seeing everything.

**Result shape, per match**: `{line, skip_lines, text}` - `line` is 1-indexed and human-readable, `skip_lines` is precomputed (`line - 1`) so the agent can hand it straight to `get_scratchpad` or the `<SCRATCHPAD_DATA skip_lines="N" />` macro without doing its own off-by-one arithmetic, and `text` is the single matching line, truncated (~200 chars) so one absurdly long line can't dominate the result.

**Explicitly rejected**: including N lines of surrounding context per match (`grep -C`-style). Search stays a lightweight index - *where* the matches are - and `get_scratchpad` stays the one place that actually extracts content. Two tools each doing one thing kept simpler than one tool that both finds and previews, and avoids two different, only-loosely-consistent pagination code paths.

**Why**: same motivation as D18's original scratchpad design (D18: scratchpad exists because generation is the expensive part of a token budget, not consumption) - search is another way to keep an agent from having to re-read or re-generate content it doesn't need, this time by narrowing *where* to look before it pays for a `get_scratchpad` call at all.
