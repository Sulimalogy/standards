# Logging and audit trail

Status: outline. The rules are not written yet.

## Covers

What is logged, what is never logged, and the record of who did what.

## Keep

Already done well in a project. These become rules.

- One logger per project, with levels and tags. (all three)
- Everything passes through a redactor before it is written. (Beeaitch)
- The phone log rotates by size and never throws. (Beeaitch)
- One audit helper records actor, action, resource, old and new value, and
  never fails the request. (Jiwar API)
- Audit retention is a setting. (Jiwar API)
- Session recording only with consent, with personal screens masked.
  (Jiwar app)

## Rule out

Seen in project code. The standard must prevent these.

- Personal data, tokens, passwords or connection strings in logs.
- Full URLs logged when they carry signed tokens.
- Request and response bodies logged in any build a user can install.
- Plain text lines with no date, request id or user id.
- A logger that drops the error it was given.
- More than one way to write an audit record.
- Changes by privileged users that are not audited.
- Whole payloads logged at info level.

## To decide

- Log format (JSON) and where logs are collected.
- Which actions must be audited.
