# Working the board, issues and replies (beeaitch)

The day-to-day rules for the GitHub project. The process they sit in is in
[development-workflow.md](../coding/development-workflow.md).

## Board

- Columns: Idea → Spec → Building → Review → Merged → Released.
- A `Version` field.
- Each repo has `board:*` labels that mirror the columns.
- Move a card by changing its `board:*` label. Board sync sets the `Status`
  field. Dragging a card does not change the label.
- Label `board:merged` after the merge. Release board labels `board:released`
  from the release tag.

## Issues

- The body describes only the technical issue, with no planning or priority
  notes.
- For voice notes, write a clear summary first. The owner's words follow,
  cleaned up and dated.
- Each issue gets a native Type and a `type:*` label.

## Replies on an issue

| When | What goes on the issue |
| --- | --- |
| Spec written | A reply linking to the spec file |
| Spec has open questions | A `spec:questions` comment listing them |
| Owner answers open questions | A comment starting `spec:answered` |
| Building | The builder's reply with repo, branch, commit and PR links |
| Review | Screenshots, on the issue and the PR |
| Review notes | A comment; the issue stays open until fixed |
| Merge conflict | A comment on each issue naming the issue it conflicted with |

## Spec labels

`spec:todo` → `spec:written` → `spec:answered`, with `spec:questions` when the
spec has open questions.
