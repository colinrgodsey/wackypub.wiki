# D86: `files-rw` gains a `symlink` command and `list` shows symlinks

- **Area:** `files-rw`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/files-rw/d86-files-rw-gains-a-symlink.md`

---

Implemented in `tools/files-rw/filesrw/ops.go` (`ListDir` rewrite), `tools/files-rw/filesrw/access.go` (creation-time confinement, hop cap, non-following leaf resolution), `tools/files-rw/main.go` (`symlink` command, `list --json`), and `.agents/SECURITY_TESTING.md` (swarm-testing checklist entry). Nested repo commits `a3a9092` (+ review-fix `78d1c9a`); parent pointer bumps `2d4e8ef`, `4a54558`.

**Problem.** Agent workspaces are built on symlinks (runtime.json -> ../runtimes/<name>.json, symlinked tools/ and skills/), but the primary file tool cannot create a link and `list` reports links indistinguishably from regular files with no target shown. `ListDir` (ops.go:303) is a thin `exec.Command("ls", ...)` wrapper with zero structured type awareness; recovering a raw target would require text-scraping `ls -l`'s `->` suffix, the brittle pattern this tool's design avoids everywhere else.

**Fix.**
- `ListDir` rewritten native: an `os.ReadDir`/`os.Lstat`/`os.Readlink` walk replaces the `ls` shell-out (same flag semantics). Symlink entries gain structured fields: `type=symlink`, `target=` (raw), and `resolved=` with three states: (a) target missing/dangling, (b) target present but outside every granted root — reported as `resolved="blocked"`, never the actual path — (c) present and reachable. The JSON field contract is the stable format downstream tooling parses; non-JSON output adds a human `-> target` suffix.
- `files-rw symlink <link> <target>` creates a symlink; target stored verbatim (relative stays relative); `--force` overwrites an existing link.
- **Creation-time confinement by files-rw ACL (Colin, 2026-09-03).** `symlink` succeeds only when the caller has write access at the source (the link's own path) AND read access at the destination (the target path lies inside a read-granted root). Coverage-based, not existence-based, so dangling links remain creatable inside read-covered roots (forward creation for runtime.json-style links). This closes the path-existence oracle: an agent with no read grant at `<dir>` can no longer probe `<dir>/file` by creating a link to it and observing dangling-vs-blocked, because the target must be inside a root the caller can already read.
- Dereference follows links transparently (already true today: `Access.Resolve`/`OpenFile` resolve via `filepath.EvalSymlinks` before root checks, confirmed by `access_test.go`, so this is existing behavior, not new scope). Chains: max 8 hops then error; cycles detected by the same hop cap. `delete` on a symlink removes only the link, never the target. `write`/`patch` through a dangling link errors (no auto-vivify).

**Rejected.** A generic fs/link-repair super-command; refusing writes through symlinks entirely (breaks the workspace's own link-built layout); existence-based target validation at create-time (kills legitimate forward/dangling links).
