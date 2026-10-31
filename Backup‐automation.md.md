# Backup Automation Guide

**Scope:** Automated backups, integrity verification, and restore procedures for Crostini environments.

## 1. Backup Types

| Type | Example | Storage | Retention |
|------|---------|---------|-----------|
| Snapshot | LXD snapshot | Local LXD storage | As configured |
| Export | LXD container export | External storage | As configured |
| File backup | `rsync` | Backup drive or NAS | As configured |
| Configuration | LXD configuration export | Version-controlled repository | As configured |

## 2. Scheduled Backups

The repository includes a systemd user service and timer for automated backups. Enable the timer in the user’s Linux environment:

```bash
systemctl --user daemon-reload
systemctl --user enable --now crostini-backup.timer
systemctl --user status crostini-backup.timer
```

The backup runner targets `~/Linux`. It provisions `~/Linux/.backups` when needed and checks for backup staleness.

## 3. Integrity Verification

Generate and verify a checksum for an exported archive:

```bash
sha256sum penguin-backup.tar.gz > penguin-backup.tar.gz.sha256
sha256sum -c penguin-backup.tar.gz.sha256
```

A restore test should use a disposable container or an isolated environment. Avoid testing a restore over the active working container.

## 4. Manual Export

Use the LXD export syntax supported by the installed LXD client and save the resulting archive to a destination with sufficient free space. Verify the archive and checksum before relying on it.

## 5. Restore Procedures

Before restoring, confirm the backup is readable, select a safe destination, and ensure the active container will not be overwritten unintentionally. After restoration, verify the container and important files before resuming normal work.

## 6. Disaster Recovery Checklist

- [ ] Confirm the backup exists and is recent.
- [ ] Verify its checksum, if available.
- [ ] Test restoration in an isolated environment.
- [ ] Record the recovery point and destination.
- [ ] Verify important files and application functionality.
- [ ] Record the recovery result in the backup log.

## 7. Maintenance

**Monthly:** Review backup freshness and retention; test a restore in a disposable environment.

**Quarterly:** Verify that off-device backups are accessible and rehearse recovery procedures.

For the repository’s emergency procedures, see [Emergency Recovery](Emergency-Recovery).

**Last updated:** 2026-10-31