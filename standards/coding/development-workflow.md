# Development workflow (beeaitch)

How beeaitch develops, written so another project can copy it. Replace
`<project>` with the project's name. Board, label and issue rules are in
[methodology.md](../github-projects/methodology.md).

## 1. Board loop

- Columns: Idea, Spec, Building, Review, Merged, Released, plus a `Version`
  field.
- `board:*` labels on every repo mirror the columns.
- Ideas are filed as issues in the project's doc repo.

## 2. Spec writer

See also [spec-automation.md](../github-projects/spec-automation.md), which
records the GitHub Action trigger as planned.

1. Label an issue `spec:todo`.
2. The writer adds `specs/issue_NNNN_<slug>.md` to the doc repo on `dev`.
3. It replies on the issue with a link and labels it `spec:written`.
4. To answer open questions, comment starting with `spec:answered`. The spec is
   updated, and the issue also gets the `spec:answered` label.

## 3. Builder

- One persistent cloud session per project, named `<project>-Builder-Main`,
  started on the doc repo with access to all the project's repos.
- An hourly routine runs inside that session.
- Each run builds every spec-labelled issue, one by one:
  - A branch `feature/<date>-<feature>` off `dev` in the right repo.
  - One PR into `dev` per issue. Related issues can share a PR.
  - A reply on the issue with the repo, branch, commit links and PR link.
- The builder merges nothing on its own. See [Merging](#5-merging).

Known limits, as reported:

- A scheduled fresh session has no working GitHub key, so the builder must be a
  session started with a repo picked.
- Cloud sessions cannot read user-owned project boards, so the builder goes by
  `board:*` labels.

## 4. Review test (trial)

**Status: new, being run for the first time.**

For each PR in Review, a cloud session:

1. Builds the app (Flutter web).
2. Runs it with mock data.
3. Takes screenshots at desktop web size and at small phone sizes (see
   [web.md](web.md)).
4. Posts every screenshot as a table in each issue and each PR.

The screenshots must match the change. Show a phone-only change at phone sizes
only, or label each shot clearly with the mode it shows.

This runs in the cloud only, never on the owner's own machines or servers.

## 5. Merging

Merging is manual. Nothing merges automatically.

1. The owner finishes the review and says which PRs to merge.
2. Only those are merged, into `dev` only, never `main`, smallest first.
3. Stop at the first conflict and report it.
4. Delete no branches.

## 6. Review notes and spec review

- Review notes and corrections go in a comment on the issue: a clear technical
  description first, then the owner's words, dated and cleaned up.
- The issue stays open until it is fixed.
- A spec sticks to what the issue asks. Flag at spec review any requirement the
  issue did not ask for, such as a connection banner for a service nobody
  required.

## 7. Hard rules

- Project repos are private.
- Build files never go in a repo.
- `main` is production and `dev` holds tested work. One branch per feature.
- No store uploads unless the owner asks for that upload.
- No GitHub Actions for builds. Cloud sessions do the work.
- No branch deletes.
- Issue text describes only the technical issue.

## Open points

- Moving a card does not change its label yet, so how an issue gets from Spec to
  Building is still undecided. The methodology says moving a card changes its
  label; that holds only when a session makes the move.
- GitHub's API has no way to attach an image to a comment. One option is to
  commit the screenshots to a branch and link them from the comment. This has
  not been tried here.
- The working rules in the methodology allow development on a remote server
  other than production. The review test is stricter: cloud only.
