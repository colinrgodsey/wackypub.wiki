# D34: Bundled `wackypub-a2a` and `wackypub-ws` Skills via `go:embed` and `wackypub skill`

- **Area:** `skills`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/skills/d34-bundled-wackypub-a2a-and-wackypub.md`

---

Implemented in `main.go` and `cmd/root.go`. Embeds `skills/wackypub-a2a/SKILL.md` and `skills/wackypub-ws/SKILL.md` directly into the `wackypub` binary using Go's `//go:embed` directive and exposes them via `wackypub skill [a2a|ws]` subcommand and `wackypub --skill [a2a|ws]` persistent flag.

**Mechanics**:
- `main.go` uses `//go:embed skills/wackypub-a2a/SKILL.md` and `//go:embed skills/wackypub-ws/SKILL.md` to embed the skill files at build time.
- **`wackypub-a2a`**: Covers CLI usage for agent-to-agent (A2A) communications, command self-discovery, flag ordering caveats, and cross-agent execution. Retrieved via `wackypub skill a2a` or `wackypub --skill a2a`.
- **`wackypub-ws`**: Covers workspace setup, environment secret stashing (`.env`), agent scaffolding, Git versioning management (D35), causal tracing notes (D36), and recommended symlink organization patterns (`runtimes/`, `skillsets/`, `toolsets/`). Retrieved via `wackypub skill ws` or `wackypub --skill ws`.

**Why**: Modularizing workspace setup from inter-agent calling gives agents and human operators focused, context-efficient skill guidance tailored to their specific task (workspace creation vs A2A messaging).
