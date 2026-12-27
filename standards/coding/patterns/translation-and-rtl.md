# Translation and RTL

Status: outline. The rules are not written yet.

## Covers

Arabic and English text, direction, digits, dates and numbers.

## Keep

Already done well in a project. These become rules.

- Every key exists in both languages, and a test fails when one is missing.
  (Jiwar app, Beeaitch)
- Western digits everywhere, with a test that scans the source for others.
  (Jiwar app)
- Arabic and Persian digits in input are converted to 0-9 on the server.
  (Jiwar API)
- Content in two languages is stored as two fields, and the server fills the
  plain field from the request language. (Jiwar API)
- The app sends its language in a header. (Jiwar app)
- Phone numbers always read left to right. (Jiwar app)
- A missing translation falls back to the other language, then the key.
  (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- Text written in code instead of a translation key.
- Formatted dates or text stored in state, so they stay in the old language
  after a switch.
- Left and right used in layout instead of start and end.
- API messages returned in one language only.
- Times sent without a zone, or shown without converting to local time.
- System permission texts in one language only.

## To decide

- Which language is the template.
- The translation file format for every project.
- Number and currency format.
