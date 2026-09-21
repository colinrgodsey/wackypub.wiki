# D102: wackydiscord interaction allowlist (/claim + /unclaim)

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d102-wackydiscord-interaction-allowlist.md`

---

# D102: wackydiscord interaction allowlist (/claim + /unclaim)

## Status
Ready for implementation (design workshop 2026-09-08 by claude-opus; full research in `research-sipt-86-cli.txt`/rusty scratchpad). Implementation task: `tasks/wackypub/wackydiscord-restrict-interaction-to-an-allowlist` (now active, claimed by implementer).

## Problem
wackydiscord currently responds to any Discord user who messages a bound channel. Verified live: HandleMessageCreate filters only bot/webhook authors (handlers.go:19-21) - zero user-identity checks anywhere. Restrict interaction to a single allowed Discord user via a one-time /claim.

## Design (claude-opus, 2026-09-08)

### Model: workspace-wide single-claimant
One top-level owner for the whole bot process/workspace, not per-channel. Per-channel ownership = Round-2 question (multi-tenant complexity with no stated need).

### Persistence
Add `claimedUserID string` to State (state.go:62). Discord IDs are snowflakes - STRINGS in discordgo, never int64 (JS precision). Serialize as `{"claimed_user_id": "123456789012345678", "bindings": {...}}`. Extend both anon structs (saveLocked state.go:243-247, NewState load state.go:83-85).

### Pre-existing bug fix (load order)
The claim must load UNCONDITIONALLY - not gated behind `loaded.Bindings != nil`. Current code conflates "apply bindings" with "apply everything", so a claimed-but-unbound bot forgets its owner. Fix in NewState.

### Insertion points (file:line)
1. **State methods (state.go)**: TryClaim, Unclaim, IsAllowedUser, ClaimedUser - all under s.mu.
2. **User-ID helper (commands.go)**: `interactionUserID(i)` - handles both Member (guilds) and User (DMs).
3. **Message gate (handlers.go, after line 21, before pre-lock binding check at line 24)**: `if !b.State.IsAllowedUser(m.Author.ID) { return }` - silent (no session mutation, no dispatch, no notice). Placed BEFORE lock acquisition to prevent DoS via lock contention.
4. **Slash registration (commands.go:11-64)**: append /claim and /unclaim ApplicationCommand entries.
5. **Slash dispatch (commands.go:78-100, HandleInteraction)**: gate every interaction except /claim itself, ephemeral rejection messages, distinct wording for unclaimed vs claimed-by-other.

### Security
- Silent ignore for disallowed messages (avoids leaking that bot is interactive)
- DoS-safe gating order (gate before lock)
- Ephemeral slash responses (only the calling user sees rejection)
- Discord ID type discipline (string, never int64)

## Acceptance
- Claimed bot ignores messages from other users silently (test: send message from non-owner, assert no session append, no reply)
- /claim by a second user is rejected (ephemeral, distinct message from /claim-by-owner which is idempotent)
- /unclaim by non-owner is rejected
- Claim survives restart (verify .wackydiscord.json round-trip)
- Default policy: configurable via flags `--default-open` (bool, default: true) and `--default-policy` (string: "open"|"closed", default: "open"), and env vars `WACKYDISCORD_DEFAULT_OPEN` (1/0/true/false) and `WACKYDISCORD_DEFAULT_POLICY` ("open"/"closed"). Starting default is OPEN for backward compatibility.
- Race test: concurrent /claim attempts - one wins, the other rejected

## Research
```
# D102 — wackydiscord interaction allowlist (/claim + /unclaim). Decision card (claude-opus workshop)

