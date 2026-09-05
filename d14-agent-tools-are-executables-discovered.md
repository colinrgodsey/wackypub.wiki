# D14: Agent tools are executables discovered under `tools/`, not a hand-authored registry

- **Area:** `tools`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/tools/d14-agent-tools-are-executables-discovered.md`

---

An agent's available tools are whatever executable files are found by recursively walking `<agent_dir>/tools/` (itself possibly a symlink, and free to contain symlinks to shared "toolpack" directories rather than individual tool files) - mirroring the existing symlink-sharing pattern used for `runtime.json` and `AGENTS.md`/`IDENTITY.md`.

**Symlink Resolution Mechanics**:
- `DiscoverAgentToolsMap` resolves directory and file symlinks using `os.Stat` and `filepath.EvalSymlinks`, traversing into symlinked "toolpack" directories (e.g. `tools/read-only-fs` -> `/path/to/toolpack`) and discovering the executable files inside them (`cat`, `ls`, `man`).
- Symlinks pointing directly to executable files are followed to their target, registering the symlink's basename as the discovered tool.
- Broken symlinks are ignored safely without halting traversal.
- Visited real directory paths are tracked to prevent infinite recursion on circular symlink loops.

**Why filesystem discovery over a hand-authored tool registry**: same
rationale as D13 - an executable that self-describes (name, description,
argument schema, on request) is a single source of truth for its own tool
definition, the same way `--help` is for a CLI command. A separate
hand-maintained list of "here are agent X's tools and their schemas" would
duplicate what the executables already know about themselves and drift out
of sync. The exact self-description query protocol (what flag or convention
a tool executable responds to) is not settled yet.

**Name collisions are accepted, not an error.** If multiple toolpacks
symlinked into `tools/` happen to contain a same-named executable, the one
that "wins" is whichever the traversal encounters last - and that order is
*not* guaranteed deterministic across filesystems, deliberately. Anyone
symlinking in toolpacks with generically-named tools that might collide is
expected to give the link itself a distinguishing name if they care which
one wins. `workspace <agent_id>` should surface detected shadowing in its
diagnostic output (see D12) so it's discoverable when someone needs to know,
without requiring the discovery process itself to block or warn.

**Scope of this decision**: it covers tool *discovery* and *naming* only.
The actual tool-use loop (model returns a `FunctionCall` part -> exec the
matching tool -> append a `FunctionResponse` -> generate again -> repeat
until the model stops calling tools) is a separate, larger, not-yet-designed
piece of work - `GenerateTurn` is single-shot today (see D2's description of
the current generation path).
