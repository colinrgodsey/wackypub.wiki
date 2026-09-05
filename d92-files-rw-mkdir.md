# D92: Explicit mkdir command in files-rw with ACL gating and parent directory creation

- **Area:** `files-rw`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/files-rw/d92-files-rw-mkdir.md`

---

**Status.** Implemented (2026-09-04 by agy on branch dranbo/d92-mkdir, commit 4d01408). Touches `tools/files-rw/main.go`, `tools/files-rw/filesrw/ops.go`, `tools/files-rw/filesrw/access.go`.

**Problem.**
`files-rw` creates parent directories implicitly when writing a file (`os.MkdirAll` in `WriteFile`), but has no explicit `mkdir` command.
Agents preparing directory structures for repositories or tools must write dummy files (`write path/to/dir/.keep --allow-empty`) or drop to raw shell `mkdir`, which bypasses the tool's ACL sandbox.

**Fix.**
1. **Command Surface (`tools/files-rw/main.go`):**
   Add `files-rw mkdir <path> [-p|--parents]`:
   - Without `-p`: Creates target directory; fails if parent directory does not exist or if target directory already exists.
   - With `-p`: Creates target and intermediate parent directories idempotently; succeeds if target already exists.
2. **Intermediate Directory ACL Containment (agy refinement):**
   - When `-p` is passed, evaluate the longest existing ancestor $E$ on disk.
   - Creating intermediate directories between $E$ and the target path requires that $E$ itself resides within a write-granted root in `FILES_RW_ACCESS`, preventing an agent with a deep grant (`w: /parent/child/leaf`) from mutating an ungranted or read-only `/parent`.
3. **Native Operations (`tools/files-rw/filesrw/ops.go`):**
   Provide `Mkdir(acc *Access, path, cwd string, parents bool) error`:
   - Lexical path canonicalization (`filepath.Clean`, symlink resolution per D22/D86).
   - Mode `0755` permissions for created directories.
   - Error messages clearly distinguish: `access denied`, `file exists`, `no such file or directory`.

**Rejected.**
- Shelling out to `/bin/mkdir` (inconsistent with native Go primitives).
- Defaulting `-p` to true (violates POSIX conventions and masks path typos).


## Round 2 Final Sign-Off Amendments (Claude Opus)
1. **Unified Containment Rule:** Target path must strictly fall within a write-granted root in `FILES_RW_ACCESS`.
2. **Intermediate Directory Creation with `-p`:** All created intermediate directories must remain within a write-granted root (or on the path to materializing a granted root), maintaining consistency between `mkdir -p` and `write`'s `MkdirAll`.
