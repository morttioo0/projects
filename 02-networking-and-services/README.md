# 02 — Networking and Services

> **Status:** Planned

## Objective

Build a small virtual network and administer the core services commonly found in Linux environments. The work should demonstrate practical understanding of addressing, name resolution, routing, firewall rules, web serving, and encrypted connections.

## Planned environment

- `srv-01` — primary Debian server.
- A second Debian VM for network/service testing.
- libvirt NAT for controlled outbound access and a separate lab network for VM-to-VM exercises.

The network diagram, subnet, addresses, DNS zone, and routing policy will be documented before implementation.

## Scope

### 1. Network fundamentals
- Inspect interfaces and addresses with `ip`.
- Configure static addressing where appropriate.
- Inspect routes and the routing table.
- Diagnose connectivity with `ping`, `tracepath`, `ss`, and `tcpdump`.
- Explain the difference between DNS resolution, routing, and transport connectivity.

### 2. DNS and DHCP
- Deploy an internal DNS service.
- Create forward and reverse records for lab hosts.
- Test records using `dig` and `host`.
- Configure or inspect DHCP within the lab network.
- Troubleshoot incorrect records, lease problems, and resolver configuration.

### 3. Firewall and service exposure
- Apply least-privilege network access rules.
- Verify listening sockets with `ss -lntup`.
- Test connectivity from both permitted and denied clients.
- Document which interfaces and addresses expose each service.

### 4. Nginx and web services
- Install and configure Nginx.
- Serve a static test page.
- Configure a reverse proxy to a backend service.
- Inspect access and error logs.
- Test configuration syntax before applying changes.

### 5. TLS
- Explain certificates, private keys, trust chains, and expiration.
- Configure HTTPS for an internal lab service using an appropriate lab certificate.
- Validate the handshake and certificate details.
- Keep private keys out of Git.

### 6. VPN (extension)
- Deploy a VPN in the isolated lab only after core networking is stable.
- Document peer configuration, routes, firewall rules, and connectivity tests.

## Evidence and deliverables

- Network topology diagram and address plan.
- DNS zone/configuration and query results.
- Firewall policy and connection tests.
- Nginx configuration with successful syntax and HTTP tests.
- TLS validation output.
- At least two documented network troubleshooting cases.

## Acceptance criteria

- Lab hosts can reach only the services intended by the network policy.
- Internal name resolution works consistently.
- Nginx serves the test site and reverse-proxies the backend.
- HTTPS works for the documented lab endpoint.
- Troubleshooting notes distinguish name-resolution, routing, firewall, and application-layer failures.
