# D13: An agent's tool for using WackyPub is single `wackypub` command execution, not a shell and not a hand-authored tool schema

- **Area:** `tools`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/tools/d13-an-agents-tool-for-using.md`

---

The intended integration for an LLM agent platform is a tool constrained to
running one `wackypub` subcommand per call - not general shell/bash access
(no pipes, no other binaries, no scripting), and not a bespoke
function-calling schema wrapping `AgentSDK` methods one by one.

**Why not a bespoke tool schema**: the CLI's `--help` output (`Short`/`Long`
on every command, per D11's argument-completeness requirement) already *is*
a complete, accurate description of every operation. A hand-authored schema
listing every command and argument up front would either duplicate that
text (and drift from it over time) or under-specify it to stay within a
reasonable context budget. A single root command sidesteps both problems:
an agent explores progressively (`wackypub --help` -> `agent --help` ->
`agent generate --help`), paying token cost only for the part of the
surface it actually needs on a given turn, instead of every registered tool
being listed regardless of relevance - which is the usual failure mode of
large tool-listing setups (context bloat, and models confusing
similar-sounding tools).

**Why not general shell access**: constraining the tool to "run one
`wackypub` subcommand" keeps the blast radius no larger than `wackypub`'s
own command set. An agent with this tool cannot `rm -rf`, pipe output into
another program, or otherwise act outside what `wackypub` itself permits,
unlike raw bash access.

**Where skills fit**: if a specific task pattern needs more guidance than
`--help` economically provides on its own (e.g. a multi-step workflow spread
across several commands), a skill supplements it. A skill should describe
*when* and *why* to use which commands together, and point at `--help` for
argument details - not duplicate argument documentation that already lives
in the CLI, for the same drift reason a hand-authored tool schema would.

**Corollary**: `AgentSDK` (see D11) remains a fully separate, independent
integration path for Go-native agent platforms or other implementers that
want direct in-process calls without running a subprocess at all. The two
paths aren't in tension - they're different callers with different needs,
and both are already fully supported today.
