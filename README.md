# Release Governance

A reusable release policy for projects that use Semantic Versioning, Conventional Commits, GitHub, and GitHub Actions release checks.

The policy separates ordinary development from production releases. Versions are derived deterministically from the changes since the last successfully accepted production version and must match the exact SemVer transition justified by those changes. Every non-merge commit in that release range must follow Conventional Commits, maintain bidirectional consistency between breaking markers and `Release-Impact: major` (except documented `0.x` to `1.0.0` graduation), and explicitly declare one `Release-Impact` trailer in its footer block; a missing or invalid declaration blocks release, and commit type never supplies a default impact. A release is not deployable until its source branch and annotated candidate tag are synchronized to GitHub, the artifact build identity and checksums are verified, and all GitHub CI workflows associated with the release have succeeded. Production cutover requires mandatory non-pruning pre-release database backups alongside scheduled backups, immutable release directories, atomic hot switching with automatic revert on health-check failure, and controlled read-only database snapshot pulls for isolated production-scenario simulation. If GitHub CD performs deployment, that workflow must also succeed before the candidate can be marked as production. Only zero or one pending candidate is allowed, and the next version cannot be created until the current candidate is successfully deployed and marked.

Only the release branch and version tag are pushed to GitHub. Deployable artifact files stay in the project's approved artifact channel; their commit identity and checksums are recorded in the annotated tag.

## Documents

- [Commit rules](COMMITS.md)
- [Versioning rules](VERSIONING.md)
- [GitHub synchronization](GITHUB-SYNC.md)
- [Hot switch and rollback](HOT-SWITCH.md)
- [Database backup and read-only pull](DATABASE-BACKUP.md)
- [Release checklist](RELEASE-CHECKLIST.md)

## Scope

These documents define process and verification requirements, not a specific GitHub Actions workflow design, deployment platform, branch strategy, or application architecture. Projects should identify their release-related workflows and implement these gates in their single documented production release entry point.

Emergency infrastructure operations remain separate, controlled procedures. They do not replace the normal release gate.
