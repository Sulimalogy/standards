# Copy the board and its flow to a project

Replace `<owner>`, `<project>` and `<project-number>` throughout.

## 1. Board

One user-owned project per product, with all its repos linked.

- `Status` options: Idea, Spec, Building, Review, Merged, Released.
- Other fields: Version, Priority, dates, Platform, Area, Kind.

## 2. Labels on every repo

| Group | Labels |
| --- | --- |
| Column | `board:idea`, `board:spec`, `board:building`, `board:review`, `board:merged`, `board:released` |
| Spec | `spec:todo`, `spec:written`, `spec:questions`, `spec:answered` |
| Type and size | `type:bug`, `type:feature`, `type:task`, `major`, `minor` |
| Topic | As needed, for example `api`, `database`, `testing`, `docs` |

## 3. Secrets

| Secret | Used by | What it is |
| --- | --- | --- |
| `BOARD_TOKEN` | Board sync, release board | A GitHub token that can write the project and the repos' issues |
| `CLAUDE_CODE_OAUTH_TOKEN` | Spec writer | Made with `claude setup-token` |

Add them to each repo by hand. Never write a value into a file.

## 4. Workflows

| Template | Goes in | Seen working |
| --- | --- | --- |
| [board-sync.yml](templates/board-sync.yml) | Each repo whose labels should move cards | Yes, it has successful runs |
| [write-spec.yml](templates/write-spec.yml) | The doc repo | Not yet: recent runs were all skipped |
| [release-board.yml](templates/release-board.yml) | Each repo that is released with `v*` tags | Not yet: no runs |

Workflows triggered by issues are read from the repo's default branch. Commit
them there directly; if the default branch is `dev`, that is where they go.

## 5. How a card moves

1. Add the `board:*` label.
2. Board sync adds the item to the project if needed and sets `Status`.
3. For issues it also sets the issue's own status: Idea to Backlog, Spec to
   Todo, Building to In progress, Review to In review. The Merged to Done step
   is not switched on. Not planned and Duplicate are never overwritten.

Dragging a card does not change its label. Board sync does not remove the older
`board:*` label, so whoever adds the new one removes the old one. Release board
does both when it marks an issue released.

## 6. Branches

`main` is production and `dev` holds finished work. Automation and structure
changes go straight to `dev`.
