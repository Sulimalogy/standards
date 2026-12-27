# Project structure

Status: outline. The rules are not written yet.

## Covers

Folder layout, naming, layers and state management.

## Keep

Already done well in a project. These become rules.

- Portable code lives in a `modules/` folder with a README and no knowledge
  of the app; a thin file wires it in. This is how code is shared between
  projects. (Jiwar)
- One environment switch, set at build time, decides everything that differs.
  (Beeaitch)
- Design tokens for colour, spacing and text styles. (Jiwar app, Beeaitch)
- Platform and window size are separate questions. (Beeaitch)
- Every screen has a URL. (Jiwar app)
- Comments explain why, and name the bug behind a rule. (Jiwar)
- Route, then controller, then model, with shared middleware. (Jiwar API)

## Rule out

Seen in project code. The standard must prevent these.

- A backend that only runs inside a desktop app.
- Business logic in controllers of a thousand lines, with no service layer.
- Pages that call the database or API client directly.
- Models that save themselves.
- Several state styles in one app.
- An unfinished migration that leaves old and new side by side.
- Entry points, packages and files that nothing uses.
- A missing environment setting that defaults to production, or to a
  developer machine.
- Paths to one developer's machine in build files.
- Small helpers rewritten in each file.

## To decide

- Folders by feature or by type.
- The state management style for Flutter.
- The layer names for each stack.
