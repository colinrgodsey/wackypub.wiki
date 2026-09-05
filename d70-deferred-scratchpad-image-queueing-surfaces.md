# D70: Deferred scratchpad-image queueing surfaces its own failures instead of silently swallowing them

- **Area:** `media`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/media/d70-deferred-scratchpad-image-queueing-surfaces.md`

---

Implemented in `pkg/agent/agent_folder.go`.

**The problem**: Investigating a live report of a deferred image (`get_scratchpad` on a binary/image entry, per D49) never actually appearing in a follow-up turn. The specific incident turned out to be user/agent error, not a `wackypub` bug (the agent piped `files-rw`'s output through `head` before it reached the scratchpad, truncating the image) - but tracing it surfaced a real, general robustness gap independent of that specific cause: `FolderAgent.GenerateTurnStream`'s deferred-image-append loop (`agent_folder.go`) silently `continue`s past any failure in `findScratchpadFile`/`os.ReadFile`/`NormalizeAndResizeImage`, with zero logging anywhere. Worse, the "Image has been queued... available in your next turn" confirmation text is generated *speculatively*, by a `BeforeModelCallbacks` short-circuit that fires as soon as `get_scratchpad` returns `deferred: true` - before the actual append is ever attempted, later, in the turn's own cleanup. So any failure in that append - a truncated/corrupted file, an unsupported image format Go's decoder can't handle, anything - produces a confirmation message that's simply false, with no path to walk it back and nothing telling the agent (or the human) that anything went wrong.

**Fix**: on a failed append, don't silently `continue` - append a distinct failure-notice user turn instead of the image turn (clear text naming the scratchpad ID and the failure reason), so the agent's next generation call sees an honest "this failed" turn in context and can relay that to the user directly, instead of the user waiting on an image reaction that will never come. Pair with basic operator-facing logging (stderr) for the failure too, matching how other swallowed-but-logged warnings already work elsewhere in this same function (e.g. the post-turn compaction error path already does this).

**Why**: A queueing mechanism that can silently lie about its own success is a real robustness gap independent of any one root cause - this specific incident happened to be user error, but the exact same silent-failure code path would produce the identical confusing symptom for a genuinely corrupted upload, an unsupported format, or any other real failure in the future.
