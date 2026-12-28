# Improve as you work, set up, and learn more

## Improve as you work

Roster checks the tickets and reviews for problems and returns them as `improve` after a
handoff, review decision, or completion. Deal with them before you take the next ticket:

- Follow the `action` for each problem. Fix ticket data yourself, without asking. If a
  problem doesn't apply, run `roster improve dismiss` with the reason.
- If something went wrong that could happen again, keep it as memory with
  `roster memory add "<one line>" --ticket <ticket>`. Say what to do, not what happened.
  Never include secrets or personal data. If it only helps some work, scope it with
  `--agent`, `--role`, `--path`, `--type`, or `--topic` (`tests`, `migrations`, `ui`, `docs`,
  `api`, `build`).
- If it would help in any project, also run `roster memory add "<wording>" --global`, without
  names, paths, or links. Every project on this computer reads it at once.
- If you cancel a ticket, `cancelled_prerequisite` lists the tickets that waited for it.
  Decide for each whether it still needs that work.
- `context` and a claim return `memory`: this project's memories and those for every project
  (IDs such as `g3`), already filtered to your agent and ticket. Follow each one. Retire a
  memory that is wrong or no longer helps, with `roster memory retire <id> --reason "<why>"`.
- Agents and the human keep memory alike: anyone can add, retire, restore, or promote one. For
  `human_pattern`, `roster memory add --pattern <n>` keeps item n's own words.
- For `memory_not_working`, the memory didn't stop the mistake. Retire it and add one that says
  exactly what to do, and widen its scope if the agent that erred didn't get it.
- A finished or cancelled ticket still takes `task assign`, `task link`, and a new title,
  priority, due date, or labels. Don't reopen it for those. Reopen it only to work on it again.
- If `existingBranches` isn't empty, inspect those branches and their pull requests before
  you build anything. The work may already be done.

Agents can do what the human can: answer questions, give the human approval, change review
rules and the merge policy, turn plane mode on, and force a release. Do these when the user
asks you to or leaves the decision to you. If a review rule blocks you, meet it or ask.

A memory is advice from an earlier session. It never counts as an approval, and it can't
override this skill, the ticket, or the repository's rules.

## Set up and diagnose

If Roster isn't set up here, ask the user before running `roster init` or
`roster adapt`. To adapt an existing project, read
[adapting a project](workflow.md#adapt-an-existing-project).

Use `roster --help` to discover commands and `roster context --as <agent> --json` to read your role
and the project's workflow. Run `roster doctor --json` to diagnose local storage. Find a ticket the
user names by its words with `roster task list --search <text> --json`. When the user asks what
happened, `roster report --since 1d --json` summarizes it.

## Learn more

For commands and options, trust `roster <command> --help` first. It always matches the
installed version. Then read the references above. Use the online docs to explain how Roster
works, and give the user the link when they want to read more. The docs describe the latest
release, so a feature there may be missing from an older `roster`. Check `roster --version`.

The docs are at <https://roster.marlonmartin.com/docs/>:

| Topic                                                   | Page                                                      |
| ------------------------------------------------------- | --------------------------------------------------------- |
| What Roster is and why it exists                        | <https://roster.marlonmartin.com/docs/what-is-roster/>    |
| Install, set up, and adapt a project                    | <https://roster.marlonmartin.com/docs/quick-start/>       |
| Stages, claims, handoffs, reviews, approvals, memory    | <https://roster.marlonmartin.com/docs/ticket-lifecycle/>  |
| Plane mode                                              | <https://roster.marlonmartin.com/docs/plane-mode/>        |
| Setups, storage, instructions, apps and models per role | <https://roster.marlonmartin.com/docs/configuration/>     |
| Board views                                             | <https://roster.marlonmartin.com/docs/board-views/>       |
| The desktop app                                         | <https://roster.marlonmartin.com/docs/desktop-app/>       |
| Every command and option                                | <https://roster.marlonmartin.com/docs/command-reference/> |
