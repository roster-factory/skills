# Plan and run work with subagents

For a planning or status request, stay within that request.

Before planning something new or large, never fill a gap with your own guess. Read the
repository and the board for facts, and ask the person for their decisions: first the goal,
then the first version's features and what it leaves out, then where it runs, its data, the
tech stack, and limits. Ask in short rounds, with choices and your recommendation, and only
what doesn't depend on an open answer. A recommendation is not an answer. List what you agreed
and get a yes before you create tickets.

For planning, find the planning
role with `roster agent list --json`. Give each implementation ticket concrete paths,
dependencies, and acceptance checks so independent tickets can start together. Break a story
into subtasks with `--type subtask --parent <story>`, and link related tickets with
`roster task relate`.

For execution, the session receiving the user's request is the coordinator, and it only
triages. It plans, starts fresh subagents, reads their results from Roster, and reports. It
never claims a ticket, edits files, commits, or reviews while it can delegate. Every builder,
reviewer, and verifier is a fresh subagent that starts from Roster's records alone, never from
the coordinator's conversation. **If you were sent one assignment by a coordinator, skip
dispatch**, follow the worker instructions below, and return after that assignment. Never
start nested workers.

1. Run `roster swarm --json`. Pass only the requested keys for named tickets, for example
   `roster swarm ENG-001 ENG-004 --json`. For a single next ticket take only the first.
   For a feature, restrict work to its tickets. Use the whole queue only for a queue request.
   Respect `ROSTER_AGENT` and pass `--as <agent>` when the user names a role.
   There is no fixed limit on how many tickets run at once. When the user names one, such as
   "at most three agents", pass `--max 3`.
2. Follow `coordinator`. When `coordinator.builds` is true, delegation is off: the user said
   "work solo", "no subagents", or equivalent (add `--solo` for the entire request), or
   `enabled` is false. Then do the work yourself one ticket at a time, as its agent. Do the
   same when the host lacks permission or tools to start subagents. Never start a reviewer in
   solo mode. Give the user the review prompt for a separate session. Skip the rest of dispatch.
3. Triage each selected ticket. Use `agent`, or choose the best fit from `candidates` using
   the returned roles and instructions. Check shared resources and work already in flight.
   A fresh worker sees only the ticket, so make it complete enough to work from alone: a
   clear description with a `## Done when` checklist, checks, and accurate paths, set with
   `roster task edit` on unclaimed tickets. For `scope_needed`, inspect the files and declare
   the paths with repeated `--scope` flags before replanning. If an active writer has unknown
   scope, wait for its owner to clarify or finish. Serialize uncertain or overlapping writes.
   Mark a ticket `--risk high` when it changes a database migration, sign-in or permissions,
   deletes data, adds a dependency, or touches release files. A worker that finds this while
   building raises it too. The person approves such a ticket, so never decide on it yourself.
4. **Launch every assignment together** as fresh subagents before waiting for any result.
   Use each ticket's `prompt`. When it is null, use the same wording with the agent you chose.
   Add only a stop point. Never pass your
   conversation, your own conclusions, or claim tokens. When `capacity` is a number, stay
   within it across all running workers. It is `null` when the user set no limit, so only the
   host's own limit applies. For one substantial ticket, also start fresh read-only
   investigators when useful, such as one to trace the failing path and one to find missing
   tests. Keep one owner for changes and claims. Helpers never claim, edit, or review their own
   work. Tell the user which tickets and roles started. Roster records the work. Only the host starts sessions.
5. **Give every worker its own git worktree.** Builders, reviewers, and the verifier never
   share a checkout, with each other or with the user. Each ticket's `worktree` has the
   `path`, `branch`, and `base`, and `create` is the `git worktree add` command. When `fetch`
   isn't null, run it first: the base is the remote's branch, and only a fetch makes it the
   newest one. If it fails, try once more, then go on from the last fetched copy and say so on
   the ticket. A builder starts from the project's merge branch, or from the ticket's existing
   branch. A reviewer
   gets a detached copy of the exact commit handed off, so a later rework never changes what
   it tests. When `worktree` is null the project names no repository: choose a folder beside
   the checkout. Remove a worktree with its `remove` command once the ticket is merged or
   cancelled. Investigators only read, so they may share their ticket's worktree.
6. Read each result from Roster, not from the worker's reply: `roster task show` gives the
   changed paths, revision, evidence, blockers, and `nextStep`. Start the next fresh subagent
   from `nextStep.prompt` as soon as it appears: a reviewer for each handoff, or the author
   again for a rejection. Builders, reviewers, and investigators of different tickets run at
   the same time. Replan with `roster swarm --json` as slots open, excluding running work.
   On failure, inspect the claim and checkpoint before retrying.
7. Once a batch is reviewed, start a fresh verifier with `coordinator.verifierPrompt`, naming
   its tickets. It merges their commits in its own worktree, `coordinator.verifierWorktree`,
   runs the project's checks, and reports
   without changing anything. Send a failure back to the ticket's author as a fresh worker.
   Report to the user only what Roster and the verifier confirm, including unfinished work.
