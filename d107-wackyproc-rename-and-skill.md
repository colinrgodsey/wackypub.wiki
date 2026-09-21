# D107: Rename wackyproc and create an embedded skill if we keep it as a separate binary

- **Area:** `continuation`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d107-wackyproc-rename-and-skill.md`

---

After D103 detached-turn-execution, wackyproc may no longer be needed as a separate process manager (wackypub implements the same primitives natively: Setsid, flock, context.WithTimeout, stdio redirection). Decision: (a) keep wackyproc as separate tool with its own embedded skill, or (b) deprecate and remove. Recommend (a) for backward compatibility but rename for clarity since "wackyproc" no longer captures scope. Reference: tasks/wackypub/wackyproc-rename-and-skill.

## Decision
Implement the referenced task directly. Single-PR scope, low risk, low priority. Implementation can begin immediately upon pre-shop framing confirmation.

## Acceptance Criteria
1. Single PR on a `dranbo/<dnum>-<slug>` branch
2. Test sweep clean (`go test -race -count=1 ./...`)
3. No other behavior changes outside the chosen scope

## Lifecycle
Steady state: no change. Triggered state: PR opens, reviewer (rusty or claude) checks the diff scope is bounded, merges.

## Non-Goals
- Any other change to the same files outside the chosen scope
- Refactors or "while Im in there" cleanups

## Rejected Alternatives
- Workshopping this further: implementation is mechanical, no architectural decisions remain.
- Bundling with adjacent work: keeps PRs reviewable.

## Cost
~50-150 lines plus tests, depending on the decision.

## Archon fast framing check
Verdict: NEEDS-FRAMING.
Unresolved Pre-Shop Five: 1) Framing decision — keep vs deprecate vs rename is still an open product choice, not a mechanical edit. 2) Actors and authority boundary — existing .proc users and backward-compat guarantee are unstated. 3) Lifecycle — no migration/deprecation path for existing records if removed or renamed.
Why: the spec recommends (a) while admitting (b) is viable, so implementation cannot stay single-PR bounded until Colin picks the product direction and states the compat/migration contract.

## Closed (2026-09-20 audit)

Merged #44 (f7e5215).
