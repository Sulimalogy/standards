# Database design

Status: draft. The rules are general best practice. "Keep" and "Rule out" at
the end come from the project code and are not yet merged into the rules.

## Naming

- Tables: plural `snake_case`, such as `order_items`.
- Columns: singular `snake_case`.
- Primary key: `id`. Foreign key: `<singular_table>_id`, such as `user_id`.
- Booleans start with `is_` or `has_`. Timestamps end with `_at`. Dates end
  with `_on`.
- Pivot tables: both singular names in alphabetical order, such as
  `role_user`.

## Structure

- Every table must have `id`, `created_at` and `updated_at`.
- Every relation must have a foreign key constraint and a stated delete rule.
- Every foreign key, and every column used to filter or sort large tables,
  must be indexed.
- Rules about data must be enforced in the database: `NOT NULL`, `UNIQUE` and
  check constraints. Application validation is in addition, not instead.
- Start normalised. Duplicate data only for a measured performance need, and
  write down which copy is the source of truth.
- JSON columns are for data that is only stored and shown. Anything filtered,
  sorted or joined must be a real column.
- Ids shown in URLs or to other systems should not be guessable. Use a UUID or
  ULID, or a separate public id column.

## Data types

| Data | Store as |
| --- | --- |
| Money | Integer in the smallest unit, plus a currency column. Never float. |
| Time | UTC timestamp. Convert to local time on screen only. |
| Status | A short string with a fixed list of values checked in code and by constraint |
| Files and images | A reference to the files table |
| Passwords | A slow salted hash (bcrypt or argon2). Never reversible. |

## Changes

- Every schema change must be a migration in the repo. Nobody changes a
  database by hand.
- A migration that has run on any shared environment must never be edited.
  Write a new one.
- Seed data needed for the app to work (roles, settings) lives in migrations
  or idempotent seeders. Demo data lives in separate seeders.

## Access from code

- Queries live in one layer (models, repositories or query classes), not in
  controllers or views.
- Every list query must be paginated or limited.
- Load related data together, to avoid one query per row.
- A change that touches several rows or tables must run in one transaction.
- Queries must use bound parameters. Never build SQL by joining strings.
- Soft delete is used only where the project needs to restore or audit. Where
  used, unique indexes must account for deleted rows.
- Tables holding important business records should have an audit trail of who
  changed what and when.

## Keep

Already done well in a project. These become rules.

- Business rules such as "only one selected" are enforced by a partial
  unique index. (Jiwar API)
- Membership of a tenant is its own record. (Jiwar API)
- Settings come from one list that generates the schema, the validation and
  the allowed fields. (Jiwar API)
- Counts are worked out, not stored. (Jiwar API)
- Migrations are dated, safe to rerun, and say why. (Jiwar API)
- One owner of the database connection, which reconnects with backoff.
  (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- A tenant key that is optional.
- Fields that are queried on every request with no index.
- A lookup field, such as email, that is not unique.
- Several writes that belong together with no transaction.
- No schema or migrations in the repo.
- An update that writes defaults over existing values.
- Old and new fields for the same thing both still read.
- A device database upgrade that drops every table.

## To decide

- The naming rules above are written for SQL. The projects use MongoDB,
  MySQL and SQLite, so naming needs a section for each.
