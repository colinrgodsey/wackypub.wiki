# D39: Line counts on auto-captured scratchpad output and `list_scratchpads`

- **Area:** `scratchpad`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/scratchpad/d39-line-counts-on-auto-captured.md`

---

Implemented in `pkg/agent/scratchpad.go` and `pkg/agent/agent_folder.go`. Verified live: filename format, `CountLines` (matches `TailFile`'s split-on-`\n`-drop-trailing-empty convention, table-tested), auto-capture tags, and `list_scratchpads` output all correct, `list_scratchpads` still doing zero content reads as intended.

**Auto-capture (`<STDOUT>`/`<STDERR>` tags from `run_command`, `agent_folder.go`)**: add `lines="N"` alongside the existing `size="N"` attribute - `<SCRATCHPAD_DATA id="X" size="1234" lines="42" />`. Free to add: `CreateScratchpad` already has the full text in memory at the moment it writes the entry, so counting lines costs nothing extra there.

**`list_scratchpads`**: also gets line counts, but *not* by reading every entry's content on every list call, which would partially reintroduce the exact problem D30 eliminated (`ListScratchpads` today is `ReadDir` + `os.Stat` per entry only, zero content reads). Since entries are write-once and never mutated after creation (same invariant D30's whole no-locking design already leans on), the line count is fixed the instant an entry is created - same as `createdBy` already is. So it gets encoded in the filename the same way: `<id>-<lines>-<createdBy>.txt` instead of today's `<id>-<createdBy>.txt`. `list_scratchpads` stays a pure filename-parse operation with no content reads, just one more field to parse out of a name it's already parsing.

**Landed less "clean break" than originally decided, kept anyway.** The plan was for old-format `<id>-<createdBy>.txt` files (D30) to become invisible to the new parser rather than specially handled. What actually shipped (`parseFilenameParts`, `pkg/agent/scratchpad.go`) branches on segment count and recovers `id`/`createdBy` from old-format files too - `lines: 0` for those, not full invisibility - with a dedicated test (`TestListScratchpads_OldFormatRobustness`) locking that in. Reviewed and kept as-is rather than sent back: it's not dangerous (never misparses `createdBy` as a line count, never crashes on the old shape) and arguably more graceful than the original plan, just not what "clean break" specified. Noting the deviation here rather than silently treating the original wording as still accurate.

**Line-counting convention**: match `TailFile`'s existing logic (`pkg/filesrw/ops.go`, D29) exactly rather than inventing a second one - split on `\n`, drop a trailing empty segment so a file ending in a newline doesn't get counted as having one extra (empty) line.

**Why**: line count is something an agent deciding how to paginate a large auto-captured entry (`get_scratchpad`'s `skip_lines`/`num_lines`) needs before it can plan a sensible read, and `list_scratchpads` giving byte size without line count forces a guess. Doing it via filename encoding rather than a content read keeps `list_scratchpads` exactly as cheap as D30 made it, rather than trading away that property for a UI convenience.
