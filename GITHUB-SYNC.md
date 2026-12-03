# GitHub Synchronization

GitHub synchronization is a release gate, not a post-release convenience. A deployment must stop unless the release branch, annotated version tag, and artifact build identity all agree on the same source commit.

The synchronization scope is the release branch and immutable version tag only. Binary artifacts stay in the project's approved artifact channel; the tag records their checksums so the exact files can be verified before deployment.

The version tag synchronized before deployment is a pending candidate. It is not a production-version mark. A project must have zero or one pending candidate, never multiple candidates awaiting production deployment.

## Before Building

1. Require a clean worktree, including staged, unstaged, and untracked files.
2. Resolve the exact release branch and production base tag.
3. Fetch the release branch from GitHub and verify that the remote tip is an ancestor of the local release commit.
4. Stop if GitHub is ahead, histories have diverged, the base cannot be verified, or the release branch is ambiguous.
5. Review the exact non-merge commit range after the production base, verify each commit against [Commit rules](COMMITS.md), confirm the candidate contains only changes authorized for this release, exclude unrelated branch work, and do not deploy from local-only commits.
6. Require valid Conventional Commit headers and exactly one valid `Release-Impact: major|minor|patch|none` trailer in the final footer block of every non-merge commit after the production base. Missing, repeated, malformed, or unsupported values block the release; do not infer impact from the Conventional Commit type.
7. Confirm bidirectional consistency between breaking markers (`!` / `BREAKING CHANGE:` / `BREAKING-CHANGE:`) and `Release-Impact: major` (allowing an unmarked `major` only for a documented `0.x` to `1.0.0` graduation), aggregate the highest impact across the release range, verify the candidate matches the exact deterministic SemVer promotion in [Versioning rules](VERSIONING.md), and reject an empty or all-`none` range unless performing an artifact-reusing prerelease or channel promotion.
8. Confirm that no other pending candidate exists. If one exists, stop and continue that candidate instead of creating or tagging a new version.

Do not include unrelated local branches in synchronization.

## Build and Push

1. Build artifacts from the exact commit that will be tagged.
2. Record the full source commit SHA in the artifact manifest.
3. Create an immutable annotated SemVer tag at that commit, including the production base version, full build commit SHA, and artifact SHA-256 values.
4. Push only the release branch and version tag in one atomic Git push. Never force-push a release.
5. Treat any push error, including a server that does not support atomic pushes, as a failed release.

## Read-Back Verification

Query GitHub after the push and verify all of the following:

- The named branch points to the local release commit.
- The remote tag is annotated, its tag object matches the local tag object, and its peeled commit is the release commit.
- The release commit and version tag are present on GitHub, and the local release branch has no commits ahead of or diverged from its GitHub branch.
- The artifact manifest's build SHA equals that same release commit.
- The artifact checksums match the files that will be deployed.
- The artifact checksums recorded in the annotated tag match the artifact manifest.

A missing ref, unexpected SHA, read-back error, or checksum mismatch blocks deployment. Do not retry with a force push or deploy from local state. Diagnose and restart the release procedure from a verified state.

## GitHub CI/CD Gate

Before deployment, inspect GitHub Actions for the exact release commit and version tag. Every CI workflow associated with this release must have completed successfully. A failed, cancelled, skipped, pending, or unavailable release-related run blocks deployment; do not treat a local build or a green run for a different commit as a substitute.

If a GitHub CD workflow performs the production deployment, its successful completion is a post-deployment release gate. The release is not complete until that workflow succeeds and the deployed health and active-version checks pass. If a project has separate pre-deployment and deployment workflows, all release-related pre-deployment checks must pass before deployment, and the deployment workflow must pass afterward. Each project must identify the GitHub workflows associated with its production release in its formal release entry point.

## Production Version Marking

Do not mark a candidate as the production version before production deployment succeeds. After deployment, require pre-release backup completion, atomic hot switch, deployment-related CD success, loopback health checks, and active-version verification, then atomically record the candidate as the new production version (see [Hot switch and rollback](HOT-SWITCH.md) and [Database backup and read-only pull](DATABASE-BACKUP.md)). A failed or incomplete release keeps the same candidate pending and blocks creation or marking of any later version. Rolling back the active version never lowers the recorded `production_version`.

## Required Guarantee

The single formal production release entry point must order operations as follows:

```text
clean worktree, valid version promotion, and no other pending candidate
-> remote ancestry check -> build -> candidate tag -> server release lock & atomic push
-> GitHub read-back, artifact verification, and release-related CI success
-> mandatory pre-release backup -> immutable release prep & forward-compatible migrations
-> atomic hot switch, graceful reload, CD success, and loopback health/version verification
-> production-version marking (or automatic revert on failure) -> next candidate becomes eligible
```

Lower-level deployment commands should not be presented as normal release procedures. Emergency server administration remains controlled and separately audited.
