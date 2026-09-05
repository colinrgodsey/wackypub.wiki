# D62: `files-rw cat <path>` - raw binary read, completing the image-read pipeline

- **Area:** `files-rw`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/files-rw/d62-files-rw-cat-path-raw.md`

---

Implemented in `tools/files-rw/filesrw/ops.go`, `tools/files-rw/main.go`.

**The problem**: D47-D48 built a complete pipeline for getting binary/image content into an agent's multimodal context: `run_command`'s captured stdout is inspected via `DetectMediaType`, and binary output is *always* routed into a `.dat` binary scratchpad entry (`CreateBinaryScratchpad`, a raw on-disk file, not JSON-embedded - no UTF-8 corruption risk) regardless of size; that entry can then be piped into another tool's stdin via the existing `<SCRATCHPAD_DATA id="X" />` macro (e.g. straight into `wackypub agent <id> add-media`'s stdin), which handles resize/normalize/deferred-multimodal-queueing from there. `files-rw` is the only broken link in that chain: `read`/`tail` both unconditionally refuse any content with a NUL byte in the first 8KB (`isBinary` in `filesrw/ops.go`), with no raw/binary-safe read path at all - so an agent cannot get an image file already sitting in its own workspace (e.g. a reference photo, a generated asset) into the pipeline at all. `files-rw cat photo.jpg` currently just errors with "looks like a binary file - refusing to read it as text."

**Fix**: A new `files-rw cat <path>` command that streams the file's raw bytes to stdout unconditionally, bypassing the `isBinary` check entirely - explicitly for piping into another tool's stdin (`run_command`'s existing `DetectMediaType` auto-capture takes it from there), not for a model to read directly as text. Goes through the exact same `Access`/permission boundary as `read` (same root-scoping, same `Access.OpenFile` call) - only the binary-content check is skipped, no change to what paths are reachable at all.

**Size limit**: NOT `read`'s existing `MaxReadSizeBytes` (200KB) - that cap exists specifically to avoid wasting LLM context tokens on oversized text, which doesn't apply here since these bytes never become text tokens; they're piped straight to another process's stdin. `cat`'s own limit is 30MB, generous enough for real photos/generated images without being unbounded.

**Must not repeat the existing `TODOS.md` gap** ("`files-rw` reads a file's full contents into memory before ever checking its size"): `cat` needs its own `os.Stat`-based size check *before* `io.ReadAll`/copying the file, rejecting early if the file already exceeds the 30MB cap - not read-then-check, which would inherit the same unbounded-memory-read pattern that gap already flags elsewhere in this tool, just with a new command reproducing it.

**Why**: Completes an otherwise-fully-built image pipeline with the smallest possible change - `files-rw` stays a generic, wackypub-agnostic byte-I/O tool (no image/MIME-type awareness added to it at all), and every bit of "smart" handling (detecting it's an image, routing to a binary scratchpad, later deferring as a real multimodal part) stays entirely on the `wackypub` side, already built and already working.
