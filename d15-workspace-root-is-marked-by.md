# D15: Workspace root is marked by a `WACKYPUB_ROOT` file, discovered by walking up from CWD only when `--ws` isn't explicit

- **Area:** `workspace`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/workspace/d15-workspace-root-is-marked-by.md`

---

**Not implemented yet - design only, see TODOS.md.** Every valid workspace
must have an (empty, content doesn't matter) `WACKYPUB_ROOT` file directly
in its root directory - the same marker-file pattern `.git`, `package.json`,
and `Cargo.toml` use for their own tools' root discovery.

- If `--ws X` is passed explicitly, `X` itself must directly contain
  `WACKYPUB_ROOT`; error if it doesn't. No walking past an explicitly-given
  path - explicit intent is respected, not second-guessed.
- If `--ws` isn't given (the default), walk up from the current directory
  looking for the nearest ancestor containing `WACKYPUB_ROOT`, and use that
  as the workspace root. Error if none is found up to filesystem root -
  never silently fall back to treating an arbitrary CWD as a workspace.

**Why**: the concrete problem this fixes already happened - running
`wackypub` from the wrong directory with no `--ws` given silently created
`session.lock`/`session.jsonl` files wherever CWD happened to be, since the
old default was a bare `.`. A hard marker-file requirement makes that
failure mode impossible: either you're somewhere under a real workspace, or
you get a clear error, never a silently-wrong location.

The walk-up also does double duty once tool invocation exists: a tool
executable (or `wackypub` invoked as a tool - see D16) running with CWD
somewhere under an agent's own folder doesn't need `--ws` passed to it at
all; it discovers its own workspace root automatically.

Bootstrapping a new workspace's `WACKYPUB_ROOT` file has no dedicated
command yet (`touch WACKYPUB_ROOT` is sufficient by hand) - see TODOS.md for
whether that's worth a command later.
