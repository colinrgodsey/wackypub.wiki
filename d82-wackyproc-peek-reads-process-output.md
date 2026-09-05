# D82: `wackyproc peek` reads process output without consuming it

- **Area:** `wackyproc`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d82-wackyproc-peek-reads-process-output.md`

---

Implemented in `tools/wackyproc` (`main.go` `peekCmd`; `proc.Peek` and `proc.trailingLines` in `proc/manager.go`). Nested repo commit `b67427d`; parent pointer bump `2580149`.

**Problem.** `wackyproc get <id>` is the only way to inspect a process record's captured output, and under D79's consumption-order disposal, getting is retrieving: the record becomes eligible for disposal once read. There is no cheap way to check a long-running process's latest stdout without either pulling a full dump or consuming the record. D79's own principle is that a peek at partial output is not consumption of final output, and that principle should hold for finished processes too.

**Fix.** Add `wackyproc peek <id> [--lines N]` (default N=20) reading the trailing N lines of the record's captured stdout and stderr from the same on-disk files `get` reads, line-bounded, and never marking the record consumed, terminal or not. `peek` is a pure observer; only `get` (retrieval intent) participates in D79's disposal. Same consumption-order benefit applies: peeking a finished record keeps it eligible while an unread crashed process stays protected by the existing rules.

**Rejected.** Overloading `get` with a `--tail` flag, because `get`'s contract is specifically "I'm retrieving this, treat it as read" (D79), and conflating a cheap progress check with retrieval muddies the one signal D79's disposal logic depends on.
