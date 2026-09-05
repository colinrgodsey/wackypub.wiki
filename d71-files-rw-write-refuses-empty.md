# D71: `files-rw write` refuses empty stdin content unless `--allow-empty` is passed

- **Area:** `files-rw`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/files-rw/d71-files-rw-write-refuses-empty.md`

---

Implemented in `tools/files-rw/main.go`.

**The problem**: Found live - an agent exploring `files-rw` invoked `write <path>` without providing `stdin` (or via a macro that resolved to empty), and `WriteFile` (`tools/files-rw/filesrw/ops.go`) did exactly what it was told: atomically replaced the target file's content with an empty string. No warning, no confirmation, no distinction between "the caller genuinely wants a zero-byte file" and "the caller forgot to provide content" - both look identical by the time `WriteFile` sees them, and `write` is otherwise a normal, unremarkable, frequently-used command, not something an agent is likely to double-check output for the way it might for a destructive-sounding one like `delete`.

**Fix**: `write`'s `RunE` (`tools/files-rw/main.go`) rejects zero-length stdin content by default, with a clear error (`refusing to write empty content to <path> - pass --allow-empty to write an empty file intentionally`). A new `--allow-empty` bool flag on `write` bypasses the check for the genuine, intentional case. `append` is not affected - empty-stdin `append` is already a harmless no-op (nothing gets added to the target either way), not a truncation, so it has no equivalent failure mode to guard against.

**Why**: Matches the project's existing pattern of requiring explicit opt-in for a risky-but-sometimes-legitimate operation rather than silently permitting it (same shape as `files-rw`'s scoped-access-by-default posture generally) - closes a real, live-demonstrated accidental-data-loss path at essentially zero cost to the legitimate use case, which just needs one extra flag.
