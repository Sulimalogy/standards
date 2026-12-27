# Deployment

Status: draft. The rules are general best practice. "Keep" and "Rule out" at
the end come from the project code and are not yet merged into the rules.

Branch rules belong to the development process standard. This file covers how
code reaches a server.

## Rules

- Deployment must be one automated command or pipeline run. Nobody edits code
  on a server.
- Build once, and deploy that same build to every environment. Environments
  differ only by configuration.
- Configuration and secrets must come from the environment or a secret store.
  They are never committed. Every repo has a `.env.example` listing each
  variable with no real values.
- Each project has at least two environments: staging and production. Staging
  must match production in versions and services.
- The pipeline must run lint, tests and build before deploying. A failure
  stops the deploy.
- Dependencies must be locked with a committed lockfile, and installed from it.

## Releases

- Deploys must cause no downtime: start the new version, check its health,
  then switch traffic.
- Every app must expose a health endpoint that checks its database and other
  required services.
- Rollback must be one step to the previous build, and tested at least once
  per project.
- Every release has a version tag and a changelog entry.

## Database changes on deploy

- Migrations run automatically as a deploy step, before traffic switches.
- A migration must work with both the old and new code. To remove or rename a
  column: add the new one, deploy code that uses it, then remove the old one
  in a later release.
- Back up the database before any migration that changes or removes data.

## After deploy

- Errors must be reported to an error tracker, tagged with the release
  version.
- Logs must be structured, go to one central place, and hold no secrets or
  personal data.
- Uptime and the health endpoint must be monitored with alerts.
- Backups must be automatic, kept off the server, and restored as a test on a
  schedule.

## Keep

Already done well in a project. These become rules.

- Configuration fails at start if anything required is missing. (Jiwar API)
- A health endpoint and an info endpoint with commit and version.
  (Jiwar API)
- Migrations run before the server accepts requests. (Jiwar API)
- The image runs as a non-root user and is tagged with the commit.
  (Jiwar API)
- The deploy webhook is signed. (Jiwar API)
- Store uploads are opt-in, and a release build fails without real signing.
  (Jiwar app, Beeaitch)
- The server sets the minimum app version and maintenance mode. (Jiwar)
- Runbooks separate manual steps from automated ones. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- Stopping the old version before the new one is healthy.
- Deploying a branch tag that can move, instead of the commit.
- Two deploy methods for one project.
- No database backup job.
- No pipeline that runs tests.
- An out-of-date `.env.example`.
- No handling of the stop signal, so requests are cut off.
