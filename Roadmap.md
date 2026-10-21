# Roadmap & Open Backlog

Tasks are managed in the GitKB Kanban board.

## Open Decisions
None. Every recorded decision is implemented and merged.

## Most Recent Decisions
- **D121** (`completed`): Keep downstream things downstream - the wackypub protocol is the contract, wackypub is its reference implementation
- **D120** (`completed`): SessionTurn.content_json delivers genai.Content 1:1 over the protocol
- **D119** (`completed`): wackydiscord over a stdio boundary — per-call spawn, bot-local state, seq cursor
- **D118** (`completed`): session watch protocol — seq-stamped event stream over the shared log, no daemon
- **D117** (`completed`): wackyacp — producer-side ACP bridge binary
- **D116** (`completed`): REMOTE_MANIFEST dispatch layer for wackypub agent backends
- **D107** (`completed`): Rename wackyproc and create an embedded skill if we keep it as a separate binary
- **D106** (`completed`): Update wackypub-a2a skill to prefer tool-linked wackypub over wackyproc-wrapped bash

To view the full task graph and acceptance criteria, run `git-kb board` in the workspace.
