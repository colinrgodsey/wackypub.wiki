# D73: A second git commit right after `MEMORY.md` is updated during compaction, before `session.jsonl` is pruned

- **Area:** `compaction`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/compaction/d73-a-second-git-commit-right.md`

---

Implemented in `pkg/agent/compaction.go`.

**The problem**: `CheckAndCompactSession` (`pkg/agent/compaction.go`) currently produces exactly one git commit per compaction pass - `CommitWorkspaceEvent(wsDir, agentID, "compact")` at the very end, after `WriteSessionTurns` has already overwritten `session.jsonl` down to just the surviving turns (`WriteSessionTurns` does a full `os.Create` truncate-and-rewrite, not an append - the pre-compaction turns aren't recoverable from the *working tree* after this point, only from git history). So the one commit that exists conflates two genuinely separate events - "memory was updated" and "session was pruned" - into a single snapshot, and nothing in git history ever shows the full pre-prune session sitting alongside the newly-written memory addendum that summarizes it.

This is also the concrete cause of an already-logged TODO: `wackypub trace`'s "fog of war" at a compaction step, where `extractTurnDiff` can't show what a compaction step actually did (it compares turn *counts*, which is all it has, since there's no commit boundary separating "memory changed" from "session shrank").

**Fix**: add a second commit, immediately after `WriteMemoryFile` succeeds (`compaction.go`, right after the existing `if err := WriteMemoryFile(...)` block, before the compaction-notice turn is prepended and before `WriteSessionTurns` runs) - `CommitWorkspaceEvent(wsDir, agentID, "compact (memory)")`. At that point `MEMORY.md` already has the new addendum on disk, but `session.jsonl` is still completely untouched - full pre-compaction history, nothing pruned yet. The existing end-of-function `CommitWorkspaceEvent(..., "compact")` call is unchanged and still fires after the prune, so a compaction pass now normally produces two commits in sequence: `compact (memory)` (memory updated, full session still present) then `compact` (session pruned to the surviving turns).

Only fires if `MEMORY.md` actually changed - i.e. `addendum != ""` after the compaction directive call, same condition already gating the existing `WriteMemoryFile` call. If the directive produces no addendum (a failed/empty compaction generation), nothing new is committed at this step - no separate opt-out needed, since `CommitWorkspaceEvent`'s existing `AllowEmptyCommits: false` already no-ops a commit with nothing staged, this is just making that the deliberate behavior rather than an accident of it never being reachable.

**Why**: Gives git history an honest, separately-diffable boundary between "what compaction decided to summarize" and "what got pruned as a result" - a future `trace` improvement (or just a human doing `git log`/`git show` by hand) can now see exactly which turns were archived and what they became, instead of inferring it from a turn-count delta across a single conflated commit. Small, additive change - no behavior changes for anything that isn't specifically reading git history around a compaction event.
