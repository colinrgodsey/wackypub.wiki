# D96: wackyproc wait rejects negative timeouts with an explicit validation error

- **Area:** `wackyproc`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/wackyproc/d96-negative-wait-timeout-validation.md`

---

**Problem.**

tools/wackyproc wait -5` fails inside pflag with the misleading message `Error: unknown shorthand flag: 5 in -5`. The user asked for a negative timeout, which is semantically invalid, but the error reads as a CLI parsing bug.

**Fix.** (Round 1 amendments folded in, agy)
1. **Flag-parsing strategy (corrected in Round 2):** the negative value dies inside pflag before RunE, and pflag's ParseErrorsWhitelist cannot help (`UnknownFlags` strips the token from args entirely, so validation never sees it). Instead, attach `waitCmd.SetFlagErrorFunc` on the wait command: when the offending token matches `^-\d+$`, return a clean `fmt.Errorf("wait: timeout must be a non-negative integer (got %s)", token)`; otherwise surface the original pflag error unchanged. Then, as defense in depth, validate positional values in `Args`/RunE for the `--for <id> N` path as well.
2. **Zero timeout semantics:** retain the existing 1s minimum clamp in `clampWaitSeconds` (manager.go:476-484). Zero is accepted but behaves as a ~1s poll; document this in the wait help text rather than changing manager semantics. True 0s snapshot inspection is deferred until a use case demands it.
3. The 500s silent cap stays documented and unchanged.

**Rejected.**
- Clamping negatives to zero (masks typos like `-n 5` misparse).
- Accepting negatives as "wait forever" (ambiguous with the 500s cap contract).
