# D103: A2A detached turn execution

- **Area:** `architecture`
- **Status:** `active`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d103-a2a-detached-turn-execution.md`

---

# D103: A2A detached turn execution

## Status
Active. Ready for implementation under D103 lifecycle. Implementation task card: `tasks/wackypub/a2a-async-reply-pattern` (contains the authoritative pre-shop framing, full exploration history, review notes, and reference implementation proof).

## Context / Problem
The problem is detached turn execution: an authorized caller agent needs to trigger a target agent's full generation turn that executes and finishes independently without the caller blocking, persisting output to a durable, observable destination — NOT "async reply routing".

Today, `wackypub agent prompt` blocks the caller synchronously until the target's generation pipeline completes, while `agent add` only appends an unprompted user message without triggering turn generation. Agents need a fire-and-continue execution path that triggers the target's full generation pipeline (tools, hooks, compaction, git commits) while the caller continues independently.

## Decision
Adopt Phil's `--detach` CLI flag on `wackypub agent prompt` (and positional dispatcher `wackypub agent <target> prompt`) with target-session-only destination (`session.jsonl`), preserving Claude's per-request correlation ID and up-front authorization, implemented with self-contained POSIX process detachment. All seven change-request items from architecture review (Rusty) are accepted as mandatory acceptance criteria.

### Key Acceptance Criteria

1. **Synchronous Parent-Side Authorization (Defense-in-Depth Child Check)**:
   - Parent calls `adkAgent.ValidateAgentTarget(target)` synchronously before spawning the detached process (`cmd/agent.go:523-530`). Authorization denials (`WACKYPUB_ALLOWED_AGENTS`) and call-chain deadlock cycles are rejected immediately with non-zero exit to caller.
   - Child independently re-runs `ValidateAgentTarget` inside `sdk.AddAndGenerateTurnStream` (`pkg/agent/sdk.go:308`, `cmd/agent.go:479-533`) as defense-in-depth enforcement.

2. **Process Independence via `Setsid` & Stdio Redirection**:
   - Detached child sets `SysProcAttr: &syscall.SysProcAttr{Setsid: true}` (`cmd/agent.go:622-624`), acquiring a new session and process group isolated from parent interrupt/cancellation signals.
   - Child stdio: `stdin` and `stdout` redirected to `/dev/null` (`cmd/agent.go:595-602`); `stderr` captured to `<ws>/<target>/.detach/<correlation_id>.log` (`cmd/agent.go:585-594`).
   - Dispatch outputs a synchronous receipt naming the PID, correlation ID, and log path (`cmd/agent.go:654-656`).

3. **Child-Side Deadline & Watchdog Escalation**:
   - Detached turn duration is bounded in the child using `context.WithTimeout` (`cmd/agent.go:663-685`), defaulting to 15m (`--detach-timeout` or `WACKYPUB_DETACH_TIMEOUT`). (Replacing `--command-timeout-seconds`, which only bounds individual tool executions in `pkg/agent/agent_folder.go:530, 893-949`).
   - Watchdog goroutine terminates with `os.Exit(124)` if turn fails to unwind within 10s of context cancellation (`cmd/agent.go:673-678`).
   - Timed-out turn appends explicit notice to `session.jsonl` (`[Generation timed out - stopping here. Send another message (e.g. "continue") to keep going.]`) and commits an `assistant` event to git (`pkg/agent/sdk.go:344-351, 364-371, 380-387`), preserving role alternation.

4. **Fail-Fast Busy Target**:
   - Non-blocking lock check `TryAcquireSessionLock(agentDir)` (`pkg/agent/lock.go:21-23, 37-58`) uses `syscall.Flock(LOCK_EX | LOCK_NB)`. If held, fails immediately with `ErrSessionBusy (held by PID <pid>)`.
   - Checked synchronously in parent before spawn (`cmd/agent.go:532-536`); child enforces `WACKYPUB_FAIL_FAST_LOCK=1` (`pkg/agent/sdk.go:324-329`).

5. **Workspace-Commit Serialization**:
   - Shared-repo workspaces (`repoDir == wsDir`, `pkg/agent/git.go:226`) serialize stage-and-commit operations behind an exclusive flock on `<repoDir>/.git.lock` via `AcquireGitCommitLock` (`pkg/agent/lock.go:27-29`, `pkg/agent/git.go:216-222`), preventing index races.

6. **Self-Contained Dependency Architecture**:
   - Self-contained within `wackypub` using OS-level POSIX primitives (`Setsid`, `flock`, `context.WithTimeout`, stdio redirection). No module dependency on `github.com/colinrgodsey/wackyproc` and no PATH binary assumption.

7. **CWD Identity Anchor & Full Upstream Call Chain Propagation**:
   - Child working directory is pinned to caller's CWD (`child.Dir = cwd`, `cmd/agent.go:614`) so identity derivation (`looksLikeAgentDir`, `pkg/agent/workspace.go:164-166, 260-263`) anchors to caller.
   - Caller's full incoming `CallChain` is propagated onward in `AGENT2AGENT` (`cmd/agent.go:560-580, 635-641`) and `WACKYPUB_CALL_CHAIN`.
   - Per-request correlation ID minted via `GenerateTraceID()` (`pkg/agent/a2a.go:24`, `cmd/agent.go:545-556`) in metadata, distinct from chain `TraceID`. Cycle detection prevents re-entrant loops (`A prompt B -> B prompt --detach C -> C prompt A` rejected).

## Lifecycle
- **Steady State**: No background detached processes; sessions idle and consistent.
- **Triggered State**: Dispatch (`wackypub agent prompt --detach <target> <message>`) validates authorization and non-blocking session lock, writes receipt, and spawns detached child. Child acquires session lock, runs turn generation under 15m timeout, commits to git, releases lock, and exits.
- **Exit Conditions**:
  - Clean completion (exit 0): Turn persisted in target `session.jsonl` and committed.
  - Timeout: Notice turn committed, process exits (or watchdog exit 124).
  - Target busy: Parent fails synchronously with `ErrSessionBusy`.
  - Crash: Kernel automatically releases flock.
- **Supervision**: Zero-daemon architecture. Detached child is reparented to init (PID 1) upon parent exit, ensuring automatic reaping without zombies. Internal watchdog enforces timeout escalation. Diagnostics logged to `<ws>/<target>/.detach/<corrID>.log`.

## Non-Goals & Explicitly Out-of-Scope
- No real-time caller notification (no daemon, inotify, or unix socket push).
- No mid-turn injection into active caller sessions.
- No pub/sub or broadcast messaging.
- No cycle-guard or allowlist relaxation.
- No mailbox or inbox spool directories.
- No signaling-only `Mode` flag without execution.
- No suppression or artificial terseness in target output.
- No reply routing back to caller; output lives exclusively in target's `session.jsonl`.
- No deduplication of repeated dispatches or priority/depth limits.
- No guarantee the caller consumes or inspects target output.

## Rejected Alternatives
- **Mailbox / Inbox routing**: Solves response delivery rather than turn execution, reproducing `add` without triggering turns.
- **Bespoke daemon / supervisor**: Unnecessary complexity; self-contained OS detachment with PID 1 reaping handles lifecycle cleanly.
- **Signaling-only Mode annotation**: Inert metadata without execution mechanism.
- **Cycle guard relaxation**: Violates authorization model and risks two-lock deadlocks.
- **Goroutine-based detach**: Shares address space and lock table; deadlocks on session locks and fails when caller process terminates.

## Cost & Sizing
- Implementation: 150-250 lines across `cmd/agent.go`, `pkg/agent/lock.go`, `pkg/agent/git.go`, and `pkg/agent/sdk.go`.
- Test suite: ~500 lines across `cmd/detach_test.go`, `pkg/agent/detach_test.go`, and `pkg/agent/lock_test.go`.

## Verification & Proof of Implementability
Implementability and correctness verified via reference commits archived at `/home/moltbot/worktrees/a2a-detach.archived`:
- Commit `79fe890`: `D103: detached turn execution mechanism and bounded lifecycle`
- Commit `abaa90d`: `D103: tests for detached execution, fail-fast busy target, upstream chain, and timeout`
- Full test suite passing with `go test -race -count=1 ./...` (cmd: 1.08s, pkg/agent: 10.59s, pkg/config: 1.01s).

## References
- Authoritative Task Card: `tasks/wackypub/a2a-async-reply-pattern`
- Related Decisions: `D33` (A2A metadata), `D35` (per-agent git repos), `D51` (wackyproc process manager pattern), `D88` (turn continuation)


---

## Archon final framing review (2026-09-09)

### Pre-Shop Five verification

1. **Framing decision.** The finalized problem statement is correct: an authorized caller must trigger a complete target generation turn that executes and persists independently, rather than merely queueing input or routing a reply. No higher-level framing change is required.
2. **Actors and authority boundary.** The caller/parent dispatch, target agent/session owner, and detached child are explicit. Parent-side `ValidateAgentTarget` provides synchronous allowlist and cycle denial; the child repeats it defensively; target session locking remains the target’s boundary; CWD anchors identity; and the full upstream call chain is propagated. No authority relaxation is introduced.
3. **Lifecycle / activation contract.** Steady state, dispatch trigger, detached child state, target lock, clean completion, busy rejection, timeout/watchdog escalation, crash lock release, stdio capture, Setsid isolation, and reaping are explicit. The child-side `context.WithTimeout` is correctly distinct from per-tool `--command-timeout-seconds`.
4. **Durable success criterion.** The primary durable proof is a complete, correlated user-to-model turn in the target’s `session.jsonl` with its workspace commit, while the detached process reaches a terminal state without a leaked lock or worker. The referenced race-enabled tests cover execution, timeout partial-record persistence, busy-target behavior, upstream-chain preservation, and workspace-commit serialization.
5. **Explicit non-goals.** The decision already excludes reply routing, completion notification, deduplication, priority/depth limits, and any guarantee that the caller consumes the target output. It also excludes daemon push, mailboxes, mid-turn injection, cycle relaxation, and artificial output suppression.

### Rusty change-request verification

- **1 — Parent authorization before spawn:** present; child re-check is explicitly defense-in-depth.
- **2 — Setsid and explicit stdio redirection:** present; stdin/stdout use `/dev/null` and stderr uses a per-request log.
- **3 — Child-side timeout:** present; uses `context.WithTimeout`, watchdog escalation, and explicitly rejects treating `--command-timeout-seconds` as the turn deadline.
- **4 — Fail-fast busy target:** present; non-blocking lock probe returns holder PID in both parent and child paths.
- **5 — Workspace commit serialization:** present; shared-repository commits are serialized behind `.git.lock`.
- **6 — Dependency honesty:** present; implementation is self-contained and does not assume a wackyproc module or PATH binary.
- **7 — Full upstream chain propagation:** present; incoming call chain is preserved in AGENT2AGENT and WACKYPUB_CALL_CHAIN, with a fresh per-request correlation ID kept distinct from the chain trace.

### Verdict

**APPROVE-WITH-NOTES.** The spec is ready for implementation. The additions above make the durable success observable and the non-goal boundary explicit in the decision record itself; no mechanism or framing change is required.
