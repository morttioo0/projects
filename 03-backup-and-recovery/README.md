# 03 — Backup and Recovery

> **Status:** Planned

## Objective

Design a simple backup strategy, automate it, monitor its outcome, and — most importantly — prove that data can be restored. A backup job without a tested restore procedure is not sufficient.

## Planned environment

- Data hosted on `srv-01`.
- A separate virtual disk or backup VM as the backup destination.
- PostgreSQL backup exercise after the database service is introduced.
- No production or personal data in the lab.

## Scope

### 1. Storage preparation
- Inspect disks, filesystems, mount points, and available capacity.
- Create a dedicated backup destination.
- Configure persistent mounting and appropriate permissions.
- Document capacity and retention assumptions.

### 2. File backups
- Compare archive-based backups and file synchronization.
- Implement a scripted backup using suitable tools such as `tar` and `rsync`.
- Preserve required metadata and permissions.
- Generate checksums and verify backup artifacts.
- Implement a simple retention policy.

### 3. Scheduling and reporting
- Schedule backups using a systemd timer.
- Log job start, result, duration, and errors.
- Return a non-zero exit status on failure.
- Make failures visible for later monitoring integration.

### 4. PostgreSQL backups
- Create logical backups with `pg_dump`.
- Restore into a separate test database with `pg_restore` or the matching PostgreSQL tools.
- Verify database objects and sample records after restoration.
- Document version and compatibility assumptions.

### 5. Recovery drills
- Restore a deleted test file.
- Restore a directory while preserving expected metadata.
- Restore a PostgreSQL database to a clean test target.
- Record recovery steps, validation, and any data-loss window.

## Evidence and deliverables

- Backup and retention design.
- Scripts and systemd timer/service units.
- Sanitized execution logs.
- Checksums or integrity checks.
- A recovery report for each restore drill.
- Measured backup and restore duration for the lab dataset.

## Acceptance criteria

- Backups run unattended on schedule.
- Failed runs are detectable and leave useful logs.
- Retention removes only intended old backups.
- At least one file-level and one database-level restore are successful.
- Restore procedures are reproducible from the documentation.
