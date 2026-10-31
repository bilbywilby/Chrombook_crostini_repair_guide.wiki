# System Architecture Overview

**Purpose:** Understand the layered architecture of the Crostini repair toolkit and how its components interact.

## High-Level Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                              │
│                   (Terminal / Web Editor / CLI)                    │
└────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│   DIAGNOSIS   │       │    BACKUP     │       │   RECOVERY    │
│    Layer      │       │    Layer      │       │    Layer      │
├───────────────┤       ├───────────────┤       ├───────────────┤
│ - diagnostics │       │ - snapshots   │       │ - restoration │
│ - netprobe    │       │ - exports     │       │ - repair      │
│ - assessments │       │ - integrity   │       │ - data rescue │
└───────────────┘       └───────────────┘       └───────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────┐
│                     CROSTINI LAYER                                 │
│   VM (termina) → Container (penguin) → ext4 filesystem              │
└────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────┐
│                      CHROMEOS HOST                                 │
│              Developer Mode → Linux Subsystem                      │
└────────────────────────────────────────────────────────────────────┘
```

## Component Inventory

### Core Scripts

| File | Purpose | Dependencies |
|------|---------|--------------|
| `crostini_master_diagnostic.py` | Multi-layer health checks | Python standard library |
| `netprobe.py` | Network connectivity testing | `requests`, `socket` |
| `setup_crostini_repair.sh` | Environment setup | `lxc`, `bash`, `vms` |
| `sync_crostini_repo.sh` | Git synchronization | `git` |
| `sync_wiki_to_readme.py` | Wiki-to-README synchronization | `python3`, `subprocess` |

### Supporting Modules

| Module | Location | Purpose |
|--------|----------|---------|
| Validation suite | `tests/` | Automated regression tests |
| Backup pipeline | `automation/` and `scripts/` | Scheduled backup operations |
| Diagnostic procedures | `automation/procedures/` | Layered diagnostic checks |

## Data Flows

**Diagnostic:** User input → diagnostic script → layer checks → exit code → remediation decision

**Backup:** Scheduled trigger → snapshot or export → integrity verification → archive → log

**Recovery:** Emergency trigger → level assessment → recovery tier → restoration → validation → log

## Dependency Map

```text
requirements.txt
├── requests
├── urllib3
├── cryptography
├── certifi
├── charset-normalizer
└── idna
```

## File Structure

```text
Chrombook_crostini_repair_guide/
├── .github/              # GitHub configuration and workflows
├── automation/           # Procedures and automation
├── scripts/              # Remediation and backup utilities
├── tests/                # Test suite
├── *.md                  # Documentation
├── *.py                  # Python diagnostic tools
├── *.sh                  # Bash automation scripts
└── requirements.txt      # Pinned Python dependencies
```

## Version Control Workflow

1. Develop and test changes locally.
2. Synchronize repository changes using `sync_crostini_repo.sh`.
3. Push approved changes to `origin/main`.
4. Synchronize wiki content using the repository’s wiki deployment workflow or script.

## Security Boundaries

| Boundary | Protection | Enforcement |
|----------|------------|-------------|
| Container isolation | LXC namespaces | ChromeOS kernel |
| Network separation | Crostini network bridge | ChromeOS networking |
| Credential storage | `~/.ssh`, `~/.gnupg` | File permissions |
| Backup encryption | Optional encryption | User configuration |

## Performance Characteristics

| Operation | Typical Duration | Resource Usage |
|-----------|------------------|----------------|
| Diagnostics | 30–60 seconds | Low CPU, minimal I/O |
| Snapshot | 2–5 minutes | High I/O, moderate CPU |
| Export | 5–15 minutes | High I/O, compression overhead |
| Restore | 5–20 minutes | High I/O, varies by size |
| Network probe | Under 5 seconds | Minimal resources |

## Extension Points

Add new checks to the diagnostic procedures and register them with the sequential runner. Add new automation stages to the relevant script, then cover them with tests in `tests/`.

**Last updated:** 2026-10-31
