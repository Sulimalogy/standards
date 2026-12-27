# Forms and validation

Status: outline. The rules are not written yet.

## Covers

Where rules live, how errors are shown, and shared form parts.

## Keep

Already done well in a project. These become rules.

- One validation middleware; the rules sit beside the route. (Jiwar API)
- Update routes accept a fixed list of fields. (Jiwar API)
- Shared input widgets: phone, date and time, confirm by typing.
  (Jiwar app)
- The submit button is disabled while the request runs. (Beeaitch)
- Validation messages are translated. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- A write route with no rules, or with validation called on an empty list.
- The same list of allowed values written in three places.
- Unknown fields accepted silently.
- No shared validators in the app, so "required" and email are copied per
  form.
- Server field errors shown as one general message, not beside the field.
- Saving on every keystroke before validating.
- Form packages installed and never used.

## To decide

- One source for allowed values that both API and app read.
- The validation library for each stack.
