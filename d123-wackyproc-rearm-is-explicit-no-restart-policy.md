# D123: wackyproc stays zero-daemon - rearm is explicit, no auto-rearm, no restart policy

- **Area:** `wackyproc`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d123-wackyproc-rearm-is-explicit-no-restart-policy.md`

---

## Status

Proposed 2026-12-15 by Claude (cloud session, TPM). Number allocated by dranbo. Ratified by Colin as written, 2026-12-15.

## Decision

**wackyproc stays zero-daemon: re-running a job is an explicit act, never a policy.**

1. `wackyproc rearm <id>` starts a new job from a finished record (same tool, args, cwd, agent folder; tool resolved again from `tools/`). It is the only way a job runs again.
2. No automatic re-arming. A job does not restart itself after its completion has been delivered (`run --rearm` or similar).
3. No crash recovery. No restart policy (`--restart on-failure`, backoff, retry caps). A job killed by a crash or a service restart stays finished until something rearms it.

## Problem

Watchers (jobs that exit on an event so their completion wakes the agent) have to be started again after every event, and a service restart kills every running job. Two automatic answers were on the table: auto-rearm after delivery, and a systemd-style restart policy.

## Options considered

- **Manual rearm only** (chosen).
- **Auto-rearm after delivery.** Saves one step per event, but needs a crash-loop guard, and it patches over the real gap: between exit and rearm, the watcher is not watching. That gap is addressed instead by letting a running job wake its agent without exiting ([notify-from-running-job](notify-from-running-job)).
- **Restart policy with backoff.** Standard for service managers, but it makes the supervisor something that has to stay alive to restart things: a daemon by another name.

## Rationale

D51 built wackyproc around "nothing running except when a process is actually being supervised" and "state lives entirely on disk". Every automatic option adds a component that must keep running and keep deciding. The membership test (philosophy Principle 2) says capabilities default to commands plus hooks; an agent, a script or a hook can call `rearm` whenever it decides to, which keeps the decision visible and attributable.

## Consequences

- After a service restart, whoever owns a watcher rearms it (the wackyproc skill's "Watchers" section says how).
- Any future proposal for automatic restarts must first answer why it is not a daemon, and cite this decision.

## Related

- [d51-wackyproc-a-zero-daemon-background](d51-wackyproc-a-zero-daemon-background)
- [rearm](rearm) (implemented as wackyproc #35, c60a526)
- [notify-from-running-job](notify-from-running-job)
- [philosophy](philosophy) Principle 2
