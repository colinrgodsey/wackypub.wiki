# D90: Macro expansion only fires for entries that exist; literal otherwise (escape hatch for authoring)

- **Area:** `scratchpad`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/scratchpad/d90-macro-expansion-only-fires-for.md`

---

Implemented in `pkg/agent/scratchpad.go` (`scratchpadMacroRegex` leading backslash capture; `ExpandScratchpadMacros` returning warnings and passing through nonexistent IDs literally; `CreateScratchpad` attaching warnings to `ScratchpadEntry`), `pkg/agent/agent_folder.go` (`executeTool` returning warnings separately `(string, []string, error)`, `run_command`/`run_skill_script` populating `RunCommandResult.Warning`, `create_scratchpad` tool returning `CreateScratchpadResult.Warning`), and `cmd/agent.go` (`scratchpadCreateCmd` printing warnings to stderr). Commit `f502b9b`.

**Problem.** D80 stopped expanding captured tool output on ingest, but `run_command` still expands macro-reference tags the AGENT authored in args and stdin. Agents cannot author examples containing macro syntax (examples self-expand to live content or abort); the workaround is string-splitting hacks. This decision closes D80's explicitly-flagged residual gap (the false-positive case where legitimate content merely quotes macro syntax, flagged "worth addressing deliberately later").

**Fix.**
- Contract change: expand only macros whose entry ID EXISTS; missing-ID text passes through literally. Verified against the code: malformed-shape ids (D81's `^[0-9a-z]{4}$` via `validateScratchpadID` -> `findScratchpadFile` -> `readScratchpadRaw`) and well-formed-but-nonexistent ids already collapse to the same generic "not found" error before the macro handler, so leaving the text in place on that path covers placeholder/example ids (`id="EXAMPLE_ID"`) for free.
- **Warning surface: routed through the tool response, not literal stderr.** `ExpandScratchpadMacros` is a pure string transform; for the in-process ADK tool path there is no OS stderr an agent ever sees. Warning text accompanies the tool's returned output (matching D80's "surface through the channel the caller reads" reasoning). Escaped literals never warn; missing-ID non-escaped macros warn always.
- **Backslash escape ships in v1 (default ON):** a backslash before the opening bracket renders literally even when the ID exists — closes the collision hazard where an example ID later becomes real. Expansion is evaluated fresh at every `run_command`; previously-literal text can start expanding if an ID appears later, and the escape is the stability mechanism.

**Rejected.** A global opt-out flag (breaks existing genuine macro use everywhere); a separate marker token (same authoring burden as the current hack, formalized).
