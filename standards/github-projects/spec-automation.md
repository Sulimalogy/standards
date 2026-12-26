# Spec automation (beeaitch)

**Status: planned, not built yet.** This is how beeaitch intends to configure
its doc repo.

## Trigger

A GitHub Action in the doc repo runs Claude when an issue gets either label:

- `board:spec` (the card was moved to Spec)
- `spec:todo` (write this spec)

Issues already in Spec when the Action starts need a one-time kick.

**Open point:** moving a card does not add a label by itself. Unless a session
(or the person moving the card) adds `board:spec`, the Action will not run.

## Authentication

- The Action uses a Claude Code OAuth token, stored as the repo secret
  `CLAUDE_CODE_OAUTH_TOKEN`.
- Make the token with `claude setup-token` on the owner's machine.
- On a personal GitHub account, add the secret to each repo by hand.

## Workflow file

- Commit it straight to the doc repo's `main` branch. GitHub runs issue label
  triggers only from the default branch, so `main` must be the default.
- It is setup, not a feature, so it gets no feature branch.
- Do not copy it into other repos for now.

## Specs

- One spec file per issue, made from the doc repo's spec template.
- Write it straight to `dev` in the doc repo, with no branch per spec.
- Write specs one at a time.
- Before editing any file, check its last commit.
- Where two specs touch the same file, mark each edit with its issue number.

## Issues and commits

- The issue gets one short reply linking to the spec file. No spec text goes in
  the issue.
- Every commit names the date, the issue number and what changed.
- `spec:todo` becomes `spec:written` when the spec is done.
