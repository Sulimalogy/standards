# Notifications

Status: draft. The rules are general best practice. "Keep" and "Rule out" at
the end come from the project code and are not yet merged into the rules.

One notification system per project. Features never send email, push or SMS
directly.

## Flow

1. A feature raises a domain event, such as `OrderShipped`.
2. A notification class for that event names the recipients, the channels and
   the content.
3. Each channel delivery runs as its own queued job.

## Rules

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

## Stored record

| Field | Holds |
| --- | --- |
| `id` | Unique id |
| `user_id` | Recipient |
| `type` | The stable key |
| `data` | JSON the template needs, including the target to open |
| `read_at` | Null until read |
| `created_at` | When raised |

## In-app delivery

- The unread count must come from the server, not be counted on the client.
- Lists must be paginated, newest first.
- Live updates should use one shared connection (WebSocket or SSE). Polling is
  acceptable for small projects, at 30 seconds or slower.
- Opening a notification must mark it read and go to its target.

## On-screen feedback (toasts)

This is feedback for the user's own action. It is separate from the
notification system.

- One toast service per app. Components call it; they do not build their own.
- Four levels only: success, info, warning, error.
- Success and info close by themselves. Errors stay until dismissed.
- Form validation errors must show beside the field, not in a toast.
- An error message must say what happened and what the user can do next.

## Keep

Already done well in a project. These become rules.

- Each notification is stored as an event key plus its data, never as a
  sentence. Text is rendered in the reader's language. (Jiwar)
- One catalogue lists every event with its recipients and text. (Jiwar API)
- A notification raised during a request is sent only after the request
  succeeds. (Jiwar API)
- The push result is stored on the record. (Jiwar API)
- A device token belongs to one account; dead tokens are removed. (Jiwar API)
- The live connection sends only what changed; the app refetches through the
  normal API. (Jiwar)
- A pure planner decides what to raise: no duplicates, per-type preferences,
  grouping. It records first, then raises. (Beeaitch)
- Tapping always opens a page, with a fallback when the item is gone. (both)

## Rule out

Seen in project code. The standard must prevent these.

- Preference switches that are saved and never read.
- No retry or queue, so a restart loses pending sends.
- An inbox with no paging and an unread count worked out on the device.
- No shared service for on-screen messages.
- The route map for a tap copied by hand into each client.
- More than one function to send a notification.
