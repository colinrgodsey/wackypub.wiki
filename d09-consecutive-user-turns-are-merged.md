# D9: Consecutive `user` turns are merged only at request-build time, never in storage

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d09-consecutive-user-turns-are-merged.md`

---

`MergeConsecutiveUserTurns` runs inside `GenerateTurn` and
`CheckAndCompactSession`, right before a request is sent to the model. It is
never applied to what `AppendSessionContent`/`WriteSessionTurns` persist.

**Why**: `session.jsonl` legitimately accumulates consecutive user turns
(multiple `add` calls without an intervening `generate`, and the injected
system-prompt+memory turn landing before whatever the first real turn is,
which is usually also `user`). Storage should stay a simple, permissive log
of what actually happened. Some backends' chat templates reject or
mishandle non-alternating roles, so the *request* needs normalizing, but
collapsing turns in storage would throw away the actual turn boundaries for
no benefit.
