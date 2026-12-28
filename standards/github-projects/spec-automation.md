# Spec automation (beeaitch)

**Status: the workflow exists in the doc repo but has not yet been seen to write
a spec.** Template: [write-spec.yml](templates/write-spec.yml).

## Trigger

A GitHub Action in the doc repo runs Claude only when an issue has all three:

- the `board:spec` label
- the `spec:todo` label
- an assignee

It runs when the last of the three arrives. Dragging a card adds no label, so add
`board:spec` by hand or through a session.

## Authentication

- The Action uses a Claude Code OAuth token, stored as the repo secret
  `CLAUDE_CODE_OAUTH_TOKEN`.
- Make the token with `claude setup-token` on the owner's machine.
- On a personal GitHub account, add the secret to each repo by hand.

## Workflow file

- Commit it straight to the doc repo's default branch (`dev` here). GitHub reads
  issue triggers only from the default branch.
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
- If the spec has open questions, a second comment starting `spec:questions`
  lists them and the issue gets that label.
- When the repo owner comments `spec:answered ...`, the spec is updated.
  Comment on one issue at a time.
- Every commit names the date, the issue number and what changed.
- `spec:todo` becomes `spec:written` when the spec is done.
