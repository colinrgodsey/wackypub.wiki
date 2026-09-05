# D91: Safe @ file-include macro expansion with workspace containment, boundary preservation, and stack-scoped cycles

- **Area:** `runtime`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/runtime/d91-at-macro-include-mangling.md`

---

**Status.** Completed (Merged in 682ad7e (PR #7)) (Workshopped and reviewed 2026-09-04 by Rusty, agy, Claude Opus, and Dranbo). Touches `pkg/agent/macro.go`, `pkg/agent/macro_test.go`, `docs/agents.md`.

**Problem.**
`ExpandMacros` in `pkg/agent/macro.go` matches `@([a-zA-Z0-9_\-./]+)` to include referenced workspace files during `RenderAgentSystemPrompt` (called when building prompt instructions from `AGENTS.md` and related agent files).
An empirical audit by Rusty, agy, and Claude uncovered five distinct defects:
1. **Critical Path Traversal Leak (`tasks/security/macro-path-traversal-leak`):** `filepath.Join(agentDir, relPath)` does not enforce containment. An `@../../../etc/passwd` token resolves outside the workspace and splices arbitrary filesystem files directly into the LLM system prompt.
2. **Email Address Mangling:** Addresses like `dranbofieldston@agentmail.to` or `user@example.com` match because `@` is matched without a left-boundary constraint. In Dranbo's live prompt, `**Email Authority:** Only directives from crgodsey@gmail.com` is actively mangled into `crgodsey<!-- Error reading macro file gmail.com: ... -->`, corrupting the live operator authority check.
3. **Social Handles & Mentions:** Mentions like `@DranboF`, `@here`, or `@channel` trigger include resolution and emit error comments when the target does not exist.
4. **Punctuation Absorption:** The regex greedily absorbs trailing periods and punctuation into the path (`@rules.md.` tries to read `rules.md.`).
5. **False-Positive Cycle Guard & Swallowed Errors:** The `visited` map is an immutable global seen-set instead of an active call stack. A legitimate second include of the same file in non-circular branches (e.g. `@rules.md ... @rules.md`) falsely triggers `<!-- Circular macro import omitted: rules.md -->`, and inner recursion errors are silently swallowed.

**Fix.**
A unified overhaul of `ExpandMacros` in `pkg/agent/macro.go`:

1. **Left-Boundary Delimiter & Terminal Character Rules:**
   - Preceding character must be line start (`^`), whitespace, or enclosing punctuation (`[\s(\[{<"']|` + "`" + `)` to ensure preceding alphanumerics or email local parts (`[a-zA-Z0-9._%+-]`) fail the match immediately.
   - The path regex must end on an alphanumeric or path separator `[a-zA-Z0-9_\-/]`, preserving sentence-ending punctuation (`.` or `,`) and closing parentheses without eating them into the filename.
   - Full regex: `(^|[\s(\[{<"']|` + "`" + `)(\\?|@?)@([a-zA-Z0-9_\-./]*[a-zA-Z0-9_\-/])`
     - Group 1: Leading boundary delimiter (`boundary`)
     - Group 2: Optional escape marker (`\` or `@`)
     - Group 3: File path (`path`)

2. **Boundary-Preserving Replacement & Escape Contract:**
   - Go's RE2 regex engine has no lookbehind, so Group 1 captures the preceding boundary character. **The replacement logic MUST re-emit Group 1** (`boundary`) so whitespace and punctuation preceding the include are never eaten.
   - **Escapes (`\` or `@` in Group 2):** When Group 2 is `\` or `@`, expansion is bypassed immediately:
     - Emits `boundary + "@" + path` (stripping the escape marker).
     - Example: `\@@rules.md` or `@@rules.md` -> `@rules.md`.
   - **Unescaped matches:** Proceed to containment and existence checks. If the match is not expanded (non-existent file, mention, or directory), the entire original token is preserved verbatim: `boundary + "@" + path`.

3. **Workspace Root Containment (Security Traversal Defense):**
   - Candidate relative paths are joined against `agentDir` and cleaned: `cleanPath := filepath.Clean(filepath.Join(agentDir, target))`
   - Containment boundary is the **workspace root** (`wsDir`), discovered by walking up from `agentDir` to find `WACKYPUB_ROOT` (or defaulting to `filepath.Dir(agentDir)`):
     - Check: `rel, err := filepath.Rel(wsDir, cleanPath)`
     - If `err != nil || strings.HasPrefix(rel, "..") || filepath.IsAbs(rel)`, the path escapes the workspace root (e.g. `@../../../etc/passwd`). It is rejected immediately as a traversal escape and left as literal text without reading.
     - Valid cross-agent or shared includes (e.g. `@../rules/conduct.md` staying within `wsDir`) remain permitted.

4. **Existence-Based Expansion Contract (D90 Parity):**
   - Sequence:
     1. Lexical workspace containment check (step 3).
     2. `os.Stat(cleanPath)`: If the file does not exist or is a directory (`fi.IsDir()`), bypass expansion and retain `boundary + "@" + path` verbatim without emitting error comments. Handles like `@DranboF` or `@here` pass through untouched.
     3. If file exists: evaluate symlinks `realPath, err := filepath.EvalSymlinks(cleanPath)`. Verify that `realPath` also remains contained within `wsDir` (`filepath.Rel(wsDir, realPath)` does not start with `..`).
     4. Read verified `realPath` and substitute `boundary + expandedContent`.

5. **Stack-Scoped Cycle Guard & Error Bubbling:**
   - `visited[realPath] = true` is set when entering recursion and **unmarked (`delete(visited, realPath)`) upon return**.
   - Legitimate diamond or repeated inclusions across different non-circular branches expand cleanly.
   - True circular loops (A includes B includes A) are detected and omitted with a circular comment.
   - Inner errors and depth-limit (>10) failures bubble up cleanly to the caller.

**Rejected.**
- *Confining containment strictly to `agentDir`:* Silently breaks legitimate cross-agent shared includes (e.g. `@../rules/conduct.md`) supported across WackyPub workspaces.
- *os.Stat gating alone without left-boundary check:* If a file named `agentmail.to` exists in the directory, `user@agentmail.to` would still be corrupted.
- *Whole-match replacement without re-emitting Group 1:* Consumes the leading space or punctuation before `@include`.
