# D120: SessionTurn.content_json delivers genai.Content 1:1 over the protocol

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d120-sessionturn-content-json-1to1.md`

---

## Problem

D112 v1 modeled protocol content as `SessionPart { text, inline_data, mime_type }` with an explicit lossy-conversion caveat: tool invocations and other non-text parts were dropped. The caveat had a sting nobody priced in until the wackydiscord stream-C deploy (2026-09-27): **`genai.Part.Thought` is also lost**, so reasoning text crossed the protocol boundary unflagged and the bot rendered agent inner monologue as regular chat. Colin verified via session.jsonl that the turns were correctly flagged - the flag died at the proto boundary (bugs/wackypub/sessionpart-drops-thought-flag).

The first fix attempt added `bool thought = 4` to SessionPart (wackypub#76, implemented and superseded pre-review). Field-by-field patching is whack-a-mole: the next genai field leaks the same way.

## Decision

**genai.Content is its own API; the protocol respects it by respecting its serialization.**

- `SessionTurn` gains `string content_json = 4` carrying the serialized JSON of the stored `genai.Content`. It is the canonical content surface: thought parts, function calls, inline data, and any future genai field arrive 1:1 with zero conversion code.
- `repeated SessionPart parts = 2` is **deprecated but still populated** - additive, so older readers keep working. New consumers MUST use content_json.
- `SessionPart` itself does not grow fields.
- Consumers unmarshal content_json into `genai.Content` directly (wackydiscord's `SessionTurnToContent` does exactly this, with a graceful legacy fallback).

Colin's framing, 2026-09-27: "SessionPart proto message - it should probably just store the serialized json content from genai.Content. genai.Content is kind of its own API, so we should probably respect it by respecting its serialization."

## Why

- **The whole lossy class retires at once.** D112's caveat listed tool parts; reasoning was the field that actually bit. A serialization passthrough cannot spring the same leak for a field nobody has invented yet.
- **Filters work on real flags.** The bot's `!p.Thought` checks had been silently dead (the flag never arrived); with 1:1 delivery they function as written.
- **New capability falls out for free**: function-call parts are now visible to protocol consumers (the bot notes this as future capability; renders nothing for them today).
- **The code got smaller in spirit**: conversion becomes marshal/unmarshal of a type the ecosystem already maintains, instead of a hand-maintained mirror.

## Alternatives

- **Field-add** (`bool thought = 4`): implemented (#76/wackydiscord#18), superseded pre-review, closed with pointers. Correct for one field; wrong shape for the problem.
- **Bot-side `<think>` stripping**: rejected - per-model text hacks at the render layer, brittle across providers.
- **Keep-only-parts, no JSON**: rejected - permanently lossy.

## Implications

- **Deploy ordering is now load-bearing**: a pre-#77 server sends no content_json and a #19-era bot silently falls back to legacy parts (the exact leak this doc fixes). Observed live during the 2026-09-27 deploy - the bot binary was #19 but the spawned server predated #77, and the leak persisted until the server binary was rebuilt. Consumers and deployers: land server before client, or accept the fallback.
- The fallback path must match the read-path dialect exactly (verified: trace fallback == read fallback modulo a no-op mime check).
- Watch/CLI human renderers still read `parts` (deprecated-but-populated keeps them correct).
- The `.git.lock` shared-repo commit serialization question from the #18 salvage notes remains open (unrelated to this decision, tracked on the a2a card).

## Implementation status

**Merged (2026-09-27):** wackypub#77 (squash `d4eaa6a4`) - content_json on SessionTurn, parts deprecated, surfaces updated (ReadSession, AddUserTurn, AddMedia, ReadSessionEventsFromDisk, trace both directions), contract test `TestProtoContract_SessionTurnContentJSON` mutation-verified on both producer paths (phil). wackydiscord#19 (squash `959617b8f1`) - content_json unmarshal + legacy fallback + render-filter regression tests. wackypub#79 (squash `a167bb4`) - submodule bump. Bot redeployed 19:16-19:46; verified clean by Colin from Discord.

Review chain: agy implemented both halves; phoebe began review (turn lost to the gufo leak mid-mutation-check); phil completed it (APPROVE / APPROVE-WITH-NOTE - the note being the deploy-ordering constraint above).

## Related

- [d112-protobuf-service-implementation-replaces-the](d112-protobuf-service-implementation-replaces-the) - the service surface this amends; its lossy-conversion caveat is retired by this decision
- [sessionpart-drops-thought-flag](sessionpart-drops-thought-flag) - the triggering bug, with the full root-cause chain
- [d119-wackydiscord-stdio-boundary-per-call-spawn](d119-wackydiscord-stdio-boundary-per-call-spawn) - the boundary that surfaced the loss
- [a2a-async-reply-pattern](a2a-async-reply-pattern) - the revised async design that shipped in the same window
