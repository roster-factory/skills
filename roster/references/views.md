# Board views

When the user asks to see something on the Roster board, such as a screen, dashboard, chart,
or count, save a board view. A view is JSON that picks blocks and filters. It can't run code.

1. Run `roster view blocks --json`. It lists every block, field, filter, allowed value, and
   the boards, stages, agents, and teams in this project. Use only names from it. Match the
   user's words to a stage by its label or category: "in progress" is the `active` category.
   When a request could mean two things, pick one and tell the user which.
   Feed `actions` must come from its `allowed` list, and ticket keys from this project.
2. Write the view to a file. Set `name` to the name you will save it under.
3. Run `roster view check --file <path> --json`. On `VALIDATION`, fix each entry in
   `details.problems` using its `path` and `allowed`, and check again.
4. Run `roster view add <name> --file <path> --json`. If the view exists, add `--replace`
   only when the user asked to change it.
5. Tell the user the view's name and title, and that `roster web --view <name>` opens it.
   A dashboard that is already open shows it in the view menu.

To change a view, start from the `view` field of `roster view show <name> --json`, edit
it, then check it and add it again with `--replace`. To rename a view, change its `title`
and keep its `name`, which identifies it. To begin from the built-in board, run
`roster view clone board <name> --json`. Never edit or remove `board`. Remove a view only
when the user asks: `roster view remove <name> --json`. Use `roster view list --json` to
see every view and whether it is valid. New factories come with `review-queue` and
`agents-at-work`, so check the list before you make a view that repeats one.