## What exists today (verified against /wackypub/tools/wackydiscord/bot)
- Two Discord entrypoints registered in `bot.go:97-99`: `handleReady`, `HandleInteraction`, `HandleMessageCreate`. These are the ONLY user-facing gates needed (watcher/sync paths are internal, not user-triggered).
- `HandleMessageCreate` (`handlers.go:17`) filters only bot/webhook authors (`handlers.go:19-21`: `m.Author == nil || m.Author.Bot || m.WebhookID != ""`). **Zero user-identity checks anywhere** — grep for `Member/User.ID/Author.ID` returns nothing outside tests. The feature is entirely missing.
- Slash machinery: `SlashCommands` slice `commands.go:11-64` (7 commands: bind/unbind/status/fill/verbose/agents/stop); registered in `RegisterSlashCommands` `commands.go:67-76`; dispatched by a `switch data.Name` in `HandleInteraction` `commands.go:78-100`. Rejections use `respondInteraction(s,i,msg,ephemeral bool)` (`commands.go:405`), which already supports ephemeral flags.
- State: `.wackydiscord.json` (`DefaultStateFileName` `state.go:13`) at workspace root; `State` struct `state.go:62-70`; **persistence marshals ONLY `{"bindings":...}`** via an anonymous struct in `saveLocked` `state.go:243-247`, and loads ONLY `Bindings` in `NewState` `state.go:83-92`. A claim field must be added to BOTH anon structs — it will not persist otherwise.
- discordgo (`interactions.go:240,245`): `Interaction.Member *Member` (populated in guilds) and `Interaction.User *User` (populated in DMs). A user-ID helper must handle both or it panics/mis-gates in DMs.

## Model: workspace-wide single-claimant (recommended)
One top-level owner for the whole bot process/workspace, not per-channel. Rationale: one process ⇒ one `.wackydiscord.json`; the spec's core framing is "a single allowed Discord user"; per-channel ownership is multi-tenant complexity with no stated need. (Per-channel = Round-2 Q1.)

## Persistence format
Add a private `claimedUserID string` to `State` (`state.go:62`). Discord IDs are snowflakes handled as STRINGS in discordgo — never int64 (JS precision). Serialize as:
```json
{ "claimed_user_id": "123456789012345678", "bindings": { ... } }
```
- Extend the `saveLocked` anon struct (`state.go:243-247`) with `ClaimedUserID string \`json:"claimed_user_id,omitempty"\``.
- Extend the `NewState` load anon struct (`state.go:83-85`) likewise, and **load the claim UNCONDITIONALLY — not gated behind `loaded.Bindings != nil`** (current guard at `state.go:86` conflates "apply bindings" with "apply everything"; a claimed-but-unbound bot must still load its owner). [MINOR correctness point.]

## Exact insertion points
1. **State methods (new, `state.go`):**
   - `func (s *State) TryClaim(userID string) (ok bool, owner string)` — check-and-set under `s.mu.Lock()` (single critical section, no TOCTOU): if `claimedUserID==""` → set + `saveLocked()` → `(true,userID)`; if `==userID` → `(true,userID)` idempotent; else `(false, claimedUserID)`.
   - `func (s *State) Unclaim(userID string) bool` — under `s.mu.Lock()`: only if `claimedUserID!="" && claimedUserID==userID` → clear + save → true; else false.
   - `func (s *State) IsAllowedUser(userID string) bool` — under `s.mu.RLock()`: if `claimedUserID==""` return the default policy (see below); else `userID==claimedUserID`.
   - `func (s *State) ClaimedUser() string`.
2. **User-ID helper (`commands.go`):** `func interactionUserID(i *discordgo.InteractionCreate) string { if i.Member != nil && i.Member.User != nil { return i.Member.User.ID }; if i.User != nil { return i.User.ID }; return "" }`.
3. **Message gate (`handlers.go`, immediately after line 21, before the pre-lock binding check at line 24):**
   ```go
   if !b.State.IsAllowedUser(m.Author.ID) { return } // silent: no session mutation, no dispatch, no notice
   ```
   Placed before the binding lookup AND before any lock acquisition — a disallowed user causes zero state work and cannot induce lock contention (DoS).
