# D121: Keep downstream things downstream - the wackypub protocol is the contract, wackypub is its reference implementation

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d121-keep-downstream-things-downstream.md`

---

## Decision (Colin, 2026-09-29)

**Keep downstream things downstream. The wackypub protocol is the contract; wackypub is its reference implementation.**

1. **The protocol matches wackypub functionality.** Protocol surface grows only when wackypub itself gains the capability. It never grows to serve one downstream integration's convenience.
2. **Downstream implements as much of the protocol as it can.** wackyacp, wackydiscord, and future bridges/clients match what they support and degrade gracefully - or refuse specifically - where they do not. They never shrink or specialize the protocol.
3. **wackypub always respects the full protocol.** Every method in the protocol must work against wackypub itself. If wackypub-the-product would not exercise a method, the method does not belong.
4. **A capability that only makes sense for one downstream integration does not enter the protocol.** It lives in the downstream binary (CLI verbs, config, manifest conventions) and touches wackypub only through the generic surface.

**Litmus test for any proposed protocol addition:** *Would wackypub-the-product need this even if no downstream consumer existed?* If no - it is a downstream feature.

## Case study (the decision's origin)

wackypub#81 proposed `SetModelConfig` as a protocol RPC. Model setting is an ACP-bridge concept: only wackyacp agents have ACP models, and only the wackyacp binary speaks the ACP config-option dialect. The RPC would have added a method wackypub itself does not fundamentally exercise - protocol growth serving a downstream integration.

**Resolution:** #81 and wackyacp#21 closed unmerged. Replaced by a `wackyacp model get|set` CLI verb executed in the acp agent folder (tasks/wackyacp/model-cli) - the same folder-convention family as REMOTE_MANIFEST generation. The wackypub protocol stays at its existing surface; the ACP-specific knowledge lives only in the binary that speaks ACP.

## Review lens (for archon + all reviewers)

When reviewing designs, cards, and PRs: flag protocol additions that serve a single downstream integration. Flag protocol methods wackypub itself would never call. Prefer CLI verbs, config conventions, and manifest fields over new protocol methods for integration-specific state.

Decided by Colin. Recorded by dranbo.
