# Spec and build flow

## Spec

- The spec Action writes only when the issue has `board:spec` **and**
  `spec:todo` **and** an assignee. Otherwise it skips. Moving to Spec alone must
  not start writing. A doc session may also write specs.
- The spec is `specs/issue_NNNN_<slug>.md` on `dev` in the doc repo.
- The writer reads every comment on the issue, then replies with a link to the
  file and labels it `spec:written`.
- A spec sticks to what the issue asks. Flag at spec review any requirement the
  issue did not ask for.

## Open questions

1. The writer posts a comment starting `spec:questions` and adds that label.
2. The owner answers them all in one round.
3. One issue at a time, a comment starting `spec:answered` carries the answers.
   The spec is updated and the issue gets the `spec:answered` label.

## Running several at once

Writer runs used to cancel each other. Queue them (one concurrency group per
issue, `cancel-in-progress: false`).

## Build

- **Never break web, phone or desktop.** Check that each change works on all
  three before opening the PR.
- A cloud session on an hourly routine, one item at a time until none are left.
  Never on the owner's local machines: those are for production, and tests run
  in the cloud.
- Build only issues with `spec:written` or `spec:answered` **and** a spec file.
  Skip `spec:questions` without `spec:answered`.
- One feature is one branch, `feature/<YYYY-MM-DD>-<name>` off `dev`, with all
  platforms (iOS, Android, web, desktop) on it.
- Branches are for code features and adjustments. Workflow, automation and
  structure changes go straight to `dev`. Config that works only from the
  default branch goes straight to the default branch.
- One PR into `dev` per issue.
- Reply on the issue with the repo, branch, commit links and PR link.
- The builder merges nothing on its own.

Known limits, as reported:

- A scheduled fresh session has no working GitHub key, so the builder must be a
  session started with a repo picked.
- Cloud sessions cannot read user-owned boards, so the builder goes by labels.

## Screenshots on every PR

- Sizes: web, and the two smallest phones, iPhone X and Galaxy A01.
- A cloud session builds the app and runs it with mock data.
- Keep them on a branch in the doc repo and link them, as a table, on the issue
  and the PR.
- A phone-only change gets phone shots only, or each shot is labelled.
- They show that PR alone, not the combined result after merging.

## Issues

- The body describes only the technical issue, with no planning or management
  notes.
- For voice notes, write a clear description first, then the owner's words,
  cleaned up and dated. Never copy them literally.

## Safety

Work only on mock data. Do not scan, recon or test real targets.
