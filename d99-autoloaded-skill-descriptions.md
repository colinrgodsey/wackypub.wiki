# D99: always_load skills render their description in the SKILL block

- **Area:** `skills`
- **Status:** `in-review`
- **Canonical Source:** GitKB `wackypub/decisions/skills/d99-autoloaded-skill-descriptions.md`

---

**Problem.**
RenderAutoloadedSkills (pkg/agent/skill.go) renders always-loaded skills as `<SKILL name="X">body</SKILL>` - name and body only. The description frontmatter field is only ever rendered while a skill is NOT loaded. For long always_load skills (scratchpad-efficiency is ~190 lines) the one-line thesis that orients the model disappears exactly when the full body is injected.

**Fix.**
1. Render autoloaded skills as `<SKILL name="X" description="Y">\n{body}\n</SKILL>` when the Skill carries a non-empty description. Note (implementation finding): `ParseSkillFile` fills a default description ("Skill <name>") when frontmatter omits it, so the attribute is effectively always present - "omit when absent" applies to the empty-string case only.
2. **Sanitize before embedding:** the description is freeform YAML frontmatter going into a double-quoted XML attribute - collapse internal whitespace/newlines to a single line and escape or strip `"`, `<`, `>` before embedding. Omit the attribute entirely when the sanitized result is empty.
3. **Fix the pre-existing raw-string bug on the same lines:** `skill.go:195` (RenderAutoloadedSkills) and `skill.go:202` (FormatLoadedSkill) use Go raw backtick strings, so their `\n` sequences emit literal backslash-n instead of newlines. Switch both to double-quoted format strings (or real newlines) as part of this change so the block - and the new attribute - renders correctly.
4. One line, no body duplication. Parser-safety verified: nothing in the codebase parses `<SKILL>` blocks back out (only writers exist), and the on-demand picker uses a different markdown-list surface, so no cross-consistency requirement applies.

**Rejected.**
- Dropping descriptions from always_load skills entirely (they still serve the on-demand picker and human readers).
- Rendering description as a separate heading line (wastes a line vs an attribute; attribute parses cleanly).
