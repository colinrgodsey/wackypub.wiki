# D20: Skills system - distilled, discoverable knowledge for agents

- **Area:** `skills`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/skills/d20-skills-system-distilled-discoverable-knowledge.md`

---

Agents can be given pre-written, distilled guidance ("skills") instead of having to re-derive how something works from raw `--help` output or trial and error every session - the same problem `run_command`'s baked-in usage guidance (D17) addresses for command execution in general, but for anything else worth writing down once.

**Discovery**:
- A `skills/` folder per agent, discovered recursively the same way `tools/` is (D14) - including symlinked "skill packs" shared across agents the same way toolpacks are today.
- A skill is a folder containing `SKILL.md` with YAML frontmatter: standard `name` and `description` fields, matching the format other agent harnesses already use so off-the-shelf skills can be dropped in as-is, plus one non-standard field: `always_load: true`. `gopkg.in/yaml.v3` is already a dependency (`pkg/config/config.go`), so this doesn't add a new one.

**On-demand skills** (the default, `always_load` unset or `false`):
- Only `name` + `description` are ever in context - surfaced in the `load_skill` tool's own dynamically-built description, the same pattern `run_command` uses for its command list (D17), always alphabetically sorted by skill name for prompt-cache stability.
- `load_skill(name)` returns the skill body as a normal tool response (`FunctionResponse`) - the same mechanical pattern `get_scratchpad`/`run_command` already use. There's no "inject into system prompt mid-session" mechanism to build, since ADK's `Instruction` isn't mutable per-turn anyway; a loaded skill just becomes part of the ordinary conversation history from that point on, same as any other tool result.

**Always-loaded skills** (`always_load: true`):
- Excluded entirely from `load_skill`'s registry - no on-demand entry for something already in context.
- Bodies are concatenated onto the end of the rendered `Instruction` string (`macro.go`'s system prompt rendering, alongside AGENTS.md), sorted alphabetically by skill name, wrapped as `<AUTOLOADED_SKILLS><SKILL name="...">...</SKILL>...</AUTOLOADED_SKILLS>`.

**Why**: Mirrors D17's `run_command` reasoning - a short, always-visible description plus content loaded only when actually needed keeps the always-in-context cost near zero while still making distilled knowledge discoverable, rather than forcing a choice between "nothing is ever pre-written" and "everything is always in every prompt." Reusing the standard `SKILL.md` + YAML-frontmatter shape (rather than inventing a new format) means existing skills written for other harnesses work here with no translation beyond the one added `always_load` field. Loading a skill as a normal tool response - not a special system-prompt mutation - keeps the mechanism consistent with everything else in the tool-calling system and avoids building a second, bespoke content-injection path alongside the one `FunctionResponse` already provides.
