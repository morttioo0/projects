# Runbooks

Operational procedures belong here. A runbook should be concise enough to use during an incident and complete enough to avoid guesswork.

## Runbook template

### Purpose
What system or service does this procedure cover?

### Preconditions
Required access, tools, permissions, and a safe maintenance window.

### Impact
What may become unavailable or change while the procedure runs?

### Procedure
Numbered steps with commands and expected results. Include a validation step before making disruptive changes.

### Verification
How to confirm the service or system is healthy again.

### Rollback / recovery
How to undo the change or recover if a step fails.

### References
Links to the relevant project, configuration, upstream documentation, and incident reports.

## Planned runbooks

- [ ] Create and verify an administrative user.
- [ ] Rotate an SSH host key or user key safely.
- [ ] Restart and diagnose a failed systemd service.
- [ ] Inspect and repair a failed filesystem mount.
- [ ] Validate and reload Nginx configuration.
- [ ] Restore a file from backup.
- [ ] Restore a PostgreSQL database.
- [ ] Investigate a host becoming unavailable in Zabbix.
