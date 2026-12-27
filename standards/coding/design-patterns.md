# Web design patterns

How recurring features are built, so every project builds them the same way.

Status: first draft. The rules below are general best practice and are not yet
checked against the projects' code. Each section will be revised after the
project code review, and stack-specific examples added then.

Words used: **must** is a rule, **should** is the default unless a project file
in `projects/` says otherwise.

## Notifications

One notification system per project. Features never send email, push or SMS
directly.

### Flow

1. A feature raises a domain event, such as `OrderShipped`.
2. A notification class for that event names the recipients, the channels and
   the content.
3. Each channel delivery runs as its own queued job.

### Rules

- Every notification type must have a stable key, such as `order.shipped`. The
  key is used for templates, user preferences, analytics and logs.
- Sending must be queued, never done inside the web request.
- Each delivery must be idempotent: a retried job does not send twice. Use a
  unique key of notification id plus channel.
- Failed deliveries must retry with backoff, then land in a failed list that
  someone can see. Do not drop them silently.
- The in-app channel must be stored in the database. It is the record of what
  the user was told; push and email are extra deliveries of the same record.
- Users must be able to turn each type off per channel, except security and
  legal notices.
- Content must come from templates with translation keys, not strings built in
  code. Store the type key and its data, and render at read time, so wording
  and language can change later.
- Push tokens must be stored per device, and removed when the provider reports
  them invalid.
- Many events of the same kind in a short time should be grouped into one
  notification.

### Stored record

| Field | Holds |
| --- | --- |
| `id` | Unique id |
| `user_id` | Recipient |
| `type` | The stable key |
| `data` | JSON the template needs, including the target to open |
| `read_at` | Null until read |
| `created_at` | When raised |

### In-app delivery

- The unread count must come from the server, not be counted on the client.
- Lists must be paginated, newest first.
- Live updates should use one shared connection (WebSocket or SSE). Polling is
  acceptable for small projects, at 30 seconds or slower.
- Opening a notification must mark it read and go to its target.

### On-screen feedback (toasts)

This is feedback for the user's own action, and is separate from the system
above.

- One toast service per app. Components call it; they do not build their own.
- Four levels only: success, info, warning, error.
- Success and info close by themselves. Errors stay until dismissed.
- Form validation errors must show beside the field, not in a toast.
- An error message must say what happened and what the user can do next.

## File upload

### Rules

- The server must validate every file. Client checks are for convenience only.
- Check the size limit, the extension against an allowlist, and the real type
  from the file's content. Never trust the client's MIME type or file name.
- The server must generate the stored name (a UUID). The original name is kept
  as data in the database and never used as a path.
- Files must be stored in object storage or a disk outside the web root, never
  in the code folder and never in the database.
- Storage access must go through one storage service, so the disk can change
  without touching features.
- Private files must be served through short-lived signed URLs or an
  authorised download route. Only truly public files get public URLs.
- Uploaded files must never be executable or served as HTML from the app's
  own domain. Send `Content-Disposition: attachment` for anything not an image,
  video or PDF.
- Upload routes must be rate limited and require authentication, unless the
  feature is public by design.

### Stored record

Every file has one row in a shared files table.

| Field | Holds |
| --- | --- |
| `id` | Unique id |
| `disk` | Which storage |
| `path` | Generated path |
| `original_name` | Name the user gave |
| `mime` | Detected type |
| `size` | Bytes |
| `checksum` | Hash of the content |
| `owner_id` | Who uploaded |
| `created_at` | When |

Other tables point to this row. They do not store paths or URLs.

### Flow

- Small files (up to about 10 MB) may post through the API.
- Larger files should upload straight to storage with a presigned URL, then
  the client confirms to the API, which verifies the object before saving the
  row.
- Very large files should use resumable or multipart upload.
- A file uploaded before its form is saved is temporary. A scheduled job must
  delete temporary files that were never attached, after 24 hours.
- Deleting a record must delete or queue deletion of its files.

### Screen behaviour

