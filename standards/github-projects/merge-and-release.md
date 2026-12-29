# Merge and release

## Before acting

Check GitHub live. A session once reported PRs as open because it had not seen
another session's merges.

## Merge

Only work that has passed Testing and Review is merged.

Merging is manual: the owner reviews, then merges or names the PRs to merge.
Only those are merged.

1. Merge in the cloud, into `dev`, smallest first.
2. Rebase each PR onto the latest `dev` first.
3. Where both sides can stand, keep both, and note on each issue which issue it
   conflicted with.
4. Build and run the tests after **each** merge.
5. Never push a merge that does not compile.
6. When two PRs contradict each other in design, stop and ask the owner. For
   example, one opens an endpoint that another, already merged, protects with a
   token.
7. Set the issues to `board:merged` and move the cards. Delete no branches.

**Why:** 18 PRs were once merged in one go and 10 conflicted. Resolving them by
hand without compiling left a conflict marker on `dev` and two different copies
of one function, which broke the build.

## Link PRs to issues

- Every PR body has `Closes <OWNER>/<DOC_REPO>#<N>`.
- Also link the PR to its issue explicitly. `Closes` does not create the link
  when the PR's base is not the repo's default branch.

## Version

From what is in Merged: any major means a major release, otherwise any minor
means minor, otherwise patch. The build number goes up by one. Propose the
number and let the owner confirm it.

## Staging (store test tracks)

Staging means Google Play internal testing and TestFlight.

1. On the owner's word, promote `dev` to `stage`.
2. When the owner asks for the upload, send the build from `stage` to Play
   internal testing and TestFlight (internal only).
3. Set the issues to `board:staging`.
4. Check the release on staging. Fix problems on a feature branch, through `dev`.

## Release (production)

The Released column means production: the production stores.

1. Bump the version on `dev` and promote it through `stage`.
2. Merge `stage` into `main`.
3. Tag `v<version>+<build>` on `main`.
4. When the owner asks for the upload, release to Google Play production.
5. **Do not release to the Apple App Store.** Jiwar has no App Store production
   yet, so iOS stays on TestFlight for now.
6. Set the issues to `board:released`.

## Uploads

- Upload **only** when the owner asks for that upload.
- Upload once per store and track per release. Bundle work into few uploads to
  stay within store limits.
- Builds and uploads run locally through SLM, with the project's own SLM project
  and keys.

## Release board

A `v*` tag should mark the issues of the merged PRs `board:released`. It once
did not trigger, because the workflow was only on the default branch, and had to
be run by hand.

- A tag push runs the copy of the workflow in the tagged commit. Make sure the
  file is on `main` before tagging. This fix has not been tested yet.
- Otherwise run it manually with the tag, first with `dry_run`.

## Check before a release

- A new capability, such as push notifications, can need a new provisioning
  profile. Switching to automatic signing then broke a separate deploy tool's
  iOS build until it was updated.
- New required config files (such as Firebase files) make the server start and
  phone builds fail when missing. Document each required file and give the
  feature a switch to turn it off.
