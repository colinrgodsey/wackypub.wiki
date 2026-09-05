# D40: `wackypub skill` drops the `--skill` flag; no-argument form lists instead of defaulting

- **Area:** `skills`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/skills/d40-wackypub-skill-drops-the-skill.md`

---

Implemented in `cmd/root.go` and `pkg/agent/skill.go` (factored `ParseSkillFile` into a shared `ParseSkillContent` core so the listing reads real frontmatter instead of a hardcoded copy). Verified live - no-arg listing, named-skill printing, the new `--help` hint, and the removed `--skill` flag correctly erroring. Amends D34.

**`--skill` persistent flag removed entirely.** D34 shipped both a `wackypub skill [a2a|ws]` subcommand and a `--skill [a2a|ws]` flag doing the same thing two ways - one canonical path is simpler for both a human and an agent discovering the CLI to reason about, and the subcommand is the one that fits this project's own `--help`-driven discovery convention (a flag on the root command doesn't show up in `wackypub --help`'s own subcommand listing the way `wackypub skill --help` does).

**`wackypub skill` with no argument now lists the available skills instead of silently defaulting to `a2a`.** D34's `GetSkillContent("")` fell back to printing `wackypub-a2a`'s content - meaning running the bare command with no argument silently picked one skill over the other with no indication a choice was even being made. Now it prints a list (name + each skill's own `description` from its frontmatter, not a separately hardcoded copy that could drift from it) and requires picking one by name to actually print it, same shape as the on-demand skill picker inside a live agent already uses (`agent_folder.go`'s `load_skill` listing).

**Agent-facing hint added to the command's own `Short` description**, since that's the line that actually shows up in `wackypub --help`'s "Available Commands" listing - something to the effect of "if you're an agent, you'll want to load one of these" - so an agent doing cold `--help`-driven discovery (the CLI's own stated design constraint, see Philosophy) has a reason to actually run `wackypub skill` rather than skip past it as a human-only utility command.

**Why**: two ways to do the same thing is exactly what D34 shouldn't have shipped given this project's own repeated stance against redundant surfaces, and silently defaulting a no-argument invocation to one specific skill hides that a choice is being made at all - listing makes the choice explicit instead of guessing on the caller's behalf.
