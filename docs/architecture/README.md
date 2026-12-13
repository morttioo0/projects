# Architecture

> **Status:** Initial target design. Update this document whenever the deployed lab differs from the plan.

## Design principles

- Keep the lab virtualized and isolated from production networks.
- Start with one server VM and add components only when a project requires them.
- Use the Arch workstation as the administration/control node.
- Prefer reproducible configuration and documented changes.
- Keep secrets, private keys, VM disks, and backup data outside Git.
- Record exact addresses, VM resources, software versions, and exposed ports after deployment.

## Target logical topology

```mermaid
flowchart TB
    W["Admin workstation\nArch Linux"]
    L["libvirt lab network"]
    S["srv-01\nDebian Stable"]
    M["mon-01\nDebian Stable"]
    B["backup target"]

    W -->|"SSH / Ansible"| L
    L --> S
    L --> M
    S -->|"metrics / checks"| M
    S -->|"scheduled backup"| B
```

## Deployment stages

1. **Stage 1:** one Debian VM, console access, SSH, users, systemd, logs, storage, and host firewall.
2. **Stage 2:** second VM and internal lab networking, DNS, and Nginx.
3. **Stage 3:** backup destination and restore drills.
4. **Stage 4:** monitoring server and alerting.
5. **Stage 5:** Ansible automation across the managed VMs.

## Live inventory

Populate this table only after creating and testing the VMs.

| Host | Role | OS release | Address | CPU / RAM / Disk | Status |
|---|---|---|---|---|---|
| srv-01 | Primary server | TBD | TBD | TBD | Planned |
| mon-01 | Monitoring | TBD | TBD | TBD | Planned |
| backup-01 | Backup target (optional VM) | TBD | TBD | TBD | Planned |
