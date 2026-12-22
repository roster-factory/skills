# Question guide

Cover these topics in whatever order the conversation takes. Each has a default to
recommend when the user has no preference, and what the answer changes.

## The work

- **What are you building, and what matters most: speed, safety, or cost?** This sets the
  tone for every later default. Safety points to more review, speed to more parallel work
  and plane mode.
- **Is it just you, or a team?** A team usually wants the project setup committed to Git, so
  everyone's agents share one board.

## Coding apps

- **Which coding app will run your agents?** Recommend the one you're running in now, and
  name it. Any app that runs shell commands works: Claude Code, Codex, Gemini CLI, Cursor,
  OpenCode, Amp, Droid, and others.
- **One app for every role, or a different app per role?** Recommend one app: it can start
  several agents at once on its own, and setup stays simple. Mixing apps suits a user who
  trusts one app for some work, such as Claude Code for the backend, Gemini CLI for the
  frontend, and Codex for reviews. A second app as reviewer also gives a truly independent
  check.
- With one app, the agents are roles inside it, and parallel work starts its own helper
  agents. With several apps, each role runs in its own app, and an app can't start another
  app's agents. Say so, and tell the user they'll open each app and name its role, such as
  "Use the roster skill. You are the reviewer agent."
- Write the app into each agent's instructions, such as "Runs in Codex.", so everyone can
  see who does what.
- Make sure every chosen app has the skill. `roster skill install --global` covers Claude
  Code, Codex, Gemini CLI, OpenCode, Amp, and Droid when they're installed. A project setup
  writes `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` if it exists, so create `GEMINI.md` first
  for Gemini CLI. Other apps use `npx skills add roster-factory/skills`.

## Where Roster keeps its data

- **This project, or one place for all your projects?** Recommend this project
  (`.roster/`, from `roster adapt`) for a codebase you commit to Git. A shared setup
  (`roster init --global`) suits many small repositories that one person runs.

## The agents

- **Which parts of the code need their own builder?** Start from the areas `adapt` found,
  such as `backend` and `frontend`. Merge them into one `developer` for a small project.
  Split them when each part has its own tools or tests.
- **Who checks the work?** Recommend one reviewer. Suggest a second, such as `qa`, when the
  user wants testing that behaves like a customer.
- **Who writes tickets?** Recommend a `manager` that plans and assigns work when the user
  will describe goals rather than tickets. Add a `business` agent only if someone should
  argue for customers' needs.
- Write each agent's `instructions` from what you learned: where its code lives, the
  commands it runs, and anything the user said to watch for.

## Reviews and approvals

- **Must a second agent check work before it's done?** Recommend yes. It sets
  `requiresAgentReview: true` on the review stage, and the builder can never approve its
  own ticket.
- **Which checks must pass before review?** Recommend every check `adapt` marked
  `required`. They go in the review stage's `requiredChecks`. Only checks `adapt` found are
  allowed.
- **Do you want to approve work yourself before it's done?** Recommend no for speed, yes for
  anything risky, such as payments or patient data. It sets `requiresHumanApproval: true` on
  the review stage, so tickets wait in the user's inbox after the agent review.
- **Which steps should agents always ask you about?** Releases, changes to live systems,
  deleting data, and spending money are asked by default. Note anything else in the
  relevant agent's instructions.

## Parallel work

- **How many agents should work at once?** By default Roster plans every independent ticket
  together, and the coding app starts as many agents as it can. Recommend that, unless the
  user is worried about cost or a busy machine. Then suggest a number they say when they
  start work, such as "work on at most two tickets", which the skill passes to
  `roster swarm --max 2`. For one agent at a time, set `swarm: false`.
- Parallel work needs each ticket to list the files it changes, so the manager should keep
  doing that.

## Merging

- **Who merges finished work: you, or agents?** Recommend the user. For agents, they pick
  one branch, such as `dev`, and run `roster merge policy agent --into dev --as human`.
  Roster refuses `main`, `master`, `production`, and `release/…`, so those stay with the
  user.

## Plane mode

- **When an agent needs you, should Roster decide instead?** Explain what it does: it
  approves work that passed its agent review, answers questions with the first suggested
  answer, and restarts stopped tickets. Reviews and checks still apply.
- Recommend off at first, so the user sees what their agents ask. Recommend on for someone
  who wants to step away and let work finish, or who already trusts the reviews.
- If the user wants their own approval and plane mode, point out the conflict: plane mode
  approves for them. Ask which matters more right now. Plane mode can be switched any time,
  from the airplane button in the desktop app or with `roster plane on --as human`.

## Settings outside the factory

These answers aren't part of the factory file. Apply them after `roster adapt`:

| Answer                    | Do this                                                      |
| ------------------------- | ------------------------------------------------------------ |
| One agent at a time       | Add `swarm: false` to `config.yaml` in the Roster folder     |
| Agents merge into `dev`   | `roster merge policy agent --into dev --as human`            |
| Plane mode on             | `roster plane on --as human`, or the desktop airplane button |
| Agent skills for the team | `roster skill install`, then commit the files it lists       |
| Agents in several apps    | Install the skill in each app, as above                      |
