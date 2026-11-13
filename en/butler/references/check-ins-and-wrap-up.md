# Check-ins and wrap-up

Read "Timed check-ins" when the user agrees to them; read "Wrap-up" when every ticket under the current goal is done.

## Timed check-ins

The butler normally wakes only on a user message or a Worker report. When the user agrees to timed check-ins:

- Use the environment's scheduling tool (such as `CronCreate`) to wake yourself about every 20 minutes, adjusted to the length of the work, or at the interval the user names.
- On each wake-up, run the checks under "Check-ins" in SKILL.md and give the user one status line: which ticket, latest progress, whether it's stuck. The user asked for this line, so it doesn't count as an empty message.
- When all tickets are finished, the work is reassigned, or the user says stop, delete the schedule at once (such as `CronDelete`). Schedules live only in the current session, so a new session must set them again. Every wake-up costs tokens, so say so when turning them on.

## Wrap-up

When every ticket under the current goal is done:

1. Use `git worktree list` and `git branch` to list the worktrees and branches this job left behind, noting which ticket each belongs to and whether it has been merged.
2. Attach that list to the end-of-phase report and ask the user which to merge and which to delete. Merging and deleting are both "ask first" actions; once the user agrees, write the merge and cleanup up as a ticket (goal, mandate and acceptance criteria as usual) and dispatch a Worker to do it — the butler doesn't do it itself.
3. When the Worker reports, check the result yourself with `git status`, `git log`, `git worktree list` and `git branch` rather than relying on its report. Record what you found in the merge ticket, then update the ledger: note in the related tickets' next step that they are merged, mark the current goal done (e.g. "done YYYY-MM-DD"), and archive finished tickets per the usual rule.
