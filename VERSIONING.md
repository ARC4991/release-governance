# Versioning Rules

Use Semantic Versioning 2.0.0:

```text
MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]
```

Build metadata (`+BUILD`) carries no precedence in SemVer 2.0.0 and must never be used to differentiate or advance a release version.

The production version is the latest version with a recorded successful production deployment and acceptance, not merely the latest Git tag. Determine the next version from every non-merge commit after that production version's source tag (see [Commit rules](COMMITS.md)). Do not increment a product version for ordinary edits, commits, or merges.

## Initial Release

For a project with no prior accepted production version, initialize the production line at `0.1.0` (or `0.1.0-<channel>.0` when starting on a prerelease channel), or at `1.0.0` (or `1.0.0-<channel>.0`) when launching directly with a stable public contract. Once the first production version is accepted, every subsequent candidate must follow the deterministic promotion rules below.

## Deterministic Version Promotion

Before every production release, compare the candidate version with the authoritative production base and verify that it matches the exact SemVer transition justified by the release range:

- Validate every non-merge commit after the production base tag against [Commit rules](COMMITS.md) and aggregate the highest declared `Release-Impact` in order: `major > minor > patch > none`.
- Reject a release range containing zero commits or only `Release-Impact: none` commits, except for an artifact-reusing prerelease promotion or prerelease channel advancement with no code changes.
- Require an **exact** deterministic transition. The candidate must be strictly greater than the production base under SemVer precedence and equal to the exact next version defined by the transition rules below.
- Reject unchanged, lower, malformed, reused, skipped (for example, `1.2.3` to `1.2.5`), or arbitrarily over-bumped (for example, `1.2.3` to `1.3.0` when the highest impact is `patch`) versions. Do not guess, infer impact from commit type, or silently rewrite the production base.

## Stable Version Transitions

From a stable production base `X.Y.Z`:

| Highest `Release-Impact` | Next stable version | Next prerelease version |
| --- | --- | --- |
| `patch` | `X.Y.(Z+1)` | `X.Y.(Z+1)-<channel>.0` |
| `minor` | `X.(Y+1).0` | `X.(Y+1).0-<channel>.0` |
| `major` | `(X+1).0.0` | `(X+1).0.0-<channel>.0` |

### Pre-1.0.0 (`0.Y.Z`) and Graduation to `1.0.0`

For projects before `1.0.0`, apply the same explicit transition rules unless the project documents a stricter compatibility exception:

- `Release-Impact: patch` advances `0.Y.Z` to `0.Y.(Z+1)`.
- `Release-Impact: minor` advances `0.Y.Z` to `0.(Y+1).0`.
- `Release-Impact: major` advances `0.Y.Z` to `1.0.0` (or `1.0.0-<channel>.0`); a breaking change does not silently downgrade to a `MINOR` bump.
- **First-stable graduation (`0.x` to `1.0.0`)**: When a `0.x` product graduates to `1.0.0` because its public contract has stabilized—even without breaking changes—the graduation must be declared explicitly as `Release-Impact: major` with the graduation rationale documented in the commit body and release notes.

## Prerelease Series and Channel Progression

Supported prerelease channels follow strict ascending precedence:

```text
alpha < beta < rc < stable
```

Each prerelease uses a dot-separated non-negative integer sequence `<channel>.<N>` starting at `0` (for example, `beta.0`, `beta.1`). Moving backward across channels (for example, `rc` to `beta`) on the same core version is forbidden.

From a prerelease production base `X.Y.Z-<channel>.N`:

- **Continuing on the same channel**:
  - `Release-Impact: patch` increments the numeric sequence: `X.Y.Z-<channel>.(N+1)`.
  - `Release-Impact: minor` advances the minor core version and resets the sequence: `X.(Y+1).0-<channel>.0`.
  - `Release-Impact: major` advances the major core version and resets the sequence: `(X+1).0.0-<channel>.0`.
- **Advancing to a higher prerelease channel (`alpha` to `beta`, `beta` to `rc`) without code changes**:
  - Follows the same commit-identity and artifact-reuse rules as stable promotion: keep `X.Y.Z`, start the higher channel at `.0` (for example, `1.2.0-beta.4` to `1.2.0-rc.0`), resolve to the exact same source commit, and reuse the exact already-tested artifacts.
- **Advancing to a higher prerelease channel with code changes**:
  - Compute the target core version from the commits' highest `Release-Impact` first (`patch` keeps `X.Y.Z-<next-channel>.0`; `minor` moves to `X.(Y+1).0-<next-channel>.0`; `major` moves to `(X+1).0.0-<next-channel>.0`) and run a full build and verification cycle.

### Examples

| Production base | Transition input | Candidate |
| --- | --- | --- |
| `0.1.8-beta.32` | `Release-Impact: patch` | `0.1.8-beta.33` |
| `0.1.8-beta.32` | `Release-Impact: minor` | `0.2.0-beta.0` |
| `0.2.0-beta.2` | `Release-Impact: patch` | `0.2.0-beta.3` |
| `0.2.0-beta.2` | `Release-Impact: minor` | `0.3.0-beta.0` |
| `0.3.0-beta.1` | Channel advance to `rc` (no code change) | `0.3.0-rc.0` |
| `0.3.0-rc.0` | Stable promotion (no code change) | `0.3.0` |
| `0.3.0` | `Release-Impact: major` (breaking or `1.0.0` graduation) | `1.0.0` |
| `1.4.2-beta.6` | `Release-Impact: major` | `2.0.0-beta.0` |
| `0.1.8` | `Release-Impact: patch` | `0.1.9` |
| `0.1.8` | `Release-Impact: minor` | `0.2.0` |
| `1.4.2` | `Release-Impact: minor` (entering `beta`) | `1.5.0-beta.0` |
| `1.4.2` | `Release-Impact: major` | `2.0.0` |

## Prerelease Promotion to Stable

A prerelease may become stable only when all of the following are true:

- The stable tag has the same `MAJOR.MINOR.PATCH` as the accepted prerelease.
- The prerelease and stable tags resolve to the same source commit.
- The exact already-tested application artifacts are reused; do not rebuild them for promotion.
- Only release metadata that must identify the stable version may be promoted. Any application code or artifact change requires a new prerelease and a new verification cycle.

A stable promotion is not permission to change functionality or silently replace an artifact. The same artifact-reuse rule applies when advancing between prerelease channels (such as `alpha` to `beta` or `beta` to `rc`) without code changes.

## Sequential Production Promotion

A version created before deployment is a pending candidate, not a production version. There may be no more than one pending candidate for a project at a time. If a pending candidate exists, do not create, tag, or mark another version; repair or retry that same candidate.

Only after the pending candidate's production deployment, release-related CD workflow, health checks, and active-version verification all succeed may the project record it as the new production version. A failed, cancelled, incomplete, or unverified deployment leaves the same candidate pending and blocks all later version increments. The next candidate may be created only after that production-version record is updated successfully.

Rolling back a production service changes only the active running version and never lowers the authoritative `production_version` (see [Hot switch and rollback](HOT-SWITCH.md)). Subsequent candidates always advance monotonically from `production_version`, never from a rolled-back older active version.

## Tags

Use immutable, annotated Git tags named with the exact SemVer, without a `v` prefix if that is the project convention. A tag created before deployment identifies the single pending candidate; it must not by itself advance the production version. Each production-marked tag should record the production base version, full build commit SHA, and SHA-256 of each deployable artifact. It must point to the commit whose artifacts were built. Do not recreate missing historical tags from an assumed version-to-commit mapping.
