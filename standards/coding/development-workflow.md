# Development process (beeaitch)

The full process from idea to release, for every project to follow. Replace
`<project>` with the project's name. Board, label and issue rules are in
[methodology.md](../github-projects/methodology.md). Where that file differs
from this one, follow this one.

Columns: Idea, Spec, Building, Review, Merged, Released, plus a `Version` field.
`board:*` labels on every repo mirror the columns.

Day-to-day board, issue and reply rules are in
[issues-and-replies.md](../github-projects/issues-and-replies.md).

## Nightly run

- Projects run at night, one after another.
- A project runs only if something changed since its last run.
- The owner reviews afterward.

## Branches

| Branch | Use |
| --- | --- |
| `main` | Production |
| `dev` | Finished work |
| `feature/<date>-<feature>` | One feature, with all its platforms |

There is no staging branch unless the project asks for one.

## 1. Idea

An issue is filed in the project's doc repo, then goes onto the board.

## 2. Spec

See also [spec-automation.md](../github-projects/spec-automation.md), which
has the GitHub Action that does this.

1. The doc session or the spec Action writes the spec. For the Action, the issue
   needs `board:spec`, `spec:todo` and an assignee.
2. The spec goes in `specs/issue_NNNN_<slug>.md` in the doc repo on `dev`.
3. It replies on the issue with a link and labels it `spec:written`. Open
   questions go in a `spec:questions` comment and label.
4. The spec lists its open questions. The owner answers them all in one round.
5. Then, one issue at a time: add a comment starting with `spec:answered`,
   update the spec, and add the `spec:answered` label.
6. A spec sticks to what the issue asks. Flag at spec review any requirement the
   issue did not ask for.

## 3. Building

- One persistent cloud session per project, named `<project>-Builder-Main`,
  started on the doc repo with access to all the project's repos. An hourly
  routine inside it checks for issues in Spec and builds them until none are
  left.
- The builder builds only an issue labelled `spec:written` or `spec:answered`
  whose spec file exists.
- It builds those one at a time, as one PR into `dev` on a
  branch `feature/<date>-<feature>` off `dev`.
- A feature keeps all its platforms (iOS, Android, desktop, web) on one branch.
  Never make one branch per platform.
- Every PR body has a `Closes <owner>/<doc-repo>#<n>` line.
- It replies on the issue with the repo, branch, commit links and PR link.
- The builder merges nothing on its own.

Known limits, as reported:

- A scheduled fresh session has no working GitHub key, so the builder must be a
  session started with a repo picked.
- Cloud sessions cannot read user-owned project boards, so the builder goes by
  `board:*` labels.

## 4. Review

- A cloud session builds the app (Flutter web), runs it with mock data and takes
  screenshots at web, iPhone X and Galaxy A01 sizes (see [web.md](web.md)). It does this in the
  cloud only, never on the owner's own machines or servers.
- Screenshots are kept on a branch in the doc repo and linked from the issue and
  the PR.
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
5. Set each issue's label to `board:merged`. Board sync moves the card (see
   [setup.md](../github-projects/setup.md)).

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
   release. Bundle many changes into one upload. Never upload often or daily.

## Where things run

- Development, tests and review builds run in the cloud, never on the owner's
  production machine.
- Only the store release runs locally (step 7).
- Use mock data only, never real targets.

## App setup

- One app ID for all platforms.
- A single build flag (an environment define) sets the dev badge, icon and name.
  The badge never shows on a production build.

## Shared features

A feature that projects share, such as notifications, is defined once in a
shared document, and every project follows it.

## Asking the owner

- Decide small choices without asking.
- Do not suggest cleanup nobody asked for.
- Never delete branches. Before proposing any delete, list every item with its
  last commit date.

## Hard rules

- Project repos are private.
- Build files never go in a repo.
- No GitHub Actions for builds. Cloud sessions do the development work; release
  builds and uploads run locally (step 7).
- Issue text describes only the technical issue.

## Open points

- Dragging a card does not change its label, so move cards by label.
- The version rule does not say what a release with only fixes gets. The
  methodology says patch.
- Linked screenshots in a private repo may show only as links, not inline. This
  has not been checked here.
