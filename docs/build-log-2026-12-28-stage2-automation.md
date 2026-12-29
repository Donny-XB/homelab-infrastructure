# Build Log — 2026-12-28: Stage 2.5 Automation

**Status:** Training milestone completed; operational hardening remains.

## Scope
Created and exercised a self-hosted automation stack using Proxmox, a Debian LXC guest, Docker Compose, n8n, Telegram, and local AI infrastructure. The purpose was to learn application health checks, scheduling, notifications, approvals, and safe operations—not to claim a production-grade self-healing system.

## Verified results
- An n8n workflow monitoring the NAS administration webpage was published on a **15-minute schedule**.
- One scheduled healthy execution succeeded, and labeled synthetic failure and recovery alerts were delivered to Telegram.
- A separate, **inactive** manual incident draft generated a synthetic failure, requested Telegram approval, and reported **simulated** recovery after approval. No real host or service was restarted; the approval flow was not independently validated.
- An earlier general approval dry run covered rejection, but the incident-specific run did not.
- The automation guest and local-AI guest have **start-at-boot enabled**. A full hypervisor reboot test was **not** performed.
- n8n operates as a nonprivileged application user, and its published editor endpoint is loopback-bound. Sensitive configuration files have restrictive permissions.
- A same-host container backup was created. Offline SQLite integrity validation returned **OK** and found **five workflows**; the archived encryption key matched the running configuration without disclosing the key.

## Important limitations
- The NAS monitor checks the **web administration endpoint only**, not disk health, storage capacity, SMB availability, or a stalled Plex process.
- The incident simulation is **not** evidence of automated recovery or independent approval enforcement.
- The backup is **on the same host**, predates the final incident-draft changes, and has not passed an isolated full restore and credential-decryption test.
- The remote approval callback is dependent on a **workstation-local SSH tunnel**; phone or remote operation was not established.
- A Proxmox API credential was **not** created; privileged hypervisor control was not implemented.
- The remote Ollama API connection from automation was **not verified**. Open WebUI health alone does not establish end-to-end local-AI integration.
- External firewall reachability, an actual host reboot, and an independent monitor for hypervisor failures remain unverified.

## Safety and controls
- Keep management interfaces off the public Internet.
- Require an authenticated, action-specific and independently validated approval before any disruptive remediation.
- Do not grant Telegram or an AI model unrestricted shell, Docker, or hypervisor privileges.
- Store backups and encryption keys securely; maintain an **off-host protected copy** and perform a non-disruptive restore test before treating the backup as recoverable.
- Do not publish credentials, internal addresses, private backups, authorization IDs, or live infrastructure configuration.

## Training takeaway
Practiced Dockerized service management, network reachability testing, scheduled workflows, HTTP health checks, Telegram integration, synthetic failure/recovery exercises, secrets handling, and backup verification. The next priority is hands-on packet analysis in the isolated lab; advanced remediation and monitoring are deliberately deferred.

## Deferred operations checklist
- [ ] Protected off-host backup and isolated restore test.
- [ ] Audit firewall exposure and access controls.
- [ ] Test start-at-boot after a planned host reboot.
- [ ] Replace workstation-only approval callback with a secure, independently verified mechanism before real remediation.
- [ ] Add application-level Plex and independent hypervisor monitoring when there is a practical use case.
