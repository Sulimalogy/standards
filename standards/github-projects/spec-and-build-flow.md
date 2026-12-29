# Spec and build flow

## Spec

- The owner moves the card to Spec when it is ready. The doc session writes the
  spec, then moves the card to Building. The owner does not write it.
- The spec is `specs/issue_NNNN_<slug>.md` on `dev` in the doc repo.
- The doc session reads every comment on the issue, replies with a link to the
  file and labels it `spec:written`.
- A spec sticks to what the issue asks. Flag at spec review any requirement the
  issue did not ask for.
- The optional [write-spec.yml](templates/write-spec.yml) Action also needs
  `spec:todo` and an assignee.

## Open questions

1. The doc session posts a comment starting `spec:questions` and adds that label.
2. The owner answers them all in one round.
3. One issue at a time, a comment starting `spec:answered` carries the answers.
   The spec is updated and the issue gets the `spec:answered` label.

## Build

- A cloud session on an hourly routine, one item at a time until none are left.
  Tests run in the cloud.
- Build only issues with `spec:written` or `spec:answered` **and** a spec file.
  Skip `spec:questions` without `spec:answered`.
- One feature is one branch, `feature/<YYYY-MM-DD>-<name>` off `dev`, with all
  platforms (web, iOS, Android) on it.
- Branches are for code features and adjustments. Workflow, automation and
  structure changes go straight to `dev`. Config that works only from the
  default branch goes straight to the default branch.
- One PR into `dev` per issue. A feature branch is merged only when clean, and
  fixes stay on its branch.
- Reply on the issue with the repo, branch, commit links and PR link.
- The builder merges nothing on its own.

Known limits, as reported:

- A scheduled fresh session has no working GitHub key, so the builder must be a
  session started with a repo picked.
- Cloud sessions cannot read user-owned boards, so the builder goes by labels.

## Testing

Testing is its own column, separate from Building and Merged, because the app is
already in production.

- When the build is done, set `board:testing`.
- Build the app and run the tests in the cloud, with mock data.
- Only work that passes moves to `board:review`. Fixes stay on the feature
  branch.

## Screenshots on every PR

- Sizes: web, and the two smallest phones, iPhone X and Galaxy A01.
- A cloud session builds the app for web and runs it with mock data.
- Keep them on a branch in the doc repo and link them, as a table, on the issue
  and the PR.
- A phone-only change gets phone shots only, or each shot is labelled.
- They show that PR alone, not the combined result after merging.

## Issues

- The body describes only the technical issue, with no planning or management
  notes.
- For voice notes, write a clear description first, then the owner's words,
  cleaned up and dated. Never copy them literally.

