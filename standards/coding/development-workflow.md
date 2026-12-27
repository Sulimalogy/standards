# Development process (beeaitch)

The full process from idea to release, for every project to follow. Replace
`<project>` with the project's name. Board, label and issue rules are in
[methodology.md](../github-projects/methodology.md). Where that file differs
from this one, follow this one.

Columns: Idea, Spec, Building, Review, Merged, Released, plus a `Version` field.
`board:*` labels on every repo mirror the columns.

Day-to-day board, issue and reply rules are in
[issues-and-replies.md](../github-projects/issues-and-replies.md).

## 1. Idea

An issue is filed in the project's doc repo, then goes onto the board.

## 2. Spec

See also [spec-automation.md](../github-projects/spec-automation.md), which
records the GitHub Action trigger as planned.

1. The doc session writes the spec. Label the issue `spec:todo` to ask for it.
2. The spec goes in `specs/issue_NNNN_<slug>.md` in the doc repo on `dev`.
3. The session replies on the issue with a link and labels it `spec:written`.
4. The owner's answers go back as a comment starting with `spec:answered`. The
   spec is updated, and the issue gets the `spec:answered` label.
5. A spec sticks to what the issue asks. Flag at spec review any requirement the
   issue did not ask for.

## 3. Building

- One persistent cloud session per project, named `<project>-Builder-Main`,
  started on the doc repo with access to all the project's repos. An hourly
  routine runs inside it.
- The builder builds each Spec issue, one at a time, as one PR into `dev` on a
  branch `feature/<date>-<feature>` off `dev`.
- A feature keeps all its platforms (iOS, Android, desktop, web) on one branch.
  Never make one branch per platform.
- It replies on the issue with the repo, branch, commit links and PR link.
- The builder merges nothing on its own.

Known limits, as reported:

- A scheduled fresh session has no working GitHub key, so the builder must be a
  session started with a repo picked.
- Cloud sessions cannot read user-owned project boards, so the builder goes by
  `board:*` labels.

## 4. Review

- A cloud session builds the app (Flutter web), runs it with mock data and takes
  screenshots at web and phone sizes (see [web.md](web.md)). It does this in the
  cloud only, never on the owner's own machines or servers.
- The screenshots go on each issue and each PR, as a table.
- A phone-only change gets phone shots only, or each shot is labelled with the
  mode it shows.
- Review notes and corrections go in a comment on the issue: a clear technical
  description first, then the owner's words, dated and cleaned up.
- The issue stays open until it is fixed.

## 5. Merge

Merging is manual. Nothing merges automatically.

1. Merge only the PRs the owner names.
2. Merge into `dev`, smallest first.
3. Fix conflicts by keeping both sides. Note on each issue which issue it
   conflicted with.
4. Delete no branches.
5. Move the cards to Merged by setting the board's `Status` field. Changing a
   label does not move a card.

## 6. Version

- Semantic versioning.
- Count the features and fixes from the type labels.
- A minor bump if nothing breaks.
- The build number goes up by one.

## 7. Release

1. Bump the version on `dev`.
2. Merge any store or signing setup branches, then merge `dev` into `main`.
3. A failing old template test does not block a release.
4. Tag `v<version>+<build>` on `main`.
5. Run builds and uploads locally through SLM. Each project has its own SLM
   project and its own store keys, never another project's.
6. iOS goes to TestFlight, internal only. Android goes to Play internal testing.
7. macOS never goes to the App Store. Build it, then install or update it
   locally.
8. Upload to a store only on the owner's explicit ask, once per store per
   release.

## Hard rules

- Project repos are private.
- Build files never go in a repo.
- `main` is production and `dev` holds tested work. One branch per feature.
- No GitHub Actions for builds. Cloud sessions do the development work; release
  builds and uploads run locally (step 7).
- No branch deletes.
- Issue text describes only the technical issue.

## Open points

- How an issue gets from Spec to Building is still undecided, because moving a
  card does not change its label and the reverse is also true.
- Cloud sessions are reported unable to read user-owned boards, so which session
  sets the `Status` field needs to be settled.
- The version rule does not say what a release with only fixes gets. The
  methodology says patch.
- GitHub's API has no way to attach an image to a comment. One option is to
  commit the screenshots to a branch and link them from the comment.
