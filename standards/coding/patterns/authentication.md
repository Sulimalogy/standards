# Authentication and sessions

Status: outline. The rules are not written yet.

## Covers

Sign-in, tokens, refresh, sign-out, account recovery and dangerous account
actions.

## Keep

Already done well in a project. These become rules.

- Only one token refresh runs at a time; other requests wait for it. (Jiwar app)
- A refresh has three results: refreshed, rejected, unavailable. Being offline
  is never a sign-out. (Jiwar app)
- Accounts are matched only on verified claims. The role never comes from the
  client. (Jiwar API)
- Dangerous actions, such as deleting an account, need a fresh sign-in.
  (Jiwar API)
- "Sign out everywhere" works by a revoked-at time on the user. (Jiwar API)
- Tokens are kept in the device's secure storage. (Jiwar app)
- An API token is checked in one central place. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- A login screen that only navigates, with no real check.
- One shared token with no expiry and no per-device revocation.
- Sign-out or password reset that leaves old tokens valid.
- Refresh tokens stored as plain text, or issued with no route to use them.
- A network or server error at start treated as "not signed in".
- A failed profile save changing the global signed-in state.
- Dead sign-in code left in place.

## To decide

- One sign-in method for every project, or a short allowed list.
- Token lifetimes.
- Second factor: for which roles.
