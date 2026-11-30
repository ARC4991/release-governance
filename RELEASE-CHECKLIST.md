# Release Checklist

Use this checklist for every production release. A failed item is a stop condition.

## Prepare

- [ ] Confirm the production version from the authoritative production record.
- [ ] Confirm that its annotated source tag exists and resolves to the expected commit.
- [ ] Confirm that no other pending candidate exists; if one exists, continue that candidate and do not create a new version.
- [ ] Review every non-merge commit after that tag, confirm only changes authorized for this release are included, and exclude unrelated branch work.
- [ ] Validate commit messages and require exactly one valid `Release-Impact` trailer on every reviewed commit; missing, repeated, malformed, or unsupported values block release.
- [ ] Confirm breaking changes declare `major`, aggregate the highest declared impact, and reject an all-`none` range; do not infer impact from commit type.
- [ ] Calculate the required SemVer bump and confirm the candidate is a valid promotion greater than the production version.
- [ ] Confirm that the release branch is clean and the GitHub branch is not ahead or diverged.
- [ ] Prepare release notes and identify any compatibility or migration risks.

## Build and Verify

- [ ] Run the project's complete required checks.
- [ ] Build from the exact commit intended for release.
- [ ] Record and verify the full commit SHA in the artifact manifest.
- [ ] Verify artifact layout, checksums, and required metadata.
- [ ] For prerelease promotion, confirm matching core version and commit and reuse the exact tested artifacts.
- [ ] Create the immutable annotated version tag and record the production base version, build commit SHA, and artifact SHA-256 values.

## Synchronize

- [ ] Atomically push only the release branch and version tag.
- [ ] Read back the branch tip and tag object from GitHub.
- [ ] Confirm the branch SHA, peeled tag commit, local tag object, and artifact build SHA all agree.
- [ ] Confirm the release commit and version tag are on GitHub and no production release commits remain local-only.
- [ ] Confirm every GitHub CI workflow associated with this release commit or tag has completed successfully.
- [ ] Stop on any push or read-back failure. Do not force-push.

## Deploy

- [ ] Deploy only after every synchronization and artifact check passes.
- [ ] Use the project's approved least-privilege deployment entry point.
- [ ] If GitHub CD performs deployment, confirm its workflow completes successfully; a failed, cancelled, skipped, pending, or unavailable release-related run blocks release completion.
- [ ] Verify health, active version, and required data migrations after deployment.
- [ ] Only after deployment and all post-deployment checks succeed, record the candidate as the new production version.
- [ ] Keep a failed or incomplete candidate as the sole pending candidate; do not create or mark a later version.
- [ ] Record the artifact checksums and deployment outcome.

Production deployment is not authorized by a successful local build alone. Any emergency infrastructure change follows its separate approved procedure and must not be used to bypass routine release verification.
