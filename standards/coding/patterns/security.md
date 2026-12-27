# Security checklist

Status: outline. The rules are not written yet.

## Covers

The baseline every project must pass before release.

## Keep

Already done well in a project. These become rules.

- Security headers, a CORS allowlist and a content-type check. (Jiwar API)
- Configuration fails at start when a secret is missing or a test bypass is
  on in production. (Jiwar API)
- Rate limits on sign-in, by address and by account. (Jiwar API)
- Signatures compared in constant time. (Jiwar API)
- Tokens in secure storage; device backup of app data is off. (Jiwar app)
- No signing keys in the repo; a release build fails without real signing.
  (Jiwar app, Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- SQL built from input, including column names taken from request keys.
- Query operators from the query string reaching the database.
- Sensitive fields returned because a query did not exclude them. Models
  must hide them by default.
- Plain HTTP, or a server open on every network interface.
- CORS open to all.
- Secrets in plain device storage.
- A database user with full rights and no password.
- Rate limits kept in memory or keyed by path.
- One secret used for two purposes.
- Large request bodies accepted before sign-in.
- Developer paths, addresses or personal details in the source.

## To decide

- How the checklist is run: by hand at release, or by a test.
- Dependency and secret scanning.
