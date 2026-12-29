# Build Log — 2026-12-28: Stage 2.5 Automation

**Status:** I completed the automation training milestone. Operational hardening and recovery verification remain outstanding.

## Scope

I developed a self-hosted automation training environment using Proxmox, a Debian LXC guest, Docker Compose, n8n, Telegram, and my local AI infrastructure. My goal was to learn scheduling, health checks, notifications, approval workflows, and safe recovery design—not to claim a production-grade self-healing system.

## What I verified

- I published an n8n workflow that checks the NAS administration web page every **15 minutes**. I observed a successful scheduled healthy execution.
- I successfully delivered labeled **synthetic failure and recovery** notifications through Telegram.
- I tested an **inactive manual incident draft** that generated a synthetic failure, sent an approval request, and reported **simulated recovery** after approval. It did **not** change or restart a real service, and the approval was **not independently validated**.
- I tested rejection in an earlier general approval dry run, but **not** during that specific incident exercise.
- I enabled **start at boot** for the automation and local AI guests, although I did **not** perform a complete hypervisor reboot test.
- I verified that n8n runs as a nonprivileged application user, its editor endpoint is loopback-bound, and sensitive configuration files have restrictive permissions.
- I created a **same-host guest backup**. An offline SQLite integrity test returned **OK** and showed **five workflows**. I also confirmed that the archived encryption key matched the running container without displaying the key.

## Limitations I have not resolved

- The scheduled monitor checks the **NAS web administration page only**. It does not validate storage capacity, SMART disk health, SMB access, or a frozen Plex application.
- My incident exercise demonstrated a **simulation**, not actual remediation or independent approval enforcement.
- My backup remained on the **same physical host**, preceded the final incident-draft changes, and has not been fully restored to an isolated guest with credentials decrypted.
- The callback for the tested approval flow depends on a **workstation-local SSH tunnel**. I did not establish mobile or remote approval access.
- I did **not** create a Proxmox API credential or automate privileged hypervisor actions.
- I have **not verified** remote Ollama API access from n8n. An Open WebUI health response does not prove end-to-end AI integration.
- I have not completed a public-exposure firewall audit, a full host reboot test, or independent monitoring for hypervisor outages.

## Security rules I am following

I keep management interfaces off the public Internet and avoid exposing n8n directly. Before I perform real recovery operations, I will require authenticated, independent, action-specific authorization.

I will not grant a Telegram bot or AI model unrestricted shell, Docker, or hypervisor privileges. I protect credentials and encryption keys outside public documentation and plan to create a **protected off-host backup** with a verified isolated restore.

## Skills I practiced

I worked with container service management, service reachability, HTTP health checks, scheduled workflows, Telegram APIs, synthetic incident handling, basic credential safeguards, and backup validation.

## Operational follow-up (planned, not complete)

- [ ] Store a protected off-host backup and validate a full isolated restoration.
- [ ] Audit firewall exposure and management access controls.
- [ ] Test automatic guest startup during a planned host reboot.
- [ ] Replace the workstation-dependent callback with a secure independently checked approval design before real remediation.
- [ ] Add Plex application checks and independent hypervisor monitoring if future exercises require them.

For training purposes, I moved on to [Stage 3](build-log-2026-12-28-stage3-isolated-lab.md), while keeping these operational tasks clearly documented.
