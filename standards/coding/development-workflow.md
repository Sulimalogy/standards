# Development process (Jiwar)

The full process from idea to release, for every project to follow. Replace
`<project>` with the project's name. Board, label and issue rules are in
[methodology.md](../github-projects/methodology.md). Where that file differs
from this one, follow the methodology, which holds Jiwar's own rules.

Columns: Idea → Spec → Building → Testing → Review → Merged → Staging → Released (production),
plus a `Version` field.
`board:*` labels on every repo mirror the columns.

Starting a project? Follow
[new-project-checklist.md](../github-projects/new-project-checklist.md), and read
[working-with-the-owner.md](../github-projects/working-with-the-owner.md).

## Nightly run

- Projects run at night, one after another.
- A project runs only if something changed since its last run.
- The owner reviews afterward.

## Branches

| Branch | Use |
| --- | --- |
| `main` | Production |
| `stage` | Staging (deployment only) |
| `dev` | Finished, tested work only |
| `feature/<date>-<feature>` | One feature, with all its platforms |

## The steps

| Step | What happens | Details |
| --- | --- | --- |
| 1. Idea | An issue is filed in the doc repo, then goes onto the board | [issues-and-replies.md](../github-projects/issues-and-replies.md) |
| 2. Spec | The spec is written and open questions are answered | [spec-and-build-flow.md](../github-projects/spec-and-build-flow.md) |
| 3. Building | The builder makes one PR per issue | [spec-and-build-flow.md](../github-projects/spec-and-build-flow.md) |
| 4. Testing | The build is tested on its own, before review and merge | [spec-and-build-flow.md](../github-projects/spec-and-build-flow.md), [web.md](web.md) |
| 5. Review | Screenshots and notes go on the issue, which stays open until fixed | [spec-and-build-flow.md](../github-projects/spec-and-build-flow.md), [web.md](web.md) |
| 6. Merge | Only the PRs the owner names, built and tested after each | [merge-and-release.md](../github-projects/merge-and-release.md) |
| 7. Staging | `dev` is promoted to `stage` and checked on Play internal testing and TestFlight | [merge-and-release.md](../github-projects/merge-and-release.md) |
| 8. Release (production) | Version, tag and production stores (not the App Store yet), only the uploads asked for | [merge-and-release.md](../github-projects/merge-and-release.md) |

## Where things run

- Development, tests and review builds run in the cloud.
- Only the store release runs locally (see merge and release).
- Review builds use mock data.

## App setup

- One app ID for all platforms.
- A single build flag (an environment define) sets the dev badge, icon and name.
  The badge never shows on a production build.

## Shared features

A feature that projects share, such as notifications, is defined once in a
shared document, and every project follows it.

## Hard rules

- Project repos are private.
- Build files never go in a repo.
- No GitHub Actions for builds. Cloud sessions do the development work; release
  builds and uploads run locally (see merge and release).
- Issue text describes only the technical issue.

## Open points

- Linked screenshots in a private repo may show only as links, not inline. This
  has not been checked here.
- The fix for the release board not triggering on a tag has not been tested.
