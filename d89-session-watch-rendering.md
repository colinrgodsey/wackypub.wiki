# D89: wackydiscord renders verbose output from the session.jsonl watch (single source of truth)

- **Area:** `wackydiscord`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackydiscord/d89-session-watch-rendering.md`

---

**Status.** In the works / Under Workshop (2026-09-03). Open questions pending. Touches `tools/wackydiscord/bot/watcher.go` (SessionWatcher), `tools/wackydiscord/bot/handlers.go` (live chunk posting), and one deliberate `pkg/agent` surface addition.

**Problem.**
Verbose mode in `wackydiscord` appends tool calls after the turn ended instead of interleaving them as they happen; the push-based stream render path batches tool events late. `AppendEvent` -> `AppendSessionContent` writes every session event to `session.jsonl` incrementally and in append order, so a tailing watcher gets ordering for free.

**Fix (draft, not adopted).**
- The watcher already exists: `SessionWatcher` (`bot/watcher.go`) tails `session.jsonl` via `fsnotify`, debounces, and drives `SyncAgentToChannels` -> `autoFillUnsyncedTurns`, deliberately suppressed during Discord-originated turns via the `IsGenerating` flag. This decision does NOT "add a watcher" — it makes the watcher the PRIMARY renderer for live Discord turns and demotes `AddAndGenerateTurnStream`'s per-chunk posting (`handlers.go:139-148`) to input-only (turn start, cancel). This supersedes/amends D76's mutual-exclusion machinery.
- Debounce fix, not just cadence: today's `debounceAgentSync` restarts the timer on every write (no leading edge, no max wait), which under a chatty long turn means zero visible output until it goes quiet. As primary renderer, switch to leading-edge debounce (emit first event immediately, then coalesce until quiet with a max-wait cap).
- Dedup of the user's own Discord turn: `AppendSessionContent` persists `genai.Content` (Role/Parts; no metadata field), so origin tagging is a `session.jsonl` schema change via a new `AddUserTurnFromDiscord` entry point that writes a tagged part; existing `PendingUserHash`/`PendingUserText` stays as interop fallback for pre-tag logs. Suppression is idempotent per turn id (restart-safe).
- `AddAndGenerateTurnStream` stays as-is for all other consumers (CLI etc.); wackydiscord moves to `AddUserTurnFromDiscord` + a non-streamed (or discarded-stream) generate call. Explicitly scoped so no silent contract change.

**Rejected.**
Reordering patch in the push renderer (a second ordering implementation, separate truth from the log); per-event Discord HTTP fanout (rate-limit risk).

**Open questions (Colin, 2026-09-03).**
1. OK to supersede/amend D76's locking model (watcher primary while `IsGenerating` suppression flips to the live-path demotion)? D76 took four review rounds to get right; this touches that machinery.
2. OK with the `session.jsonl` schema change (origin-tagged parts) vs. keeping hash-based dedup only?
3. Drop the verbose toggle entirely (always log-rendered) or keep both modes?


## Deep Dive Notes & Recommendations

### 1. D76 Locking Model vs. Watcher-Primary

#### The Current Conflict Under D76
In Decision D76, [`State.LockChannel(channelID)`](file:///wackypub/tools/wackydiscord/bot/state.go#L72-L88) was introduced to serialize concurrent read-modify-write sequences across [`ChannelBinding`](file:///wackypub/tools/wackydiscord/bot/state.go#L17-L29). In the current implementation:
1. [`HandleMessageCreate`](file:///wackypub/tools/wackydiscord/bot/handlers.go#L31-L32) acquires `LockChannel` once at the entry point and holds it via `defer unlock()` across the entire 30–60+ second generation turn.
2. It sets `binding.IsGenerating = true`, streams chunks via [`AddAndGenerateTurnStream`](file:///wackypub/pkg/agent/sdk.go#L297-L376), posts verbose tool logs at the end, updates `LastTurnIndex` and `LastTurnHash`, and resets `IsGenerating = false`.
3. Meanwhile, [`SessionWatcher`](file:///wackypub/tools/wackydiscord/bot/watcher.go#L20-L27) fires on filesystem events and calls [`SyncAgentToChannels`](file:///wackypub/tools/wackydiscord/bot/bot.go#L158-L174), which also calls `LockChannel(channelID)`.
4. Inside [`autoFillUnsyncedTurns`](file:///wackypub/tools/wackydiscord/bot/handlers.go#L199-L201), there is an explicit guard:
   ```go
   if binding == nil || binding.IsGenerating {
       return 0, nil
   }
   ```

Under D76, `LockChannel` performed two conflicting roles:
- **Concern A (Turn Ingestion Exclusivity)**: Serializing Discord user message dispatch so that a second user message arriving mid-turn queued up cleanly rather than racing concurrent model calls.
- **Concern B (Channel State & Output Synchronization)**: Atomically diffing unsynced turns and committing `LastTurnIndex` / `LastTurnHash`.

Because Concern A held `LockChannel` across the entire generation, the watcher was completely locked out during Discord-initiated turns. Even if it acquired the lock, `IsGenerating == true` caused it to abort immediately.

#### The Watcher-Primary Evolution
To make the watcher the primary renderer during generation, we must decouple Concern A from Concern B:

```
                  ┌────────────────────────────────────────────────────────┐
                  │                 HandleMessageCreate                    │
                  │   Holds chanTurnMu (Turn Ingestion Exclusivity)        │
                  │   1. AddUserTurn() -> writes session.jsonl             │
                  │   2. Launches SDK.GenerateTurn() in goroutine/stream   │
                  └──────────────────────────┬─────────────────────────────┘
                                             │ writes events
                                             ▼
                                     [session.jsonl]
                                             │ fsnotify
                                             ▼
                  ┌────────────────────────────────────────────────────────┐
                  │                    SessionWatcher                      │
                  │   1. Leading-edge debounce wakes up                    │
                  │   2. Calls SyncAgentToChannels()                       │
                  │   3. Acquires LockChannel (chanSyncMu) BRIEF FLUSH     │
                  │   4. autoFillUnsyncedTurns() renders to Discord        │
                  │   5. Commits LastTurnIndex / LastTurnHash              │
                  └────────────────────────────────────────────────────────┘
