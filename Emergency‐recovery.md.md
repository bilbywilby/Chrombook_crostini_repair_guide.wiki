# Emergency Recovery

**Purpose:** Recover access to Crostini or rescue data while minimizing the risk of overwriting or deleting recoverable files.

> **Before any reset, removal, resize, or destructive repair:** Stop and confirm that a usable backup exists. If the data matters and no backup is available, prioritize data rescue over getting Linux running again.

## Recovery Principles

- Work from the top down: ChromeOS → Termina VM → LXD container.
- Run `vmc` commands in Crosh, not in the Linux container.
- Run container diagnostics and LXD commands in their supported execution context.
- Record error messages and command output before changing system state.
- Do not destroy or recreate Termina as an early troubleshooting step.

ChromeOS provides a built-in Linux **Backup & restore** feature in Settings → Developers → Linux. A backup can be saved as a `.tini` file. The ChromeOS developer documentation also describes `vmc export` as a way to export a VM for diagnostics or data extraction; it does not describe it as an import-and-restore workflow. <citation src="1,8"></citation>

## 1. Assess the Incident

Record:

- What failed and when it started
- Whether ChromeOS itself is responsive
- Whether the Terminal app opens
- Whether `penguin` appears to start
- The most recent backup date and location
- Any recent storage, update, or configuration changes

If the container is still accessible, back up important files before attempting repairs.

## 2. Level 1: Container Restart

From the Linux environment, inspect container status:

```bash
lxc list
lxc info penguin
```

If the container is stopped, try starting it using the project’s supported LXD workflow. If it starts, immediately verify access to important files and create or confirm a backup before proceeding with other changes.

If LXD is unavailable or the container will not start, continue to Level 2. Do not delete the container or its snapshots.

## 3. Level 2: Termina VM Check

Open Crosh with **Ctrl+Alt+T** and inspect the VM:

```text
vmc list
```

If `termina` is not running, try starting it:

```text
vmc start termina
```

If it is already running or the start attempt times out, try connecting to the existing VM:

```text
vsh termina
```

From the Termina shell, inspect LXD and container state using the repository’s supported commands. If the VM starts but the container remains inaccessible, capture the errors and continue to Level 3. <citation src="9"></citation>

## 4. Level 3: Data Rescue and VM Recovery

If the container cannot be recovered through routine checks:

1. Avoid repeated repair attempts that could alter the container’s data.
2. Check whether a recent ChromeOS Linux backup is available in **Settings → Developers → Linux → Backup & restore**.
3. If there is no usable backup, consider a VM export for data-rescue analysis. Treat the export as a rescue artifact, not as a direct restore method.
4. If the data is important and the filesystem may be damaged, preserve the export and seek help before resetting or recreating the Linux environment.
5. Only after confirming that needed data is backed up or rescued should you consider resetting Linux through ChromeOS settings.

## 5. Restore from a ChromeOS Backup

Use ChromeOS **Backup & restore** to select an available `.tini` backup and follow the on-screen restore flow.

After restoration:

- Open Terminal and confirm the Linux environment starts.
- Verify important files and required applications.
- Run the project diagnostics:

  ```bash
  python3 automation/procedures/crostini_master_diagnostic.py
  ```

- Re-enable the user backup timer if needed:

  ```bash
  systemctl --user status crostini-backup.timer
  ```

## 6. Verify and Document

Record the recovery date, the backup or rescue source used, the steps taken, and any remaining issues. Confirm that automated backups are running and that a fresh backup completes.

For recurring checks, see [Diagnostic Tools](Diagnostic-Tools). For backup verification and timer setup, see [Backup Automation](Backup-Automation).

**Last updated:** 2026-10-31
