# Home Lab Infrastructure

A living portfolio documenting the design, deployment, security, automation, and recovery of my self-hosted home infrastructure.

## Current Status — 2026-12-28

**Current focus: Stage 3 — network security and traffic analysis.** Lesson 1 is complete: isolated lab construction, basic isolation checks, ARP/ICMP packet capture, local baseline snapshots, and documentation. Next: traffic interpretation and authorized Nmap reconnaissance.

| Milestone | Current state | Evidence |
| --- | --- | --- |
| Raspberry Pi NAS, SMB and Plex | Core operational | [NAS/Plex build log](docs/build-log-2026-10-14-nas-plex.md) |
| Proxmox virtualization and ORACLE local AI | Core infrastructure deployed | Automation milestone below; advanced local-AI integration not fully verified |
| Stage 2.5 — n8n / Telegram automation | **Training milestone complete**; operational hardening pending | [2026-12-28 automation log](docs/build-log-2026-12-28-stage2-automation.md) |
| Stage 3 Lesson 1 — isolated lab | **Completed**; packet capture and baseline snapshots reported | [2026-12-28 lab log](docs/build-log-2026-12-28-stage3-isolated-lab.md) |
| Independent backups and restores | Not complete | Same-host automation backup exists; separate secure backup and restore testing remain |

### Next hands-on exercise

Review the completed **ARP/ICMP** capture in Wireshark (or with tcpdump), then investigate **TCP/UDP traffic** and introduce limited **Nmap** scanning against the two owned isolated Debian guests. Reinforce concepts through selected TryHackMe / HTB Academy modules in their own authorized environments. Actual IP addresses and home-network details remain in private documentation.

**Training rule:** Build → Understand → Capture evidence → Investigate → Document. Learn new languages and tools when an active lab project calls for them; do not wait for perfect homelab automation to begin cybersecurity training.

## Complete Learning Curriculum

The [**expanded Techie learning curriculum**](docs/learning-agenda.md) includes **17 hands-on tracks (0–16)**, each with learning objectives, exercises, practical deliverables, and progress checkpoints. **Learning depth and just-in-time language sequencing updated October 25, 2026.**

- **Current work** — [Homelab and ORACLE build priorities](docs/learning-agenda.md#current-status-and-priority).
- **Cybersecurity:** Blue-team monitoring and incident response; isolated red-team and purple-team exercises; dedicated **Pwnagotchi/Wi-Fi security** (authorized capture auditing, Kismet/Wireshark, Python plugins, wireless defense). See the [12 advanced Red/Blue/Purple Team modules and investigation capstone](docs/red-blue-purple-specializations.md): threat hunting, adversary emulation, detection engineering, DFIR, malware research, AD/identity, web/API, cloud, deception, CTI, DevSecOps and BAS.
- **Self-hosting and physical technology:** Privacy, backups, home automation/Ring, smart access, IoT and local AI agents.
- **RF and hardware:** SDR fundamentals, weather satellite reception, surveillance/ALPR technical awareness, strictly contained RF interference/resilience labs, RF red/blue/purple tests, cyberdeck/Flipper/Proxmark/embedded firmware, and a future mission-control dashboard.

**Personalized learning depth:** **Go deep** on network security/reconnaissance, threat hunting/DFIR, Red Team/penetration testing, malware analysis/reversing (later), web/API security, OSINT/CTI, and AI security. **Working knowledge** in RF/SDR/wireless and embedded/hardware. **Just explore** cloud security. Learn each supporting language only when a real project requires it: Python first, JS/PHP/SQL with web work, PowerShell for Windows, and C/C++/Assembly later with malware analysis. See the [master learning-depth matrix](docs/learning-agenda.md#personalized-cybersecurity-learning-depths-updated-2026-10-25) and [advanced specialization guide](docs/red-blue-purple-specializations.md).

The topics are an interest-driven playground rather than a fixed study timetable. **Basic lab isolation is now established**; verify boundaries again before riskier exercises. Independent NAS backup remains deferred until a separate physical drive is available.

## Cybersecurity Hardware & Field Toolkit

The [**Cybersecurity Hardware & Tooling Curriculum**](docs/cybersecurity-hardware-toolkit.md) covers **Flipper Zero, Proxmark3, Pwnagotchi, WiFi Pineapple, HackRF, RTL-SDR, Wi-Fi monitoring, USB Rubber Ducky, O.MG Cable, LAN Turtle, Bus Pirate, JTAG/firmware tooling, ESP32 and cyberdecks**. It maps each optional tool to protocol fundamentals, authorized hands-on labs, Blue/Red/Purple exercises, and documented checkpoints. Hardware learning follows the local AI milestone and is **not** an equipment purchase commitment.

## Additional Goals

- Maintain the existing Proxmox host and lightweight isolated lab guests; expand only when the exercises justify it.
- Add a **separate backup destination** and practice restore/recovery.
- Integrate Home Assistant and Ring, add personal automations and monitoring.
- Develop Python automation and infrastructure tools.
- Explore photo management (Immich), optional alternative media stacks, and privacy/self-hosting.
- Expand into RF/SDR and authorized wireless security labs when foundational work is ready.

## Architecture

- **Storage and media:** Raspberry Pi 5 NAS, OpenMediaVault 8, IronWolf 4 TB, Docker, Plex.
- **Lab compute** — Dell OptiPlex 7060 running Proxmox virtualization, local AI, and a separate internal-only training bridge.
- **Automation (planned):** Home Assistant and narrowly scoped agent integrations.
- **Development:** Python, Git, APIs.
- **Security lab:** Two isolated Debian training VMs, basic segmentation checks, ARP/ICMP capture, and local baseline snapshots are complete; deeper packet interpretation and reconnaissance are next.

## Repository Structure

- `docs/` — architecture notes, learning agenda, and dated build logs
- `proxmox/` — virtualization configuration and notes (planned)
- `nas/` — storage, shares, backup and recovery (planned)
- `home-assistant/` — automations and integrations (planned)
- `self-hosting/` — Plex and other services (planned)
- `python/` — automation, monitoring, and tooling (planned)
- `ai/` — local AI experiments and integrations
- `privacy/` — sanitized privacy and data-protection workflows (planned)
- `security-lab/` — isolated red-team / blue-team exercises (planned)

## Security Note

Do not commit passwords, API keys, tokens, public IP addresses, private home addresses, MAC addresses, Wi-Fi credentials, Ring credentials, or sensitive network details to this repository. Describe configurations without sharing secrets.

## Build Log

- [2026-10-14 — Raspberry Pi NAS and Plex](docs/build-log-2026-10-14-nas-plex.md)
- [2026-12-28 — Stage 2.5 automation milestone](docs/build-log-2026-12-28-stage2-automation.md)
- [2026-12-28 — Stage 3 Lesson 1: isolated lab, first PCAP and snapshots](docs/build-log-2026-12-28-stage3-isolated-lab.md)
