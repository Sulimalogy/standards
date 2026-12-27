# Authorization

Status: outline. The rules are not written yet.

## Covers

Roles, permissions, tenant scope, and where each check lives.

## Keep

Already done well in a project. These become rules.

- Checks sit on the router, so a new endpoint is protected by default.
  (Jiwar API)
- Layers run in a fixed order: signed in, tenant scope, role, then the object
  itself. (Jiwar API)
- The server returns what the user may do (`canRate`, `canBook`), so the app
  does not guess. (Jiwar API)
- An item the user may not see answers 404, not 403. (Jiwar API)
- The app treats its own checks as convenience; the server is the real check.
  (Jiwar app)
- A role change reaches the open app live. (Jiwar app)

## Rule out

Seen in project code. The standard must prevent these.

- Tenant scope that continues unscoped when it cannot work out the tenant.
  It must fail closed.
- More than one definition of the same role.
- Raw role strings compared across many files, with no enum or helper.
- Screens for one role with no route guard.
- A record created or updated straight from the request body.
- A write route with no role limit where one is needed.
- No roles at all, where one token grants everything.

## To decide

- Roles only, or roles plus named permissions.
- The shared name for the tenant key.
