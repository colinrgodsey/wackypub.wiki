# D98: bundled wackyproc skill documents both wait modes and terminal-invisibility contract

- **Area:** `wackyproc`
- **Status:** `in-review`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d98-bundled-skill-doc-wait-modes.md`

---

**Problem.**
The bundled always_load skill (tools/wackyproc/skills/wackyproc/SKILL.md) still teaches only bare wait <seconds>. D78 added `wait --for <id>` and made already-terminal-at-entry processes invisible to any-mode wait, but the skill - injected into every agent prompt - teaches none of it. Agents learn the broken pattern and assume `wait N` returns anything that has finished.

**Fix.**
1. Update the bundled skill wait section to document both forms:
   - `wait N`: block up to N seconds for ANY tracked process to reach terminal state.
   - `wait --for <id> N`: block for a specific process.
2. Document the contract: processes already terminal at entry are invisible to any-mode wait (use --for + get instead); 500s silent cap with re-call guidance (already present).
3. Keep it tight - the skill is always_load, so every added line costs prompt tokens across all agents.
4. In coordination with D97, update the CRASHED row in the skill lifecycle table (SKILL.md:111) to drop the obsolete "(recorded as 137)" note.
