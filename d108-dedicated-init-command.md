# D108: Add wackypub init command for standardized scaffold creation

- **Area:** `continuation`
- **Status:** `backlog`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d108-dedicated-init-command.md`

---

Currently agent dir scaffolding is implicit (wackypub workspace discovers existing dirs, or runtime expects a layout). A dedicated `wackypub init <agent-name>` command would: create agent dir, AGENTS.md template, runtimes/<name>.json template, MEMORY.md, session.lock stub. Standardized scaffold = fewer first-run surprises, better onboarding for new agents. Reference: tasks/wackypub/dedicated-init-command.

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
Unresolved Pre-Shop Five: 1) Framing decision — which onboarding failure the scaffold fixes vs templates/docs is unstated. 2) Actors and authority boundary — who may create/overwrite an agent dir and with what idempotency guard is missing. 3) Lifecycle — trigger, overwrite vs fail-closed behavior, default runtime contents, and exit conditions are unspecified.
Why: a new CLI verb expands surface area under Hyrum's Law, so template contents, overwrite safety, and defaults must be decided before implementation stays bounded.
