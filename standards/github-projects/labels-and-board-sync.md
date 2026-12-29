# Labels and board sync

## Columns are moved by label

- `board:idea` to `board:released` mirror the columns.
- Changing a `board:*` label moves the card.
- Dragging a card does **not** change the label, so always move by label.
- A card's labels must match its column. Board sync does not remove the old
  `board:*` label, so whoever adds the new one removes the old one.
- Change labels in one pass across all the issues, not one by one.

## Issue status dropdown

| Column | Issue status |
| --- | --- |
| Idea | Backlog |
| Spec | Todo |
| Building | In progress |
| Review | In review |
| Merged | Done (the workflow template does not set this yet) |

Only the owner sets Not planned or Duplicate. Automation never overwrites them.

## Size and type labels

- Size: plain `major` and `minor`.
- Type: `type:bug`, `type:feature`, `type:task`.
- The Jiwar method text still says `type:major`, `type:minor`, `type:patch`.
  beeaitch does not use that form.

## Keep the board complete

After every idea round, add its new issues to the Idea column. A session that
cannot reach the board must say so, so another one can add them.