```

1. **Decouple the Locks in [`State`](file:///wackypub/tools/wackydiscord/bot/state.go#L32-L38)**:
   - Retain `LockChannel(channelID)` (or rename internally to `chanSyncMu`) strictly for fast, atomic state read/diff/commit operations in `autoFillUnsyncedTurns`, `/fill`, and `/unbind`.
   - Introduce `LockChannelTurn(channelID)` (`chanTurnMu`) held exclusively by `HandleMessageCreate` across the lifecycle of a user prompt to prevent overlapping generation dispatches.
   ```go
   type State struct {
       mu          sync.RWMutex
       chanLocksMu sync.Mutex
       chanLocks   map[string]*sync.Mutex // Fast sync mutex (held only during diff-and-post)
       turnLocks   map[string]*sync.Mutex // Turn mutex (held during active generation)
       filePath    string
       Bindings    map[string]*ChannelBinding `json:"bindings"`
   }

   func (s *State) LockChannelTurn(channelID string) func() {
       s.chanLocksMu.Lock()
       if s.turnLocks == nil {
           s.turnLocks = make(map[string]*sync.Mutex)
       }
       mu, ok := s.turnLocks[channelID]
       if !ok {
           mu = &sync.Mutex{}
           s.turnLocks[channelID] = mu
       }
       s.chanLocksMu.Unlock()
       mu.Lock()
       return func() { mu.Unlock() }
   }
   ```
2. **Repurpose `IsGenerating`**:
   - **Remove from [`autoFillUnsyncedTurns`](file:///wackypub/tools/wackydiscord/bot/handlers.go#L199)**: The watcher **must** sync turns while `IsGenerating == true`. That is precisely how real-time interleaved rendering occurs.
   - **Retain as an Observational / UI State Flag**:
     - Keeps Discord typing indicator active while `IsGenerating == true`.
     - Displays `Generating...` in [`/status`](file:///wackypub/tools/wackydiscord/bot/commands.go#L239-L255).
     - Allows [`/stop`](file:///wackypub/tools/wackydiscord/bot/commands.go#L97) to know when to cancel an in-flight turn via [`SDK.CancelTurn`](file:///wackypub/pkg/agent/sdk.go#L212).
     - Gates manual [`/fill`](file:///wackypub/tools/wackydiscord/bot/commands.go#L282) command invocations to avoid race conditions with live generation.
3. **Eliminate the Dual-Writer Race on Sync Markers**:
   - In D76, both `HandleMessageCreate` (lines 170–173) and `autoFillUnsyncedTurns` (lines 268–270) mutated `LastTurnIndex` and `LastTurnHash`.
   - In Watcher-Primary: **`HandleMessageCreate` never mutates `LastTurnIndex` or `LastTurnHash`**.
   - `autoFillUnsyncedTurns` is the sole writer and owner of channel sync markers. When `HandleMessageCreate` completes, the watcher has already advanced the markers as events were written to disk.

---

### 2. User Turn Deduplication

#### Comparison of Approaches

| Metric | (a) Schema Change to `session.jsonl` (`AddUserTurnFromDiscord`) | (b) State-Based Ring-Buffer Tracking (`PendingUserHashes`) |
| :--- | :--- | :--- |
| **SDK & Storage Cleanliness** | ❌ **Severe Violation**: Contaminates [`genai.Content`](file:///wackypub/pkg/agent/session_store.go#L38) with Discord transport metadata. | ✅ **Clean Separation**: Storage remains pure AI session content; transport tracking stays in bot state. |
| **LLM Context Impact** | ❌ Synthetic origin parts inflate prompt token counts and can bias model responses across providers. | ✅ **Zero Context Pollution**: No synthetic tags in session turns. |
| **Compaction & History Rewrites** | ❌ **High Risk**: [`WriteSessionTurns`](file:///wackypub/pkg/agent/session_store.go#L103) and [`compaction.go`](file:///wackypub/pkg/agent/compaction.go#L358) deserialize into `genai.Content` and reserialize, silently discarding non-schema JSON keys. | ✅ **Resilient**: Compaction rewrites do not affect bot state; hashes are compared against post-compaction turns. |
| **Multi-Channel Routing** | ❌ If Channel A and Channel B are bound to the same agent, a generic `origin: discord` tag suppresses the turn in *both* channels. Channel B fails to see Channel A's message. | ✅ **Correct Multi-Channel Behavior**: Hash exists only in Channel A's binding. Channel A suppresses echo; Channel B displays it as a user backfill turn. |
| **Blast Radius** | ❌ Affects `pkg/agent`, compaction, tools, CLI commands, and session migration. | ✅ **Zero blast radius** outside `tools/wackydiscord/bot`. |

#### Recommendation: State-Based Ring Buffer (Approach b)
We strongly recommend **Approach (b)**. The only previous vulnerability in hash-based deduplication was a single-slot `PendingUserHash string` and hash mismatch when user hooks modified the input text.

We solve both issues completely:

1. **Capture Exact Post-Hook Content**:
   In [`pkg/agent/sdk.go`](file:///wackypub/pkg/agent/sdk.go#L78-L116), [`SDK.AddUserTurn`](file:///wackypub/pkg/agent/sdk.go#L78) runs user message hooks and returns [`UserTurnResult.Content`](file:///wackypub/pkg/agent/sdk.go#L40). By computing the hash directly on `res.Content`, the hash is guaranteed to match the exact bytes written to `session.jsonl`, regardless of any hook transformations.
2. **Ring Buffer Data Structure in [`ChannelBinding`](file:///wackypub/tools/wackydiscord/bot/state.go#L17-L29)**:
   ```go
   const MaxPendingUserHashes = 32

   type ChannelBinding struct {
       ChannelID         string   `json:"channel_id"`
       AgentID           string   `json:"agent_id"`
       GuildID           string   `json:"guild_id,omitempty"`
       Verbose           bool     `json:"verbose"`
       IsGenerating      bool     `json:"is_generating,omitempty"`
       LastTurnHash      string   `json:"last_turn_hash,omitempty"`
       LastTurnIndex     int      `json:"last_turn_index"`
       PendingUserHashes []string `json:"pending_user_hashes,omitempty"` // Bounded FIFO ring buffer
       WebhookID         string   `json:"webhook_id,omitempty"`
       WebhookToken      string   `json:"webhook_token,omitempty"`
   }

   func (b *ChannelBinding) AddPendingUserHash(hash string) {
       if hash == "" {
           return
       }
       for _, h := range b.PendingUserHashes {
           if h == hash {
               return
           }
       }
       if len(b.PendingUserHashes) >= MaxPendingUserHashes {
           b.PendingUserHashes = b.PendingUserHashes[1:]
       }
       b.PendingUserHashes = append(b.PendingUserHashes, hash)
   }

   func (b *ChannelBinding) ConsumePendingUserHash(hash string) bool {
       for i, h := range b.PendingUserHashes {
           if h == hash {
               b.PendingUserHashes = append(b.PendingUserHashes[:i], b.PendingUserHashes[i+1:]...)
               return true
           }
       }
       return false
   }
   ```

3. **Ingestion & Suppression Flow**:
   - In [`HandleMessageCreate`](file:///wackypub/tools/wackydiscord/bot/handlers.go#L78):
     ```go
     res, err := b.SDK.AddUserTurn(binding.AgentID, userText)
     if err != nil { /* handle error */ }
     actualHash := ComputeTurnHash(res.Content)
     
     // Store in pending hashes under lock
     binding.AddPendingUserHash(actualHash)
     binding.IsGenerating = true
     _ = b.State.SetBinding(binding)
     ```
   - In [`autoFillUnsyncedTurns`](file:///wackypub/tools/wackydiscord/bot/handlers.go#L231-L239):
     ```go
     if turn.Role == "user" {
         turnHash := ComputeTurnHash(turn)
         if binding.ConsumePendingUserHash(turnHash) {
             // User message originated from this Discord channel; suppress echo!
             continue
         }
         // Otherwise, turn originated externally (CLI / A2A / other Discord channel); backfill it!
         text := FormatUserBackfillMessage(turn)
         if text != "" {
             _ = SendAgentMessage(s, channelID, "User", text, nil)
         }
     }
     ```

---

### 3. Live Streaming Text vs. Interleaved Tool Events in Discord

#### Anatomy of `session.jsonl` Writes
Under Google ADK and [`FileSessionService.AppendEvent`](file:///wackypub/pkg/agent/file_session_service.go#L193-L216), `session.jsonl` is written **at discrete turn/event boundaries**, never token-by-token:
- **Event 1 (Model Tool Call)**: Model returns `FunctionCall` -> written as `role: model` turn.
- **Event 2 (Tool Execution Result)**: Tool completes -> written as `role: user` turn with `FunctionResponse`.
- **Event 3 (Model Final Text)**: Model emits final response -> written as `role: model` turn with text parts.

Because every tool call and response is committed as a valid, complete JSON line in real time, tailing `session.jsonl` provides natural, causal interleaving without partial JSON corruption or token tearing.

#### Why Hybrid (Push Text + Watch Tools) Must Be Rejected
A hybrid model where `HandleMessageCreate` streams text live via `SendAgentMessage` while `SessionWatcher` streams tool cards guarantees out-of-order delivery. Because Discord messages are dispatched over asynchronous HTTP endpoints, text chunks and tool embeds race each other over the network, reproducing the exact disordered output D89 aims to eliminate. Watcher-Primary must be the **sole** renderer for all channel output.

#### Leading-Edge Debounce with Hard Max-Wait Cap
Today's [`debounceAgentSync`](file:///wackypub/tools/wackydiscord/bot/watcher.go#L157-L168) restarts a 300ms timer on every write, causing complete silence during rapid tool execution.

We propose a dual-timer debounce structure in [`SessionWatcher`](file:///wackypub/tools/wackydiscord/bot/watcher.go#L20-L27):

```go
type debounceTracker struct {
    timer        *time.Timer   // Trailing quiet-window timer (400ms)
    maxTimer     *time.Timer   // Hard max-wait ceiling timer (1200ms)
    firstEventAt time.Time
}

