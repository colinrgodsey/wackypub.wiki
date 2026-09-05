# D53: `run_command` no longer echoes raw call args into a tool's stdin / `WACKYPUB_TOOL_ARGS`

- **Area:** `tools`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/tools/d53-run-command-no-longer-echoes.md`

---

Implemented in `pkg/agent/agent_folder.go`. Verified live with a real model: rebuilt, re-ran the exact `wackyproc`/`build-repo.sh` scenario that surfaced this (see below), confirmed `.proc/<id>/stdin` no longer gets created at all when the agent didn't provide explicit stdin.

**Found live, testing `wackyproc` with a real model (`testws/clerk`), not by inspection.** `executeTool` had a fallback, present since the very first tool-use-loop commit (`79f9deb`, bundled with D14/D17/D18): whenever a tool was called with `Args`/`Env` but no explicit `Stdin`, it fed the tool a JSON-serialized echo of its own call (`{"args": [...], "env": {...}}`) as stdin, and set the same blob as `WACKYPUB_TOOL_ARGS` in its environment. Harmless for a tool that ignores stdin, but `wackyproc run <tool>` always has non-empty `Args` (the target tool name is required) and always drains whatever's on its own stdin into `.proc/<id>/stdin` to relay to the spawned child - so this fallback meant `wackyproc` was silently forwarding wackypub's internal invocation JSON to every backgrounded process as if the calling agent had asked for it to be piped in, even when it never had. Confirmed via a real trace: `.proc/<id>/stdin` contained `{"args":["run","build-repo.sh"]}` after a call where the agent never mentioned stdin at all.

**No use case for it survived scrutiny - args are already available to the tool the normal way.** `args` are passed as real argv (`cmd := exec.CommandContext(execCtx, absToolPath, cmdArgs...)`), so nothing about this fallback gave a tool information it couldn't already get from `os.Args`. No prior decision recorded a reason for it either - D17's own "Why" section justifies everything else in that decision except this specific line, which is listed as a bare feature with no rationale, and the introducing commit's message doesn't call it out either. Concluded it was carried over from an early design instinct (predating the scratchpad macro system as the real mechanism for passing data through a tool call) that never actually had a justification, not something anyone deliberately decided was load-bearing.

**Removed both halves, not narrowed.** No explicit `Stdin` now means `cmd.Stdin` stays unset entirely - the spawned tool gets `/dev/null` (`exec.Cmd`'s own default), the same as any tool with no `Args`/`Env` already got before this fallback existed. `WACKYPUB_TOOL_ARGS` is gone from the environment too. A tool that wants to know its own invocation still has `args`/`env` the normal way; nothing lost that wasn't already redundant.

**Why**: closes a real, live-discovered surprise - a companion tool that itself relays its own stdin (like `wackyproc`) had no way to distinguish "the agent intentionally wants this piped through" from "wackypub always sends something regardless" - for a feature that never had a documented reason to exist and was already fully redundant with normal argv.
