# D100: examples/ holds example hooks; a2a-announce-self becomes a hook instead of an always_load skill

- **Area:** `repo-layout`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/repo-layout/d100-examples-dir-and-a2a-announce-hook.md`

---

**Problem.**
1. The repo-root hooks/on-user-message/ directory (00-date) is example content living where real workspace hooks belong.
2. The a2a-announce-self convention (prepend [Message from agent: <id>] to outgoing A2A messages) is taught via an always_load skill injected into every agent prompt - a per-prompt token tax for a mechanical behavior.

**Fix.**
1. Move hooks/on-user-message/00-date to examples/hooks/on-user-message/00-date (alongside examples/compaction and examples/runtimes); update docs referencing the old path. Root hooks/ is reserved for real deployed hooks.
2. Retire skills/a2a-announce-self as an always_load skill. **Enforcement premise corrected (review, Colin):** although on-user-message hooks fire on inbound turns and the announce convention was sender-side, the hook can still enforce it mechanically on the RECEIVING side - hook processes inherit the agent process environment, which carries the `AGENT2AGENT` call-chain header (D33) whenever the turn came from another agent. The example hook (`examples/hooks/on-user-message/10-announce-check`) reads `caller_id` from that header and prepends `[Message from agent: <caller_id>]` for agent-originated turns. Human turns (no header), malformed headers, and already-announced turns pass through unchanged (fail open, no double-stamping); `call_chain` last-link is the fallback when `caller_id` is absent. With the hook installed, senders no longer need to self-announce at all. Verified live: A2A prompt into a hooked agent produced an annotated user turn; unheadered turns pass through byte-identical.
3. **Test migration:** update `TestScaffoldExample00Date` (pkg/agent/hooks_test.go:577-592) to read the scaffold from `examples/hooks/on-user-message/00-date` as part of the move, or the suite breaks.
4. **Live-workspace migration:** the skill walk follows symlinks and silently skips dangling ones (os.Stat ENOENT -> continue; EvalSymlinks nil for broken dirs), so removal is functionally safe for workspaces that symlinked the skill - but clean up the stale `a2a-announce-self` symlinks (e.g. dranbo/skills chain) in the same change rather than leaving dangling links.
5. Keep the convention itself documented in the wiki and downstream AGENTS.md files (agents without the hook still follow it); sweep the wiki mirror for references advertising a2a-announce-self as a bundled always_load skill.

**Rejected.**
- Keeping the skill always_load (per-prompt token cost for every agent, forever, for a mechanical rule).
- Moving examples without retiring the skill (halves the win).
