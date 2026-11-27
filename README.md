# Release Governance

A reusable release policy for projects that use Semantic Versioning, Conventional Commits, and GitHub.

The policy separates ordinary development from production releases. Versions are derived from the changes since the last production tag. A release is not deployable until its source branch and annotated tag are synchronized to GitHub and the artifact build identity and checksums are verified.

Only the release branch and version tag are pushed to GitHub. Deployable artifact files stay in the project's approved artifact channel; their commit identity and checksums are recorded in the annotated tag.

## Documents

- [Versioning rules](VERSIONING.md)
- [GitHub synchronization](GITHUB-SYNC.md)
- [Release checklist](RELEASE-CHECKLIST.md)

## Scope

These documents define process and verification requirements, not a specific CI provider, deployment platform, branch strategy, or application architecture. Projects should implement the gates in their single documented production release entry point.

Emergency infrastructure operations remain separate, controlled procedures. They do not replace the normal release gate.
