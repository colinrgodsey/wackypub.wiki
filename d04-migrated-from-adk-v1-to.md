# D4: Migrated from ADK v1 to `google.golang.org/adk/v2`

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d04-migrated-from-adk-v1-to.md`

---

**Why**: `adk-utils-go` requires ADK v2. Before migrating, every type this
repo actually uses (`model.LLM`, `llmagent.Config`, `runner.Config`,
`session.Event`) was diffed between v1 and v2 and found unchanged aside from
the import path - the migration was a mechanical `google.golang.org/adk/...`
-> `google.golang.org/adk/v2/...` rewrite plus a `go.mod` bump, not a
behavioral change.
