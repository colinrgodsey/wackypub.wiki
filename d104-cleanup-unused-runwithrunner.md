# D104: Delete unused FolderAgent.RunWithRunner method

- **Area:** `continuation`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d104-cleanup-unused-runwithrunner.md`

---

FolderAgent.RunWithRunner (pkg/agent/agent_folder.go:~1414) is unused. D45 narrowing confirmed no callers in repo or in any agent runtime. Single-PR deletion. Test sweep to confirm no compile breakage across cmd/, pkg/agent, pkg/config. Reference: tasks/wackypub/cleanup-unused-runwithrunner.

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
Pre-Shop Five FAST: 1) Remove dead RunWithRunner to shrink surface. 2) Implementer deletes, reviewer verifies no callers; no unrelated refactors. 3) PR opens, test sweep passes, merges. 4) Method stays gone with clean `go test -race` over time. 5) No other file-scope changes.
Tightening: confirm zero callers with code-intelligence callers/dead check before deletion, not grep alone.


## Closed (2026-09-20 audit)

Merged #17 (d1925b7).
