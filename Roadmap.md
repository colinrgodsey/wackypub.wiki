# Roadmap & Open Backlog

Tasks are managed in the GitKB Kanban board.

## Open Decisions
None. Every recorded decision is implemented and merged.

## Most Recent Decisions
- **D124** (`completed`): nothing specific to our workspace goes into any repo
- **D123** (`completed`): wackyproc stays zero-daemon - rearm is explicit, no auto-rearm, no restart policy
- **D121** (`completed`): Keep downstream things downstream - the wackypub protocol is the contract, wackypub is its reference implementation
- **D120** (`completed`): SessionTurn.content_json delivers genai.Content 1:1 over the protocol
- **D119** (`completed`): wackydiscord over a stdio boundary — per-call spawn, bot-local state, seq cursor
- **D118** (`completed`): session watch protocol — seq-stamped event stream over the shared log, no daemon
- **D117** (`completed`): wackyacp — producer-side ACP bridge binary
- **D116** (`completed`): REMOTE_MANIFEST dispatch layer for wackypub agent backends

To view the full task graph and acceptance criteria, run `git-kb board` in the workspace.
