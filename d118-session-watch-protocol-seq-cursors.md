# D118: session watch protocol — seq-stamped event stream over the shared log, no daemon

- **Area:** `session`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/session/d118-session-watch-protocol-seq-cursors.md`

---

## Problem

Frontends that want to show an agent working had no protocol surface to consume. wackydiscord and humans read `session.jsonl` **directly**: `bot/watcher.go` was 246 lines of fsnotify with 400/1200 ms debounce, plus hash/offset catch-up, plus a `<COMPACTION_NOTICE>`/`<CONTINUATION>` marker scan. Three problems follow from that:

1. **Module coupling.** A consumer that opens the file is bound to the file's format and to the module that writes it. This is the one thing that blocked [decouple-from-sdk-stdio](decouple-from-sdk-stdio) — "wackydiscord should only call wackypub over the protocol, which is entirely possible now EXCEPT for session-file watching" (Colin, 2026-09-23).
2. **Position is not addressable.** File offsets and content hashes are not stable under compaction: compaction replaces the turn prefix, so a positional or hash-anchored consumer must re-derive where it was from content and marker strings. That derivation was the entire complexity of `DiffUnsyncedTurns`.
3. **No observation surface at all** for passive watching — a bound Discord chat cannot watch an agent while *another* agent is talking to it, because our default is no persistent processes and nothing exposed the stream.

## Decision

Serve session events over a protocol stream keyed by a **monotonic sequence number**, and retire the file *watch* — not the file.

**Topology: N independent readers over one shared log (Colin, 2026-09-24).** No multiplexing service, no daemon, no client registry inside wackypub. The durable log is what we already append to; many processes may read it concurrently, and the substrate handles fan-out rather than a coordinator.

**Seq is inferred from the log, not a watermark file (amended 2026-09-28).** The original design kept `session.seq` (one file per agent) as the authoritative monotonic counter: `NextSeq` acquired the cross-process session flock plus an in-process mutex, and `writeSeqFile` wrote a unique temp name (`session.seq.*.tmp`), fsynced, then renamed. A missing or corrupt watermark was recovered by scanning `session.jsonl` (`RecoverSeq`), with pre-seq legacy turns treated as occupying `1..N`.

**D118 amendment (Colin 2026-09-29): session.seq NEVER existed. Full reversal, not softened.** Colin, verbatim: "we're still backwards supporting session.seq - lets not do that. lets pretend it never existed and only use session.jsonl. the backwards compat is lots of baggage we dont need to hold on to." The code therefore has ZERO references to session.seq: no read, no write, no delete, no check, no orphan handling, no compat branch, no migration. `NextSeq` infers the next value by seeking to (not scanning) the last line of session.jsonl under the existing cross-process session lock; `AppendSessionContentGetSeq` holds the lock across BOTH inference and append so the tail advances before release. Pre-#65 legacy rows (no seq key) and tail-without-seq edge cases use a max-inference fallback that treats each unsequenced row as occupying 1..N - this is CORRECTNESS FOR THE LOG FORMAT, not back-compat with the file. The #65 race class existed only because of the derived file; with inference from the log under the session lock it is structurally gone. A stray session.seq left on disk from the brief window is inert - never referenced.

**Two surfaces over one event source:**
- `ReadSessionEvents{agent_id, since_seq|last_n}` — one-shot poll, so consumers stay **ephemeral**. `head_only` returns only `baseline_seq`/`latest_seq`/`latest_turn_seq`.
- `SubscribeSession{..., live_only}` — server-streaming push for consumers that want it.

Plus a CLI skin: `wackypub agent <id> watch [--raw] [--since-seq N] [--last N]`. `--raw` emits **verbatim file bytes**, so an existing `tail -f session.jsonl` habit transfers unchanged. One persistent process per consumer is justified exactly like `tail -f`: persistence lives in the client that chose to run it.

**Cursors are client-side.** The server keeps no per-consumer state at all. The only server-side addition is the seq counter.

**Replay-then-live.** Open with replay (`since_seq` or last-N), then go live. Registration precedes the snapshot read.

**Backpressure is honest.** Per-subscriber buffering (`maxSubscriberBuffer = 64`); when a buffer fills, the **oldest** pending events are trimmed and `lastEmittedSeq` advances only over what was actually sent, so the remainder is re-read from disk on the next pass. `dropped_events` is reported on the stream. A slow consumer loses latency, never the tail, and never silently.

**Durable replay = session turns + live-only ephemerals.** There is no separate tool-journal file. Colin's ruling, verbatim from [retire-session-watch](retire-session-watch) ("DECISION: the journal is REMOVED", 2026-09-25):

> "replay = session turns + live-only ephemerals. yeah lets ditch the extra journal. its a whole new file, whole extra mechanism, just to log a thing that doesnt actually happen (its an attempt, not an effect)."

**Visibility inherits `ReadSession`** — if you can read the session you can watch it. No new authorization class.

## Why

- **A daemon would be a worse answer to the same question.** A multiplexing service needs a lifecycle, an idle policy, crash recovery, and its own state — and it becomes the thing you now have to watch. The shared log already provides fan-out; a coordinator adds a serial bottleneck and a second source of truth about who is listening.
- **A seq is the only cursor primitive that survives compaction.** Content hashes vanish when the prefix is replaced; an integer does not. It also makes loss *detectable*: a vanished range is a gap, which is strictly better than a hash mismatch that the consumer can only guess about.
- **Poll and stream are the same read, different eagerness.** Keeping both means wackydiscord can stay request/response — it already holds a protocol client — while humans and future frontends get push. One event source, so the two can never disagree.
- **`--raw` byte-identity is what makes retirement acceptable to humans.** Retiring a watch that people rely on means giving the habit somewhere to go, not merely deleting code.
- **Attempt vs effect.** A tool call that was denied or failed and produced no effect has no durable representation in the session. A journal would have logged attempts, which conflates "the agent tried" with "something happened" — and the cost of that conflation is a whole extra file, its own seq path, its own pruning at compaction, and its own failure modes. The in-tree defense (compaction events that write no turn; rows outliving archived turns; a redacted/bounded projection) was documented in good faith at `c07a9d7`, verified to hold, and still judged insufficient *as a reason to keep a mechanism*.
- **Not building visibility nobody asked for.** A live-only denial announce is "nice but not necessary"; compaction and aside internals may be opaque — "it is in every other harness" (Colin).

## Alternatives considered

- **Multiplexing daemon / broker process** (rejected): reintroduces exactly the persistent-process class our runtime default avoids, and becomes a new failure surface to monitor.
- **Client registry inside wackypub** (rejected): server-side per-consumer state is the thing cursors exist to avoid.
- **CLI-only wrapper over the file** (rejected): wackydiscord must consume a *protocol*, or the decoupling goal fails. This was archon's 2026-09-23 recommendation and it governed the shape.
- **Keep file-watching and standardize the hash/offset catch-up** (rejected): it is the problem, not a solution — the five cases in `DiffUnsyncedTurns` exist only because a hash can silently vanish.
- **Keep the tool journal** (rejected after a documented defense — see *Why*).
- **Build a denial/retry breaker** (rejected, risk explicitly accepted): a denial is `err == nil`, so it never feeds the failure breaker and in fact resets it; loops are bounded by `maxToolTurns` (~300 model calls). "i think this is fine" (Colin). **Do not build this.**

## Implications

- ~~The agent directory gains one more state file, `session.seq`~~ (amended 2026-09-28: the watermark is removed; no state file beyond session.jsonl). Its *rewind* is still **detectable and reported** via `rolled_back` / `baseline_seq` / `rewound`. Consumer obligation: handle four cursor-state fields, not one. Note: the #65 race class (35 duplicate allocations before the temp-name fix) existed only BECAUSE of the derived watermark file - with inference from the log under the session lock, that class is structurally gone.
- **Detection is the product answer to restoration.** A cursor above the seq of a restored or copied agent dir used to stall silently forever (`rewound=false`, zero events). It now reports `rolled_back`, and the consumer resets to `baseline_seq`.
- The fsnotify dependency disappears from consumers entirely.
- **Live delivery is a latency property, not a correctness property.** The subscribe loop re-reads the file on a 50 ms ticker regardless of registration order, so correctness never depends on wake ordering. The no-gap guarantee comes from register-before-snapshot, and it is pinned by `TestReplayThenLiveNoGapLoadBearingOrdering`.
- Bridged agents (agy/claude over [d117-wackyacp-producer-side-acp-bridge-binary](d117-wackyacp-producer-side-acp-bridge-binary)) are **out of scope for v1 — native agents only.** Mapping bridged sessions is wackyacp work and is likely v2. This is a stated non-goal, not an oversight, but it is a real gap for anyone watching a bridged agent today.
- The journal removal means there is no durable record of denied or failed tool attempts. Debugging those is a live-watch or model-context concern, not a forensic one.

## Implementation status

**Merged** — wackypub#65, squash `9f2405a5` (2026-09-26), after Colin's LGTM. 18 files, +3360/−229. Author: agy. Changer: phoebe. Reviewers: rusty (rounds 1–2), Colin (change request), agy (verification).

Final scope: seq stamping, `ReadSessionEvents`, `SubscribeSession`, `wackypub agent <id> watch`, cross-process seq safety, and journal-free replay — the two-file event source lived and died inside this single PR.

**Watermark removal (the amendment above) merged** as wackypub#83 (squash `00669d1`), then hardened by #88 (`c5fd90c` - tail seek sized to the persist bound, scan on unparseable tail), #99 (`983a9a0` - fail-closed on unscannable log), and #101 (`bf2db9c` - bounded alloc-bump map). Acceptance re-verified on main `6361e92` (2026-10-03): 5x25 cross-process zero duplicates, stale-file inertness, 100k-turn perf (tail inference 13.94 us/op).

Two review findings are worth preserving because they are easy to re-introduce:
- **Cross-process seq safety.** `writeSeqFile` originally used a *fixed* temp path and `NextSeq` was guarded only by an in-process mutex. Measured across 5 processes × 25 attempts: 88 allocations, 53 distinct values, **35 duplicates** — and since subscribers dedup on `ev.Seq <= lastEmittedSeq`, a duplicate seq means an event dropped silently and permanently. The goroutine-based concurrency test could not detect it by construction; the test must use separate processes.
- **Trim direction.** Trimming kept the *newest* pending events and dropped the *oldest*, so a 100-event burst permanently lost seq 2–37 below `lastEmittedSeq`. Fixed to trim the oldest and advance only over what was sent.

## Related

- [retire-session-watch](retire-session-watch) — the full history: archon's design, Colin's topology ruling, both review rounds, the journal decision, the merge
- [decouple-from-sdk-stdio](decouple-from-sdk-stdio) — the consumer this unblocks
- [d112-protobuf-service-implementation-replaces-the](d112-protobuf-service-implementation-replaces-the) — the service surface these two RPCs extend
- [d117-wackyacp-producer-side-acp-bridge-binary](d117-wackyacp-producer-side-acp-bridge-binary) — the bridged-agent case explicitly deferred to v2
