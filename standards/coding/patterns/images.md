# Images

Status: draft. The rules are general best practice. "Keep" and "Rule out" at
the end come from the project code and are not yet merged into the rules.

Images follow every rule in [file-upload.md](file-upload.md), plus these.

## Processing

- The original must be kept unchanged and private. The app serves generated
  versions only.
- Re-encode every uploaded image on the server. This removes hidden content
  and metadata, including GPS location.
- Apply the EXIF rotation before removing metadata.
- Set a maximum pixel size and reject anything larger, to protect memory.
- Generate versions in a queued job, not in the request.
- SVG from users must be sanitised or refused.

## Versions

Each project defines one fixed list of named sizes and uses only those.

| Name | Longest side | Typical use |
| --- | --- | --- |
| `thumb` | 150 px | Lists, avatars |
| `medium` | 600 px | Cards |
| `large` | 1600 px | Detail view |

- Serve WebP, with AVIF where supported and JPEG as fallback.
- Quality should be about 80.

## Display

- Every image must have width and height set, or an aspect ratio, so the page
  does not jump while loading.
- Use `srcset` and `sizes` so the browser picks the right version.
- Images below the first screen must use `loading="lazy"`. The main image of
  the first screen must not.
- Every image must have alt text. Decorative images use an empty `alt`.
- Show a placeholder while loading, and a fallback when loading fails.

## Delivery

- Serve images through a CDN.
- File names must change when content changes, so they can be cached for a
  year with `Cache-Control: public, max-age=31536000, immutable`.

## Keep

Already done well in a project. These become rules.

- Images are resized on the device before upload. (Jiwar app)
- One avatar widget, with initials while loading and on error. (Jiwar app)
- One function builds every file URL. (Jiwar app)
- A failed image falls back to a bundled one. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- No server processing: originals served as uploaded, with location data.
- No disk cache on the device.
- Different resize settings on each screen.
- Several field names for the same thing on one record.
