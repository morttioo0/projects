# 01 — Linux Server Administration

> **Status:** Planned

## Objective

Deploy a clean Debian Stable virtual machine and demonstrate the routine tasks expected from a junior Linux system administrator: account management, secure remote access, service management, log inspection, storage administration, host firewall configuration, and basic troubleshooting.

## Planned environment

- One Debian Stable server VM (`srv-01`).
- KVM / libvirt on the Arch Linux workstation.
- A libvirt NAT network for initial package access.
- SSH from the administration workstation.

Exact VM resources, release details, addresses, and package versions will be recorded after the VM is created.

## Scope

### 1. Installation and system inventory
- Install Debian Server without a desktop environment.
- Record OS release, kernel, CPU, memory, disks, filesystems, and network interfaces.
- Capture a baseline using tools such as `uname`, `hostnamectl`, `lscpu`, `free`, `lsblk`, `findmnt`, and `ip`.

### 2. Users and permissions
- Create an administrative user and a regular user.
- Configure groups and sudo access.
- Practise ownership, mode bits, umask, and ACLs.
- Verify access boundaries with positive and negative tests.

### 3. SSH and access security
- Configure SSH key authentication.
- Restrict direct remote root access.
- Validate the effective SSH configuration before restarting the service.
- Keep a working VM console session available during SSH changes.

### 4. Packages, processes, and services
- Install and update packages with APT.
- Inspect and control processes.
- Manage systemd units and service dependencies.
- Inspect boot and service logs with `journalctl`.

### 5. Logs and scheduled tasks
- Inspect system and authentication logs.
- Understand log rotation.
- Create a scheduled task with cron or a systemd timer.
- Verify its execution and failure behavior.

### 6. Storage
- Inspect block devices, partitions, filesystems, UUIDs, and mount points.
- Add a second virtual disk.
- Create a filesystem and configure a persistent mount using UUID.
- Introduce LVM in a separate exercise if the VM layout permits.

### 7. Host firewall
- Configure a minimal inbound policy with nftables.
- Allow only the services required by the lab.
- Verify allowed and blocked connections from another machine.

### 8. Troubleshooting exercises
- Diagnose and repair a failed systemd service.
- Diagnose an SSH connectivity/configuration problem.
- Diagnose a failed or missing filesystem mount.
- Investigate a simulated high disk-usage condition.

## Evidence and deliverables

- Reproducible installation and configuration notes.
- Sanitized command output for inventory and validation.
- Documented SSH and firewall configuration.
- Storage layout and mount verification.
- At least three troubleshooting reports with diagnosis and resolution.

## Acceptance criteria

- The VM is reachable over SSH from the workstation using key authentication.
- Administrative privileges are limited to the intended account.
- Required services start correctly and survive a reboot.
- The additional filesystem mounts correctly after reboot.
- Firewall rules match the documented service requirements.
- Each troubleshooting exercise includes symptoms, diagnostic commands, root cause, fix, and verification.

## Validation checklist

- [ ] Record the initial VM baseline.
- [ ] Configure users, groups, sudo, and permissions.
- [ ] Configure and validate SSH.
- [ ] Practise package, process, and systemd management.
- [ ] Document logs and scheduled tasks.
- [ ] Add and persist a second filesystem.
- [ ] Configure and test nftables.
- [ ] Complete troubleshooting exercises.
- [ ] Rebuild or reproduce the setup using this documentation.
