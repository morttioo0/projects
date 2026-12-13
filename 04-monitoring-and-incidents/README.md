# 04 — Monitoring and Incidents

> **Status:** Planned

## Objective

Monitor the lab infrastructure, detect service and resource problems, and practise an operational response: detect, diagnose, restore, verify, and document.

## Planned stack

- Zabbix Server and Zabbix Agent as the first monitoring implementation.
- A separate monitoring VM (`mon-01`) when the lab has more than one server.
- Prometheus and Grafana are optional extensions, not prerequisites.

## Scope

### 1. Monitoring deployment
- Install and configure Zabbix Server.
- Install agents on monitored Debian hosts.
- Configure host registration and availability checks.
- Document ports, credentials handling, and network access.

### 2. Host metrics
- CPU load and utilization.
- Memory and swap usage.
- Filesystem capacity and inode usage.
- Network interface availability and traffic.
- Host and agent availability.

### 3. Service checks and alerts
- Monitor SSH, Nginx, and PostgreSQL where deployed.
- Create triggers for service failure and resource thresholds.
- Configure at least one notification channel suitable for the local lab.
- Test both alert generation and recovery notifications.

### 4. Incident exercises
- Stop Nginx and investigate the alert.
- Simulate high disk usage safely in a disposable test VM.
- Stop PostgreSQL and diagnose service availability.
- Investigate a host or agent becoming unreachable.

### 5. Incident documentation
For every incident, record:
- Impact and symptoms.
- Detection source and timeline.
- Diagnostic commands and findings.
- Root cause.
- Recovery steps and verification.
- Preventive follow-up work.

## Evidence and deliverables

- Monitoring topology and deployment notes.
- Sanitized screenshots or exported dashboard definitions.
- Host and service checks.
- Alert and recovery evidence.
- At least three incident reports.

## Acceptance criteria

- All intended lab hosts report to Zabbix.
- Host resource and service health are visible.
- Test failures generate the expected alerts.
- Recovery clears the alert.
- Incident reports contain enough detail for another person to reproduce the diagnosis.
