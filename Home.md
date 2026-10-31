# Crostini Repair Guide

**Purpose:** Comprehensive diagnostic, backup, and recovery procedures for Chromebook Linux (Crostini) environments.

## Quick Links

| Task | Page | Status |
|------|------|--------|
| Run diagnostics | [Diagnostic Tools](Diagnostic-Tools) | Active |
| Schedule backups | [Backup Automation](Backup-Automation) | Active |
| Emergency restore | [Emergency Recovery](Emergency-Recovery) | Active |
| View pipeline stages | [Repair Pipelines](Repair-Pipelines) | Active |
| Test coverage | [Test Suite Reference](Test-Suite-Reference) | Active |
| System architecture | [Architecture Overview](Architecture-Overview) | Active |

## Current Status

| Metric | Value | Last Checked |
|--------|-------|--------------|
| Repository State | Clean | 2026-10-31 |
| Dependency Vulnerabilities | 0 blocking | 2026-10-31 |
| Wiki Pages | 8/8 complete | 2026-10-31 |
| Pipeline Health | Operational | 2026-10-31 |

## Getting Started

### First-Time Setup

1. Enable Linux on your Chromebook: **Settings → Developers → Linux development environment → Turn On**.
2. Run initial diagnostics:

   ```bash
   python3 crostini_master_diagnostic.py
   ```

3. Create an initial backup snapshot:

   ```bash
   lxc snapshot penguin initial-setup
   ```

### Regular Maintenance

| Frequency | Task |
|-----------|------|
| Daily | Backup snapshot |
| Weekly | Run full diagnostics |
| Monthly | Test restore on a disposable container |
| Quarterly | Full disaster recovery drill |

## Troubleshooting Index

