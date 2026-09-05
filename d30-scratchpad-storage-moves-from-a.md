# D30: Scratchpad storage moves from a single `scratchpad.json` blob to one file per entry

- **Area:** `scratchpad`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/scratchpad/d30-scratchpad-storage-moves-from-a.md`

---

Implemented in `pkg/agent/scratchpad.go`, `pkg/agent/sdk.go`, `pkg/agent/agent_folder.go`, and `cmd/agent.go`. `pkg/agent/scratchpad.go`'s current design (`ReadScratchpadStore`/`WriteScratchpadStore`) reads and JSON-parses *all* live entries' full `Text` on every single operation - `get_scratchpad`, `list_scratchpads`, and `search_scratchpad` each pay the cost of every other entry's content just to touch one, and `create_scratchpad` does a full read-modify-write of the same blob. At a 50-entry cap this is wasteful; it doesn't get better by raising the cap under the current design, it gets worse.

**New storage**: `<agentDir>/scratchpad/<id>-<createdBy>.txt`, one file per entry, content is the raw stored text with no envelope. `id` keeps the existing 4-character `[0-9a-z]` random format; `createdBy` is the short, closed-set tag already in use (`create_scratchpad`, `run_command`, `cli`) - safe to put directly in the filename, no encoding needed. `ScratchpadFileName`/`ScratchpadStore`/`ReadScratchpadStore`/`WriteScratchpadStore` are removed entirely.

**Fields dropped, not just hidden**: `Seq` and `CreatedAt` are removed from `ScratchpadEntry`/`ScratchpadItem` and from every tool result and CLI output that currently surfaces them (`CreateScratchpadResult.Seq`, `cmd/agent.go`'s `scratchpad create` print statement, `list_scratchpads`' entries). Ordering is now conveyed purely by position: `list_scratchpads`/`scratchpad list` sort entries by file mtime ascending (oldest first) and return them in that order, with no explicit sequence number and no timestamp in the output. Real-world wall-clock time is deliberately never exposed to the model through this path - mtime is used only as an internal sort key, never rendered. (The file's mtime still exists as normal filesystem metadata and isn't otherwise hidden from the OS - this is about not routinely handing it to the model in scratchpad output, not a hard confidentiality boundary.)

**ID uniqueness and creation**: generate a random ID, attempt `os.OpenFile(path, O_CREATE|O_EXCL|O_WRONLY, ...)`, retry on collision. This is atomic and correct across separate OS processes for free - unlike the uniqueness check it replaces (scanning the in-memory `liveEntries` map from a just-read blob).

**Get/search by ID**: entries are looked up with a `filepath.Glob(id + "-*.txt")` (one directory scan, filenames only, no content read) since the caller only has the ID, not the `createdBy` suffix.

**Eviction/cap**: raised from 50 to 300, now cheap to raise because per-entry cost stopped scaling with total blob size. On `create`, if live-entry count exceeds the cap, evict the file with the oldest mtime - a `ReadDir` + stat pass over filenames, never file content.

**Locking removed entirely**: `getScratchpadMutex`/`scratchpadMutexes`/`globalScratchpadMu` (`sync.Map` of in-process `*sync.Mutex`, D27's own review already flagged these as giving zero protection across separate CLI processes) are deleted, not replaced. Entries are write-once and never mutated after creation (no `UpdateScratchpad` exists), so reads need no lock; creates are collision-safe via `O_CREATE|O_EXCL`; the only mutating op left, eviction's `os.Remove`, is fine to race - a reader that loses the race just sees "not found," a legitimate outcome for an entry that just aged out. This is a strict correctness improvement, not just a simplification: D27 gave `scratchpad create` the session lock specifically to work around the old in-memory mutex's cross-process blindness, and that workaround is no longer needed either.

**Migration**: none. Existing `scratchpad.json` files are simply never read again post-upgrade (orphaned, harmless, not auto-deleted) - scratchpads are ephemeral working memory, not history worth preserving across this change, unlike `session.jsonl`/`MEMORY.md`.

**Why**: fixes a real, measured resource-waste problem (full-blob read/parse/rewrite on every operation, including read-only ones) and incidentally closes a real cross-process locking gap that was only ever papered over, not fixed, by D27's session-lock workaround. Found while reviewing D29 and evaluating whether `files-rw` had an equivalent problem (it doesn't, per-file already) - prompted checking whether the scratchpad system had the same shape of issue, and it did, worse.
