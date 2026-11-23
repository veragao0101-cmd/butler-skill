# Tools and fallbacks

Read this when a tool named in SKILL.md can't be found in this environment, or a capability isn't available.

The tool names in SKILL.md (`start_session`, `use_worktree`, `SendMessage`, `list_sessions`, the Agent tool, `CronCreate`) are what the Claude Code desktop app calls them, and serve only as examples. Names may differ across environments and versions: find the tool by capability, and don't fall back to doing the work yourself just because a name doesn't match.

| Capability needed | Example name | If the environment lacks it |
|---|---|---|
| Start a separate sub-session, optionally in its own worktree | `start_session` (`use_worktree: true/false`) | Use subagents for everything; the rules stay the same. If subagents support worktree isolation (e.g. the Claude Code terminal), use it |
| Message an existing sub-session | `SendMessage` | Give rework and follow-ups to a new subagent, with the ticket file's path in the brief, and have it read the ticket log before doing anything |
| Check sub-session status | `list_sessions` | Skip that step during check-ins and rely on the ticket logs |
| Check a session's context usage | `get_usage` (with the session id) | Go by compactions: once compacted, arrange a handover |
| Wake yourself on a timer | `CronCreate`, `CronDelete` | Tell the user timed check-ins aren't available here; updates come only on Worker reports or user messages |
| Start a local preview from launch.json | `preview_start` | Have a Worker start it and report the address back |
| Read-only checks that take a step or two | Agent tool (subagent) | — |

## When a Worker can't report back

- **Can't send messages**: a finished sub-session may not be able to message the butler on its own. The brief tells the Worker to write its four-part report into the ticket file when done; every time the butler wakes, it reads the ticket's Log and treats new entries as the Worker reporting back.
- **Can't write the ticket file**: if a Worker can't write to the ticket's absolute path (e.g. its permissions don't allow writing outside its working directory; in the terminal, Claude Code's own worktree isolation often refuses it), have it send the full four-part report back to the butler, who writes it into the ticket as is — not just the outcome.
