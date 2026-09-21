# D105: Document AGENTS.md state-injection gotcha in skill pack or examples/

- **Area:** `continuation`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/continuation/d105-document-agentsmd-state-injection-gotcha.md`

---

ADK v2.0.0 internal/llminternal/instruction_processor.go:204 InjectSessionState regex-matches `{+[^{}]*}+` in the entire instruction (including AGENTS.md content); valid-identifier content in braces is treated as a session state lookup; missing key fails hard with "state key does not exist". Add a knowledge note or examples/ README warning authors to avoid brace-delimited env-var names. Reference: tasks/wackypub/document-agentsmd-state-injection-gotcha.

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
Pre-Shop Five FAST: 1) Warn AGENTS.md authors away from brace-delimited identifiers that InjectSessionState treats as lookups. 2) Doc writer adds note; no auth change; forbidden: changing ADK injection behavior here. 3) Note merges, authors read it at authoring time. 4) Fewer hard "state key does not exist" failures from AGENTS.md braces. 5) Not fixing upstream ADK escaping in this iteration.
Tightening: name the exact doc location and include one minimal failing `{EXAMPLE}` vs safe alternative.


## Closed (2026-09-20 audit)

Merged #19 (284d5a9).
