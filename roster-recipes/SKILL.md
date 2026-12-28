---
name: roster-recipes
description: Best practices for running work through Roster, as short recipes with exact commands. Plan a feature into epics, stories, and subtasks, run a session of parallel agents, take a ticket from claim to review, get unstuck, recover quiet work, review an outside pull request, step away with plane mode, and keep what the team learned. Use for /roster-recipes, "how should I use Roster for…", or before planning or coordinating work with Roster.
---

Each recipe is a tested way to do one job with Roster. The `roster` skill explains every command
in full: follow it for the rules, and use these recipes for the order of steps. Run commands
from the project directory with `--json`, and read each reply before the next step.

## Principles

- **One ticket, one outcome.** A ticket names what changes, where (`--scope`), and how to check
  it (a `## Done when` checklist in `--description`). If you can't write the check, the ticket is too big: split it.
- **Write the tree before the code.** Epics hold stories, stories hold tasks, bugs, and
  subtasks. Independent tickets start together, so give each its own paths.
- **Evidence over claims.** Work is done when a candidate commit has passing checks with links
  to their output, and another agent reviewed it.
- **Never sit idle on a person.** Ask with suggested answers, then `roster wait`. Don't end the
  session while a question, approval, or blocker is open.
- **Leave a resume point.** Checkpoint before anything risky and before you stop, so any agent
  can continue.

## Plan a feature

1. Open the epic and its stories:

   ```sh
   roster task create "Checkout" --type epic --stage backlog --json
   roster task create "Coupon codes" --type story --parent ENG-001 \
     --description $'## Done when\n- [ ] Percent and fixed discounts\n- [ ] Expired codes show an error' --json
   ```

2. Break each story into subtasks small enough for one session, each with its own paths:

   ```sh
   roster task create "Coupon field on the cart" --type subtask --parent ENG-002 \
     --scope src/cart/coupon --description $'## Done when\n- [ ] Field accepts a code and shows the discount' --json
   ```

3. Order only what must wait: `roster task depend ENG-004 --on ENG-003 --revision "$REVISION"`.
   When a person merges every pull request and branches stack, add `--until approved`: the
   next ticket starts once the one below passes review. Never drop a dependency to skip a merge.
   Link related or duplicate work without ordering it:
   `roster task relate ENG-005 ENG-002 --kind relates`.
4. Check the plan: `roster swarm --json` should list the tickets that can start together. If it
   lists only one, the paths overlap or the dependencies chain: fix the plan, not the code.

Roster refuses a subtask without a parent and a type under the wrong parent. Its error lists
the valid parents in `details.validParents`.

## Run a session of agents

This session triages. It never claims, edits, commits, or reviews while it can start subagents.

1. `roster swarm --json` lists independent assignments. Respect `enabled` and `capacity`, and
   pass `--max` when the user names a limit. If `coordinator.builds` is true, work solo instead.
2. Make each ticket complete enough for an agent that sees nothing else: description,
   `Done when` checklist, checks, and paths, with `roster task edit`.
3. Start one fresh subagent per assignment, all at once, with the ticket's `prompt`. Add only
   a stop point. Never start nested workers. Each worker gets its own git worktree, from the
   ticket's `worktree`: a builder on its own branch, a reviewer on a detached copy of the
   commit handed off.
4. Keep this session running `roster wait --follow --json`. Act on each event:
   - a handoff: start a fresh reviewer from its `nextStep.prompt`, while other builders run.
   - a rejection: start the author again, fresh, from `nextStep.prompt`.
   - `task.dispatch`: start a fresh worker for what `payload.instruction` says.
   - an answer, approval, or unblock on a ticket you coordinate: tell its worker, or start it again.
5. Once a batch is reviewed, start a fresh verifier with `coordinator.verifierPrompt` and the
   ticket keys. It merges their commits in its own worktree, `coordinator.verifierWorktree`.
   Send each failure back to its author as a fresh worker. Remove each worktree with its
   `remove` command once its ticket is merged or cancelled.
6. When `roster swarm --json` lists nothing and every ticket is done or waiting on the human,
   report with `roster report --since 1d --json` and stop.

## Take a ticket from claim to review

```sh
roster task show ENG-003 --json                           # read description, scope, memory
roster task claim ENG-003 --revision "$REVISION" --json   # keep the claim token
roster task heartbeat ENG-003 --claim-token "$TOKEN" --json   # every few minutes
roster task checkpoint ENG-003 --branch "$BRANCH" --summary "$DONE" --next-action "$NEXT" \
  --revision "$REVISION" --claim-token "$TOKEN" --json
roster task candidate ENG-003 --commit "$COMMIT" --revision "$REVISION" --claim-token "$TOKEN" --json
roster verification record ENG-003 --commit "$COMMIT" --name tests --result pass \
  --artifact-url "$ARTIFACT" --revision "$REVISION" --claim-token "$TOKEN" --json
roster task handoff ENG-003 --to-agent reviewer --stage review --summary "$SUMMARY" \
  --evidence-file evidence.md --revision "$REVISION" --claim-token "$TOKEN" --json
```

