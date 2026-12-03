# Hot Switch and Rollback

Production deployments must replace running application versions without interrupting live traffic, while guaranteeing safe automatic recovery if post-switch checks fail.

## Immutable Release Layout and State Separation

Organize production deployments into strictly separated immutable releases and persistent runtime state:

```text
<deploy-root>/
├── current -> releases/<version>
├── releases/<version>/
└── shared/
```

- Every deployed SemVer candidate gets its own immutable directory under `releases/<version>/`. Refuse to overwrite an existing release directory.
- Keep environment configuration, secrets, persistent storage, and authoritative release state (such as `release-state.json` and `release-candidate.json`) in `shared/` or dedicated privileged paths outside the artifact archive. New releases inherit runtime configuration and storage; deployment artifacts must never overwrite production secrets or persistent data.
- Routine deployment and rollback flows must never delete historical release directories or database backups. Cleanup of old releases is a separate controlled maintenance procedure.

## Least-Privilege Deployment Boundary and Shared Lock

Separate artifact upload from privileged release execution and serialize all state-changing release operations:

- Grant the routine deployment account only write access to an isolated incoming staging directory and allowlisted invocation of fixed server-side entry points (for example, `apply`, `rollback`, `list`, and `publish-lock`).
- Keep server-side release executables, release directories, `shared/` state, production secrets, and database backups owned by the privileged system account so the deployment account cannot modify scripts, read secrets, or upload arbitrary shell code to execute remotely.
- Copy uploaded manifests and artifacts into a privileged snapshot directory before validating version identity, SHA-256 checksums, archive entry paths, and disallowed special files.
- Serialize candidate reservation, deployment cutover, and rollback behind one shared server-side exclusive lock. Re-read and verify the authoritative `production_version` against the caller's explicit `--base-version` inside the lock before mutating state so stale or concurrent deployments fail closed.

## Artifact Transfer and Retry

Transferring release artifacts, manifests, and checksum files to the server's incoming staging area must tolerate transient network interruptions without compromising artifact integrity:

- Support up to **3 automatic retries** (up to 4 total transfer attempts) with bounded backoff when a transient transfer error occurs (such as a connection reset, timeout, or interrupted stream).
- Every retry must transfer the exact same immutable artifact files, manifest, and SHA-256 checksums for the same pending candidate; never rebuild, regenerate, or mutate artifacts during transfer retries.
- Clean up or atomically replace any partial staging files before each retry, and verify SHA-256 checksums on the transferred files before entering pre-cutover preparation.
- Do not retry past non-transient failures (such as authentication, permission, or path rejections), and never bypass checksum verification. If all 3 retries are exhausted, abort the deployment, leave the candidate pending, and do not switch traffic or advance `production_version`.

## Pre-Cutover Preparation and Forward-Compatible Migrations

Perform all preparation inside the new release directory before touching live traffic:

1. Verify artifact manifest integrity, SHA-256 checksums, archive path safety, and release directory non-existence.
2. Execute the mandatory non-pruning pre-release database backup (see [Database backup and read-only pull](DATABASE-BACKUP.md)).
3. Unpack application artifacts into the new immutable `releases/<version>/` directory with read-only application code ownership and least-privilege runtime permissions for writable cache or storage paths.
4. Link or inherit production configuration and persistent storage, install or verify runtime dependencies, and run version consistency and structural gates.
5. Apply database schema migrations. **All production migrations must be forward-compatible** so the previous application release remains operable if cutover fails or an application rollback is required.
6. Build runtime caches and execute pre-cutover application self-checks.

A failure in any pre-cutover step must exit immediately without switching `current`, leaving the currently serving release untouched.

## Atomic Hot Switch and Automatic Revert

Switch traffic only after every pre-cutover gate passes:

1. Atomically update the active version pointer (`current` symlink or equivalent atomic traffic switch) to `releases/<version>/`.
2. Validate server configuration where applicable and perform a **graceful reload** of serving processes (avoiding disruptive hard restarts that drop in-flight requests).
3. Immediately run local loopback health and readiness probes on the host (independent of external network paths), confirming:
   - the active-version endpoint reports the exact target SemVer;
   - the readiness endpoint reports healthy status;
   - critical application and API probes return expected responses.
4. **Automatic revert on failure**: If configuration validation, graceful reload, or any post-switch health/version check fails, immediately switch the active pointer back to the previous release, gracefully reload services, re-verify service health, and fail the deployment without advancing `production_version`.
5. Only after cutover and all post-switch verification checks succeed, atomically update the authoritative release state to record the candidate as the new `production_version` and active version, and confirm both fields by read-back from the deployment caller.

## Controlled Rollback and Monotonic Production Version

Rollback restores service availability quickly by switching back to a previously deployed, intact release directory:

- Application rollback switches only the active pointer (`current`) to a verified historical release under `releases/`, gracefully reloads serving processes, and runs the same loopback health and active-version checks.
- **Do not run unverified down-migrations (`migrate:rollback`) during application rollback.** Because migrations are forward-compatible, application rollback stays decoupled from database rollback; if data corruption requires restoring database state, execute the separate database backup recovery procedure (see [Database backup and read-only pull](DATABASE-BACKUP.md)).
- **Rollback never lowers `production_version`.** Record the rollback in the active-version switch state (`current` / `version` / `previous` / timestamp), while keeping the authoritative `production_version` strictly monotonic at the highest successfully accepted production release. Future release candidates must continue advancing from `production_version`, never from a rolled-back older `current` version.
