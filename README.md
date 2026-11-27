# Release Governance

A reusable release policy for projects that use Semantic Versioning, Conventional Commits, and GitHub.

The policy separates ordinary development from production releases. Versions are derived from the changes since the last production tag, and a release is not deployable until its source, tag, and built artifacts have been synchronized to GitHub and verified.

## Documents

- [Versioning rules](VERSIONING.md)
- [GitHub synchronization](GITHUB-SYNC.md)
- [Release checklist](RELEASE-CHECKLIST.md)

## Scope

These documents define process and verification requirements, not a specific CI provider, deployment platform, branch strategy, or application architecture. Projects should implement the gates in their single documented production release entry point.

Emergency infrastructure operations remain separate, controlled procedures. They do not replace the normal release gate.
