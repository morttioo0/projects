# 05 — Infrastructure Automation

> **Status:** Planned

## Objective

Reduce repetitive manual administration by writing safe scripts and using Ansible to configure hosts consistently. Automation must be understandable, repeatable, and tested.

## Planned environment

- Arch Linux workstation as the initial Ansible control node.
- Debian server VMs as managed nodes.
- SSH key access established in Project 01.
- Git as the source of truth for reviewed configuration.

## Scope

### 1. Bash
- Write scripts with clear arguments and exit codes.
- Check prerequisites and handle errors.
- Avoid unsafe assumptions about paths and input.
- Add logging and dry-run behavior where appropriate.
- Build small utilities for system inventory and routine checks.

### 2. Python
- Parse command output and structured data.
- Validate configuration inputs.
- Query network services where useful.
- Add tests for reusable functions.
- Handle subprocess failures and timeouts explicitly.

### 3. Ansible fundamentals
- Configure inventory and connection variables.
- Write playbooks for package installation, users, SSH, and baseline configuration.
- Use handlers and templates.
- Split reusable logic into roles.
- Store secrets with Ansible Vault; never commit vault passwords.

### 4. Idempotency and validation
- Run playbooks more than once and verify that the second run makes no unnecessary changes.
- Use check mode where supported.
- Validate syntax and use linting.
- Test against disposable VMs before changing the main lab server.

## Evidence and deliverables

- Tested Bash utilities with usage examples.
- Python scripts with tests.
- Ansible inventory, playbooks, roles, and templates.
- Execution output from initial and repeated runs.
- A short explanation of idempotency and any tasks that are not fully idempotent.

## Acceptance criteria

- A new managed VM can receive the documented baseline configuration through Ansible.
- Re-running the playbook does not introduce unintended changes.
- Scripts handle invalid input and failures predictably.
- Secrets are excluded from Git and handled using an appropriate secret-management mechanism.