type SessionWatcher struct {
    mu             sync.Mutex
    bot            *Bot
    watcher        *fsnotify.Watcher
    watchedDirs    map[string]bool
    trackers       map[string]*debounceTracker
    stopCh         chan struct{}
}
```

```go
func (sw *SessionWatcher) debounceAgentSync(agentID string) {
    sw.mu.Lock()
    defer sw.mu.Unlock()

    tr, exists := sw.trackers[agentID]
    if !exists {
        // Leading edge: Execute sync immediately for the first event
        go sw.bot.SyncAgentToChannels(agentID)

        tr = &debounceTracker{
            firstEventAt: time.Now(),
        }
        // Start hard ceiling timer (1200ms)
        tr.maxTimer = time.AfterFunc(1200*time.Millisecond, func() {
            sw.flushAgentSync(agentID)
        })
        sw.trackers[agentID] = tr
    }

    // Reset trailing quiet timer (400ms)
    if tr.timer != nil {
        tr.timer.Stop()
    }
    tr.timer = time.AfterFunc(400*time.Millisecond, func() {
        sw.flushAgentSync(agentID)
    })
}

func (sw *SessionWatcher) flushAgentSync(agentID string) {
    sw.mu.Lock()
    if tr, exists := sw.trackers[agentID]; exists {
        if tr.timer != nil { tr.timer.Stop() }
        if tr.maxTimer != nil { tr.maxTimer.Stop() }
        delete(sw.trackers, agentID)
    }
    sw.mu.Unlock()

    sw.bot.SyncAgentToChannels(agentID)
}
```

#### Discord API Rate Limits Compliance
- **Discord Rate Limits**: 5 channel message sends per 5 seconds (~1 msg/sec sustained) and 5 message edits per 5 seconds per message.
- With a 400ms quiet window and 1200ms max-wait cap, the watcher flushes at most once every ~0.8–1.2s.
- During a multi-step turn (e.g. 3 tool calls + responses), flushes naturally batch contiguous tool call/response pairs into a single render pass.
- In [`syncAgentTurnsToChannel`](file:///wackypub/tools/wackydiscord/bot/handlers.go#L230), multiple tool summaries can be concatenated into a single message if they occur in the same diff window, staying well below Discord's 5 msg/5s rate limit.

---

### 4. Verbose vs. Standard Mode

#### Architectural Pipeline vs. Presentation Filter
Watch-based rendering is the **ingestion and synchronization pipeline**; `/verbose` is a **channel presentation filter**. Conflating the pipeline with the display policy would force all channels into verbose mode or strip tool visibility completely.

#### Recommendation: Retain `/verbose` as a Channel Toggle
1. **Standard Mode (`verbose: false`)**:
   - `autoFillUnsyncedTurns` ingests tool call and response turns from `session.jsonl`.
   - Tool turns advance `LastTurnIndex` and `LastTurnHash` silently without emitting Discord messages.
   - When the final model text turn arrives, it is posted cleanly using the persona webhook.
   - Standard channels experience a conversational chat interface with zero tool noise.
2. **Verbose Mode (`verbose: true`)**:
   - `autoFillUnsyncedTurns` renders each tool turn via [`FormatToolTurnSummary`](file:///wackypub/tools/wackydiscord/bot/sync.go#L124) as it occurs.
   - Cards are delivered as distinct messages (`🔧 Tool Call` / `⚡ Tool Output`), interleaved chronologically with the assistant's replies.
   - Developers and channel owners can toggle this preference freely via `/verbose enabled:true|false`.

---

### 5. Coupling with D88 (Auto-Continuations)

Decision D88 executes multi-turn continuation loops within a single model run (e.g. post-compaction resume, deferred image injection). Watcher-primary rendering must handle D88 gracefully across three critical touchpoints:

#### 1. Synthetic Sentinel User Turn Suppression
D88 injects synthetic user turns directly into `session.jsonl`:
- `<CONTINUATION reason="post-compaction">Session context was compacted. Resume and complete your task from where you left off...</CONTINUATION>`
- `<IMAGE>The following image is stored in scratchpad '...'</IMAGE>`

Because these turns have `Role: "user"` but were created by the harness (not human users), they will not match `PendingUserHashes`. Naive backfilling would echo them to Discord as:
```markdown
> 👤 **[User Turn]**
> <CONTINUATION reason="post-compaction">Session context was compacted...
```

**Fix in [`sync.go`](file:///wackypub/tools/wackydiscord/bot/sync.go)**:
```go
func IsSyntheticHarnessTurn(turn *genai.Content) bool {
    if turn == nil || turn.Role != "user" {
        return false
    }
    text := strings.TrimSpace(agent.ContentText(turn))
    return strings.HasPrefix(text, "<CONTINUATION") ||
           strings.HasPrefix(text, "<IMAGE") ||
           strings.HasPrefix(text, "<COMPACTION_NOTICE")
}
```
- In **Standard Mode**: Synthetic turns advance `LastTurnIndex`/`LastTurnHash` with zero chat output.
- In **Verbose Mode**: Synthetic turns render as a compact, subtle status badge:
  ```markdown
  🔄 **[Auto-Continuation]** Post-compaction resume
  ```

#### 2. Surviving Mid-Stream Compaction (`DiffUnsyncedTurns`)
In D88, when a mid-turn bail occurs, post-turn compaction immediately rewrites `session.jsonl` using a temp file rename. Older turns are truncated and replaced with a compaction summary/notice turn.
- If [`DiffUnsyncedTurns`](file:///wackypub/tools/wackydiscord/bot/sync.go#L41-L82) relied solely on numerical index offsets, the offset would point past the end of the compacted session, dropping new turns.
- Because `DiffUnsyncedTurns` performs reverse hash scanning (`ComputeTurnHash`), it correctly finds `lastHash` in the retained window.
- **Edge Case Fix**: If compaction pruned the exact turn matching `lastHash`, `DiffUnsyncedTurns` must fall back to matching the compaction notice turn and return all subsequent turns, ensuring newly appended continuation turns are never dropped.

#### 3. Preventing Multi-Turn Debounce Stalls
During rapid D88 continuations (Bail -> Compaction -> `<CONTINUATION>` -> Turn 2), writes hit `session.jsonl` in rapid bursts (<100ms apart).
- Under the old trailing-only debounce, the timer was repeatedly postponed until the entire continuation sequence finished.
- Under our **leading-edge + max-wait debounce**, the first turn's bail outputs immediately on the leading edge (0ms), and continuation progress flushes reliably at the 1200ms ceiling, preventing UI freezing.

---

### Architectural Summary & Concrete Signatures

```go
// bot/state.go
type ChannelBinding struct {
    ChannelID         string   `json:"channel_id"`
    AgentID           string   `json:"agent_id"`
    GuildID           string   `json:"guild_id,omitempty"`
    Verbose           bool     `json:"verbose"`
    IsGenerating      bool     `json:"is_generating,omitempty"`
    LastTurnHash      string   `json:"last_turn_hash,omitempty"`
    LastTurnIndex     int      `json:"last_turn_index"`
    PendingUserHashes []string `json:"pending_user_hashes,omitempty"`
    WebhookID         string   `json:"webhook_id,omitempty"`
    WebhookToken      string   `json:"webhook_token,omitempty"`
}

