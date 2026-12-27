# Lists

Status: outline. The rules are not written yet.

## Covers

Search, filter, sort, pagination, refresh, and the empty, loading and error
states.

## Keep

Already done well in a project. These become rules.

- One shared table for typed columns, filters, sort, server paging and a phone
  layout. (Beeaitch)
- A filter object that feeds the data provider. (Beeaitch)
- "Load more" keeps the loaded rows when the next page fails. (Jiwar app)
- Tabs and filters live in the URL. (Jiwar app)
- Search waits about 350 ms after typing stops. (Jiwar app)
- A count and its list use the same filter, so they always match.
  (Jiwar API)
- Sort columns come from an allowlist. (Beeaitch)
- The page and the total come from one query. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- Two pagination systems in one app.
- A list with no limit, or a fixed cap that hides rows silently.
- Sorting by any field the client names.
- No tie-breaker in the sort, so rows repeat or go missing between pages.
- The page length shown as the total.
- A query started inside the widget's build.
- A pull-to-refresh spinner that does not wait for the data.
- A search that names a field that does not exist.

## To decide

- Page size and maximum.
- Offset or cursor paging.
- Skeleton or spinner for loading.
