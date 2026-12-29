# Labels and board sync

## Columns and labels

- Columns: Idea → Spec → Building → Review → Merged → Staging → Released.
- `board:idea` to `board:released`, including `board:staging`, mirror the
  columns.
- Sessions update the card and its label together. Jiwar uses no GitHub Actions
  for board moves.
- A card's labels must match its column: remove the old `board:*` label when
  adding the new one.
- Change labels in one pass across all the issues, not one by one.
- Only the owner sets an issue's status to Not planned or Duplicate.

## Size labels

`type:major`, `type:minor` and `type:patch`, on every issue.

## Open point

Cloud sessions are reported unable to reach boards owned by a personal account.
A session that cannot move a card sets the label and says so. The optional
[board-sync.yml](templates/board-sync.yml) would move cards from labels, but it
is a GitHub Action, which Jiwar's rule currently excludes.

## Keep the board complete

After every idea round, add its new issues to the Idea column. A session that
cannot reach the board must say so, so another one can add them.
