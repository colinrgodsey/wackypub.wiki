# D50: `wackypub agent <id> repl` replaces `scripts/repl.sh`; blocked from agent context

- **Area:** `cli`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/cli/d50-wackypub-agent-id-repl-replaces.md`

---

Implemented in `cmd/agent.go`, `scripts/init_container_env.sh`, `scripts/run_container.sh`. Verified live: multi-turn conversation against a mock backend correctly persists alternating user/model turns to `session.jsonl`, `exit`/`quit`/Ctrl+D all correctly end the session, and invoking it from inside an agent's own directory correctly refuses (both `wackypub agent bob repl` and `wackypub agent repl bob` dispatcher forms).

**A real Go subcommand replaces the standalone `scripts/repl.sh`** the Docker demo environment (`run_container.sh`/`init_container_env.sh`) was shelling out to - a thin `while read -p` loop wrapping repeated `wackypub agent prompt` calls. Same interactive shape (prompt, read a line, print the response, repeat), but now built into the binary itself rather than a separate script that has to be copied into the container workspace and kept in sync on every run (`run_container.sh` previously re-copied it on every single invocation specifically to guard against drift - that whole step is gone now, there's nothing to drift). `docker exec -it $CONTAINER_NAME wackypub agent main repl` replaces `docker exec -it $CONTAINER_NAME /ws/repl.sh main` directly - `/bin/wackypub` is already on the image's `PATH` (`Dockerfile`'s `COPY wackypub /bin`), and `docker exec` inherits the image's `WORKDIR /ws` by default, so no `--ws` flag is needed either.

**Blocked from agent context via the same `refuseIfAgentContext` helper D41 already established for `trace`/`workspace snapshot`/`tag`/`push`** - reused directly, no new detection logic. This is an interactive tool built for a human at a real terminal to drive an agent by hand; it was never meant to be something an agent invokes on itself via `run_command`. In practice a `run_command`-spawned subprocess wouldn't actually hang forever on this (Go's `exec.Cmd` defaults an unset `Stdin` to `/dev/null`, which reads as immediate EOF, not a blocked read on an inherited real terminal) - but it's still a nonsensical call for an agent to make, the same category of thing the other four blocked commands already are, so it gets the same treatment on principle, not just to prevent a literal hang.

**Why**: one less thing to keep in sync (a shell script copied into a generated directory, versus a subcommand that ships with the binary itself), and closes a real gap the shell version had no way to address at all - nothing stopped an agent from invoking `/ws/repl.sh main` via `run_command` before this, since it was just another executable in the workspace with no awareness of who was calling it.
