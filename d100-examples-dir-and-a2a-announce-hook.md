# D100: examples/ holds example hooks; a2a-announce-self becomes a hook instead of an always_load skill

- **Area:** `repo-layout`
- **Status:** `in-review`
- **Canonical Source:** GitKB `wackypub/decisions/repo-layout/d100-examples-dir-and-a2a-announce-hook.md`

---

**Problem.**
1. The repo-root hooks/on-user-message/ directory (00-date) is example content living where real workspace hooks belong.
2. The a2a-announce-self convention (prepend [Message from agent: <id>] to outgoing A2A messages) is taught via an always_load skill injected into every agent prompt - a per-prompt token tax for a mechanical behavior.

**Fix.**
1. Move hooks/on-user-message/00-date to examples/hooks/on-user-message/00-date (alongside examples/compaction and examples/runtimes); update docs referencing the old path. Root hooks/ is reserved for real deployed hooks.
2. Retire skills/a2a-announce-self as an always_load skill. **Enforcement premise corrected (Round 1, Claude):** the announce convention is sender-side/outbound, but on-user-message hooks fire on inbound user turns only (D87 deliberately dropped outbound events for v1) - a hook cannot mechanically enforce it. The example hook ships as a receiver-side annotator that flags inbound A2A turns missing the `[Message from agent:]` prefix, explicitly documented as a diagnostic, not enforcement. The convention itself remains documentation-only until a pre-send event exists (D87 deferral).
3. **Test migration:** update `TestScaffoldExample00Date` (pkg/agent/hooks_test.go:577-592) to read the scaffold from `examples/hooks/on-user-message/00-date` as part of the move, or the suite breaks.
4. **Live-workspace migration:** the skill walk follows symlinks and silently skips dangling ones (os.Stat ENOENT -> continue; EvalSymlinks nil for broken dirs), so removal is functionally safe for workspaces that symlinked the skill - but clean up the stale `a2a-announce-self` symlinks (e.g. dranbo/skills chain) in the same change rather than leaving dangling links.
5. Keep the convention itself documented in the wiki and downstream AGENTS.md files (agents without the hook still follow it); sweep the wiki mirror for references advertising a2a-announce-self as a bundled always_load skill.

**Rejected.**
- Keeping the skill always_load (per-prompt token cost for every agent, forever, for a mechanical rule).
- Moving examples without retiring the skill (halves the win).
