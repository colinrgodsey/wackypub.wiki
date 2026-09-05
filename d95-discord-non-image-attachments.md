# D95: wackydiscord supports non-image file attachments via text inclusion and scratchpad

- **Area:** `wackydiscord`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackydiscord/d95-discord-non-image-attachments.md`

---

**Status.** Completed (Merged in f4bfd56 (wackydiscord PR #2)) (Workshopped 2026-09-04 by Rusty and Dranbo). Touches `tools/wackydiscord/bot/handlers.go`, `tools/wackydiscord/bot/util.go`, `pkg/agent/scratchpad.go`.

**Problem.**
`wackydiscord` currently only processes attachments that pass image MIME validation (`image/*`). Non-image files (.txt, .py, .go, .json, .pdf, .zip) are silently dropped.
Furthermore, Rusty's audit revealed that `downloadAttachment` uses unbounded `io.ReadAll` (DoS vulnerability), `CreateBinaryScratchpad` is vulnerable to `createdBy` path traversal, and `SendAgentMessage` lacks `AllowedMentions` protection against `@everyone` injection via filenames.

**Fix.**
1. **Bounded Download & Timeouts (Rusty hardening):**
   - Use `io.LimitReader(resp.Body, maxAttachmentBytes+1)` capped at 20MB.
   - Enforce per-file download deadline (10s) and per-message budget (30s) to prevent head-of-line blocking under channel locks.
   - Maximum 5 attachments processed per turn; remainder receive an explicit notice.
2. **Robust Multi-Layer Text/Binary Classifier:**
   - Step 1: Trust Discord `ContentType` header.
   - Step 2: Check explicit extension allowlist (`.txt .md .py .go .json .yaml .yml .toml .csv .log .diff .patch .ini .sh`).
   - Step 3: Magic-byte veto with `filetype.Match` / `http.DetectContentType` (prevents renamed PDFs from being inlined).
   - Step 4: NUL-byte scan. Only files passing all four are treated as text; all others route to scratchpad.
3. **Text Files ($\le 100	ext{KB}$):**
   - Inlined into user turn text using dynamic markdown fences (longer than any fence in the payload) to prevent fence breakouts.
4. **Binary & Large Files ($\le 20	ext{MB}$):**
   - Deposited into agent scratchpad via `CreateBinaryScratchpad`.
   - Sanitize `createdBy` to `^[a-z0-9_-]{1,32}$` at both call site and SDK level to prevent path traversal outside scratchpad directories.
5. **Outbound Notification Security:**
   - Sanitize filenames in notices (strip control characters, cap length to 80 chars).
   - In `SendAgentMessage`, set `AllowedMentions: &discordgo.MessageAllowedMentions{Parse: []string{}}` to prevent mention injection.


## Round 2 Final Sign-Off Amendments (Rusty & Claude Opus)
1. **`createdBy` Sanitization:** Regex-validate `createdBy` against `^[a-z0-9_-]{1,32}$` in `CreateBinaryScratchpad` to prevent directory traversal escapes outside `scratchpad/`.
2. **Mention Defense:** Set `AllowedMentions: &discordgo.MessageAllowedMentions{Parse: []string{}}` on all outbound messages in `SendAgentMessage`.
3. **Dynamic Fencing:** Inlined code blocks use fences longer than any backtick sequence in the payload.