// bot/sync.go
func DiffUnsyncedTurns(turns []*genai.Content, lastHash string, lastIndex int) ([]*genai.Content, int, string)
func IsSyntheticHarnessTurn(turn *genai.Content) bool
func FormatToolTurnSummary(turn *genai.Content) string
func FormatAssistantBackfillMessage(turn *genai.Content) string

// bot/watcher.go
type debounceTracker struct {
    timer    *time.Timer
    maxTimer *time.Timer
}
func (sw *SessionWatcher) debounceAgentSync(agentID string)
func (sw *SessionWatcher) flushAgentSync(agentID string)
```

This design cleanly satisfies all five requirements, eliminates the D76 locking deadlocks, avoids leaky schema changes in `pkg/agent`, ensures real-time interleaved tool and text display, respects Discord rate limits, and integrates seamlessly with D88 auto-continuations.


## Round 1 Review Refinements (Claude Opus)
1. **Binding RMW Mutex Invariant:** `chanSyncMu` is the sole guardian of all `ChannelBinding` read-modify-write sequences across both the turn path and the watcher path. `chanTurnMu` only prevents overlapping generation turn dispatches.
2. **Atomic Ingestion & Registration:** Hold `chanSyncMu` across the atomic unit `[AddUserTurn + AddPendingUserHash]` so that leading-edge debounce cannot wake the watcher before the hash is registered.
3. **Verbose Coalescing & Rate Limits:** To comply with Discord's 5 msgs / 5s rate limit, `autoFillUnsyncedTurns` batches contiguous tool call and response pairs in the same diff window into at most 1–2 messages per flush.
4. **Post-Compaction Resync:** If `session.jsonl` turns are shorter than `LastTurnIndex` (indicating compaction occurred), resync from the start of the compacted window rather than stalling.


## Round 2 Final Sign-Off Amendments (agy & Claude Opus)
1. **Synchronous Flush on Turn Completion:** When `HandleMessageCreate` completes model generation, it immediately calls `SessionWatcher.FlushNow(agentID)` to flush pending turns without waiting for the 400ms trailing debounce timer.
2. **Discord 2000-Character Message Chunking:** When coalescing tool call and output turns into batch messages, chunks are strictly split at 2000 characters before calling `SendAgentMessage`.
3. **Unbind & Bind Synchronization:** `/unbind` acquires `chanTurnMu` to prevent active turn generation from resurrecting state after an unbind.
4. **Sole Guardian Mutex Invariant:** `chanSyncMu` is held across all `ChannelBinding` RMW sequences and across `[AddUserTurn + AddPendingUserHash]`.
