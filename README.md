# Linux Infrastructure Lab

A hands-on lab for learning **Linux system administration and infrastructure operations**, with a practical path toward DevOps.

The goal is to build, operate, secure, monitor, back up, troubleshoot, and automate a small Linux infrastructure — then document every task so another person can reproduce it.

> **Project status:** Work in progress. Sections marked *Planned* are not implemented yet. A task is marked complete only after it has been tested and its evidence has been committed.

## Lab goals

- Administer Linux servers from installation through routine maintenance.
- Understand users, permissions, processes, systemd, logs, storage, and networking.
- Deploy and maintain common infrastructure services.
- Apply basic server hardening and least-privilege access.
- Design backups and prove that data can be restored.
- Monitor infrastructure and investigate incidents.
- Automate repeatable administration with Bash, Python, and Ansible.
- Maintain clear operational documentation and reproducible configuration.

## Lab environment

| Component | Planned setup |
|---|---|
| Administration workstation | Arch Linux laptop |
| Virtualization | KVM / libvirt |
| Server operating system | Debian Stable |
| Initial network | libvirt NAT; isolated lab network where needed |
| Configuration management | Ansible |
| Version control | Git and GitHub |

The workstation is the administration/control node. Server workloads run in virtual machines. The lab is intended to remain local and should not expose test services directly to the public Internet.

Exact VM resources, OS release, package versions, addresses, and network details will be recorded in the relevant project documentation after implementation.

## Target architecture

The infrastructure will grow incrementally. The diagram describes the **target state**, not an already deployed environment.

```mermaid
flowchart TB
    W["Arch Linux workstation\nGit · SSH · Ansible"]
    N["Lab network"]
    S["srv-01 · Debian Stable\nLinux administration\nNginx · DNS · PostgreSQL"]
    M["mon-01 · Debian Stable\nZabbix server and agent"]
    B["backup target\nSeparate VM or virtual disk"]

    W -->|"SSH / Ansible"| N
    N --> S
    N --> M
    S -->|"metrics / availability"| M
    S -->|"scheduled backups"| B
```

## Projects

| # | Project | Main topics | Status |
|---:|---|---|---|
| 01 | [Linux Server Administration](01-linux-server-administration/README.md) | Installation, users, SSH, systemd, logs, storage, firewall, troubleshooting | Planned |
| 02 | [Networking and Services](02-networking-and-services/README.md) | TCP/IP, routing, DNS, DHCP, Nginx, TLS, VPN | Planned |
| 03 | [Backup and Recovery](03-backup-and-recovery/README.md) | Storage, backup automation, PostgreSQL backup, restore drills | Planned |
| 04 | [Monitoring and Incidents](04-monitoring-and-incidents/README.md) | Zabbix, metrics, alerts, incident response, postmortems | Planned |
| 05 | [Infrastructure Automation](05-infrastructure-automation/README.md) | Bash, Python, Ansible, idempotent configuration | Planned |

## Repository layout

```text
linux-infrastructure-lab/
├── 01-linux-server-administration/
├── 02-networking-and-services/
├── 03-backup-and-recovery/
├── 04-monitoring-and-incidents/
├── 05-infrastructure-automation/
├── docs/
│   ├── architecture/
│   ├── runbooks/
│   └── postmortems/
├── scripts/
├── .gitignore
└── README.md
```

## Documentation standard

Every substantial task should include:

1. **Purpose** — what is being configured and why.
2. **Environment** — OS release, packages, VM/network context, and assumptions.
3. **Implementation** — commands, configuration files, and explanations.
4. **Validation** — exact commands and expected results.
5. **Troubleshooting** — symptoms, diagnostic steps, and the root cause where applicable.
6. **Recovery / rollback** — how to safely undo or recover the change.
7. **Evidence** — sanitized command output, diagrams, or screenshots where useful.

Sensitive information must never be committed. Do not store passwords, private SSH keys, API tokens, real credentials, or personal network details in this repository. Use placeholders and sanitized examples.

## Completion criteria

A project is not considered complete just because its configuration files exist. It must be reproducible from its documentation, validated on the lab environment, and include evidence of the expected behavior. Recovery-related tasks must include a successful restore test.

## Learning sequence

1. Build and document the first Debian server.
2. Configure access, system services, storage, and host firewall.
3. Add a second VM and build the lab network and services.
4. Implement backups and test recovery.
5. Deploy monitoring and practise incident response.
6. Automate repeatable configuration with Ansible.
7. Extend the lab with Docker, Compose, and CI/CD as a bridge to DevOps.

## Scope and safety

This is an educational homelab, not a production reference architecture. Configurations will be tested in isolated virtual machines before being documented. Security controls and operational decisions will be explained rather than copied blindly.
