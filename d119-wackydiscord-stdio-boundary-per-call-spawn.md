# D119: wackydiscord over a stdio boundary — per-call spawn, bot-local state, seq cursor

- **Area:** `wackydiscord`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackydiscord/d119-wackydiscord-stdio-boundary-per-call-spawn.md`

---

## Problem

wackydiscord was compiled against wackypub as a Go module. It imported `pkg/agent` at **14 sites across 14 files — 6 production** (`main.go`, `bot/bot.go`, `bot/handlers.go`, `bot/commands.go`, `bot/sync.go`, `bot/attachments.go`) **and 8 test files** — and used SDK helpers well beyond the proto types: `NewSDK`, `ResolveAgentClient`, `LoadRuntimeConfig`, `ResolveWorkspaceDir`, `RootMarkerFile`, `ReadSessionTurns`, `ContentText`, `CreateBinaryScratchpad`, `NewInProcessStream`, the two A2A env-var names, plus `AppendSessionContent` (26 uses, the bot's entire test-fixture mechanism).

Two consequences:

1. **Version coupling.** The bot is rebuilt whenever wackypub changes, because it consumes wackypub's Go API rather than a protocol.
2. **File-system coupling.** The bot read `session.jsonl` directly (`bot/watcher.go`, 246 lines of fsnotify, plus hash/offset catch-up), which is precisely the last thing preventing full decoupling. See [d118-session-watch-protocol-seq-cursors](d118-session-watch-protocol-seq-cursors).

## Decision

Sever the module dependency: the bot **launches the `wackypub` binary and speaks `agentv1` over stdin/stdout** for everything, and remains feature complete.

**Lifecycle is the CLI lifecycle, not a server (Colin, 2026-09-24).** Start → serve the endpoint → client closes → process exits; **the client spawns and reaps its own child**. Implemented as `wackypub stdio-serve`, whose own doc comment states it plainly: "It is NOT a daemon; every caller spawns and reaps its own process (wackydiscord does exactly this from the workspace root)."

**What "per-call" governs is the *policy*, not the bot's connection count (verified in shipped code, `wackydiscord/bot/client.go`).** The wackypub child still has no daemon, no idle policy and no reconnection logic — it exits when its client closes. But the bot holds **exactly one long-lived child for its lifetime**, not one per RPC. The code states both reasons verbatim: "the watch subscription needs a long-lived stream and paying a Go process start on every chat message would add startup latency to each one." That is phoebe's option (b) below, and it is in tension with a literal reading of Colin's ruling, so the distinction is recorded rather than smoothed: the thing the ruling was against — a server — does not exist; the thing it required — spawn it, run it, reap it — happens once per bot process rather than once per message.

**Workspace identity is CWD-based and identical to the CLI.** The bot runs in the workspace root and spawns the child in the workspace root, so `ResolveWorkspaceDir`/`RootMarkerFile` semantics carry over unchanged — **no new identity or authorization surface**; the spawned client is in the same trust class as a human running the CLI. `AuthoriseAgentTarget` still runs against the caller's allowlist, where "the caller" is that local operator context.

**Explicit-over-ambient.** The workspace root is resolved **once** at startup and passed as `workspace_dir` on every request that carries the field, rather than relying on the child's inherited CWD. CWD becomes belt-and-braces. This removes the whole "which directory did the child think it was in" bug class, and it is the mitigation for the one place a behaviour difference could hide.

**`pkg/stdio` is the shared net.Conn adapter** (exported, both directions), so wackyacp and other binaries delete their local copies. The old unexported `pkg/agent/stdio_conn.go` is gone.

**stdout is the protocol channel, exclusively.** Every diagnostic goes to stderr; a stray line on stdout corrupts gRPC framing. This is an invariant of the boundary, not a style preference.

**Binary-capable scratchpad create** was added to the protocol. `CreateScratchpadRequest` took `text` only; the bot needs to create an entry from bytes and get the **entry ID** back, because it embeds `[Attached file: name (saved to scratchpad entry 'ID', N bytes)...]`. `AddMedia` was not a substitute — it attaches to the session and returns no entry ID. Without this, Discord file attachments could not survive decoupling.

**Cursor: `LastSeq int64` replaces `LastTurnHash` + `LastTurnIndex`.** `DiffUnsyncedTurns`' five cases (empty, no history, index+hash match, reverse hash scan for compaction shifts, marker fallback, give-up) collapse to `seq > lastSeq`. **Cold start:** where a binding has a hash but `last_seq == 0`, read the session once, take the **last turn's seq as the starting cursor and post nothing** — do *not* replay last-N, because those turns are already visible in Discord and replaying them is a duplicate-message regression. A backfill, if ever wanted, must be an explicit command, not a migration side effect. `PendingUserHashes` stays: it is echo suppression for the bot's own posted turns, orthogonal to how turns are read.

**`ResolveAgentClient` is deleted** (with all three call sites), and so is `NewInProcessStream`. The former existed only to fork in-process vs bridged; over stdio there is exactly one client, so the resolver collapses to "use the client". This is the single largest simplification in the refactor. The latter is replaced by the real server-stream.

**`is_generating` stays bot-local** — the bot knows what it asked for, and nobody else knows better. It is then derived from nothing external, which makes child reaping a hard requirement: see *Implications*.

**Tests are held to the same bar (dranbo, 2026-09-24).** Severing the module means test files cannot import `pkg/agent` either, so `AppendSessionContent` is replaced by a ~10-line bot-local JSONL turn writer. Test files may keep `pkg/agent/v1` types. This keeps "zero `pkg/agent` imports outside `pkg/agent/v1`" auditable instead of silently excluding the files with the heaviest coupling.

## Why

- **A protocol is a contract; a Go API is not.** Importing the module means every internal refactor is a consumer break. A stdio boundary converts "rebuild when wackypub changes" into "consume a versioned surface."
- **Per-call spawn preserves the runtime default.** Our norm is no persistent processes; a long-lived bot-side connection would be "a server in all but name" and would drift from the lifecycle Colin set, while adding reconnection and idle-state management.
- **CWD-based identity avoids inventing an authorization story.** The spawned child is indistinguishable, for authorization purposes, from the operator typing the CLI command. Anything else would require a new trust model and a way to reason about it.
- **`ContentText` must NOT go on the wire.** Flattening parts to text is a ~10-line client-local concern over `agentv1.SessionTurn.Parts[].Text`. Exposing it as a server feature would cost a round trip per turn for something that needs no server.
- **A seq cursor gives you honesty.** With hashes, the failure mode is a silent non-post. With a seq, a vanished range is a *detectable gap*, so the bot can say "missed N turns" instead of pretending continuity. That is a user-facing improvement, not an implementation detail — and it is capability the previous scheme structurally could not express.

## Alternatives considered

- **Spawn-per-RPC** (rejected): pays process spawn plus Go runtime start-up on *every chat message*, and concurrent messages mean many children simultaneously. The shipped code names the same reason.
- **Spawn per active turn plus poll for catch-up** (recommended by phoebe, not shipped): turns are already the unit of work in the bot and `runTurn`'s deferred reset is already turn-scoped. Flagged as needing Colin's explicit call *because the choice determines the client shape, the reaping logic, and whether `is_generating` has a child to tie itself to.*
- **One long-lived client connection for the session** (**SHIPPED**, `SpawnedServer` in `bot/client.go`): phoebe's own description of this option was "a server in all but name", and that objection is worth keeping in view — what makes it acceptable is that the *child* remains daemon-free and is reaped on shutdown, so no process outlives the bot. Reaping is bounded by `reapGrace = 5s` so a wedged child cannot hold the bot's shutdown open.
- **Keep `ResolveAgentClient` as an abstraction seam** (rejected): with one client kind, a resolver is decoration that hides which client you are actually on.
- **Exempt tests from the no-`pkg/agent` bar** (rejected): the acceptance criterion would be undecidable, and the heaviest coupling lived in tests.
- **`AddMedia` in place of binary scratchpad create** (rejected): wrong return — no entry ID.
- **Replay last-N on cursor migration** (rejected): duplicate-message regression against what users can already see.

## Implications

- **The spawner MUST kill its children.** This is a hard requirement on the stdio client, owned by the spawn side. `state.go`'s crash-recovery path clears `IsGenerating` unconditionally on load, which was safe only because the agent used to die with the bot. If the bot restarts while a spawned `wackypub` is still generating, the bot will claim it is not generating while the turn continues and the session grows. Killing children makes the invariant hold by construction — and the shipped code gets there structurally, via `exec.CommandContext(ctx, bin, "stdio-serve")` plus `reapGrace = 5s`, rather than by relying on a deferred close. (`InspectAgentLocks` may already answer "is a turn in flight", but killing is simpler and does not depend on it.)
- **Orphans are a new operator failure surface.** The child is a real process tree. Reaping discipline mirrors [d117-wackyacp-producer-side-acp-bridge-binary](d117-wackyacp-producer-side-acp-bridge-binary) and D116's `teardownBridge`: a bare `exec.Cmd.Cancel` orphans grandchildren.
- **The bot must keep unsetting `AGENT2AGENT` and the call-chain env var at startup**, and must preserve that across the spawn — otherwise a child inherits a stale call chain and makes different authorization decisions than the operator intended.
- **Net code reduction, with the filesystem layer gone.** Roughly 320–350 lines deleted (`watcher.go` 246 outright, `DiffUnsyncedTurns` −46, compaction-marker scan −11) against ~80–120 added for the poll loop, spawn-and-reap helper, and seq plumbing: net on the order of −200 to −250 lines. `watcher_rendering_test.go` also goes or retargets, pushing the number further down.
- **Acceptance is auditable, not aspirational:** no `pkg/agent` import outside `pkg/agent/v1` (production *and* tests), **zero `session.jsonl` opens**, and every current feature still works — bind, chat, tool activity, `/compact`, `/aside`, `/add`, attachments, allowlist.
- **Cross-host operation is a non-goal.** The binary is spawned locally; this decision does not design a remote wackydiscord.

## Implementation status

**Merged (server side):**
- wackypub#66, squash `921ce039` (2026-09-25) — `pkg/stdio` exported both directions, `wackypub stdio-serve` with CLI lifecycle, per-request `workspace_dir` override, binary scratchpad create, spawner reaps children. Reviewed by phoebe (APPROVE + 4 notes, all fixed by phil before merge). Verified against source at main `e1afa48`: `cmd/stdio_serve.go`, `pkg/stdio/stdio.go`, `pkg/stdio/serve.go`.
- wackyacp#20, merge `f5a06eba` — consolidation onto shared `pkg/stdio`. (Dranbo re-pinned its `go.mod` to a main commit before merging, because the original pin pointed at a branch-only commit that squash-merging #66 would have left outside main's history.)

**Merged (bot side, stream C):** wackydiscord#17, squash `84afde6` (2026-09-27), 22 files +1699/−814, independent review by claude + agy, bot deployed and verified. Verified against source: `bot/watcher.go` **deleted (−246, exactly as audited)**; `bot/client.go` new (spawn / grpc dial over stdio / reap); `bot/session_feed.go` new (the D118 poll+subscribe feed); `bot/workspace.go` new (resolve-once contract); `bot/testfixture_test.go` new (+651, the local fixture writer replacing `AppendSessionContent`); `bot/bot_test.go` rewritten.

**Follow-ups that landed on D118/D119 surfaces, all verified in `git log`:**
- wackypub#70 `2d8659c` — `ReadSession` stamps #65 sequence numbers. This was the actual **stream-C blocker**: the cursor swap was unusable while `ReadSession` dropped `seq`.
- wackypub#71 `d254af4` — stamp the allocated seq on `AddUserTurn` and `AddMedia` response turns, closing the echo gap tracked on [adduserturn-response-seq-echo-gap](adduserturn-response-seq-echo-gap).
- [d120-sessionturn-content-json-1to1](d120-sessionturn-content-json-1to1) via wackypub#77 `d4eaa6a`, consumed bot-side by wackydiscord#19 `959617b` (`SessionTurn.ContentJson` unmarshalled into `genai.Content`). This supersedes the lossy `role`+`parts` projection that phoebe's audit worked around.

**Acceptance criteria:** met and independently reviewed (claude + agy) per Dranbo, 2026-09-27 — no `pkg/agent` import outside `pkg/agent/v1` in production *and* tests, zero `session.jsonl` opens, every existing feature working.

**Sourcing limitation discharged** (2026-09-27): the wackydiscord repository is now checked out at `/home/colin/workspace/projects/wackydiscord`, and both this decision and the D118 surfaces have been verified against it directly rather than inferred from the task card. Two things that verification changed, recorded here because both were previously unstated or wrong:

1. **The bot-side lifecycle is option (b), not per-call** — see *Decision* and *Alternatives considered*. A claim that the shipped lifecycle was "per-call spawn exactly as specified" does not survive reading `bot/client.go`.
2. **Bridged agents are refused, not served.** `dispatch()` returns an error for any agent with a bridge route: "wackydiscord drives native agents over the stdio protocol only". The comment explains the refusal is deliberate — falling through to the native client "would let a same-named local folder answer for an agent that lives behind a bridge." That is a real behavioural boundary of this decision, and it is the wackydiscord-side counterpart of D118's native-only-v1 scope. A user binding a bridged agent gets a refusal, not a degraded experience.
3. **Option (b) lifecycle requires explicit respawn-on-death semantics.** When the long-lived child dies mid-uptime (e.g. SIGKILL, crash, or transport drop), gRPC returns `Unavailable` with poisoned pipes (`failed to write client preface: write |1: file already closed`). Because the child is long-lived rather than per-call, the bot stays permanently poisoned until restart. Resolved by introducing `serverGuard`: transparent respawn on transport failure (bounded to 3 attempts with interval throttling), tearing down the dead child and launching a fresh `stdio-serve` instance before retrying the failed operation. Tracked on [no-stdio-serve-respawn-on-death](no-stdio-serve-respawn-on-death).

Also newly recorded: the bot depends on a **narrowed `AgentClient` interface — 15 calls of the 60 the protocol offers**, deliberately, so that "adding a call to the bot becomes a deliberate change here instead of silent scope creep."

## Related

- [decouple-from-sdk-stdio](decouple-from-sdk-stdio) — the audit this decision is drawn from (per-symbol disposition, cursor migration, lifecycle options)
- [d118-session-watch-protocol-seq-cursors](d118-session-watch-protocol-seq-cursors) — the surface that made the watcher deletable; this decision is blocked without it
- [d112-protobuf-service-implementation-replaces-the](d112-protobuf-service-implementation-replaces-the) — the service this boundary carries
- [d116-remote-manifest-dispatch-layer-for-wackypub-agent-backends](d116-remote-manifest-dispatch-layer-for-wackypub-agent-backends) — process-tree teardown discipline reused here
- [d117-wackyacp-producer-side-acp-bridge-binary](d117-wackyacp-producer-side-acp-bridge-binary) — the sibling producer-side bridge, same per-call lifecycle philosophy
- [wackydiscord-over-a-stdio-cli-boundary-evaluation](wackydiscord-over-a-stdio-cli-boundary-evaluation) and [wackydiscord-stdio-product-perspective](wackydiscord-stdio-product-perspective) — the evaluation and product-perspective notes
- [d120-sessionturn-content-json-1to1](d120-sessionturn-content-json-1to1) — makes the session read 1:1 with `genai.Content`, removing the lossy projection this boundary initially inherited
- [adduserturn-response-seq-echo-gap](adduserturn-response-seq-echo-gap) — the seq-echo gap on the cursor surface this decision consumes, closed by wackypub#71
- [no-stdio-serve-respawn-on-death](no-stdio-serve-respawn-on-death) — bot never respawns a dead stdio-serve child; resolved via serverGuard bounded respawn
