# D97: wackyproc persists CRASHED state in a dedicated crash marker file

- **Area:** `wackyproc`
- **Status:** `in-review`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d97-crashed-status-persistence.md`

---

**Problem.**
`CheckLiveness` (liveness.go:60-69) reads the on-disk `exit_code` file before any crash logic and reports any non-zero value as FAILED - including 137, the sentinel its own crash branch persists at liveness.go:103/:113. After the first detection, every later reader sees `FAILED`/137: the CRASHED label is lost. Worse, 137 is also the legitimate exit code of a process genuinely killed by SIGKILL, so "crash observed by supervisor" and "honest non-zero exit" are byte-identical on disk. The sentinel is indistinguishable from one of the two states it exists to separate. Verified live via kill -9 on a supervisor + child group.

**Fix.**
1. Persist crashes in a dedicated marker file (e.g. `.proc/<id>/crashed`) written by the crash branch, instead of relying on exit_code==137 as the sentinel.
2. `CheckLiveness` reads the crash marker first: if present, report CRASHED regardless of exit_code contents.
3. exit_code keeps its honest value (137 or otherwise) for display; it is no longer overloaded as a crash signal.
4. Migration: on read, if exit_code==137 and no marker exists, keep reporting FAILED (legacy ambiguity accepted) - markers are written going forward.
5. **Acceptance semantics clarified (Round 3, Rusty live probe):** CRASHED is reserved for orphaned records - the tracked PID is gone AND the supervisor is gone AND no exit_code was ever written (plus PID-reuse detection). A killed child with a surviving supervisor legitimately yields a known exit code (FAILED). Acceptance: a process whose supervisor dies without recording an exit code must report CRASHED on every subsequent list/wait read, with an empty exit column, and must never degrade to FAILED.
5. Define `CrashedFileName = "crashed"` in types.go; deprecate `CrashedExitCode = 137` (types.go:18).
6. The crash branches at liveness.go:103/:113 write the marker file and record `exitCode = nil` (no exit_code file written for observed crashes); update `TestPIDReuseDetection` (proc_test.go:318) to expect `exitCode == nil`.

**Rejected.**
- A distinct sentinel outside 0-255 (exit_code file is written by os.Exit semantics; out-of-range values are fragile).
- Reading crash state before generic non-zero path only (does not fix the 137-is-also-SIGKILL collision).
