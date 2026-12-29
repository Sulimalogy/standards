# Set up a new project from zero

Replace `<OWNER>`, `<PROJECT>` and `<BOARD_NUMBER>`. Work in this order.

## Repos

- [ ] Create the repos, including a doc repo. All are private unless the owner
      says otherwise.
- [ ] Branches: `main` (production), `stage` (staging, deployment only) and
      `dev`.
- [ ] In every repo, gitignore the places secrets and builds could land:

```gitignore
secrets/
keys/
deploy/
*.jks
*.keystore
*.p8
*.p12
*.mobileprovision
key.properties
*service-account*.json
.env
build/
```

Firebase service files (`google-services.json`, `GoogleService-Info.plist`) stay
out too.

## Board

- [ ] Create one private board named after the project.
- [ ] `Status` columns: Idea → Spec → Building → Testing → Review → Merged → Staging → Released (production).
- [ ] Fields: Version (single select), Priority, dates, Platform, Area, Kind.
- [ ] Link all the project's repos.

## Labels, secrets, workflows

- [ ] Create the labels in every repo (command below).
- [ ] Add the repo secrets: see [tokens-and-secrets.md](tokens-and-secrets.md).
- [ ] Put [board-sync.yml](templates/board-sync.yml) straight on each repo's
      default branch, then test it. Other workflows are optional.

```bash
for l in board:idea board:spec board:building board:testing board:review board:merged \
         board:staging board:released spec:todo spec:written spec:questions spec:answered \
         type:major type:minor type:patch; do
  gh label create "$l" -R <OWNER>/<REPO> || true
done
```

## Sessions and routines

Tag every session with its project.

| Session | Job | Cadence |
| --- | --- | --- |
| Idea | Brainstorms with the owner, files issues, adds them to Idea | When the owner wants |
| Doc session | Writes specs | When an issue is ready |
| Builder, `<PROJECT>-Builder-Main` | Builds specified issues | A routine, hourly |

Across projects, night runs go one project after another, and only for projects
that changed since their last run.

## Before the first release

- [ ] The project has its own store keys and service accounts.
- [ ] The Android keystore is backed up.
- [ ] Signing covers every capability the app uses.
