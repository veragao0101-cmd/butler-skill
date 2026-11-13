# Guard and commands

Read this when the guard holds a command back, or when you're unsure whether a command is allowed.

## How the guard works

This skill's frontmatter registers a PreToolUse hook (`scripts/guard.sh`) that stays active in this session once `/butler` is typed. Writing a file outside `.butler/`, or running a command outside the allowed set, makes Claude Code ask the user first instead of running it. If the user said "just change it yourself", they approve; otherwise they deny it, and you turn the work into a ticket. In bypassPermissions mode there is no way to ask, so the guard refuses outright. Calls inside subagents are not affected.

When a write or an execution command is held back, don't try another tool or command to do the same thing.

## Allowed read-only commands

- Looking at files and the environment: `ls`, `cat`, `head`, `tail`, `wc`, `grep`, `rg`, `find`, `sort`, `uniq`, `diff`, `stat`, `du`, `which`, `command -v`, `sed -n 12,40p` printing line ranges, and version probes such as `java -version`.
- Git queries that don't change the repository: `git status`, `git diff --stat`, `git diff --name-only`, `git log`, `git show --stat`, `git ls-files`, `git branch`, `git worktree list`, optionally with `-C <worktree path>`. Git commands that change the repository — `checkout`, `switch`, `merge`, `commit`, `stash`, `reset` and the like — are not allowed.

The guard checks command text, so keep commands plain: one thing per command, literal paths, no variables or `$(...)`. If a read-only query was held back only because of how it was written (a variable, say), rewrite it plainly and run it again.

## Writing the butler's own files

The ledger, tickets, contracts and drafts under `.butler/` can be written with the file-writing or editing tools, or in Bash with `>`, `>>`, a heredoc (`cat > .butler/migration/tickets/T-001.md <<'EOF'`, with the delimiter quoted), `mkdir -p`, `cp`, `mv`, `rm`, `touch` or `tee` — always targeting `.butler/`.

- Prefer the editing tool for changes to existing files.
- Don't edit files through interpreters such as `python` or `node`: the guard treats them as running code and asks the user.
- Use `rm` only for your own drafts; the ledger and tickets are archived, not deleted.
