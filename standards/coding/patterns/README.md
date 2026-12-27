# Design patterns

How recurring features are built, so every project builds them the same way.
One file per topic.

| Topic | Status |
| --- | --- |
| [Notifications](notifications.md) | Draft |
| [File upload](file-upload.md) | Draft |
| [Images](images.md) | Draft |
| [Deployment](deployment.md) | Draft |
| [Database design](database-design.md) | Draft |
| [Authentication and sessions](authentication.md) | Outline |
| [Authorization](authorization.md) | Outline |
| [API design](api-design.md) | Outline |
| [Error handling](error-handling.md) | Outline |
| [Forms and validation](forms-and-validation.md) | Outline |
| [Lists](lists.md) | Outline |
| [Background jobs and scheduling](background-jobs.md) | Outline |
| [Caching](caching.md) | Outline |
| [Translation and RTL](translation-and-rtl.md) | Outline |
| [Payments](payments.md) | Outline |
| [Logging and audit trail](logging-and-audit.md) | Outline |
| [Testing](testing.md) | Outline |
| [Security checklist](security.md) | Outline |
| [Project structure](project-structure.md) | Outline |

## Status

| Status | Meaning |
| --- | --- |
| Outline | Scope and findings only. No rules yet. |
| Draft | Rules written, not yet agreed. |
| Agreed | The owner has approved it. Projects follow it. |

## Words

**Must** is a rule. **Should** is the default unless a project file in
`projects/` says otherwise.

## Where the findings come from

"Keep" and "Rule out" come from reading the `dev` branches of the Jiwar app,
the Jiwar API and the Beeaitch app on 2026-12-27. A project named beside a
"Keep" item is where the pattern was seen, not a rule that only applies there.
