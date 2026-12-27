# Error handling

Status: outline. The rules are not written yet.

## Covers

One path for an error from where it happens to what the user reads.

## Keep

Already done well in a project. These become rules.

- One error type in the app, and one function that turns it into a sentence in
  the user's language. (Jiwar app)
- Text that looks technical is replaced by a calm general message.
  (Jiwar app, Jiwar API)
- A test scans the source and fails if a screen shows a raw error.
  (Jiwar app)
- App errors are reported to the project's own backend, de-duplicated by
  fingerprint with a count. (Jiwar)
- Error to enum to translated text. (Beeaitch)
- A sealed success-or-failure result from data calls. (Beeaitch)
- An empty screen says whether there is no data or no connection. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- A failure returned as an empty list.
- Raw exception text shown to the user or sent in a response.
- Database errors for bad input answered as 500.
- Branching on the wording of a message instead of a code.
- `message` holding a sentence in one place and a translation key in another.
- Several ways to show an error in one app.
- Empty `catch` blocks.
- The same error logged twice.

## To decide

- The list of stable error codes shared by API and app.
- 400 or 422 for failed validation.
