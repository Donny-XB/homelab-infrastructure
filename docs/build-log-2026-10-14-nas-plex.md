# Build Log — 2026-10-14: Raspberry Pi NAS and Plex

**Milestone:** My first functional self-hosted NAS and media service  
**Status:** Core setup operational; maintenance and backups remain ongoing.

## Hardware and system

I used a Raspberry Pi 5 running 64-bit Raspberry Pi OS Lite on Debian 13 (Trixie), with a Seagate IronWolf 4 TB drive connected through a USB enclosure. I installed OpenMediaVault 8 and administered the system headlessly over Ethernet and SSH, including package updates.

## Storage and file sharing

I prepared and mounted the IronWolf with EXT4, then configured authenticated SMB shares:

- **NAS** — my primary Windows-mapped share with Media, Docs, and Backups subfolders.
- **CyberLabs** — a separate share reserved for future security projects and tighter access controls.

I created and verified a nonadministrative SMB account distinct from my SSH and OMV administrative accounts. I resolved a Windows SMB credential conflict after an account rename and configured a DHCP reservation to keep the NAS reachable at a stable local address.

I enabled SMART monitoring and scheduled short and extended disk-health self-tests.

## Docker and Plex

I installed Docker Engine and the OpenMediaVault Compose plugin, then relocated Docker storage to the IronWolf rather than relying on the Pi's microSD card.

I deployed Plex Media Server in a Docker container with persistent application data and mapped the NAS media directory into Plex as **read-only**. I verified playback on the home network.

I also configured a single manually forwarded Plex TCP port on my router. While troubleshooting remote access, I found that a VPN running on my Windows PC had made a public-IP connectivity test misleading. I subsequently verified **remote Plex playback** outside the home network.

I do not publish the actual port-forward target, external IP address, or private network configuration.

## Skills and concepts I practiced

I worked with Linux administration and SSH, ARM64 and Debian compatibility, EXT4 storage, permissions, Samba/SMB identities, DHCP reservations, SMART, Docker storage and persistent volumes, NAT and port forwarding, and local-versus-remote service diagnostics.

## Outstanding maintenance

- **Independent backup:** My Backups directory is on the same disk as the data. It does **not** protect me from physical drive failure. I still need separate backup media and a restore test.
- **Email notifications:** I intentionally deferred email alerts.
- **Older Plex migration:** I have not verified that the old Windows Plex installation has been fully decommissioned or its library history migrated.
- **Maintenance and exposure:** I plan to maintain Plex updates and review exposed services. I do not intend to publish SMB, SSH, or OMV administration to the Internet.
- **Drive health and restore:** I plan to periodically check enclosure SMART reporting and test recovery procedures.

## Historical next priority — October 14, 2026

At the time, my next major planned build was a fully local cybersecurity tutor on the Dell OptiPlex, leaving the Raspberry Pi focused on NAS and media tasks. I intended to audit the Dell hardware, choose suitable local models, and implement a private, permission-restricted study interface before starting formal cybersecurity labs.

**Later progress:** I subsequently deployed Proxmox and the ORACLE AI services, completed a practical n8n/Telegram training milestone, and built an isolated Stage 3 cybersecurity lab. The original priority above is preserved as a historical plan, not my current next task.

## Personal reflection (October 14)

Today moved the homelab from parts and plans into an always-on service. I assembled a working Linux NAS, made storage available across my home network, learned the practical difference between local and remote connectivity, and got my Plex library service operating without depending on my everyday Windows computer. The work involved mistakes, diagnosis, and iteration—not just following commands. The next step is a local AI tutor, but the right move now is to take a break.
