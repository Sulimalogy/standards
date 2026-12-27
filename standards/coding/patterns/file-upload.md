# File upload

Status: draft. The rules are general best practice. "Keep" and "Rule out" at
the end come from the project code and are not yet merged into the rules.

## Rules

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

## Stored record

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

## Flow

- Small files (up to about 10 MB) may post through the API.
- Larger files should upload straight to storage with a presigned URL, then
  the client confirms to the API, which verifies the object before saving the
  row.
- Very large files should use resumable or multipart upload.
- A file uploaded before its form is saved is temporary. A scheduled job must
  delete temporary files that were never attached, after 24 hours.
- Deleting a record must delete or queue deletion of its files.

## Screen behaviour

- Show progress, allow cancel, and allow retry on failure.
- State the allowed types and size limit before the user picks a file.
- Disable the submit button while an upload is running.

## Keep

Already done well in a project. These become rules.

- Files upload first; the record is created after, naming them. Only the
  uploader's own files are accepted. (Jiwar)
- The server picks the stored name and checks an allowlist. (Jiwar API)
- Private files sit in a separate folder behind an authorised route.
  (Jiwar API)
- File links are signed and expire. (Jiwar API)
- Storage is checked at start and in the health check. (Jiwar API)

## Rule out

Seen in project code. The standard must prevent these.

- Files that are never deleted when their record or owner goes.
- The upload running before validation and permission checks.
- No cancel, retry or progress on the screen.
- The file type taken from the client without checking the content.
- An image-only route that also accepts other types.
- Uploaded files stored inside a container with no mounted volume.
