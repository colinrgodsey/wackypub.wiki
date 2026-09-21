# D106: Update wackypub-a2a skill to prefer tool-linked wackypub over wackyproc-wrapped bash

- **Area:** `continuation`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d106-a2a-skill-prefer-tool-linked-wackypub.md`

---

Backtick-quote footgun during D102 review dispatch (live failure mode). Skill should instruct agents to invoke wackypub directly via run_command tool, NOT through wackyproc run bash -c wrapping. Avoids shell-quoting footguns; more reliable argument passing. One-paragraph edit to skillsets/wackypub/wackypub-a2a/SKILL.md section on shell invocation. Reference: tasks/wackypub/a2a-skill-prefer-tool-linked-wackypub.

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
Verdict: READY — easy-win confirmed, no framing work needed.
Pre-Shop Five FAST: 1) Steer agents to direct tool-linked wackypub invocation to avoid shell-quoting failures. 2) Skill editor updates guidance; no auth or tool-resolution change. 3) Skill merges, applies on next agent load. 4) Fewer backtick/quote dispatch failures over time. 5) Not changing wackyproc resolution or A2A auth in this iteration.
Tightening: quote the exact skill paragraph to replace and keep the wackyproc path as explicitly discouraged, not removed.


## Closed (2026-09-20 audit)

Merged #23 (dbe176e).
