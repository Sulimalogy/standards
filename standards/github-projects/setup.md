# Copy the board and its flow to a project

Starting from nothing? Follow
[new-project-checklist.md](new-project-checklist.md) first.

Replace `<owner>`, `<project>` and `<project-number>` throughout.

## 1. Board

One private project per product, with all its repos linked. Jiwar's is named
`Jiwar`, number 1.

- `Status` options: Idea, Spec, Building, Testing, Review, Merged, Staging,
  Released. Released means production; put that in the column's description.
- Other fields: Version, Priority, dates, Platform, Area, Kind.

## 2. Labels on every repo

| Group | Labels |
| --- | --- |
| Column | `board:idea`, `board:spec`, `board:building`, `board:testing`, `board:review`, `board:merged`, `board:staging`, `board:released` |
| Spec | `spec:todo`, `spec:written`, `spec:questions`, `spec:answered` |
| Type and size | `type:major`, `type:minor`, `type:patch` |
| Topic | As needed, for example `api`, `database`, `testing`, `docs` |

## 3. Secrets

See [tokens-and-secrets.md](tokens-and-secrets.md).

## 4. Workflows

Install board sync in each repo whose labels move cards. The other two are
optional. The status column below is from beeaitch, before Testing and Staging
were added.

| Template | Goes in | Seen working |
| --- | --- | --- |
| [board-sync.yml](templates/board-sync.yml) | Each repo whose labels should move cards | Yes, it has successful runs |
| [write-spec.yml](templates/write-spec.yml) | The doc repo | Not yet: recent runs were all skipped |
| [release-board.yml](templates/release-board.yml) | Each repo that is released with `v*` tags | Not yet: no runs |

Workflows triggered by issues are read from the repo's default branch. Commit
them there directly; if the default branch is `dev`, that is where they go.

## 5. Cards and branches

See [labels-and-board-sync.md](labels-and-board-sync.md) and
[spec-and-build-flow.md](spec-and-build-flow.md).
