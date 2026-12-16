# D112: Protobuf Service Implementation Replaces the SDK Facade; CLI Becomes an In-Process Client

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d112-protobuf-service-implementation-replaces-the.md`

---

# D112: Protobuf Service Implementation Replaces the SDK Facade; CLI Becomes an In-Process Client

## Status

Accepted (2026-09-13). Revised 2026-09-13 to drop the bufconn transport layer after Colin review; this revision supersedes the prior published text. Synthesizes and supersedes both source drafts (agy D111, phil D115).

Parent task: `tasks/wackypub/replace-sdk-with-protobuf-service-impl-cli-becomes`
Inputs: agy draft (263 lines, "D111"), phil draft (146 lines, "D115"), 2026-09-12 workshop framing, Colin's 2026-09-13 transport correction (this revision).

## Context

WackyPub's founding contract is D11: "the CLI is a thin wrapper over `AgentSDK`; every SDK method gets a CLI command." That contract does not hold in practice, and both source drafts independently converge on the same evidence:

1. **Two hand-synchronized surfaces.** Every capability needs a Go signature in `pkg/agent/sdk.go` and a Cobra command in `cmd/agent.go`/`cmd/workspace.go`, kept in lockstep by review discipline rather than by anything the compiler enforces. D104 is the concrete failure: `FolderAgent.RunWithRunner` was orphaned when `cmd/agent.go` moved on to `GenerateTurnStream`, and nobody noticed until a dedicated cleanup cycle.
2. **Streaming has no CLI shape.** D69's `iter.Seq2[string, error]` turn generators can't be expressed as a CLI flag or a flat byte round-trip. Every consumer — the discord watcher, the D103 detached-turn child, the compaction seed path — hand-rolls its own chunk framing.
3. **Consumers multiplied beyond the CLI.** wackydiscord drives `AgentSDK` directly; the D103 detached child re-execs the CLI binary; compaction runs the real runner in-process. Each has grown slightly different assumptions about what "a turn" is.

`AgentSDK` today exposes 26 public methods across five shapes: simple unary reads, `iter.Seq2` streams, long-running turn execution, a fire-and-forget control signal (`CancelTurn`, D85), and context-bounded maintenance (`CompactSession*`, `InspectSessionContext` D93, `InspectAgentLocks` D100).

The 2026-09-12 workshop with Colin rejected "maintain two shapes by convention, harder this time" and set the frame this decision implements: collapse the two surfaces into one generated shape, in-process only for v1.

## Decision

Replace "CLI mirrors SDK" with **"CLI calls the SDK through a protobuf-generated interface; the Go service implementation IS the SDK."**

1. A canonical protobuf service (`wackypub.agent.v1.AgentService`, `proto/wackypub/v1/agent.proto`) becomes the interface of record for all 26 current methods.
2. The `AgentSDK` struct in `pkg/agent` implements the generated `AgentServiceServer` interface directly. External Go importers keep the same import path (`github.com/colinrgodsey/wackypub/pkg/agent`) — nothing moves.
3. **The CLI calls `AgentSDK` methods directly, in-process, with proto-typed request/response structs — no transport, no serialization, no listener, no client stub.** This is the point of Colin's 2026-09-13 correction: a Go gRPC service implementation is just a regular struct satisfying a generated interface. That struct is fully usable as a plain Go value. `cmd/agent.go` constructs a `*v1.AddUserTurnRequest{...}` and calls `sdk.AddUserTurn(ctx, req)` the same way it calls any other Go method today — the generated interface is the compiler-enforced contract, not a network (or in-memory-network) boundary. The gRPC server registration, client stub, and bufconn listener that an earlier draft of this decision specified are **not built for v1**; they're reserved for the day a remote/hosted service (Q1) becomes real, at which point the same `AgentServiceServer` implementation gets wrapped in an actual `grpc.NewServer()` without changing the implementation itself.

### Q4 — stack: grpc-go + buf, for codegen only

Both source drafts picked grpc-go + buf for the same reason — footprint: `google.golang.org/grpc` and `google.golang.org/protobuf` are already indirect dependencies via `google.golang.org/adk/v2`/`google.golang.org/genai`. That reasoning still holds, but the shape of what we use from it has changed:

- `buf generate` (via `buf.yaml`/`buf.gen.yaml`) still produces `protoc-gen-go` message structs and a `protoc-gen-go-grpc` `AgentServiceServer` interface. **We use only the generated types and the interface definition — never `grpc.NewServer`, never a generated client stub, never a listener of any kind (real or in-memory).** The interface is pure Go: a set of method signatures the compiler checks `AgentSDK` against. That's the entire value we take from grpc-go's codegen for v1.
- Generated `*.pb.go` / `*_grpc.pb.go` files are still committed to the repo; `go build`/`go test` never depend on `buf` having run. CI still runs `buf lint` and `buf breaking`.
- Turn generation keeps its `iter.Seq2[string, error]` shape internally. The proto `stream` keyword in `rpc AddAndGenerateTurnStream(...) returns (stream GenerateTurnStreamResponse)` still documents the *shape* of the contract (one request, many responses) and still generates the `oneof`-typed `GenerateTurnStreamResponse` message used for each yielded chunk — but nothing pushes those messages over a stream transport. The CLI calls the method, gets back the same `iter.Seq2` it gets today, and ranges over it in-process, exactly as now.
- This is the leaner reading of "you already ship this package": we use its codegen, not its runtime. Net-new linked runtime surface from grpc-go is effectively zero, because we don't invoke any of its serving/dialing machinery.

### Q5 — wire stability

Unchanged. Internal and churn-friendly for v1; no cross-version compatibility promise until a genuinely external (out-of-process) consumer exists — the event that would be the first reason to actually stand up the gRPC server this decision currently leaves unbuilt.

### Q1/Q2 — boundaries (unchanged)

In-process only, and now more literally so than the original text: there is no transport at all, real or simulated, until a Q1-scope hosted-service decision says otherwise.

### Resolved sub-decisions (settled here, not left open)

- **Errors**: domain errors (`ErrSessionBusy`, target-authorization failures) are returned as plain Go errors wrapping the same information they carry today (holder PID, denial reason), typed against the proto request/response shape where relevant. gRPC status codes and `google.rpc.Status`/`anypb` details are deferred until an actual gRPC server exists to emit them — inventing status-code mapping for a transport we don't run in v1 would be speculative.
- **`AddMedia`**: unary method with a bounded `bytes media_data` field on the request struct. Still the right call independent of transport — it matches the existing 10MB ceiling either way.
- **Cancellation parity**: `CancelTurn` remains its own method on the interface, called directly by the CLI on SIGINT alongside the existing context-cancellation path — same behavior as today, now backed by a typed request struct instead of a positional argument.
- **Generated-artifact location**: `proto/wackypub/v1/agent.proto`, generated output in `pkg/agent/v1/`.
- **"Zero breakage" claim, corrected** (still holds under this revision): import path unchanged; method *signatures* change from positional Go args to proto request/response structs. No compatibility facade — external callers are migrated explicitly per the inventory step below.

## Consequences

### Positive
- Drift is deleted by construction: a D104-class orphaned method becomes a compiler error against the generated interface.
- **Runtime behavior is close to a no-op change.** The CLI calls a Go struct's methods in-process today; it calls a Go struct's methods in-process after this decision too. What changes is that the shape of those methods is now generated from one schema instead of hand-matched by two authors.
- Streaming keeps a documented contract (the `oneof` response message) without requiring any actual stream transport to get the benefit.
- Tests can construct request structs directly and call methods with no process boundary to fake.
- Effectively zero new runtime dependency weight — we don't run any of grpc-go's serving code, only its generated types.
- acpx / persistent-session integration is still cheap *later*: if a session host ever wants a real service boundary, the `AgentServiceServer` implementation is already there to wrap in `grpc.NewServer()` — that step is deferred, not foreclosed.
- CI still gets schema guards for free (`buf lint`, `buf breaking`).

### Negative
- No per-call marshal/unmarshal tax to accept, and no bufconn plumbing to write or maintain — this revision removes cost that the prior text had accepted as a tradeoff, rather than trading it for a new one.
- The proto schema is still load-bearing: signature changes flow through `.proto` + `buf breaking` + regen instead of a plain Go edit.
- Generated code is still a real new surface (`proto/` tree, `*_grpc.pb.go` files) even though the grpc-specific parts (server registration boilerplate, client stubs) are dead code in v1 — unused but present, and worth a comment in the generated-code wrapper explaining why.
- Signature churn still hits the same narrow set of external callers (agy's consumers, wackydiscord) — unchanged by this revision.

### Neutral
- CLI command surface unchanged; only the internal call shape changes.
- `agent generate` streaming to stdout is unchanged; the CLI still ranges over the same kind of iterator it does today.

## Alternatives considered

Unchanged from the original synthesis except where the transport question directly bears on them:

**A. Continue "CLI mirrors SDK" by discipline.** Rejected — D104 is direct evidence the discipline already failed once.

**B. Connect-RPC.** Still not chosen, and the reasoning weakens further under this revision rather than strengthening: since v1 runs no transport at all (not even bufconn), the HTTP/1.1-friendliness that made Connect worth a second look no longer differentiates it from grpc-go for *this* decision. It remains the right reopen candidate if and when a real hosted service (Q1) is proposed.

**C. grpc-go + buf, codegen-only (chosen, revised).** Already in the module graph; the generated `AgentServiceServer` interface is the structural guarantee this decision buys, and per Colin's correction we get that guarantee without building or running any serving machinery.

**D. Hand-rolled dispatch.** Still rejected — irrelevant to the transport question; the hand-rolled *interface* was always the problem, not the transport.

**E. `--proto` flag bolted onto existing CLI commands.** Still rejected — keeps the hand-built CLI layer as the primary shape.

## Migration strategy

Unchanged in structure; the meaning of the "two-step window" is narrower and more honest under this revision.

### Flag-gating shape

Same per-method allowlist: `WACKYPUB_PROTO_METHODS` (env var / `wackypub.yaml`), empty by default. A listed method's CLI command builds a proto request struct and calls the new method signature; an unlisted method still calls the old positional-argument signature. **Both sides call the same in-process `AgentSDK` struct either way** — the flag no longer chooses between two transports (there was only ever going to be one, and now there's zero), it chooses between two *call signatures* into the same implementation. That's a smaller, more honest two-step window than the original text described.

### Ordering (unchanged)

1. **Read-only unary queries first** — `ListAgents`, `InspectAgent`, `ReadSession`, `ReadMemory`, `RenderSystemPrompt`, `InspectSessionContext`, `InspectAgentLocks`.
2. **Streaming turn methods second** — `GenerateTurnStream`, `AddAndGenerateTurnStream` (+ non-streaming siblings). Still migrated early, but the canary question changes: it's no longer "does bufconn handle backpressure correctly," it's "does the proto request struct capture everything the positional args did, and does the `iter.Seq2` composition still work when the impl is called directly." Cheaper to answer than the original question, and still worth answering before ten more methods commit to the request-struct pattern.
3. **Stateful mutations third** — `AddUserTurn`, `AddMedia`, `CancelTurn`, `StripSignatures`, `CompactSession` (+ variants), full scratchpad CRUD.
4. **Side-effectful / background last** — git commit hooks, compaction's runner path.
5. **Cutover** — once every method's allowlist entry is permanent, remove `WACKYPUB_PROTO_METHODS`; the proto-typed signature is simply how `cmd/agent.go` calls `AgentSDK`.

### External-caller inventory (unchanged)

Still a hard gate on cutover: enumerate every module importing `pkg/agent` directly (wackydiscord, agy's consumers, other sub-agent tooling) and migrate each with its own PR before Phase 5.

## Open questions

1. **Streaming backpressure — dissolved for v1.** The original open question (bounded-channel sizing for a push-based stream into a pull-based iterator) no longer applies: there is no stream transport, so there is nothing to buffer. If a real gRPC server is ever stood up for a Q1 hosted service, this question returns at that time, not before.
2. **Does the D103 detached-turn child adopt the proto-typed call signatures, and when?** Unchanged from the original: D103 re-execs the CLI binary today and has its own lifecycle guarantees (timeouts, watchdog, lock semantics) this decision shouldn't casually perturb. Left as a follow-up, likely after Phase 3.
3. **Connect-RPC reopen condition.** Unchanged in substance, restated under the revision: if a hosted/networked service is proposed before the wire-stability milestone, re-evaluate grpc-go vs. Connect *then*, against whatever that proposal actually needs — at that point we'd be choosing a real transport for the first time, not revisiting a choice we already exercised.

## References

- D11 — "The CLI is a thin wrapper over `AgentSDK`" (the contract this decision replaces)
- D69 — `iter.Seq2` turn iterator
- D85 — `CancelTurn` control signal
- D93 — `InspectSessionContext`
- D100 — `InspectAgentLocks`
- D103 — detached turn execution (`--detach`); see Open Question 2
- D104 — orphaned `FolderAgent.RunWithRunner` (the lockstep-drift evidence both source drafts cite)
- Task card `replace-sdk-with-protobuf-service-impl-cli-becomes` (Q1–Q5 framing)
- Workshop 2026-09-12 (Colin): collapse of CLI-mirrors-SDK into a single generated shape
- Colin, 2026-09-13: transport correction — a gRPC service implementation is a plain struct satisfying a generated interface, usable directly without running a server; this revision removes the bufconn layer the original synthesis had specified
- Superseded: agy's D111 proposal, phil's D115 proposal, and the pre-revision text of this document (bufconn-based transport)
[acpx] tokens: input=4 output=5660 cache_read=500009 cache_write=5686 total=511359
