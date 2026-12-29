# Home Lab Infrastructure

I use this repository to document the infrastructure I've built, the security decisions I've tested, and the technical skills I'm developing through my self-hosted homelab.

## Current Status — 2026-12-28

**My current focus is Stage 3 — network security and traffic analysis.** I completed Lesson 1 by building an isolated lab, validating basic isolation, capturing ARP/ICMP packets, creating local snapshots, and recording my results. My next lesson covers traffic interpretation and authorized Nmap reconnaissance.

| Milestone | Current state | Evidence |
| --- | --- | --- |
| Raspberry Pi NAS, SMB and Plex | Core operational | [NAS/Plex build log](docs/build-log-2026-10-14-nas-plex.md) |
| Proxmox virtualization and ORACLE local AI | Core infrastructure deployed | Automation milestone below; advanced local-AI integration not fully verified |
| Stage 2.5 — n8n / Telegram automation | **Training milestone complete**; operational hardening pending | [2026-12-28 automation log](docs/build-log-2026-12-28-stage2-automation.md) |
| Stage 3 Lesson 1 — isolated lab | **Completed**; packet capture and baseline snapshots reported | [2026-12-28 lab log](docs/build-log-2026-12-28-stage3-isolated-lab.md) |
| Independent backups and restores | Not complete | Same-host automation backup exists; separate secure backup and restore testing remain |

### My next hands-on exercise

I plan to review my **ARP/ICMP** capture in Wireshark (or with tcpdump), then investigate **TCP/UDP** traffic and conduct limited **Nmap** scans of my two isolated, owned Debian guests. I will use selected TryHackMe and HTB Academy exercises as reinforcement in their own authorized environments. I keep actual private-network details in separate private documentation.

**My learning rule:** Build → Understand → Capture evidence → Investigate → Document. I introduce new tools and programming languages when an active lab project gives me a practical reason to use them.

## Complete Learning Curriculum

I maintain an [**expanded TECHIE learning curriculum**](docs/learning-agenda.md) covering **17 hands-on tracks (0–16)**, including objectives, proposed exercises, deliverables, and progress checkpoints. I revised the learning-depth priorities and just-in-time language sequence in October 2026. These tracks are my plan, **not a claim that I have completed every exercise**.

- **My current work** — [Stage 3 lab and remaining infrastructure priorities](docs/learning-agenda.md#current-status-and-priority).
- **Cybersecurity:** Blue-team monitoring and incident response; isolated red-team and purple-team exercises; dedicated **Pwnagotchi/Wi-Fi security** (authorized capture auditing, Kismet/Wireshark, Python plugins, wireless defense). See the [12 advanced Red/Blue/Purple Team modules and investigation capstone](docs/red-blue-purple-specializations.md): threat hunting, adversary emulation, detection engineering, DFIR, malware research, AD/identity, web/API, cloud, deception, CTI, DevSecOps and BAS.
- **Self-hosting and physical technology:** Privacy, backups, home automation/Ring, smart access, IoT and local AI agents.
- **RF and hardware:** SDR fundamentals, weather satellite reception, surveillance/ALPR technical awareness, strictly contained RF interference/resilience labs, RF red/blue/purple tests, cyberdeck/Flipper/Proxmark/embedded firmware, and a future mission-control dashboard.

**My learning priorities:** I plan to go deep in network security/reconnaissance, threat hunting/DFIR, Red Team/penetration testing, malware analysis/reversing (later), web/API security, OSINT/CTI, and AI security. I want working knowledge of RF/SDR/wireless and embedded hardware, plus a brief exploration of cloud security. I learn supporting languages just in time—Python for relevant analysis, JavaScript/PHP/SQL during web work, PowerShell for Windows, and C/C++/Assembly later for reverse engineering. See my [learning-depth matrix](docs/learning-agenda.md#personalized-cybersecurity-learning-depths-updated-2026-10-25) and [specialization guide](docs/red-blue-purple-specializations.md).

I treat these subjects as an interest-driven set of projects rather than a fixed timetable. **I have established basic lab isolation**, and I'll recheck those boundaries before riskier exercises. My independent NAS backup remains deferred until I have separate physical backup media.

## Cybersecurity Hardware & Field Toolkit

The [**Cybersecurity Hardware & Tooling Curriculum**](docs/cybersecurity-hardware-toolkit.md) covers **Flipper Zero, Proxmark3, Pwnagotchi, WiFi Pineapple, HackRF, RTL-SDR, Wi-Fi monitoring, USB Rubber Ducky, O.MG Cable, LAN Turtle, Bus Pirate, JTAG/firmware tooling, ESP32 and cyberdecks**. It maps each optional tool to protocol fundamentals, authorized hands-on labs, Blue/Red/Purple exercises, and documented checkpoints. I treat this hardware curriculum as an optional exploration track, **not** a commitment to buy every tool or a prerequisite for the isolated lab I've already built.

## Additional Goals (planned)

- I will maintain the existing Proxmox host and isolated lab, expanding only when an exercise requires it.
- I plan to add an **independent backup destination** and validate restores.
- I may integrate Home Assistant, Ring, and additional personal automations and monitoring.
- I plan to develop Python security-analysis and infrastructure utilities as projects require them.
- I may explore Immich, alternative media stacks, and privacy/self-hosting.
- I plan to explore lawful RF/SDR and authorized wireless security through short practical labs.

## Architecture and status

- **Storage and media (built):** I run a Raspberry Pi 5 NAS with OpenMediaVault 8, IronWolf storage, Docker, and Plex.
- **Lab compute (built):** I run Proxmox on a Dell OptiPlex 7060, hosting local AI services and an isolated training bridge.
- **Automation (working training milestone):** I deployed n8n and Telegram workflow tests. Full independent monitoring and real automated remediation are not complete.
- **Development (ongoing):** I'm learning Python, Git, and APIs through practical use cases.
- **Security lab (Lesson 1 complete):** I deployed two isolated Debian VMs, checked basic segmentation, captured ARP/ICMP, and created local snapshots. Deeper analysis and reconnaissance are next.
- **Home Assistant and additional agents (planned):** I have not documented these as deployed.

## Repository Structure (existing and planned)

- `docs/` — existing architecture notes, learning agenda, and dated build logs
- `proxmox/` — virtualization configuration and notes (planned)
- `nas/` — storage, shares, backup and recovery (planned)
- `home-assistant/` — automations and integrations (planned)
- `self-hosting/` — Plex and other services (planned)
- `python/` — automation, monitoring, and tooling (planned)
- `ai/` — existing local AI plan and notes
- `privacy/` — sanitized privacy and data-protection workflows (planned)
- `security-lab/` — isolated red-team / blue-team exercises (planned)

## Security Note

I keep actual network addresses, credentials, keys, MAC addresses, raw captures, private backup contents, and sensitive local paths out of this public repository. I publish sanitized configurations and verified observations instead.

## Build Log

- [2026-10-14 — Raspberry Pi NAS and Plex](docs/build-log-2026-10-14-nas-plex.md)
- [2026-12-28 — Stage 2.5 automation milestone](docs/build-log-2026-12-28-stage2-automation.md)
- [2026-12-28 — Stage 3 Lesson 1: isolated lab, first PCAP and snapshots](docs/build-log-2026-12-28-stage3-isolated-lab.md)
