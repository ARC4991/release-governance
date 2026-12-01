# Commit Rules

Every non-merge commit on a release branch must be atomic, reviewable, and machine-checkable. Commit history is the authoritative record for calculating version bumps and release notes; commit standards are enforced when commits are created, not reconstructed at release time.

## Commit Hygiene and Atomicity

- Keep one logical change per commit. Do not bundle unrelated edits or mix distinct `Release-Impact` levels in a single commit when they can be reviewed or reverted independently.
- Separate formatting, documentation, and behavior-preserving refactoring from functional changes (features, bug fixes, or breaking changes).
- Keep every commit on a release branch self-contained. Do not commit broken intermediate states, generated build artifacts, local temporary files, or secrets.
- Write a concise subject stating what changed. Include a body explaining why the change is needed, along with any operational, compatibility, or migration impact, whenever the subject alone is not self-evident—especially for `minor`, `major`, and `revert` commits.

## Message Format

Use Conventional Commits 1.0.0 with a mandatory `Release-Impact` Git trailer:

```text
type[(scope)][!]: description

[optional body]

[optional BREAKING CHANGE: <incompatibility and migration notes>]
Release-Impact: major|minor|patch|none
```

Format requirements:

- `type` must be lowercase ASCII and machine-readable.
- `scope` is optional unless a project requires it. `scope` and `description` may follow the repository's language convention. Keep `description` concise and without a trailing period.
- Place `Release-Impact` in the final Git trailer block, separated from the subject or body by a blank line.
- Use the exact key `Release-Impact:` followed by one lowercase value (`major`, `minor`, `patch`, or `none`) with no trailing commentary or punctuation.
- Every non-merge commit must contain exactly one `Release-Impact` trailer. Missing, repeated, malformed, or unsupported trailers block release; never guess or silently apply a default.

## Allowed Types

The Conventional Commit `type` describes the change category only. It must never be used to infer release intent or calculate a SemVer increment.

| Type | Change category |
| --- | --- |
| `feat` | New user-facing capability or API addition |
| `fix` | Bug fix or behavioral defect correction |
| `perf` | Performance or resource-efficiency improvement |
| `refactor` | Internal code restructuring without intended behavior change |
| `revert` | Reversal of a previous commit |
| `docs` | Documentation-only change |
| `test` | Test additions, fixes, or test harness updates |
| `build` | Build system, packaging, or dependency configuration |
| `ci` | CI/CD pipeline or automation configuration |
| `style` | Formatting, whitespace, or lint-only adjustment |
| `chore` | Routine repository maintenance or tooling |

## Release-Impact Classification

Declare `Release-Impact` based on the commit's effect on shipped production behavior and consumer contracts:

| Value | When to use |
| --- | --- |
| `major` | Breaking change to a public API, CLI, configuration schema, wire/storage format, or supported runtime contract that requires consumer or operator action; or an explicit `0.x` to `1.0.0` stability graduation (see [Versioning rules](VERSIONING.md)). |
| `minor` | Backward-compatible new user-facing capability, API, endpoint, configuration option, or deprecation notice without removal. |
| `patch` | Backward-compatible bug fix, security fix, production performance fix, or runtime/dependency update that changes shipped production behavior or artifacts without adding features or breaking compatibility. |
| `none` | Change with no runtime or deliverable effect on production behavior, including documentation, tests, CI, build/dev tooling, formatting, governance files, or strictly behavior-preserving internal refactors that do not justify a production release on their own. |

When a single commit unavoidably combines multiple effects, declare the highest applicable impact (`major > minor > patch > none`). Never under-declare impact to avoid a version bump.

## Breaking Changes

Breaking markers and `Release-Impact: major` must be bidirectionally consistent:

- Any commit marked with `!` before `:` (for example, `feat(api)!: ...`) or containing a `BREAKING CHANGE:` / `BREAKING-CHANGE:` footer must declare `Release-Impact: major`. A missing or lower declaration blocks release.
- Conversely, any commit declaring `Release-Impact: major` must include `!` and/or a `BREAKING CHANGE:` (or `BREAKING-CHANGE:`) footer explaining the incompatibility and migration path.
- **Sole exception**: An explicit `0.x` to `1.0.0` first-stable graduation with no breaking change may declare `Release-Impact: major` without a breaking marker, provided the production base is `0.x` and the commit body explicitly records the `1.0.0` stability graduation rationale.

## Reverts, Squashes, and Merges

- **Revert commits**: Use the `revert` type, cite the reverted commit SHA in the body, and set `Release-Impact` according to the effect relative to the current production base:
  - Reverting a change already deployed to production requires `patch` if backward-compatible, or `major` (with breaking markers) if it removes or breaks a shipped contract.
  - Reverting an unreleased commit within the same release range does not automatically erase the earlier commit's declared impact during range aggregation. Either drop/squash the cancelled pair before publishing the release branch, or ensure the remaining commit range accurately reflects the intended release impact.
- **Squash commits**: A squash-merged commit is a non-merge commit on the release branch. It must obey the full message format, declare a single `Release-Impact` equal to the highest impact among the squashed commits, and preserve breaking markers if any squashed commit was breaking.
- **Merge commits**: True merge commits are excluded from the `Release-Impact` requirement because their constituent non-merge commits are validated individually. Merge commits must not introduce hidden manual changes beyond conflict resolution.
