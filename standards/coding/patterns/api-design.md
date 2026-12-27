# API design

Status: outline. The rules are not written yet.

## Covers

URL naming, response shape, pagination, versioning and the written contract.

## Keep

Already done well in a project. These become rules.

- All routes sit under a version prefix, `/api/v1`. (Jiwar API)
- A shipped API is never broken: additions change in place, anything else is
  a new version beside the old one. (Jiwar API)
- Every response carries a request id and the API version. (Jiwar API)
- The app keeps every API path in one file and has one client. (Jiwar app)
- Liveness is open; the detailed health check needs sign-in. (Beeaitch)
- A dependency being down answers fast with a machine code. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- More than one response shape in a project, or one endpoint with several.
- Client and server that disagree on the shape, with no test to catch it.
- A hand-written API description that nothing checks against the server.
- Routing by path prefix, where a wrong path still matches.
- A bulk write that reports success when items failed.
- Duplicate endpoints for the same thing.
- Unwrapping the response by hand in every caller.
- No maximum page size.

## To decide

- The one response envelope, for success, lists and errors.
- Page numbers from 0 or 1, or a cursor.
- How the contract is kept true: generated from code, or a contract test.
