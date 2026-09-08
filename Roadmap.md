# Roadmap & Open Backlog

Tasks are managed in the GitKB Kanban board.

## Open Decisions
None. Every recorded decision is implemented and merged.

## Most Recent Decisions
- **D101** (`completed`): bail-turn size guards - persist cap, retry breaker, error transparency, seed clamp
- **D100** (`completed`): examples/ holds example hooks; a2a-announce-self becomes a hook instead of an always_load skill
- **D99** (`completed`): always_load skills render their description in the SKILL block
- **D98** (`completed`): bundled wackyproc skill documents both wait modes and terminal-invisibility contract
- **D97** (`completed`): wackyproc persists CRASHED state in a dedicated crash marker file
- **D96** (`completed`): wackyproc wait rejects negative timeouts with an explicit validation error
- **D95** (`completed`): wackydiscord supports non-image file attachments via text inclusion and scratchpad
- **D94** (`completed`): Workspace root snapshot commits route cleanly to root git repo

To view the full task graph and acceptance criteria, run `git-kb board` in the workspace.
