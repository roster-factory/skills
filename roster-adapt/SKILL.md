---
name: roster-adapt
description: Adapt Roster to the repository you're in. Reads the whole codebase, proposes agents, checks, and review rules that match it, and confirms each part with the user until the setup fits the repository and how they work. Use for /roster-adapt, "adapt Roster to this repo", or when roster-setup chooses to adapt.
---

Your job is a Roster setup that matches this repository exactly, and that the user has
agreed to piece by piece. Read before you propose, confirm before you write, and never
invent a detail the repository doesn't have.

## 1. Read the repository

```sh
roster doctor --json
roster adapt --dry-run --json
```

`adapt --dry-run` reads package and build files and changes nothing. It finds the main parts
of the code, their tools, and the test, lint, and type check commands. It can miss things, so
read the repository yourself as well:

- The README, AGENTS.md, CLAUDE.md, and CONTRIBUTING.md.
- The top-level folders, and what each part of the code does.
- The scripts in each `package.json`, the `Makefile`, and the CI workflow files, to see which
  checks the project really runs.
- Anything risky: payments, personal data, migrations, deployments.

If `roster status --json` already works, Roster is set up here, and `adapt` can't run again.
Use the `roster-setup` skill to change the setup instead.

## 2. Confirm, part by part

Walk the user through what you found, one topic at a time. For each one, say what you found,
what you recommend, and why, then ask them to confirm or correct it. Don't move on until they
agree. If an answer changes an earlier part, go back to it.

1. **The parts of the code.** "I found `apps/api` (Express) and `apps/web` (Next.js). Is that
   everything that matters, and is anything here unused?"
2. **The agents.** One builder per part that has its own tools, or one `developer` for a
   small project. A reviewer, and a planner if the user describes goals rather than tickets.
3. **The coding apps.** Which app runs the agents. Recommend the one you're running in now. Ask
   whether they want one app for everything, or a different app per role, such as Claude Code
   for the backend, Antigravity CLI for the frontend, and Codex for reviews. Agents use each
   app's default model unless the user names one. Check that each chosen app is installed,
   signed in, and answers, as in "Check each app works" in the `roster-setup` questions.
   Roster doesn't install apps or models.
4. **The checks.** Which of the detected checks must pass before review. Only checks that
   `adapt` found are allowed. If the user wants another, they add the script first.
5. **Review and approval.** A second agent must check the work. Ask whether the user also
   approves work themselves, and for which kind of work.
6. **Each agent's instructions.** Show what you'll write: where its code lives, the commands it
   runs, and anything risky to watch for.
7. **Parallel work, merging, and plane mode.** How many agents work at once, who merges, and
   whether Roster may decide for them.
8. **Where tickets live.** Always ask, offering Roster only, GitHub Issues, GitLab Issues,
   Linear, and Jira. Suggest one from the git remote. After applying the setup, save it with
   `roster template source <none|github|gitlab|linear|jira>`.
9. **Rules.** Ask whether to keep Roster's default rules or make their own, from
   `roster rule list`. Only the person turns one off: give them the command.

The question guide in the `roster-setup` skill has the default and the reasoning for each
topic. If it isn't installed, run `roster skill print roster-setup`.

**The repository recipe.** Offer a `roster.recipe.json` at the top of the repository, so a
fresh worktree works the first time: `setup` lists the commands that prepare it, and `checks`
maps each check's name to its command, using the names the board requires. Put no secrets or
environment values in it.

```json
{ "setup": ["bun install --frozen-lockfile"], "checks": { "tests": "bun test" } }
```

Show the file, and write it only after the user says yes. It counts once it is committed to the
branch work merges into.

## 3. Write and check the setup

Save the `factory` value from `adapt --dry-run --json` to a file outside the repository, and
edit it to match what the user confirmed. Then check it:

```sh
roster adapt --dry-run --from "$FILE" --json
```

Roster rejects checks it didn't find, folders and files that don't exist, and scripts or make
targets the project doesn't define. On `VALIDATION`, read each entry in `details.problems`.
Its `path` points to the field, and `allowed` lists what exists. Fix the file and check again.

## 4. Final confirmation, then apply

Summarize the whole setup in plain words: the agents and what each does, which app runs each
one, the stages, the checks before review, what needs the user's approval, parallel work,
merging, and plane mode. Ask for a final yes. Then:

```sh
roster adapt --from "$FILE" --json
```

Apply the settings that aren't part of the factory, as the question guide describes. Run the
command that turns on plane mode or lets agents merge only when the user has said yes to that
exact command in this conversation, or give them the command to run.

Finish with `roster doctor --json`, suggest committing `.roster/`, and tell the user which
agents to start, in which app, and what to say to each one.
