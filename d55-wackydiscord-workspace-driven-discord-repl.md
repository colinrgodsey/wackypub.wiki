# D55: `wackydiscord` — Workspace-driven Discord REPL & multi-agent channel bridge

- **Area:** `wackydiscord`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackydiscord/d55-wackydiscord-workspace-driven-discord-repl.md`

---

Implemented in `tools/wackydiscord`.

**Architecture**: A standalone Go module in `tools/wackydiscord` (`github.com/colinrgodsey/wackydiscord`) that wraps `AgentSDK` in-process (`pkg/agent/sdk.go`) and connects a Discord bot to a WackyPub workspace directory.

**Core Mechanics**:
1. **Channel-to-Agent Bindings (`/bind`, `/unbind`, `/status`, `/agents`)**:
   - Pure Discord Application Slash Commands registered at bot startup.
   - Binds a Discord channel (or DM) to a specific `agent_id` in the workspace.
   - Binding state persisted to `<ws_dir>/.wackydiscord.json` so associations survive bot restarts.
2. **Auto-Fill & Compaction-Resilient Syncing**:
   - Automatically backfills any unseen turns before running an interactive user turn (or on explicit `/fill`).
   - Tracks `last_synced_turn_hash` (SHA-256 of canonical turn content) alongside `last_synced_turn_index` in state. If compaction truncates history, the hash scan anchors the sync boundary without duplicate message spam.
   - User turns from background activity are formatted distinctly with blockquotes (`> 👤 **[User Turn]** ...`).
3. **Live File Watcher (`fsnotify`)**:
   - Watches bound agent directories in real-time for `session.jsonl` modifications, creations, and atomic renames.
   - Debounces events (~300ms) and pushes newly appended background turns directly into bound Discord channels without waiting for a user message.
4. **Webhook Persona Posting**:
   - Messages are posted via channel webhooks with the bound agent's username and custom avatar if present, falling back gracefully to standard channel message delivery if webhook management permissions are absent.
5. **Interactive Turn Driving**:
   - Heartbeat typing indicator (`s.ChannelTyping`) kept alive in a background goroutine while `AgentSDK.AddAndGenerateTurn` executes under the session lock.
   - Long responses automatically split along newline boundaries to stay within Discord's 2000-character message limit.
   - `/verbose` mode displays real-time tool execution badges and status.

**Why**: Provides a high-fidelity, multi-agent interactive interface for human users and external platforms to monitor, drive, and converse with folder-based agents in real-time across Discord channels, with seamless persona presentation, instant live updates from background executions, and reliable state sync across compaction events.
