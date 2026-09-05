# D42: `files-rw access` - report an agent's own granted permissions

- **Area:** `files-rw`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/files-rw/d42-files-rw-access-report-an.md`

---

Implemented in `pkg/filesrw/access.go` (`Access.Summary()`) and `cmd/files-rw/main.go`. Verified live - correct read-write/read-only split, dedup (a write root does not also list under read-only), graceful "(none)" when a list is empty. Same family of problem as D41 (self-orientation), different tool: agents were getting confused about what `files-rw` actually lets them touch, with no way to ask other than trial and error against `read`/`write` and reading the error message.

**New `files-rw access` command, no arguments.** Reads `FILES_RW_ACCESS` via the same `LoadAccess` every other `files-rw` command already calls, then reports what it parsed: read-write roots, read-only roots (the two are currently conflated in `Access.readableRoots`, a superset of `writableRoots` - the command reports them as two clearly separate lists, not the internal representation's shape), and a note that `FILES_RW_ACCESS`'s own path is always denied for writes regardless of the rules. Requires exporting a `Summary()` (or equivalent) method on `Access`, since its fields are all unexported today.

**Deliberately does not read `FILES_RW_ACCESS` as a file through the normal access-check path.** Confirmed live while designing this: `files-rw read FILES_RW_ACCESS` already fails today whenever the granted root is a subdirectory rather than the CWD itself (`Resolve` has a bypass for reading `FILES_RW_ACCESS` itself, `OpenFile` - what every real read operation actually goes through - doesn't reach that bypass unless root-membership already passed). Logged as its own TODO rather than fixed here, since it's a separate, pre-existing inconsistency. `files-rw access` sidesteps it entirely by formatting the struct `LoadAccess` already parsed into memory, rather than re-reading the file as text through the same path that has the gap.

**Why**: an agent that can't answer "what am I actually allowed to touch" without trial-and-error against real read/write attempts is exactly the kind of self-orientation gap D41 just fixed for agent identity - same shape of problem, same fix pattern (make the tool answer directly instead of making the agent guess), applied to `files-rw` instead of `wackypub` itself.
