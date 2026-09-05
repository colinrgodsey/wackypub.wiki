# D58: `wackyproc` adopts D14 recursive tool discovery & symlink resolution

- **Area:** `wackyproc`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d58-wackyproc-adopts-d14-recursive-tool.md`

---

Implemented in `tools/wackyproc/proc/manager.go`.

**Context**: In WackyPub, D14 established that tools in `<agentDir>/tools/` are discovered recursively (`DiscoverAgentToolsMap`), resolving and following directory symlinks (such as shared toolpacks or nested tool directories) with cycle detection, while strictly denying `$PATH` fallback.

**The problem**: `wackyproc` initially resolved tools using a flat `filepath.Join(cwd, "tools", toolName)` lookup. While direct file symlinks worked, directory symlinks (e.g. `./tools/toolpack -> /opt/toolpack/`) and nested tool directories (e.g. `./tools/nested/sub/subtool`) were not discoverable by their base command name, forcing callers to provide explicit relative subpaths or failing altogether.

**Fix**:
1. Added `ResolveToolPath(cwd, toolName)` to `wackyproc/proc`:
   - Checks direct relative paths under `./tools/` first (with boundary checks preventing `../` path traversal escapes outside `./tools/`).
   - Performs a recursive walk under `<cwd>/tools/` following directory symlinks (`filepath.EvalSymlinks`) with cycle detection, identical to WackyPub's D14 mechanics.
   - Preserves strict isolation: only executable files under `./tools/` are resolved; commands outside `./tools/` fail with "no PATH fallback".
2. Added unit tests in `tools/wackyproc/proc/proc_test.go` covering nested directories, directory symlinks, file symlinks, and path traversal attempts.

**Why**: Ensures `wackyproc` and `wackypub` share identical tool resolution semantics, so an agent can spawn any tool via `wackyproc run <tool>` that it can run synchronously via `run_command command="<tool>"`.
