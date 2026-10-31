# Diagnostic Tools & Scripts

**Execution context:** Python diagnostics and LXD commands run in the LXD container or Termux shell. `vmc` commands must run in ChromeOS crosh.

## 1. Master Diagnostic Script

**File:** `automation/procedures/crostini_master_diagnostic.py`

Runs the diagnostic procedures sequentially across the ChromeOS shell, Termina VM, and LXD container layers.

### Execution

```bash
python3 automation/procedures/crostini_master_diagnostic.py
```

### Diagnostic Layers

| Layer | Checks |
|-------|--------|
| ChromeOS / hypervisor | VM state and available Crosh checks |
| Container | LXD container state and accessibility |
| Disk | Filesystem space and inode availability |
| Network | Connectivity and DNS checks |

## 2. Network Probing Utilities

**File:** `netprobe.py`

Tests connectivity through the Crostini network stack.

```bash
python3 netprobe.py --full
python3 netprobe.py --bridge
python3 netprobe.py --dns
```

## 3. Setup Automation

**File:** `setup_crostini_repair.sh`

Prepares the environment for Crostini repair workflows.

| Function | Purpose |
|----------|---------|
| `ensure_vm_start()` | Starts the Termina VM if supported in the execution context |
| `mount_ext4_rw()` | Checks or prepares the filesystem for read-write operations |
| `install_deps()` | Installs required tools |
| `create_restore_point()` | Creates a snapshot before repairs |

**Execution note:** Commands that manage the ChromeOS VM, including `vmc`, must be run from Crosh. Container-level LXD commands belong in the Linux container or Termux context.

## 4. Diagnostic Best Practices

Before diagnostics:

1. Confirm the correct execution context for each command.
2. Check container status with `lxc list`.
3. Check available disk space with `df -h`.
4. Create a restore point before making changes.

After diagnostics:

1. Save the output to a dated log file.
2. Record findings and the diagnostic results.
3. Follow the relevant procedure in [Repair Pipelines](Repair-Pipelines) or [Emergency Recovery](Emergency-Recovery).

## 5. Troubleshooting

| Symptom | Start with |
|---------|------------|
| VM won't start | Check VM status from Crosh |
| Container is unresponsive | Inspect container status and logs |
| No network | Run the network probe and DNS checks |
| Disk full | Review filesystem usage and the storage procedure in [Repair Pipelines](Repair-Pipelines) |
| Backup verification failed | Follow [Backup Automation — Integrity Verification](Backup-Automation#3-integrity-verification) |

**Last updated:** 2026-10-31
