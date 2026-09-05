# D78: `wackyproc wait` can target a process ID and ignores processes already terminal when the call began

- **Area:** `wackyproc`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d78-wackyproc-wait-can-target-a.md`

---

Implemented in `tools/wackyproc/main.go` (`waitCmd`) and `tools/wackyproc/proc/manager.go` (`Wait`, plus the `isTerminal` helper), and documented in that tool's `README.md`. The bundled `skills/wackyproc/SKILL.md` still documents only the bare `wait <seconds>` form - tracked in TODOS.md.

`wackyproc wait [seconds]` blocks until a process that was still running when the call began reaches a terminal state, exiting 0 and printing its ID. Before polling, it snapshots the set of already-terminal process IDs once and never reports a member of that set. With no tracked processes it blocks until the timeout. The timeout defaults to `MaxWaitSeconds`.

`wackyproc wait --for <id> [seconds]` blocks until the named process reaches a terminal state, sharing the same `MaxWaitSeconds` default. Because IDs are drawn from a charset containing every digit (`id.go:13`, `IDLength = 4`), a bare positional argument cannot be resolved between an ID and a timeout, so ID selection is a flag rather than a positional: `wait 1234` means 1234 seconds, `wait --for 1234 30` waits up to 30 seconds for process `1234`. A `--for` target with no corresponding `.proc/<id>` directory fails immediately with the same `process %q not found` error `Get` and `Stop` return (`manager.go:248`, `manager.go:321`), rather than blocking until the timeout. Baseline exclusion does not apply to `--for`: a target already terminal at entry is reported immediately.

`waitCmd` sets `SilenceUsage`, so a timeout prints one diagnostic line instead of the full usage block.

**Why**: the previous contract scanned every tracked process and returned the first terminal one (`manager.go:303-306`), ordered by `StartedAt` ascending (`manager.go:234`), so any terminal entry satisfied the call immediately and permanently, and the `deadline` check, positioned after the scan, was unreachable. Targeting an ID makes the contract match caller intent. The baseline snapshot makes the remaining any-mode correct while keeping the documented `wait [seconds]` form working; it is local to one invocation, so no new on-disk state and no new concurrency surface. Fail-fast on an unknown target matches `Get`/`Stop`, and is the only safe reading — a mistyped ID must not silently become a timeout.

**Rejected:** skipping only consumed records (the `consumed` flag, D79) as the fix, which still returns the oldest matching record rather than the one the caller awaits; and any wall-clock behavior in either mode, since agent turns may be seconds or days apart.
