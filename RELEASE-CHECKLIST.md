# Release Checklist

Use this checklist for every production release. A failed item is a stop condition.

## Prepare

- [ ] Confirm the production version from the authoritative production record.
- [ ] Confirm that its annotated source tag exists and resolves to the expected commit.
- [ ] Confirm that no other pending candidate exists; if one exists, continue that candidate and do not create a new version.
- [ ] Review every non-merge commit after that tag against [Commit rules](COMMITS.md), confirm commits are atomic and contain only changes authorized for this release, and exclude unrelated branch work.
- [ ] Validate Conventional Commit headers and require exactly one valid `Release-Impact` trailer in the final footer block of every reviewed commit; missing, repeated, malformed, or unsupported values block release.
- [ ] Confirm bidirectional consistency between breaking markers (`!` / `BREAKING CHANGE`) and `Release-Impact: major` (except documented `0.x` to `1.0.0` graduation), aggregate the highest declared impact, and reject an empty or all-`none` range unless performing an artifact-reusing prerelease or channel promotion; do not infer impact from commit type.
- [ ] Calculate the exact deterministic SemVer transition per [Versioning rules](VERSIONING.md) and confirm the candidate has no version skips, downgrades, build-metadata-only changes, or arbitrary over-bumps.
- [ ] Confirm that the release branch is clean and the GitHub branch is not ahead or diverged.
- [ ] Prepare release notes and identify any compatibility or migration risks.

## Build and Verify

- [ ] Run the project's complete required checks.
- [ ] Build from the exact commit intended for release.
- [ ] Record and verify the full commit SHA in the artifact manifest.
- [ ] Verify artifact layout, checksums, and required metadata.
- [ ] For stable promotion or no-code-change prerelease channel advancement, confirm matching core version and commit and reuse the exact tested artifacts.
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
- [ ] Transfer immutable release artifacts, manifest, and checksum files to the incoming staging area (allowing up to 3 automatic retries on transient transfer failures) and verify SHA-256 checksums before entering cutover.
- [ ] Confirm scheduled database backups are healthy and run the mandatory non-pruning pre-release backup inside the privileged server-side deployment entry point (see [Database backup and read-only pull](DATABASE-BACKUP.md)); never skip backup.
- [ ] Use the project's approved least-privilege deployment entry point under the shared server-side release lock, re-verifying the explicit production base version inside the lock.
- [ ] Prepare the candidate inside a new immutable release directory with forward-compatible migrations and pre-cutover checks before switching live traffic (see [Hot switch and rollback](HOT-SWITCH.md)).
- [ ] Atomically switch the active version pointer, gracefully reload serving processes, and verify local loopback health, readiness, and active version; confirm automatic revert on failure.
- [ ] If GitHub CD performs deployment, confirm its workflow completes successfully; a failed, cancelled, skipped, pending, or unavailable release-related run blocks release completion.
- [ ] Only after cutover, migrations, and all post-deployment checks succeed, atomically record the candidate as the new `production_version` and confirm by read-back.
- [ ] Keep a failed or incomplete candidate as the sole pending candidate; do not create or mark a later version.
- [ ] If an application rollback is required, switch only the active release directory without running unverified down-migrations or lowering `production_version`; handle data recovery via isolated backup restoration.
- [ ] Record the artifact checksums and deployment outcome.

Production deployment is not authorized by a successful local build alone. When simulating production scenarios, pull database snapshots only through the controlled read-only entry point and restore strictly into an isolated non-production instance. Any emergency infrastructure change follows its separate approved procedure and must not be used to bypass routine release verification.
