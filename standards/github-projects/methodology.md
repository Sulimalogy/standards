# GitHub Projects methodology

This method applies to every project.

## Boards

- One private board per project, named after the project.
- Link all of the project's repos to its board.
- No combined board across projects.

## Status columns

A person or session moves a card by changing its label, and board sync then
updates the board.

| Column | How a card gets there |
| --- | --- |
| Idea | The owner files it |
| Spec | The owner moves it when it is ready to be specified |
| Building | The doc session writes the spec, then moves it |
| Testing | Build sessions move it once the build is done |
| Review | It moves here after testing passes |
| Merged | The owner merges, then it moves here |
| Staging | `dev` is promoted to `stage` on the owner's word. Store test tracks: Play internal testing and TestFlight |
| Released (production) | `stage` is released to `main`, and to the production stores. No App Store production yet, so iOS stays on TestFlight |

## Versions

- `Version` is a single-select field, left blank on new ideas.
- Group the board view by `Version`.
- The next version comes from what is in Merged: any major means a major
  release, otherwise any minor means minor, otherwise patch.

## Labels

Every repo has these.

- `board:idea` through `board:released`, including `board:staging`, mirror the
  columns. Moving a card changes
  its label, so sessions without board access can filter by label.
- `type:major`, `type:minor`, `type:patch` go on every issue in every column.
  The doc session labels new specs.

## Issues

- An idea starts as an issue in the doc repo, then goes onto the board as Idea.
- The body holds only the technical feature or problem, with no planning notes.
- For dictated requests, write a clear description first, then the original
  wording cleaned up. Never transcribe literally.
- Whether it is a feature or a bug follows how the request was worded.

## Filtering

- By column: `label:board:<column>`
- By size: `label:type:<size>`
- By release: the `Version` field

## Branches

| Branch | Use |
| --- | --- |
| `main` | Production |
| `stage` | Staging (deployment only) |
| `dev` | Finished, tested work only |
| `feature/<date>-<name>` | One per feature, branched off `dev` |

A feature branch is merged only when clean. Fixes stay on its branch.

## Automation

Sessions change `board:*` labels. The [board-sync](templates/board-sync.yml)
workflow moves the cards, using a board access token stored as a repo secret.

## Project bot

Each project creates its own bot, a GitHub App named after the app (for example
`<app>-bot`), and installs it on all of the project's repos.

- One GitHub App is one bot identity. One bot can cover all of a project's
  repos. A project that wants more bots makes more apps.
- Sessions make issues, comments, label changes and board moves as the bot, so
  they do not show as the owner's personal account.
- Only the owner registers and installs the app.
- The app's private key stays outside every repo, is never committed, and is
  kept where the project's sessions can read it.
- Grant only what is needed: Issues and Pull requests read and write, Contents
  read, and organization Projects read and write if the bot moves board cards.

**Limit on board moves:** GitHub Apps are reported not to reach boards owned by a
personal account, only boards owned by an organization. Check this before
relying on the bot for card moves.
