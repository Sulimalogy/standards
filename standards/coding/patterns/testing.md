# Testing

Status: outline. The rules are not written yet.

## Covers

What each project must test, where tests live, and when they run.

## Keep

Already done well in a project. These become rules.

- Guard tests that scan the source and fail when a house rule is broken.
  (Jiwar app, Beeaitch)
- API tests per role against a real server. (Jiwar)
- A coverage report of endpoints with no test. (Jiwar API)
- Every source file names its test or the reason it has none. (Beeaitch)
- Fake clocks and small interfaces with fakes. (Beeaitch)
- Stable keys on widgets for tests to find. (Jiwar app)

## Rule out

Seen in project code. The standard must prevent these.

- Tests that no pipeline runs.
- A deploy that nothing automatic can block.
- Unit tests kept in the folder that needs a device.
- A known defect written into a test header instead of fixed.
- Template or empty test files.
- Tests that write to a shared database.
- Test accounts with known passwords that could exist in production.

## To decide

- Where API tests live when the app and API are separate repos.
- The minimum that must pass before merge.
