# Database Backup and Read-Only Pull

Database backups are a mandatory safety gate for routine operations, production releases, and incident recovery. Controlled read-only snapshot pulls allow teams to reproduce production scenarios safely in isolated environments without exposing production write access or raw privileged directories.

## Scheduled Backups

Every production database must have an automated recurring backup schedule:

- Run a consistent point-in-time backup on a documented schedule and timezone (for example, daily) under an exclusive lock so overlapping backup runs cannot corrupt output.
- Write each backup to a temporary file inside the privileged backup directory, verify archive integrity, atomically rename it to a deterministic timestamped filename, and atomically write a matching SHA-256 checksum file.
- Enforce bounded retention rotation (for example, retaining the latest `N` scheduled backups) only during scheduled backup runs, deleting expired backup archives together with their checksum files.
- Monitor backup execution, verification status, and storage capacity. Replicate backups off-host to independent storage and perform periodic isolated restore drills; local-only backups do not protect against host or disk loss.

## Pre-Release Mandatory Backups

Every production deployment that runs migrations or switches production releases must execute a mandatory pre-release backup:

- Trigger the pre-release backup inside the privileged server-side deployment entry point before applying database migrations or switching the active release.
- Run pre-release backups in **non-pruning** mode (for example, `--no-prune`) so extra release snapshots never evict scheduled retention history.
- Do not expose a skip-backup option to the deployment caller. Any backup creation, integrity, or checksum failure must stop the release before modifying the live service or database.

## Access Isolation and Least Privilege

Backup storage contains sensitive production data and must remain strictly isolated:

- Keep the backup directory owned by the privileged system account with owner-only permissions (`0700`, regular directory, not a symlink) and store backup archives and checksum files with owner-only permissions (`0600`, regular files, not symlinks).
- Store database backup credentials in an owner-only file readable solely by the backup execution identity; never pass database passwords on command lines or commit them to source control.
- Do not allow the routine deployment account to list, read, overwrite, or delete backup files.
- Separate backup triggering from backup reading: permission to trigger an on-demand backup must not grant direct filesystem access to historical backups.

## Controlled Read-Only Database Pull

To let developers and operators simulate real production scenarios or investigate data issues without touching live workloads, projects should provide a controlled read-only database pull mechanism backed by verified backups (or an isolated read-only snapshot channel that guarantees zero write or lock impact on production):

- Expose a fixed, privileged, read-only pull entry point (for example, a dedicated allowlisted backup reader) that accepts no arbitrary filesystem paths or ad-hoc shell arguments.
- Restrict operations strictly to metadata listing (`list`) and streaming a single named snapshot (`read`), validating filenames against a strict standard naming pattern and rejecting symlinks or path traversal.
- Verify backup directory ownership/permissions, the `.sha256` checksum, and archive integrity before streaming any data; abort on any verification failure.
- Record every read access in an immutable system audit log (such as `syslog`), including caller identity and requested snapshot name.
- Never allow the read-only pull entry point to delete, overwrite, or modify backups, nor grant direct interactive query credentials against the primary production database.

## Isolated Restoration and Simulation Hygiene

Pulled database snapshots carry full production data sensitivity and must follow strict isolation rules:

- **Never import a historical backup directly into a live production database** for debugging or scenario testing. Production restoration is an emergency recovery procedure requiring write-freeze, explicit target verification, and privileged execution.
- Restore pulled snapshots only into an **isolated** local, staging, or simulation database instance completely separated from production networks and credentials.
- Apply data masking, redaction, or access controls required by the project's data classification policy before sharing simulation datasets across environments or teams.
- Use temporary least-privilege read-only accounts when inspecting restored production snapshots, and remove temporary simulation databases, downloaded dump files, and temporary credentials once verification completes while preserving access audit records.
