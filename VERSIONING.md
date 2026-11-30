# Versioning Rules

Use Semantic Versioning 2.0.0:

```text
MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]
```

The production version is the latest version with a recorded successful production deployment and acceptance, not merely the latest Git tag. Determine the next version from every non-merge commit after that production version. Do not increment a product version for ordinary edits, commits, or merges.

Before every production release, compare the candidate version with the authoritative production version and verify that it is a valid SemVer promotion justified by the release-relevant commits. The candidate must be greater than the production base under SemVer precedence. Reject unchanged, lower, malformed, or unjustified versions; do not guess or silently rewrite the production base.

## Sequential Production Promotion

A version created before deployment is a pending candidate, not a production version. There may be no more than one pending candidate for a project at a time. If a pending candidate exists, do not create, tag, or mark another version; repair or retry that same candidate.

Only after the pending candidate's production deployment, release-related CD workflow, health checks, and active-version verification all succeed may the project record it as the new production version. A failed, cancelled, incomplete, or unverified deployment leaves the same candidate pending and blocks all later version increments. The next candidate may be created only after that production-version record is updated successfully.

## Commit Messages

Use Conventional Commits:

```text
type(scope): description
```

The scope and description may follow the repository's language convention. Keep the type machine-readable. A `!` after the scope or a `BREAKING CHANGE:` footer marks a breaking change. Independently, every non-merge commit after the production base that is included in a release must contain exactly one `Release-Impact` trailer in its commit body:

```text
Release-Impact: major
```

Allowed values are `major`, `minor`, `patch`, and `none`. The Conventional Commit `type` describes the change category only; it must not be used to infer release intent or SemVer impact. Use `none` for commits that do not require a production release, including documentation, tests, build, CI, style, refactor, and maintenance changes. Missing, repeated, malformed, or unsupported trailers block release; do not guess or silently apply a default based on the commit type.

A breaking change marked by `!` or `BREAKING CHANGE` must explicitly declare `Release-Impact: major`; a missing or lower declaration blocks release. For a range of commits, use the highest declared impact in this order: `major > minor > patch > none`. A range containing only `none` commits is not a production release.

For projects before `1.0.0`, apply the same explicit rule unless the project documents a stricter compatibility policy. A breaking change increments MAJOR; it does not silently become a feature increment.

## Prereleases

Prerelease identifiers such as `alpha`, `beta`, and `rc` are lower precedence than the matching stable version. Within a prerelease series, increment the numeric sequence for a patch-level change. A feature or breaking change advances the appropriate core version and starts the new prerelease series at zero.

Examples:

| Production base | Changes | Candidate |
| --- | --- | --- |
| `0.1.8-beta.32` | `Release-Impact: patch` | `0.1.8-beta.33` |
| `0.1.8-beta.32` | `Release-Impact: minor` | `0.2.0-beta.0` |
| `0.2.0-beta.2` | `Release-Impact: patch` | `0.2.0-beta.3` |
| `0.2.0-beta.2` | `Release-Impact: minor` | `0.3.0-beta.0` |
| `1.4.2-beta.6` | `Release-Impact: major` | `2.0.0-beta.0` |
| `0.1.8` | `Release-Impact: patch` | `0.1.9` |
| `0.1.8` | `Release-Impact: minor` | `0.2.0` |
| `1.4.2` | `Release-Impact: major` | `2.0.0` |

## Prerelease Promotion

A prerelease may become stable only when all of the following are true:

- The stable tag has the same MAJOR.MINOR.PATCH as the accepted prerelease.
- The prerelease and stable tags resolve to the same source commit.
- The exact already-tested application artifacts are reused; do not rebuild them for promotion.
- Only release metadata that must identify the stable version may be promoted. Any application code or artifact change requires a new prerelease and a new verification cycle.

A stable promotion is not permission to change functionality or silently replace an artifact.

## Tags

Use immutable, annotated Git tags named with the exact SemVer, without a `v` prefix if that is the project convention. A tag created before deployment identifies the single pending candidate; it must not by itself advance the production version. Each production-marked tag should record the production base version, full build commit SHA, and SHA-256 of each deployable artifact. It must point to the commit whose artifacts were built. Do not recreate missing historical tags from an assumed version-to-commit mapping.
