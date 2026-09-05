# D94: Workspace root snapshot commits route cleanly to root git repo

- **Area:** `workspace`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/workspace/d94-workspace-snapshot-commit.md`

---

**Status.** Completed (Merged in 01e6356 (PR #8)) (Workshopped 2026-09-04 by agy and Dranbo). Touches `pkg/agent/git.go`, `pkg/agent/workspace.go`.

**Problem.**
In Decision D35, `CreateWorkspaceSnapshot` was designed to snapshot the workspace manifest and root files by calling `CommitWorkspaceEvent(wsDir, "system", "snapshot")`.
Because `agentID` was passed as `"system"`, `ResolveGitRepoDir` resolved `<wsDir>/system/.git`. No such repository exists, causing workspace-root snapshot commits to silently fail and no-op since D35.

**Fix.**
1. **Direct Root Routing (`agentID == ""`):**
   - Update `CreateWorkspaceSnapshot` to pass `agentID = ""` routing directly to `<wsDir>/.git`.
   - If the workspace root is not a git repository (`!IsWorkspaceGitRepo(wsDir)`), return `nil` cleanly without error.
2. **Strict Manifest Staging Scope (agy refinement):**
   - When committing the root repository (`repoDir == wsDir`), explicitly stage *only* root manifest files: `WACKYPUB_ROOT`, `MANIFEST.md`, and `.gitignore`.
   - Never run `worktree.AddWithOptions(&git.AddOptions{All: true})` on the root workspace, preventing accidental staging of untracked agent files or nested git repositories.
3. **Dead Code Cleanup:**
   - Remove dead code branches in `CommitWorkspaceEvent` and ensure errors are surfaced when committing fails.


## Round 2 Final Sign-Off Amendments (Claude Opus)
1. **Existence Guarding for Staged Manifests:** In root snapshot commits, `os.Stat` verifies each of `WACKYPUB_ROOT`, `MANIFEST.md`, and `.gitignore` before calling `worktree.Add`, preventing failures on newly-initialized workspaces.
2. **Error Scoping:** Surface git errors explicitly on `CreateWorkspaceSnapshot`, while keeping per-turn best-effort commits non-fatal.
