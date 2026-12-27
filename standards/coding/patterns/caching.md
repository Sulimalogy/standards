# Caching

Status: outline. The rules are not written yet.

## Covers

What may be cached, for how long, and when it is cleared.

## Keep

Already done well in a project. These become rules.

- A small cache with a short life and explicit clearing on change.
  (Jiwar API)
- API data is sent with `no-store`; only files are cached by the browser.
  (Jiwar API)
- Cached data is refreshed by topic when the server signals a change.
  (Jiwar app)
- A cached profile is used only if its account id matches. (Jiwar app)
- The last route and filters are restored on start. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- Cached data that survives sign-out and shows to the next account.
- File links that change on every response, which defeats caching.
- No disk cache for images.
- The same user and membership lookups repeated on every request.
- Personal data cached in plain storage.

## To decide

- Which data may be read offline.
- Whether a shared cache such as Redis is standard.
