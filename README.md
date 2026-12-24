<p align="center">
  <img src=".github/banner.png" alt="Roster skills: teach your coding agent to plan, build, and review with Roster" width="100%">
</p>

Skills that teach your coding agent to work with [Roster](https://roster.marlonmartin.com),
the software factory plane your agents run.

```sh
npx skills add roster-factory/skills
```

This works with Cursor, GitHub Copilot, Windsurf, Cline, and the other agents that the
skills installer supports. With the `roster` command
installed, `roster skill install --global` sets up Claude Code, Codex, Gemini CLI, OpenCode,
Amp, and Droid instead.

| Skill                                     | What it teaches                                                                |
| ----------------------------------------- | ------------------------------------------------------------------------------ |
| [roster](roster/SKILL.md)                 | Triage work to fresh agents, each in its own worktree, with verified handoffs. |
| [roster-setup](roster-setup/SKILL.md)     | Interview you, one question at a time, and set Roster up to fit you.           |
| [roster-adapt](roster-adapt/SKILL.md)     | Fit Roster to an existing repository, confirming each part with you.           |
| [roster-recipes](roster-recipes/SKILL.md) | Best practices as short recipes: plan, run agents, get unstuck, step away.     |

## Try it

The skill needs the `roster` command. See the
[quick start](https://roster.marlonmartin.com/docs/quick-start/) to install it. Then ask your
agent:

```text
Use the roster-setup skill. Set up Roster for this project.
```

```text
Use the roster skill. Create a small example ticket for this project and assign it.
```

```text
Use the roster skill. Work on the next ticket and hand it to the reviewer.
```

This repository is a copy that is updated automatically, so changes made here are overwritten.
Report problems in [roster-factory/roster](https://github.com/roster-factory/roster/issues).
