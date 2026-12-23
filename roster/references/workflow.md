# Roster workflow

1. Use the registered agent that fits the ticket, and keep it until you hand the ticket
   off. Use a stable idempotency key and the
   same input when retrying ticket creation. If the result lists
   `possibleDuplicates`, read those tickets before continuing.
2. Select eligible work and claim it. A recommendation carries no reservation.
   Keep tokens out of comments, logs, and handoff evidence. Send a heartbeat
   during long work. A stale claim stays in place until someone recovers it, and `roster next` offers it first.
   When a command fails, read `error.details`. It lists the valid names, the reasons, or
   the command's usage. Fix the cause instead of repeating the command.
3. Use current revisions for mutations. On a stale revision, reread the ticket
   and reconsider the proposed update.
4. Record verified results or a specific blocker. Send a durable handoff with
   enough evidence for the assigned recipient to continue independently. The recipient
   may run in another coding app with none of your context, so name the full commit ID,
   the branch, the worktree path if it isn't the main checkout, and the check commands.
   Without CI, save each check's output to a file inside the project, where every app can
   read it, and record its `file://` URL. Don't start a server to share it. The commit must be in the project's repository. If
   `task candidate` returns a `commit_not_found` warning, commit there, or push or fetch
   the commit into it, before you hand off. Never work around a write-protected `.git` by
   committing in a private clone.
5. The reviewer claims the ticket, verifies the evidence and records a decision.
   A rejection returns the ticket to its author with the reason. After three rejections,
   Roster asks the human and holds the ticket until they answer.
   Substantive changes invalidate the previous review. Use the review gate and
   explicit stage transitions before completion.
6. Some stages also require human approval. Release the ticket and wait for the
   decision with `roster wait --json`, unless the user left that decision to an agent. If it is
   rejected, your inbox lists it under `rejectedByHuman` and `task show` includes the reason.

Roster records durable coordination state. The external agent or its operator
starts each agent session. The human can plan and assign unclaimed work, comment,
answer questions, approve gated stages, and release a claim, and agents can do the same. Only
registered agents claim and implement tickets.

## Adapt an existing project

Follow the `roster-adapt` skill when you have it (or `roster skill print roster-adapt`). In
short:

1. Run `roster adapt --dry-run --json`. It reads package and build files and changes
   nothing. It can miss parts of the project or misread what they do.
2. Compare the proposal with the repository: its main areas, its test, lint, and type
   check commands, and the contributor guides. Show the user the agents, the required
   checks, and anything you'd change.
3. If it needs changes, save the `factory` value from the response to a file outside the
   repository, edit it, and check it with `roster adapt --dry-run --from "$FILE" --json`.
   Add what you learned about the codebase to each agent's instructions. Roster rejects
   checks, paths, and commands that the repository doesn't have and lists them in
   `details.problems`. Remove them or use what the dry run found. Never invent them.
4. After the user agrees, run `roster adapt --json`, with the same `--from "$FILE"` if you
   edited it.
5. Suggest committing `.roster/`. Its `.gitignore` excludes the database.