- Show progress, allow cancel, and allow retry on failure.
- State the allowed types and size limit before the user picks a file.
- Disable the submit button while an upload is running.

## Images

Images follow every upload rule above, plus these.

### Processing

- The original must be kept unchanged and private. The app serves generated
  versions only.
- Re-encode every uploaded image on the server. This removes hidden content
  and metadata, including GPS location.
- Apply the EXIF rotation before removing metadata.
- Set a maximum pixel size and reject anything larger, to protect memory.
- Generate versions in a queued job, not in the request.
- SVG from users must be sanitised or refused.

### Versions

Each project defines one fixed list of named sizes and uses only those.

| Name | Longest side | Typical use |
| --- | --- | --- |
| `thumb` | 150 px | Lists, avatars |
| `medium` | 600 px | Cards |
| `large` | 1600 px | Detail view |

- Serve WebP, with AVIF where supported and JPEG as fallback.
- Quality should be about 80.

### Display

- Every image must have width and height set, or an aspect ratio, so the page
  does not jump while loading.
- Use `srcset` and `sizes` so the browser picks the right version.
- Images below the first screen must use `loading="lazy"`. The main image of
  the first screen must not.
- Every image must have alt text. Decorative images use an empty `alt`.
- Show a placeholder while loading, and a fallback when loading fails.

### Delivery

- Serve images through a CDN.
- File names must change when content changes, so they can be cached for a
  year with `Cache-Control: public, max-age=31536000, immutable`.

## Deployment

Branch rules are in the development process standard. This section covers how
code reaches a server.

### Rules

- Deployment must be one automated command or pipeline run. Nobody edits code
  on a server.
- Build once, and deploy that same build to every environment. Environments
  differ only by configuration.
- Configuration and secrets must come from the environment or a secret store.
  They are never committed. Every repo has a `.env.example` listing each
  variable with no real values.
- Each project has at least two environments: staging and production. Staging
  must match production in versions and services.
- The pipeline must run lint, tests and build before deploying. A failure
  stops the deploy.
- Dependencies must be locked with a committed lockfile, and installed from it.

### Releases

- Deploys must cause no downtime: start the new version, check its health,
  then switch traffic.
- Every app must expose a health endpoint that checks its database and other
  required services.
- Rollback must be one step to the previous build, and tested at least once
  per project.
- Every release has a version tag and a changelog entry.

### Database changes on deploy

- Migrations run automatically as a deploy step, before traffic switches.
- A migration must work with both the old and new code. To remove or rename a
  column: add the new one, deploy code that uses it, then remove the old one
  in a later release.
- Back up the database before any migration that changes or removes data.

### After deploy

- Errors must be reported to an error tracker, tagged with the release
  version.
- Logs must be structured, go to one central place, and hold no secrets or
  personal data.
- Uptime and the health endpoint must be monitored with alerts.
- Backups must be automatic, kept off the server, and restored as a test on a
  schedule.

## Database design

### Naming

- Tables: plural `snake_case`, such as `order_items`.
- Columns: singular `snake_case`.
- Primary key: `id`. Foreign key: `<singular_table>_id`, such as `user_id`.
- Booleans start with `is_` or `has_`. Timestamps end with `_at`. Dates end
  with `_on`.
- Pivot tables: both singular names in alphabetical order, such as
  `role_user`.

### Structure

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

### Data types

| Data | Store as |
| --- | --- |
| Money | Integer in the smallest unit, plus a currency column. Never float. |
| Time | UTC timestamp. Convert to local time on screen only. |
| Status | A short string with a fixed list of values checked in code and by constraint |
| Files and images | A reference to the files table |
| Passwords | A slow salted hash (bcrypt or argon2). Never reversible. |

### Changes

- Every schema change must be a migration in the repo. Nobody changes a
  database by hand.
- A migration that has run on any shared environment must never be edited.
  Write a new one.
- Seed data needed for the app to work (roles, settings) lives in migrations
  or idempotent seeders. Demo data lives in separate seeders.

### Access from code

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
