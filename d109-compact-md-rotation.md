# D109: Implement max-lines cap with prune-earlier on COMPACT.md

- **Area:** `continuation`
- **Status:** `backlog`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d109-compact-md-rotation.md`

---

COMPACT.md (per-agent compaction log) is append-only and grows unbounded. Colin preference: max-lines cap with prune-earlier idea (rotate oldest entries past threshold). Implementation: header/footer preservation (like MEMORY.md head/tail banners in D101 P0), keep newest N entries, drop oldest. ~50-line implementation. Reference: tasks/wackypub/compact-md-rotation.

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
Unresolved Pre-Shop Five: 1) Framing decision — durable retention contract for COMPACT.md vs MEMORY.md is unstated. 4) Durable success criterion — no observable proving pruned policy survives without silent loss. 3) Lifecycle — prune trigger, protected header/footer, and newest-N boundary are only sketched.
Why: this is the same brittle compaction-retention area Colin flagged for high-level ideation, so a cap-and-rotate mechanism must follow an explicit retention/success contract first.
