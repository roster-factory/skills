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
  name it. Any app that runs shell commands works: Claude Code, Codex, Antigravity CLI,
  Gemini CLI, Cursor, OpenCode, Amp, Droid, and others.
- **One app for every role, or a different app per role?** Recommend one app: it can start
  several agents at once on its own, and setup stays simple. Mixing apps suits a user who
  trusts one app for some work, such as Claude Code for the backend, Antigravity CLI for the
  frontend, and Codex for reviews. A second app as reviewer also gives a truly independent
  check.
- With one app, the agents are roles inside it, and parallel work starts its own helper
  agents. With several apps, most apps can't start another app's agents, so the user opens
  each app and names its role, such as "Use the roster skill. You are the reviewer agent."
  Some apps, such as T3 Code, start agents on other providers themselves, like Codex and
  Claude in one place. With one of those, the user stays in one app: the coordinator starts
  each role on its provider and passes it `nextStep.prompt`, so nobody pastes prompts.
- **Models.** Each agent uses its app's default model. Don't ask which model to use. Set or
  check a model only when the user names one for a role.
- Roster doesn't install coding apps or models, or sign the user in to them. Before you give
  an app a role, check every app the user chose, and say what you found. See "Check each app
  works" below.
- Write the app into each agent's instructions, such as "Runs in Codex." or "Runs on Codex,
  started from T3 Code.", so everyone can see who does what. Add a model only if the user
  chose one.
- Make sure every chosen app has the skill. `roster skill install --global` covers Claude
  Code, Codex, Gemini CLI, Antigravity CLI, OpenCode, Amp, and Droid when they're installed.
  A project setup writes the note to `AGENTS.md`, and links `CLAUDE.md` and `GEMINI.md` to
  it. Other apps use `npx skills add roster-factory/skills`.

## Check each app works

Do this for every app the user picked, whether one app or several. An app that is installed but
not signed in, or without a model it may use, can't run its role.

1. **Installed.** Run its version command. A missing command means it isn't installed.
2. **Signed in, with a working model.** Ask first, because it sends a short prompt and may
   use a little of the user's quota. Then run one tiny prompt that asks for a fixed reply:

   | App             | Installed            | Answers a prompt                     |
   | --------------- | -------------------- | ------------------------------------ |
   | Claude Code     | `claude --version`   | `claude -p "Reply with OK only."`    |
   | Codex           | `codex --version`    | `codex exec "Reply with OK only."`   |
   | Antigravity CLI | `agy --version`      | `agy -p "Reply with OK only."`       |
   | Gemini CLI      | `gemini --version`   | `gemini -p "Reply with OK only."`    |
   | OpenCode        | `opencode --version` | `opencode run "Reply with OK only."` |

   For another app, use its own non-interactive command from its `--help`, or ask the user to
   open it and confirm it answers. Pass on any warning an app prints, such as a sign-in that
   ends in a few days, so a long run doesn't stop halfway.

   - **Codex** refuses to run outside a Git repository unless you add
     `--skip-git-repo-check`. Its `workspace-write` sandbox blocks `.git`, so a Codex builder
     can't commit. Run it with `--add-dir <repository>/.git`, or approve the write when Codex
     asks.
   - **Antigravity CLI** reads the word after `-p` as the prompt, so put its other options
     before `-p`.
   - **Gemini CLI** no longer accepts a free Google sign-in. It needs a Gemini API key or a
     Google Cloud project, and a busy model can leave it retrying with no output. For Google's
     models on a free account, suggest Antigravity CLI (`agy`) instead.

3. **The model the user wants.** Skip this unless the user named a model for a role, such as
   a specific Claude or Gemini model. Then check the app can use it, for example with the
   app's model option on the same prompt. Some models need a paid plan or an API key.
4. **The same Roster.** With several apps, ask each one to run `roster --version` and
   `roster status --json` in the project. Each app may start its own shell with its own
   `PATH`, so one can find an older `roster` that can't read the database. Every app must
   report the same version and the same factory. If one doesn't, show the user where each
   copy is (`which -a roster`, or `where.exe roster` on Windows) and have them remove the old
   one, or update it with that copy's `roster upgrade`.

Report each app as working, not installed, not signed in, without the model, or using another
Roster. Don't give a role to an app that failed. Tell the user how to fix it, such as
installing it or signing in, and offer a working app for that role meanwhile. Check again when
they say it's fixed. Never ask for or handle API keys or passwords yourself: the user signs in
within the app.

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
- The main session only triages: it starts a fresh helper agent for every build, review,
  and final check, each in its own git worktree beside the repository, and never builds
  itself. With `swarm: false`, or in an app that can't
  start helpers, the main session does the work. Tell the user this; it isn't a choice.
- Parallel work needs each ticket to list the files it changes, so the manager should keep
  doing that.

## Merging

- **Who merges finished work: you, or agents?** Recommend the user. For agents, they pick
  one branch, such as `dev`, and run `roster merge policy agent --into dev`.
  Roster refuses `main`, `master`, `production`, and `release/…`, so those stay with the
  user.

## Plane mode

- **When an agent needs you, should Roster decide instead?** Explain what it does: it
  approves work that passed its agent review, answers questions with the first suggested
  answer, and restarts stopped tickets. Reviews and checks still apply.
- New projects start with plane mode off. On, agents don't wait for a click and work through
  the whole board, Backlog included, which spends much more of their plan. Recommend it only when
  the user wants to step away.
- If the user wants their own approval and plane mode, point out the conflict: plane mode
  approves for them. Ask which matters more right now. Plane mode can be switched any time,
  from the airplane button in the desktop app, or with `roster plane on` and
  `roster plane off`.

## Settings outside the factory

These answers aren't part of the factory file. Apply them after `roster adapt`:

| Answer                    | Do this                                                  |
| ------------------------- | -------------------------------------------------------- |
| One agent at a time       | Add `swarm: false` to `config.yaml` in the Roster folder |
| Agents merge into `dev`   | `roster merge policy agent --into dev`                   |
| Plane mode off            | `roster plane off`, or the desktop airplane button       |
| Agent skills for the team | `roster skill install`, then commit the files it lists   |
| Agents in several apps    | Install the skill in each app, as above                  |

## Hand work between apps

When roles run in different apps, each app works only as its own agents. Tell the user the
prompt to paste into each app, such as "Use the roster skill. You are the reviewer agent."
Every handoff must say where the commit is, so another app can find it:

- the full commit ID and branch, and the worktree path if it isn't the main checkout
- the check output: a CI link, or a `file://` URL of a saved log when there's no CI
- anything the next agent needs to run, such as the test command
