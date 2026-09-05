# D33: Standardize agent-to-agent metadata via `AGENT2AGENT` JSON environment variable

- **Area:** `a2a`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/a2a/d33-standardize-agent-to-agent-metadata.md`

---

Implemented in `pkg/agent/a2a.go` and `pkg/agent/workspace.go`. Standardizes inter-agent communication and call-chain propagation using the Agent2Agent (A2A) protocol metadata format.

**Payload Structure**:
- `AGENT2AGENT` environment variable carries a dense (minified) JSON payload:
  `{"caller_id":"<id>","call_chain":["id1","id2"],"trace_id":"<id>","metadata":{...}}`
- `caller_id`: The immediate caller agent ID.
- `call_chain`: Ordered array of agent IDs in the active execution path used for cycle/deadlock prevention (supersedes legacy `WACKYPUB_CALL_CHAIN`).
- `trace_id`: Optional correlation ID for multi-agent swarm flows (auto-generated if empty).
- `metadata`: Key-value map for out-of-band context flags.

**Validation & Propagation (`ValidateAgentTarget`)**:
- Ingests `AGENT2AGENT`. If `AGENT2AGENT` is missing, falls back to parsing legacy `WACKYPUB_CALL_CHAIN` CSV strings for backward compatibility.
- Rejects calls if `targetAgentID` already exists in `call_chain` (deadlock cycle prevention).
- Appends `targetAgentID`, sets `caller_id`, serializes to dense JSON, and sets `os.Setenv("AGENT2AGENT", json)` for the duration of the target command, restoring the original environment state on cleanup.

**Why**: Standardizing on A2A metadata enables seamless interoperability with external agent platforms while providing receiving agents with reliable, un-spoofable caller identity and trace context.
