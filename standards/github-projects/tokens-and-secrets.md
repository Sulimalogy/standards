# Tokens, keys and secrets

This file says how they are set up. It never holds a value.

## Repo secrets

| Secret | In which repos | Needs | Made how |
| --- | --- | --- | --- |
| `BOARD_TOKEN` | Every repo that runs a board workflow | Project read and write, and repo access to the issues | A GitHub personal access token |
| `CLAUDE_CODE_OAUTH_TOKEN` | The doc repo | Runs Claude in the spec Action | `claude setup-token` |

- For a board owned by a personal account, use a classic token with the
  `project` and `repo` scopes. Fine-grained tokens and GitHub Apps are reported
  not to reach such boards.
- Add each secret to each repo by hand.
- The token file itself is kept outside every repo, on the owner's machine.

## Store signing and service keys

Apple API key, Play service account, Firebase service files and the Android
keystore.

- Keep them only outside repos, folders `700` and files `600`.
- Back up the Android keystore. Without a backup, a lost keystore can block
  app updates.
- Each project gets its own Apple API key and Play service account. Never reuse
  another project's deploy keys, and do not mix projects.

## If a key leaks

Keys have ended up committed in a repo and pasted into a document.

1. Revoke the key first.
2. Then remove it. Removing alone is not enough, because history keeps it.
3. Make a new one.

Never paste a key into an issue or a chat.

## Access

A coordinating chat may have no access to a repo (403). Do the work through the
project's own sessions.
