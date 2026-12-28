# GitHub Projects methodology

This method applies to every project.

## Boards

- One private board per project, named after the project.
- Link all of the project's repos to its board.
- No combined board across projects.

## Status columns

Nothing moves on its own.

| Column | How a card gets there |
| --- | --- |
| Idea | The owner files it |
| Spec | The owner moves it when it is ready to be specified |
| Building | The doc session writes the spec, then moves it |
| Review | Build sessions move it |
| Merged | The owner merges, then it moves here |
| Released | A release, dev → stage → main |

## Versions

- `Version` is a single-select field, left blank on new ideas.
- Group the board view by `Version`.
- The next version comes from what is in Merged: any major means a major
  release, otherwise any minor means minor, otherwise patch.

## Labels

Every repo has these.

- `board:idea` through `board:released` mirror the columns. Moving a card changes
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

No GitHub Actions for board moves. Sessions update cards and labels directly.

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

---

# beeaitch: comparison with the Jiwar method

Everything above this line is the Jiwar text, unchanged. Everything below is
from beeaitch, as reported by its session.

## beeaitch differences from the Jiwar file

| Topic | Jiwar file | beeaitch |
| --- | --- | --- |
| Environments | `dev`, `stage`, `main`; release goes dev → stage → main | Dev and prod only, with no staging branch or environment |
| Feature or bug | Follows how the request was worded | GitHub's native Type (Feature, Bug, Task) is set on every issue, decided per issue |
| `type:` labels | Size: `type:major`, `type:minor`, `type:patch` | Also a `type:` label matching the native Type |

## beeaitch additions, not in the Jiwar file

### Issues and labels

- Use topic labels across all repos, for example: connection, database,
  database-connection, api, data-filtering, testing, docs, release, sync, backup.
- Link related or overlapping issues with real GitHub relationships, not just a
  "Related" line. Note overlaps so the work is not built twice.
- Issue bodies hold no status notes. (The Jiwar file already excludes planning
  notes.)
- For voice notes, the owner's cleaned-up words are dated and marked "over
  voice", after the session's own technical description.

### Working rules

- Write project names in full, never abbreviated.
- Upload to a store (TestFlight, Play testing) only when the owner explicitly
  asks for that upload. Batch uploads rather than making them often.
- Do not delete branches. Before even proposing a delete, list every branch by
  name with its last commit date.
- Do not suggest cleanup nobody asked for. Decide small, non-critical choices
  without asking.
- Run development, tests and Docker in the cloud or on a remote server, never on
  a production machine.

### Keys, builds and security

- Each project has its own store signing keys and service accounts, never shared
  with another project.
- Build files never go in any repo.
- For security tooling, develop with mock data only. Do not scan, recon or test
  real targets.

## Spec automation

See [spec-automation.md](spec-automation.md) and [setup.md](setup.md). beeaitch
uses GitHub Actions to write specs and to move cards from labels. This differs
from the Jiwar rule above against Actions for board moves. Specs are committed
straight to `dev`, without a feature branch.
