# Labels and board sync

## Columns and labels

- Columns: Idea → Spec → Building → Testing → Review → Merged → Staging → Released (production).
- `board:idea` to `board:released`, including `board:testing` and
  `board:staging`, mirror the columns.
- Changing a `board:*` label moves the card, through
  [board-sync.yml](templates/board-sync.yml).
- Dragging a card does **not** change its label, so always move by label.
- A card's labels must match its column: remove the old `board:*` label when
  adding the new one.
- Change labels in one pass across all the issues, not one by one.
- Only the owner sets an issue's status to Not planned or Duplicate.

## Size labels

`type:major`, `type:minor` and `type:patch`, on every issue.

## Keep the board complete

After every idea round, add its new issues to the Idea column. A session that
cannot reach the board must say so, so another one can add them.

## Board access token

- A board access token is stored as the repo secret `BOARD_TOKEN` in every repo
  whose labels move cards. See [tokens-and-secrets.md](tokens-and-secrets.md).
- The workflow file goes straight to each repo's default branch.
- Board sync sets the issue's own status: Idea to Backlog, Spec to Todo,
  Building and Testing to In progress, Review to In review. It leaves Merged,
  Staging and Released alone.
