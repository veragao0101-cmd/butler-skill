# Setup and migration

Read this only when the project has no `.butler/` yet, or still has the layout of an older version.

## First use

If the project has no `.butler/`:

1. Copy `templates/rules.md` from this skill's directory into the project's `.butler/`, then create the first topic as described under "Topics" in SKILL.md.
2. Tell the user: project-specific red lines (e.g. "never write back to system X", "never change the design spec") go in `.butler/rules.md`, which the butler reads every time it starts work.
3. If the project is a git repository, put a `.gitignore` in `.butler/` containing a single line, `*`, so the whole folder stays out of git. The ledger and tickets are the butler's working state, not project code: committed, they clutter the project history, and every Worker's worktree gets a stale copy. Tell the user: to commit these files, just delete that `.gitignore`.

## Old location `.claude/butler/`

If the project has `.claude/butler/` but no `.butler/`, it was set up by an older version. `.claude/` is a protected folder in Claude Code, so every write there asks the user, which is why it moves out.

Tell the user first, then on their turn run `mv .claude/butler .butler && ln -s ../.butler .claude/butler` (the guard will prompt; the user approves). The link at the old location lets Workers that are still running write through the old paths. After the move, new tickets and briefs use `.butler/` only.

## Old layout: ledger at the top level

If `.butler/ledger.md` is still at the top level, the project predates topics. Ask the user which topics to split it into; if there's only one job, move it all into one topic folder. After splitting, check that no ID was lost.
