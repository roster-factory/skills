# Roster command reference

- `roster swarm [tickets...] --json` plans every independent assignment it finds, with no fixed limit. Add `--max <count>` when the user sets one. It makes no reservations. Respect `enabled` and `capacity`, which is `null` without a limit. Follow `coordinator`: in `triage` mode the session only delegates, starting each ticket's `prompt` as a fresh subagent and `verifierPrompt` once the batch is reviewed. Each ticket's `worktree` (and `coordinator.verifierWorktree`) gives the worker's own git worktree: `path`, `branch`, `base`, and the `create` and `remove` commands. It is null when the project names no repository. In `solo` mode (`builds: true`) it does the work itself. Use `--solo` for one request or set `swarm: false` in the Roster home's `config.yaml` to disable delegation. The host launches workers.

- `roster context --as <agent> --json`, `roster inbox --as <agent> --json`, and `roster next --json` show your project, queues, and recommendation. `context` and `inbox` need `--as` or `ROSTER_AGENT`.
- `roster next --json` without `--as` or `ROSTER_AGENT` lists up to 20 claimable tickets and the agent for each. `reason` is `assigned`, `only_candidate`, or `choose_by_role`. For the last one, `agent` is null, so choose from `candidates` using the roles in `agents`.
- `roster task show ENG-001 --json` shows the current revision, description, dependencies, and evidence.
- `roster task explain ENG-001 --json` explains eligibility and suggests independent work using declared path scopes.
- `roster task claim ENG-001 --revision "$REVISION" --json` returns this session's claim token and the new revision. A claim on paths another claimed ticket covers is refused and lists the overlaps.
- `roster task heartbeat ENG-001 --claim-token "$CLAIM_TOKEN" --json` keeps the claim active during long work. It doesn't change the revision.
- `roster task reclaim ENG-001 --revision "$REVISION" --reason "$REASON" --json` recovers your agent's claim after 60 quiet minutes and replaces its token.
- `roster wait --json` waits until the human or another agent acts on your work, such as an answer, an approval, or an unblock, and returns `events` and `cursor`. Pass `--after "$CURSOR"` on the next call so nothing is missed. It returns `timedOut: true` with no events after `--timeout` seconds, 540 by default. `--all` waits for everything the human does in the project. A `task.dispatch` event means the human sent you the ticket: do what its `payload.instruction` says.
- `roster ask ENG-001 --question "$QUESTION" --option "$FIRST" --option "$SECOND" --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` asks the human and holds the ticket until they answer.
- `roster question list --status open --json` lists unanswered questions.
- `roster task comment ENG-001 --body-file evidence.md --json` appends evidence.
- `roster task checkpoint ENG-001 --branch "$BRANCH" --summary "$SUMMARY" --next-action "$NEXT" --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` records a resume point.
- `roster task candidate ENG-001 --commit "$COMMIT" --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` selects the commit for review.
- `roster verification record ENG-001 --commit "$COMMIT" --name tests --result pass --artifact-url "$ARTIFACT" --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` reports a check that passed. `$ARTIFACT` links to the output: a CI run, or a `file://` URL for a log saved on this computer.
- `roster task block ENG-001 --reason "$REASON" --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` records a blocker.
- `roster task handoff ENG-001 --to-agent reviewer --stage review --summary "$SUMMARY" --evidence-file evidence.md --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` transfers ownership.
- `roster task dispatch KEY --json` sends a ticket to an agent, which gets it from `roster wait` with an instruction. Pass `--agent <slug>` to choose the agent, and `--reason` for what the human did: `look`, `answered`, `approved`, `rejected`, `unblocked`, or `ready`.
- `roster task relate KEY OTHER --kind relates|duplicates|clones --json` links two tickets without changing the order of work, and `roster task unrelate` removes the link. Parents are strict: stories sit under epics, tasks and bugs under epics or stories, and subtasks under stories, tasks, or bugs. A subtask needs `--parent`.
- `roster review "$PR_URL" --agent reviewer --json` opens a ticket to review a pull request that no ticket wrote, such as one the user opened, with the pull request linked. Asking again for the same pull request returns the open ticket. A pull request one of your tickets wrote is reviewed on that ticket instead.
- `roster approval decide ENG-001 --decision approved --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` records a decision as the assigned reviewer. Add `--rule "<id>=pass: why"` for each rule the person added.
- `roster gate run ENG-001 --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` runs the project's own checks in your worktree, on the candidate commit. A review handoff needs them to pass. `roster gate list --json` shows them.
- `roster merge clear ENG-001 --revision "$REVISION" --claim-token "$CLAIM_TOKEN" --json` confirms that you may merge the approved commit and returns the pull request, commit, branch, and what to check. It fails if the human does the merging.
- `roster improve list --json` shows every problem found, with the tickets and what to do. `roster improve dismiss missing_scope --ticket ENG-001 --reason "$REASON" --json` stops reporting one that doesn't apply.
- `roster memory add "$MEMORY" --ticket ENG-001 --json` keeps a one-line memory of up to 300 characters. A project keeps 80 active memories. Scope one with `--agent backend`, `--role backend`, `--path src/api`, `--type bug`, or `--topic tests` (also `migrations`, `ui`, `docs`, `api`, `build`) so only that work receives it. Repeat an option for more values. `roster memory list --retired --json` shows their history, and `roster memory retire 3 --reason "$REASON" --json` removes one. `roster memory promote 3 --agent backend --json` moves one into that agent's instructions, and `roster memory restore 3 --json` undoes either.
- `roster memory add "$MEMORY" --global --json` keeps a memory of up to 200 characters for every project on this computer, without names, paths, or links. Its ID starts with `g`, such as `g3`. `roster memory list --global --json` lists them, and `memory retire g3` or `memory restore g3` changes one for every project.
- `context` and `task claim` return `memory`, the memories that fit your agent and ticket, and `memoryElsewhere`, how many went to other work. Follow each one. Agents and the human keep memory alike. For `human_pattern`, `roster memory add --pattern 1` keeps item 1's words.
- `roster activity list --after "$CURSOR" --json` reads new activity. `roster activity list --latest --json` starts with the newest, and `--before "$CURSOR"` continues with older entries.

Setup commands, to run only when the user asks:

- `roster init --local --template software-engineering --json` sets up this project in `.roster/`. Use `--global` to share one setup across the computer.
- `roster adapt --dry-run --json` proposes a factory for the current repository. Without `--dry-run`, it creates it. Add `--from "$FILE"` to use a version you edited.
- `roster skill install --json` adds this skill and a note about Roster to the files agents read, such as `AGENTS.md` and `CLAUDE.md`. `roster init` and `roster adapt` do it too, unless you add `--no-skill`. Use `--dry-run` to list the changes, and `roster skill remove` to undo them.

The person running the factory uses these with `--as human`. Agents can run them too, as themselves:

- `roster inbox --as human` shows open questions, approvals to decide, stale claims, and blocked tickets.
- `roster answer 12 --body "$ANSWER"` answers question 12. Use `--option 2` to pick a suggested answer.
- `roster approval decide ENG-001 --decision approved --revision "$REVISION"` gives the human approval at a stage that requires it, once no agent review is waiting.
- `roster merge policy agent --into dev` lets agents merge reviewed work into `dev` only. `roster merge policy human` returns merging to the person.
- `roster task release ENG-001 --force --reason "$REASON" --revision "$REVISION"` ends any agent's claim.

Run the subcommand with `--help` for argument details. For list-bearing
responses, use the returned cursor for the list you are continuing.