4. **Slash registration (`commands.go:11-64`):** append two `ApplicationCommand` entries: `claim` (no options), `unclaim` (no options).
5. **Slash dispatch + gate (`commands.go:78-100`, inside `HandleInteraction`, after `data := i.ApplicationCommandData()`):**
   ```go
   uid := interactionUserID(i)
   if data.Name != "claim" && !b.State.IsAllowedUser(uid) {
       msg := "❌ This bot is claimed by another user."
       if b.State.ClaimedUser() == "" { msg = "❌ This bot is unclaimed — run `/claim` to take ownership." }
       b.respondInteraction(s, i, msg, true) // ephemeral
       return
   }
   switch data.Name { ... case "claim": b.handleClaimCommand(s,i); case "unclaim": b.handleUnclaimCommand(s,i) }
   ```
   `/claim` bypasses the gate (first-come enforcement lives in `TryClaim`); everything else (incl. `/unclaim`) requires `IsAllowedUser` (owner). Note the asymmetry vs messages: slash rejections are ephemeral (the command list is already visible to guild members, so hiding interactivity is moot and Discord needs a <3s response), whereas message rejections are silent (avoid leaking that channel messages drive an agent).
6. **New handlers (`commands.go`):** `handleClaimCommand` → `ok, owner := TryClaim(uid)`; respond ephemerally with success or "already claimed by <@owner>". `handleUnclaimCommand` → `Unclaim(uid)` (owner guaranteed by the gate, but re-check for defense-in-depth) → confirm release.

## Default-open vs default-closed → **DEFAULT-CLOSED** (recommended)
Recommendation: an **unclaimed bot serves no one** (`IsAllowedUser` returns `false` when `claimedUserID==""`); the first action after deploy is `/claim`.
Rationale (reasoned, not arbitrary):
- This is a security-tagged control and wackypub agents wield real capability (tools/bash). Security features must be **secure-by-default** — a default-open allowlist protects nobody who forgets to claim, which is exactly the population it exists to protect.
- The migration cost is one command, one time (`/claim`). Trivial vs the value of eliminating the pre-claim open window, during which default-open serves *every* user in a bound channel.
- Honest limit: default-closed does NOT stop a rogue **first** claimer (claim is first-come-first-served in both models). It only closes the pre-claim message-processing window. Mitigate by claiming in a channel not yet exposed, or immediately on deploy — see Security. To fully close the claim-race, seed the owner out-of-band (Round-2 Q3).
- Provide an explicit escape hatch for operators who want legacy behavior: env `WACKYDISCORD_DEFAULT_OPEN=1` flips the unclaimed policy in `IsAllowedUser` to allow-all. Off by default. This makes the behavior change opt-out, not silent.

## Test plan (bot package; concurrency tests under -race)
- `TestClaim_FirstClaimWins`: A claims → (true,A); B claims → (false,A); owner stays A.
- `TestClaim_Idempotent`: A claims twice → both (true,A), no error, single owner.
- `TestClaim_ConcurrentRaceSingleWinner`: N goroutines `TryClaim` distinct IDs → exactly one `ok==true`, `ClaimedUser()` stable; asserts no TOCTOU (must pass `-race`).
- `TestMessage_NonOwnerSilentlyIgnored`: claimed by A; message from B → `HandleMessageCreate` returns with no `SDK` call and no Discord send (spy asserts zero side effects).
- `TestMessage_OwnerProcessed`: claimed by A; message from A → passes the gate into normal processing.
- `TestUnclaim_OwnerReleases`: A claims, A unclaims → `claimedUserID==""`; B can then claim.
- `TestUnclaim_NonOwnerRejected`: A claims, B `/unclaim` → gate ephemeral-rejects, `Unclaim(B)` returns false, owner still A.
- `TestClaim_SurvivesRestart`: claim A, `NewState(sameFile)`, `IsAllowedUser(A)==true`, `ClaimedUser()==A`.
- `TestPersistence_ClaimedUserIDShape`: marshaled file contains `"claimed_user_id":"<snowflake string>"` (string literal, not JSON number); round-trips.
- `TestLoad_ClaimWithoutBindings`: state file with `claimed_user_id` and empty/absent `bindings` loads the claim correctly (guards the `loaded.Bindings != nil` gotcha).
- `TestDefaultClosed_UnclaimedDeniesAll`: unclaimed, default-closed → `IsAllowedUser(anyID)==false`; message from anyone dropped; every slash cmd except `/claim` ephemeral-rejected.
- `TestDefaultOpen_EnvEscapeHatch`: `WACKYDISCORD_DEFAULT_OPEN=1`, unclaimed → `IsAllowedUser(anyID)==true`.
- `TestInteractionUserID_GuildAndDM`: resolves `i.Member.User.ID` (guild) and `i.User.ID` (DM); returns "" without panic when both nil.
- `TestSlashGate_NonClaimCommandBlockedForNonOwner`: claimed by A; B runs `/status` → ephemeral rejection, no binding mutation.

