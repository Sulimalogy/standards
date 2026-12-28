# Icon design

Status: draft. Not yet agreed by the owner.

## Quick brief

Paste this into any session or prompt that builds a screen.

```text
Icons: follow the icon standard.
- Set: Material Icons only. No other icon pack, no emoji, no pictures as icons.
- Style: outlined by default. Filled only for the selected or active state.
  Never rounded or sharp.
- Size: 16 inline with small text, 20 in buttons, fields and list rows,
  24 in bars and navigation, 48 for empty states. No other sizes.
- Colour: from the theme, never a hard-coded colour. An icon matches the text
  beside it. Colour alone never carries the meaning.
- Meaning: one icon per meaning across the app, taken from the app's icon
  catalogue file. Add to the catalogue before using a new icon.
- Direction: icons that point (back, forward, send, chevrons) flip in Arabic.
- Access: an icon-only button has a tooltip and a tap area of at least 48.
  An icon beside its label is decorative.
```

## Rules

### Set and style

- Every app must use one icon set: Material Icons, which ships with Flutter.
- The default style is outlined (`Icons.name_outlined`). Where an icon has no
  outlined version, use the plain one.
- Filled is used only to show that an item is selected, such as the current
  tab or a liked post. The same icon is outlined when not selected.
- Rounded, sharp and two-tone styles must not be used.
- A custom icon is allowed only when the set has nothing for the meaning. It
  must be an SVG on a 24 grid with a 2 px stroke, round ends and one colour,
  so it sits beside the set without standing out.

### Size

| Token | Size | Use |
| --- | --- | --- |
| `xs` | 16 | Inline with small text, chips, table cells |
| `sm` | 20 | Buttons, form fields, list rows |
| `md` | 24 | App bar, navigation, standalone icon buttons |
| `xl` | 48 | Empty states and full-page messages |

- Sizes must come from these tokens, defined once beside the spacing tokens.
- An icon in a tinted container uses the app's one shared container widget.

### Colour

- Icon colour must come from the theme.
- An icon beside text takes the text's colour.
- Status icons use the status colours: success, info, warning, error.
- A disabled icon uses the theme's disabled colour, not a lower opacity set
  by hand.

### One icon per meaning

- Each app has one catalogue file that names its icons by meaning, such as
  `AppIcons.delete` and `AppIcons.maintenance`. Screens use the catalogue, not
  `Icons.` directly.
- The same meaning uses the same icon everywhere. The same icon is never
  used for two meanings.
- These meanings are fixed across all projects:

| Meaning | Icon |
| --- | --- |
| Add | `add` |
| Edit | `edit_outlined` |
| Delete | `delete_outlined` |
| Search | `search` |
| Filter | `filter_list` |
| Settings | `settings_outlined` |
| Notifications | `notifications_outlined` |
| Close | `close` |
| More actions | `more_vert` |
| Back | `chevron_left` |
| Success | `check_circle_outlined` |
| Info | `info_outlined` |
| Warning | `warning_amber_outlined` |
| Error | `error_outline` |

### Direction

- Icons that show direction or movement must mirror in Arabic: back,
  forward, chevrons, send, reply, undo.
- Icons that do not show direction must not mirror: search, check, clock,
  media play, brand marks.

### Access

- An icon-only button must have a tooltip, which also serves as its label for
  screen readers.
- Its tap area must be at least 48 x 48, whatever the icon size.
- An icon next to its own text label is marked decorative.
- An action that is not obvious from its icon must show a text label.

### App icon

- One master image per app: 1024 x 1024, square, no transparency, no text.
- The mark sits inside the centre two thirds, so no platform's mask cuts it.
- All platform sizes are generated from the master by one tool. Nobody
  exports sizes by hand.
- A dev build must be visibly different from production, with a badge or a
  different background.

## Seen in the projects

Both apps already use Material Icons only. These are the gaps:

- Outlined, plain and rounded versions of the same icon are mixed.
- About twelve different icon sizes are in use, set by hand per screen.
- No icon catalogue, so screens pick icons directly.

## To decide

- Outlined as the default. It is already the most used style.
- Whether to move to Material Symbols, which has outlined versions of every
  icon and adjustable weight.
