---
name: roster-setup
description: Set up Roster, or change how it's set up, by interviewing the user until the agents, coding apps, reviews, approvals, parallel work, merging, and plane mode fit how they work. Starts by asking whether to plan fresh software or adapt the current repository. Use for /roster-setup, "set up Roster", "configure Roster", or a request to change reviewers, approvals, or plane mode.
---

Your job is to make Roster fit this user, not to finish fast. Interview them until you
understand how they want their agents to work, then set Roster up to match.

## 1. Look before you ask

Run these first, and don't ask anything they already answer:

```sh
roster doctor --json
roster status --json
```

- If `roster` is missing, ask before installing it with the command in the
  [quick start](https://roster.marlonmartin.com/docs/quick-start/).
- If `status` works, Roster is already set up here. Skip to
  [change an existing setup](#6-change-an-existing-setup).

## 2. Ask: fresh software, or this repository?

Your first question is always this one: do they want to plan fresh software, or adapt the
repository they're in?

- Recommend **adapt** when the folder already has code, such as a `package.json`, `go.mod`,
  or source folders. Then follow the `roster-adapt` skill. If it isn't installed, run
  `roster skill print roster-adapt` and follow that.
- Recommend **fresh** for an empty folder, or when the user is starting something new. Continue
  below.

## 3. Interview the user

Ask one question at a time. Give your recommended answer with each question and say why in a
sentence, so the user can just say "yes". Let each answer decide the next question, and skip
any question an earlier answer already settles. When the user already said what they want,
confirm it instead of asking again.

Keep it loose. This is a conversation, not a form. Follow up when an answer is vague or
contradicts an earlier one, such as wanting strict approvals and plane mode at once. Stop
when you could explain back how their agents will work and they agree. Most setups need
five to ten questions.

[The question guide](references/questions.md) lists what to cover, the default for each
topic, and how each answer maps to the setup. For fresh software, cover at least:

- What they're building, who it's for, and what the first version must do.
- Who works on it: just them, or a team.
- Which coding app runs the agents: the one you're running in, another one, or a different
  app per role, such as Claude Code building the backend, Antigravity CLI the frontend, and
  Codex reviewing. Agents use each app's default model unless the user names one. Check that
  each chosen app is installed, signed in, and answers before you give it a role. See "Check
  each app works" in the questions.
- Where Roster keeps its data: in this project, or one place for all their projects.
- The agents, how strict review is, how many agents work at once, who merges, and plane mode.

## 4. Start from a template

Pick the starter that is closest to the answers:

| Template               | Team                                              |
| ---------------------- | ------------------------------------------------- |
| `software-engineering` | A manager, backend and frontend engineers, review |
| `solo-developer`       | One developer without a separate reviewer         |
| `bug-investigation`    | An investigator, a fixer, and a verifier          |
| `code-review`          | A reviewer and a verifier                         |
| `research`             | A researcher and a reviewer                       |

Summarize the plan in plain words and apply it only after the user agrees:

```sh
roster init --local --template software-engineering --json
```

Use `--global` instead of `--local` if they chose one place for all projects. Then shape the
starter to the answers with the commands in
[change an existing setup](#6-change-an-existing-setup): rename or add agents, write their
instructions, and set the review rules.

## 5. Settings for the person, and the first tickets

Ask whether they want Roster's default rules or a factory of their own. `roster rule list`
shows the rules. Only the person turns one off or removes it: give them
`roster rule set <rule> off --as human`. Settings > Core in the desktop app lists only the
rules they add.
Keep rules they add with `roster memory add "<one line>"`.

Always ask where tickets live, and offer all five: Roster only, GitHub Issues, GitLab Issues,
Linear, or Jira. Suggest one from `git remote get-url origin`, but still ask. Save the answer,
so the desktop app's Settings > Tickets shows it:

```sh
roster template source <none|github|gitlab|linear|jira> --as <agent>
```

Leave `--as` out while the project has no agents.

With a source other than `none`, check that its tool works, such as `gh auth status`, and say
what to set up if it doesn't. Don't ask for or store its token.

New projects start with plane mode off. Ask whether to turn it on. Some settings are the
person's to choose: turning plane mode on or off, letting agents merge, and
removing or loosening a review rule. Roster lets agents change them too, so run such a
command only when the user has said yes to that exact command in this conversation.
Otherwise give them the command to run, or point them to the airplane button in the desktop
app for plane mode.

If the user states a standing preference for the agents, such as "ask before changing the
public API", keep it as memory: `roster memory add "<one line>" --json`, with `--role`,
`--type`, or `--topic` when it only applies to some work, and `--global` for every project.
Agents read the memories that fit them, and anyone can retire one.

For fresh software, offer to turn what they told you into the first tickets in Backlog, with
the planning agent: `roster task create "<title>" --stage backlog --as <planner> --json`.
Keep each ticket small, with a `Done when` checklist in its description, and show the list before you create it.

Finish with `roster doctor --json`, and tell the user which agents they can start and what to
say to each one. When agents run in different apps, say which app to open for each role and
what to paste there.

## 6. Change an existing setup

Interview the user about what isn't working, then make the smallest change with the matching
command:

| Change                         | Command                                                                   |
| ------------------------------ | ------------------------------------------------------------------------- |
| Add an agent                   | `roster agent create <key> --role "<role>" --instructions-file <path>`    |
| Change an agent's instructions | `roster agent update <key> --instructions-file <path>`                    |
| Rename an agent                | `roster agent update <key> --name "<name>"`                               |
| Require a check                | `roster board stage edit <board> --key <stage> --required-check <name>`   |
| Require a second agent         | `roster board stage edit <board> --key <stage> --requires-agent-review`   |
| Require the user's approval    | `roster board stage edit <board> --key <stage> --requires-human-approval` |
| Let agents merge               | `roster merge policy agent --into <branch>`                               |
| Turn plane mode on or off      | `roster plane on` or `roster plane off`                                   |
| One agent at a time            | Add `swarm: false` to `config.yaml` in the Roster folder from `doctor`    |
| Keep a memory for the agents   | `roster memory add "<one line>"`                                          |
| Drop a memory                  | `roster memory retire <id> --reason "<why>"`                              |

A stage must have no tickets in progress to change its review rules. Read
`roster context --as <agent> --json` again afterwards, with any agent from
`roster agent list --json`, and confirm the change with the user.
