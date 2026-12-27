# Working the board, issues and replies (beeaitch)

The day-to-day rules for the GitHub project. The process they sit in is in
[development-workflow.md](../coding/development-workflow.md).

## Board

- Columns: Idea → Spec → Building → Review → Merged → Released.
- A `Version` field.
- Each repo has `board:*` labels that mirror the columns.
- A card moves only through its `Status` field. Changing a label does not move
  it.
- Set a card to Merged after the merge, and to Released after the release.

## Issues

- The body describes only the technical issue, with no planning or priority
  notes.
- For voice notes, write a clear summary first. The owner's words follow,
  cleaned up and dated.
- Each issue gets a native Type and a `type:*` label.

## Replies on an issue

| When | What goes on the issue |
| --- | --- |
| Spec written | Only a reply linking to the spec file |
| Owner answers open questions | A comment starting `spec:answered` |
| Building | The builder's reply with repo, branch, commit and PR links |
| Review | Screenshots, on the issue and the PR |
| Review notes | A comment; the issue stays open until fixed |
| Merge conflict | A comment on each issue naming the issue it conflicted with |

## Spec labels

`spec:todo` → `spec:written` → `spec:answered`
