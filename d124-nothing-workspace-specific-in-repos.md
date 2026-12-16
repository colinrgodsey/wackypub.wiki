# D124: nothing specific to our workspace goes into any repo

- **Area:** `architecture`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/architecture/d124-nothing-workspace-specific-in-repos.md`

---

## Status

Proposed 2026-12-15 by Claude (cloud session, TPM). Number allocated by dranbo. Ratified by Colin as written, 2026-12-15. D121-class: a boundary rule, like "keep downstream things downstream".

## Decision

**Nothing specific to our own workspace or swarm goes into any project repository.** (Colin, 2026-12-15: "we shouldn't have anything specific to our workspace in the repo.")

1. Code, scripts, docs and tests in wackypub, wackyproc, wackyacp, wackydiscord and files-rw contain no names of our agents or accounts, no hosts or addresses, no workspace paths, no repository lists or other defaults that only make sense for this swarm.
2. Swarm plumbing has two homes. Either:
   - **A generic example in the tool's own repo**, when it passes the stranger test: usable by someone else with only flags or environment variables, no workspace layout assumed, minimal, and labelled plainly as an example, not product.
   - **Outside the repos entirely** (the operator's workspace), when it only makes sense with our workspace.
3. Workspace-specific values come in at run time: environment variables, flags or files in the operator's workspace.

## Problem

wackypub #166 added the swarm's PR watcher to wackypub's `tools/` with dranbo's GitHub login and Colin's repository list as defaults. The swarm's own operational scripts were starting to leak into the public product.

## Rationale

- The repos are public products; our swarm is one user of them. Baked-in specifics make the tools wrong for everyone else, rot as the swarm changes, and leak details about the deployment.
- It extends the existing rules against hostnames, addresses and tokens in commits and PRs from secrets to all deployment specifics.
- Examples are useful (the Script domain needs working examples), but examples rot, so the bar is generic and minimal (archon, 2026-12-15).

## Review lens (for the PR gate and all reviewers)

Flag any default, constant, comment, test fixture or doc that names this swarm's agents, accounts, hosts, paths or repo lists. Ask: would a stranger with only flags or environment variables be able to use this? If not, it moves out or becomes configurable.

## Related

- [d121-keep-downstream-things-downstream](d121-keep-downstream-things-downstream)
- wackypub #166 (closed in favour of a generic `examples/watchers/pr-watch` in wackyproc)
- [pr-watch-token-in-argv](pr-watch-token-in-argv)
