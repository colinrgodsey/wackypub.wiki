# D11: The CLI is a thin wrapper over `AgentSDK`; every subsystem gets its own `pkg/<name>` + `<Name>SDK` + `wackypub <name>` triple

- **Area:** `cli`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/cli/d11-the-cli-is-a-thin.md`

---

Every `agent` CLI subcommand's `RunE` does argument parsing and formatting
only - the actual work happens in an `AgentSDK` method
(`pkg/agent/sdk.go`), which itself delegates to a package-level function
that doesn't acquire the session lock (so it's independently reusable). No
CLI-only business logic is allowed to live in `cmd/agent.go`.

**Why**: two different kinds of caller need the same operations. The CLI's
primary consumers are agent platforms shelling out to `wackypub` as a single
command per call (see D13) - they only ever see the CLI surface. Separately,
a Go-native agent platform or other implementer can `import
"github.com/colinrgodsey/wackypub/pkg/agent"` and call `AgentSDK` directly,
skipping the CLI entirely. Keeping the SDK method as the single place
behavior and documentation live means both callers get the same behavior
for free, and neither one requires re-deriving or duplicating what already
exists in `cmd/agent.go`.

**Corollary - `pkg/roleplay` and `pkg/cluster` were removed**: they were a
second, YAML-config-driven (`wackypub.yaml` personas/clusters) way to define
and orchestrate agents, existing in parallel with folder-based agents rather
than building on `AgentSDK`. Folder-based agents already cover defining and
driving an agent; the parallel system wasn't earning its maintenance cost
and didn't fit the CLI-is-a-wrapper-over-SDK shape (its commands read/wrote
YAML config directly in `RunE`). If multi-agent orchestration is needed
again, build it as `AgentSDK`-backed methods plus a `pkg/roleplay`-style
package following this same pattern, not as a parallel config format.
