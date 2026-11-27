# GitHub Synchronization

GitHub synchronization is a release gate, not a post-release convenience. A deployment must stop unless the release branch, annotated version tag, and artifact build identity all agree on the same source commit.

The synchronization scope is the release branch and immutable version tag only. Binary artifacts stay in the project's approved artifact channel; the tag records their checksums so the exact files can be verified before deployment.

## Before Building

1. Require a clean worktree, including staged, unstaged, and untracked files.
2. Resolve the exact release branch and production base tag.
3. Fetch the release branch from GitHub and verify that the remote tip is an ancestor of the local release commit.
4. Stop if GitHub is ahead, histories have diverged, the base cannot be verified, or the release branch is ambiguous.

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
- The artifact manifest's build SHA equals that same release commit.
- The artifact checksums match the files that will be deployed.
- The artifact checksums recorded in the annotated tag match the artifact manifest.

A missing ref, unexpected SHA, read-back error, or checksum mismatch blocks deployment. Do not retry with a force push or deploy from local state. Diagnose and restart the release procedure from a verified state.

## Required Guarantee

The single formal production release entry point must order operations as follows:

```text
clean worktree -> remote ancestry check -> build -> tag -> atomic push
-> GitHub read-back and artifact verification -> deployment
```

Lower-level deployment commands should not be presented as normal release procedures. Emergency server administration remains controlled and separately audited.