| Symptom | Start Here |
|---------|------------|
| Container won't start | [Emergency Recovery — Level 1](Emergency-Recovery#level-1-recovery-container-restart) |
| VM crashed | [Emergency Recovery — Level 3](Emergency-Recovery#level-3-recovery-vm-recreate) |
| No network connectivity | [Diagnostic Tools — Network Probing](Diagnostic-Tools#2-network-probing-utilities) |
| Disk space critical | [Repair Pipelines — Remediation Actions](Repair-Pipelines#stage-3-remediation-actions) |
| Backup verification failed | [Backup Automation — Integrity Verification](Backup-Automation#3-integrity-verification) |

## Contributing

**Report issues:** Create an issue in the main repository.  
**Submit improvements:** Fork → branch → pull request.  
**Documentation:** Update the corresponding wiki page and commit source changes to `main`.

**Last updated:** 2026-10-31
###########ARCHIVED############


# Chromebook Crostini Repair Guide & Skill Architecture

<!-- BEGIN crostini-guide-nav -->

## Guide Sections

* [[Architecture Overview|Architecture-Overview]]
* [[Command Context & Repair Pipelines|Repair-Pipelines]]
* [[Diagnostic Tools|Diagnostic-Tools]]
* [[Test Suite Reference|Test-Suite-Reference]]
* [[Backup Automation|Backup-Automation]]
* [[Emergency Recovery|Emergency-Recovery]]

<!-- END crostini-guide-nav -->

Welcome to the official wiki for the **Chromebook Crostini Repair Guide** repository. This documentation provides a comprehensive operational, diagnostic, and architectural manual for troubleshooting, repairing, and hardening Linux (Crostini) environments on ChromeOS.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Diagnostic Framework](#diagnostic-framework)
3. [Core Repair & Setup Procedures](#core-repair--setup-procedures)
4. [Test Suite & Verification](#test-suite--verification)
5. [Network & Hypervisor Troubleshooting](#network--hypervisor-troubleshooting)
6. [Backup, Recovery, and GFS Retention](#backup-recovery-and-gfs-retention)
7. [Hardening & Maintenance Best Practices](#hardening--maintenance-best-practices)

---

## Architecture Overview

Crostini is the ChromeOS feature that enables running Linux applications securely in a virtual machine (VM) container environment. Understanding the layered architecture is essential for effective diagnosis and repair.

```
+-----------------------------------------------------------------------+
|                             ChromeOS Host                             |
|                                                                       |
|  +-----------------------------------------------------------------+  |
|  |                       crosvm (Hypervisor)                       |  |
|  |                                                                 |  |
|  |  +-----------------------------------------------------------+  |  |
|  |  |                   termina (VM Instance)                   |  |  |
|  |  |                                                           |  |  |
|  |  |  +-----------------------------------------------------+  |  |  |
|  |  |  |              LXD Container (penguin)                |  |  |  |
|  |  |  |                                                     |  |  |  |
|  |  |  |  - User Applications                                |  |  |  |
|  |  |  |  - Python / Node / Dev Tools                        |  |  |  |
|  |  |  |  - Shared Mounts (/mnt/chromeos)                    |  |  |  |
|  |  |  +-----------------------------------------------------+  |  |  |
|  |  +-----------------------------------------------------------+  |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

### Component Breakdown

* **ChromeOS Host / Crosh:** The base operating system shell providing top-level controls via `vmc` commands.
* **crosvm:** Google's KVM-based virtual machine monitor managing guest isolation and virtual hardware devices.
* **termina VM:** The minimal ChromeOS Linux VM optimized to run LXD containers safely.
* **LXD / Container (`penguin`):** The default Debian container where development environments and user packages reside.
* **Virtio-9p / Wayland:** Virtualization bridges providing access to shared host filesystems (`/mnt/chromeos`) and GUI display pass-through.

---

## Diagnostic Framework

The repository includes `crostini_master_diagnostic.py` and `netprobe.py` to assess systemic, network, and storage health.

### 1. Master Diagnostic Tool (`crostini_master_diagnostic.py`)

Run this executable script to perform automated multi-layer health checks across hypervisor state, container status, and disk allocation.

```bash
python3 crostini_master_diagnostic.py
```

#### Diagnostic Metrics Evaluated:
* **Hypervisor & VM Check:** Verifies if `termina` is active and responsive to `vmc` controls.
* **Storage Allocation:** Inspects free space on `ext4` partitions and shared virtio mounts to prevent silent disk exhaustion.
* **Container Lifecycle:** Queries `lxc list` status flags to detect crashed, frozen, or hung containers.
* **System Environment:** Verifies key environment variables, active paths, and dependency bindings.

### 2. Network Probe Utility (`netprobe.py`)

`netprobe.py` isolates DNS, gateway, and virtual network device issues between host and container layers.

```bash
python3 netprobe.py
```

* **Default DNS Check:** Queries `10.0.2.3` (Crostini virtual DNS gateway).
* **Interface Probe:** Verifies status of virtual network interfaces (`eth0`, `veth*`).
* **Route Analysis:** Ensures proper default routing out of the container bridge.

---

## Core Repair & Setup Procedures

The shell script `setup_crostini_repair.sh` automates environment recovery, dependency resolution, and repair workflows.

### Executing Automated Setup & Repair

```bash
# Ensure execution permissions
chmod +x setup_crostini_repair.sh

# Run the master repair script
./setup_crostini_repair.sh
```

### Key Repair Operations Managed by `setup_crostini_repair.sh`:

1. **Dependency Installation:** Ensures Python 3, Pytest, and core system utilities are properly configured.
2. **Directory & Permission Reset:** Re-establishes broken directory structures (e.g., `~/Linux/.backups`, SSH keys).
3. **LXD Service Restart:** Restarts hung container services without requiring a complete ChromeOS host reboot.
4. **Environment Audit Generation:** Emits timestamped system snapshot files (e.g., `env_audit_<timestamp>.txt`) for forensic analysis.

---

## Test Suite & Verification

The `tests/` directory houses modular unit and integration verification scripts designed to validate system stability.

### Test Directory Overview

```
tests/
├── 01_environment_audit_verifier.py
├── 02_hypervisor_health_verifier.py
├── 03_network_probe_verifier.py
├── 04_storage_capacity_verifier.py
├── 05_container_state_verifier.py
├── 06_security_hardening_verifier.py
└── 07_backup_integrity_verifier.py
```

### Test Module Reference

| Module | Purpose & Validation Target |
| :--- | :--- |
| **`01_environment_audit_verifier.py`** | Validates installed Python/Node packages and environment variables against requirements. |
| **`02_hypervisor_health_verifier.py`** | Tests `crosvm` process responsiveness and socket connectivity. |
| **`03_network_probe_verifier.py`** | Verifies internal container DNS (`10.0.2.3`), external reachability, and network routes. |
| **`04_storage_capacity_verifier.py`** | Checks storage headroom across native container storage and shared virtio mounts. |
| **`05_container_state_verifier.py`** | Queries LXD daemon state, checking for healthy container runtime status. |
| **`06_security_hardening_verifier.py`** | Audits file permissions (`700`/`600` for sensitive dirs) and firewall policies. |
| **`07_backup_integrity_verifier.py`** | Validates backup archive existence, freshness (staleness check), and format integrity. |

### Running Tests

Execute the full suite with Pytest:

```bash
pytest -v
```

Or execute individual verifier scripts directly:

```bash
python3 tests/07_backup_integrity_verifier.py
```

---

## Network & Hypervisor Troubleshooting

### Issue: "Error starting Crostini container" or LXD Freeze

**Symptom:** Terminal fails to launch, or hangs at "Starting the virtual machine".

**Resolution Steps:**
1. Open Crosh (`Ctrl + Alt + T` in ChromeOS browser).
2. Stop the VM:
   ```bash
   vmc stop termina
   ```
3. Restart the VM manually:
   ```bash
   vmc start termina
   ```
4. If LXD fails inside `termina`:
   ```bash
   vsh termina
   systemctl restart lxc
   ```

### Issue: No Internet Access inside `penguin` Container

**Symptom:** `ping 8.8.8.8` works, but `apt update` or domain name lookups fail.

**Resolution Steps:**
1. Run `netprobe.py` to identify the failure layer.
2. Verify domain resolution:
   ```bash
   cat /etc/resolv.conf
   ```
   Ensure nameserver is pointing to `10.0.2.3` or Google Public DNS (`8.8.8.8`).
3. Flush and restart container networking:
   ```bash
   sudo systemctl restart networking
   ```

---

## Backup, Recovery, and GFS Retention

To prevent data loss during Crostini crashes or ChromeOS powerwashes, maintain automated Grandfather-Father-Son (GFS) backups.

### Setting Up Backup Directories

The verifier suite expects local backups under `~/Linux/.backups`:

```bash
mkdir -p ~/Linux/.backups
```

### Manual Backup Creation

To create a timestamped archive of key container projects:

```bash
tar -czvf ~/Linux/.backups/backup_$(date +%Y%m%d_%H%M%S).tar.gz -C ~ Active_Projects
```

### Verifying Backup Freshness

Execute the integrity verifier to confirm that recent backups exist and are not stale:

```bash
python3 tests/07_backup_integrity_verifier.py
```

---

## Hardening & Maintenance Best Practices

1. **Keep Permissions Restricted:** Maintain tight permissions on root and user configuration directories (`chmod 700` for SSH and config paths; `chmod 600` for sensitive files/keys).
2. **Monitor Storage Thresholds:** Maintain at least 5GB of free space on the Crostini virtual partition to avoid filesystem corruption during LXD snapshot creation.
3. **Automate Manifest Audits:** Regularly generate and compare `manifest_report.json` outputs to track dependencies and system changes across update cycles.