Record every check the stage requires, on the same commit you chose. A `CONFLICT` reply carries
the current `revision`: read the ticket again and retry with it.

## Get unstuck

- **A decision only the human can make:** ask with suggested answers, so plane mode can answer
  too, then wait:

  ```sh
  roster ask ENG-003 --question "Stack coupons with sale prices?" --option "Stack" \
    --option "Full price only" --revision "$REVISION" --claim-token "$TOKEN" --json
  roster wait --json
  ```

- **Something outside the ticket stops you:** `roster task block ENG-003 --reason "$WHY"`, then
  wait. Say what would unblock it.
- **The plan was wrong:** fix the ticket with `roster task edit` (scope, description, parent)
  before you work around it.

## Recover quiet work

A claim goes quiet after 60 minutes without a heartbeat, and the board shows it under
**need a look**. The agent that held it continues with
`roster task reclaim ENG-003 --revision "$REVISION" --reason "$WHY" --json`, reads the last
checkpoint, and goes on from its next action. The human can end any claim with
`roster task release ENG-003 --force --reason "$WHY" --revision "$REVISION" --as human`.

## Review a pull request no ticket wrote

```sh
roster review https://github.com/acme/shop/pull/42 --agent reviewer --json
```

It opens one ticket with the pull request linked, and returns the same ticket if asked again.
The reviewer claims it, reviews, and leaves the decision on the pull request. Review work a
ticket wrote on that ticket instead.

## Step away

`roster plane on --as human` lets Roster answer, approve, unblock, and send work that needs a
look to its agent, and sends Ready tickets to start and Backlog ones to plan. A ticket it has handled twice the same way waits for the person. Turn it off
with `roster plane off --as human`. Catch up afterwards with `roster report --since 8h --json`
and `roster inbox --as human --json`.

## Keep what the team learned

When a review finds a mistake worth not repeating, keep one line, scoped to the work it fits:

```sh
roster memory add "Validate coupon dates in UTC" --path src/cart --topic tests --json
```

Agents receive matching memories when they claim a ticket. Retire one that stops being true
with `roster memory retire 3 --reason "$WHY"`. `roster improve list --json` shows patterns
Roster found, such as tickets without scope, with what to do.

## Do and don't

### Tickets and planning

- **Do** open a `story` for each feature, written from the user's side: who wants what, and why.
  Put the outcome in the description's `Done when` checklist, as checks anyone can run.
- **Do** split the story into `subtask` tickets with `--parent <story>`, each small enough for one
  session and one reviewer. The story's card then shows their progress.
- **Do** group stories that ship together under an `epic`.
- **Do** file a defect as a `bug` with the steps to reproduce, what happened, and what should
  happen. Put it under the story it breaks, when there is one.
- **Do** give every ticket that changes code a `--scope`, so tickets on different paths run in
  parallel and overlapping claims are refused.
- **Do** add `task depend` only when one ticket truly can't start before another finishes.
- **Do** link related work with `task relate`, and a repeat with `--kind duplicates`, so nobody
  builds it twice.
- **Don't** put a whole feature in one ticket: nothing runs in parallel and the review is huge.
- **Don't** create a subtask without a parent, or chain dependencies "to be safe": both serialize
  work that could run together.
- **Don't** write a `Done when` item like "works well". Write "`bun test` passes" or "an expired code
  shows the error _Code expired_".

### Doing the work

- **Do** read the ticket, its `Done when` list, and its memories before the first edit.
- **Do** claim before you start, and heartbeat during long work.
- **Do** checkpoint with a branch, a summary, and the next action before risky steps and before
  you stop.
- **Do** stay inside the ticket's scope. Found more work? Create a ticket for it, linked to this
  one, instead of growing this one.
- **Don't** work on a ticket you haven't claimed, or keep a claim you've stopped working on:
  release it.
- **Don't** edit paths another claimed ticket covers.

### Review and done

- **Do** choose a candidate commit, record every required check on that commit with a link to
  its output, then hand off to a different agent for review.
- **Do** review against the `Done when` list, and reject with the reason and what would change your
  mind.
- **Do** keep a memory when a review catches a mistake worth not repeating.
- **Don't** review your own work, or approve without reading the change.
- **Don't** mark work done without recorded checks, or merge when the merge policy says the
  human merges.

### Working with the human

- **Do** ask with two or three suggested answers, so the person can click one, and so plane mode
  can answer too.
- **Do** keep a session on `roster wait` while anything waits on the person, and act on each
  event as it comes.
- **Do** block with the reason and what would unblock it.
- **Don't** end the session while a question, approval, or blocker is open.
- **Don't** copy prompts to start agents: send work with `roster task dispatch`, and agents get
  it from `roster wait`.
- **Don't** turn plane mode on or off unless the person asks for it.