## Security review (subtle bypasses)
- **Claim race / TOCTOU [BLOCKER if done naively]:** two simultaneous `/claim` must not both win. Do check-and-set inside ONE `State` method under `s.mu.Lock()` (`TryClaim`), never a `GetClaim()`-then-`SetClaim()` in the handler. State has `s.mu` but no claim-specific serialization today — the atomic method is mandatory.
- **ID spoofing [non-issue if sourced correctly]:** `m.Author.ID` / `i.Member.User.ID` come from Discord's authenticated gateway and cannot be forged by a client. The ONLY safe source is these gateway fields — never parse an ID from message *content* or a mention. Bot/webhook messages (which could carry arbitrary author display data) are already dropped at `handlers.go:19-21`; keep the allowlist gate AFTER that filter so a webhook can never reach it.
- **DM nil-Member panic:** reading `i.Member.User.ID` unconditionally panics in DMs (Member nil). The `interactionUserID` helper is mandatory. Same care: messages in DMs still populate `m.Author`, so the message gate is fine.
- **Gate placement / DoS:** the message gate must precede lock acquisition and binding I/O (it does, at line ~22) so a flood from disallowed users does zero work.
- **Unclaim auth:** owner-only, enforced under `s.mu` in `Unclaim`; the gate also blocks non-owners from even reaching it. Belt-and-suspenders.
- **First-claimer risk [accepted, documented]:** `/claim` is intentionally open so the operator can self-serve. A rogue user who claims first locks out the operator (operator must have process/file access to reset). Mitigations: deploy to a private/unshared channel and claim immediately; or pre-seed the owner (Round-2 Q3). Document prominently.
- **Multi-guild:** one workspace-wide owner governs all guilds the bot is in — correct for single-operator, surprising for multi-guild (Round-2 Q1/Q2).
- **Reset/lockout recovery:** if the owner's account is lost, recovery = edit/delete `claimed_user_id` in `.wackydiscord.json` and restart (file access = out-of-band admin). Acceptable; note it.

## Round-2 questions (unresolved from code)
- **Q1 (scope):** Workspace-wide (recommended) vs per-channel claim? Spec says "workspace-wide OR per-channel" — pick one; I recommend workspace-wide.
- **Q2 (single vs multi):** Title says "allowlist", body says "single allowed user". Implement single-claimant (`claimed_user_id` string) now; if a multi-user allowlist is wanted, widen to `[]string` claimed_user_ids + `/claim` appends / an admin adds. Confirm intended cardinality.
- **Q3 (claim-race hardening):** Should `/claim` require a Discord permission (e.g., guild admin) or be disabled entirely in favor of a pre-seeded `WACKYDISCORD_OWNER_ID` env owner? That fully closes the first-claimer window.
- **Q4 (default policy sign-off):** Confirm DEFAULT-CLOSED + `WACKYDISCORD_DEFAULT_OPEN` escape hatch is acceptable given it changes behavior for existing open deployments on upgrade.
```


## Closed (2026-09-20 audit)

D102 merged #4 (6015c34).
