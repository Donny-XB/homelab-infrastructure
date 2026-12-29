# Techie Homelab — Complete Learning Curriculum

**Living roadmap | Blue Team and digital network intelligence integrated December 27, 2026**
**My philosophy:** I use this curriculum as a playground of hands-on projects, not a rigid productivity schedule. I follow my curiosity, take breaks when appropriate, and document what I learn. The suggested progression helps me build useful foundations without imposing a fixed calendar. Unless labeled as completed, the exercises below are **my plans**, not claims of finished work.

> **My current priority (2026-12-28)** — I completed **Stage 3 Lesson 1**: I built the isolated Proxmox lab, checked its basic isolation, recorded ARP/ICMP traffic, and documented my local snapshots. Next, I plan to review the capture in Wireshark, study TCP/UDP behavior, and conduct limited Nmap discovery against my owned lab guests. I closed Stage 2.5 for training purposes while retaining its documented operational work. [SENTINEL](#sentinel) is my wider network-security/Blue Team specialization.

## Current status and priority

| Milestone | State | Evidence / next action |
| --- | --- | --- |
| Raspberry Pi 5 NAS on Debian 13 + OpenMediaVault 8 | **Operational** | [2026-10-14 build log](build-log-2026-10-14-nas-plex.md) |
| IronWolf 4 TB EXT4 storage, authenticated SMB, mapped network drive, separate CyberLabs share | **Operational** | Local file access tested |
| SMART monitoring and scheduled disk self-tests | **Configured** | Review results periodically |
| Docker + Plex media server | **Operational** | Local and remote media playback confirmed |
| Independent NAS backup | **Deferred** | Obtain a *separate physical drive*; do **not** use the Windows PC as the substitute backup destination |
| Email alert notifications | **Deferred / optional** | Not required for current NAS operation |
| Homelab and automation core | **Stage 2.5 training complete; operations ongoing** | Scheduled n8n check and Telegram synthetic alerts tested; [automation build log](build-log-2026-12-28-stage2-automation.md) identifies hardening gaps. |
| ORACLE local AI | **Deployed; further integration not yet verified** | Open WebUI health was checked, but Ollama access from automation, offline knowledge-base tutoring and full agent integration remain unverified. |
| Stage 3 Lesson 1 — isolated lab | **Completed** | Two Debian guests on an isolated bridge, basic reachability/isolation validation, ARP/ICMP PCAP (10 packets, no reported drops), baseline snapshots and local notes. [Lab build log](build-log-2026-12-28-stage3-isolated-lab.md). |
| Home automation, privacy, SDR/RF, satellite, hardware hacking and mission control | **Exploration tracks** | No fixed deadlines |

## Personalized cybersecurity learning depths (updated 2026-12-27)

**My rule: I build for a real use case, learn supporting theory and languages only when needed, and specialize by interest.** These are my priorities, not deadlines or a requirement to master every tool. The NAS, ORACLE, THE FORGE, REEL and security lab provide a continuous set of practical use cases.

| Cybersecurity subject | Depth | Expected hands-on outcome |
| --- | --- | --- |
| Network security & reconnaissance | **GO DEEP** | Map and segment an owned lab, explain packet flow, scan authorized services, analyze PCAPs and assess changes |
| Blue Team and digital network intelligence (TDNA preparation) | **GO DEEP** | Characterize a network, analyze communications metadata, assess device continuity, hunt threats and reconstruct incidents from evidence |
| Red Team / penetration testing | **GO DEEP** | Perform scoped tests of isolated targets, write findings, remediate and retest with defender telemetry |
| Malware analysis & reverse engineering | **GO DEEP — LATER** | Build a separately isolated analysis range, analyze safe training executables, inspect binaries and write YARA/behavior reports |
| Web application & API security | **GO DEEP** | Build a small app/API, test intentionally vulnerable training apps, fix vulnerabilities and verify remediation |
| OSINT & cyber threat intelligence | **GO DEEP** | Investigate public information, assess source confidence, map TTPs, and turn intelligence into hunt ideas |
| AI security & LLM red teaming | **GO DEEP** | Threat-model ORACLE, safely test prompt injection/tool permissions, log results and validate mitigations |
| RF / SDR / wireless security | **WORKING KNOWLEDGE** | Complete a scoped Pwnagotchi/Wi-Fi monitoring exercise and a lawful receive-only SDR mini-project |
| Hardware & embedded security | **WORKING KNOWLEDGE** | Examine an owned ESP32/firmware or serial-interface demo and document one security implication |
| Cloud security | **JUST EXPLORE** | Do one small sandbox IAM/logging/misconfiguration exercise; decide later whether to go deeper |

**How much is enough?**
- **GO DEEP:** I revisit a subject through multiple connected projects, troubleshoot independently, compare offensive and defensive evidence, and publish a substantial sanitized case study. I measure depth by practical ability, not encyclopedic coverage.
- **WORKING KNOWLEDGE:** I learn the vocabulary and underlying principles, complete one or two safe demonstrations, and record what interests me. More equipment or deeper study remains optional.
- **JUST EXPLORE:** I take a short orientation, complete one small practical exercise, and reflect on whether I want to continue. No large deployment or certification commitment unless my interests change.
- Supporting disciplines (identity/Active Directory, detection engineering, Purple Team methods, DevSecOps, etc.) enter **only as needed** for the seven deeper specializations. Their presence in the detailed reference syllabus does not make all modules mandatory.
- After any first demo, mark **Continue / Park / Promote**. Curiosity can move any subject into deeper study later.

### Just-in-time languages and technical tools

| Actual project/use case | Learn at that point — not months before |
| --- | --- |
| COMMS / THE FORGE / first network investigations | Linux CLI, **Packet Tracer**, Wireshark, **Python**, essential Bash, Git; add PowerShell while administering Windows |
| SENTINEL threat hunting / DFIR | Python parsing and regex, Windows Event Logs, **PowerShell**, Sysmon, Sigma, SQL-like queries as required |
| REEL or another web dashboard/API | HTTP, JSON, REST, **HTML/CSS/JavaScript**, **SQL**; introduce **PHP** through a small server-side app or isolated web-security exercise when useful |
| SPECTRE web/API and authorized penetration-testing labs | JavaScript, PHP, SQL, Burp Suite, browser developer tools, authentication/session handling; write defensive fixes too |
| OSINT / CTI | Python automation, public APIs, JSON, data cleaning, provenance and source evaluation |
| ORACLE AI-security labs | Python, model/tool APIs, RAG boundaries, prompt injection, role/permission enforcement and audit logging |
| **Later** malware/reverse-engineering lab | **C fundamentals → C++ → x86/x64 Assembly** as needed; debugging, Ghidra, binary formats and isolated analysis techniques |
| RF / hardware mini-labs | Python for signal/data work; C/firmware concepts only if the chosen owned hardware project actually requires them |
| Cloud taste test | Basic IAM, cloud logging and minimal CLI/API concepts; no commitment to a full cloud curriculum |

**Other languages:** I will learn Java if an Android/Java enterprise project requires it, or TypeScript for a larger JS project when useful. I do not require myself to finish separate language courses in advance. My default cycle is **Build → Understand → Observe → Test in authorized scope → Defend → Document → Decide whether to deepen**.

### Practical cybersecurity project sequence (flexible, not a timetable)

1. **Use the established isolated lab.** Stage 2.5 infrastructure and automation have reached a practical training stopping point; operational hardening remains tracked separately. Stage 3 Lesson 1 packet capture and local documentation are completed. Next review the PCAP, build an expected traffic baseline, and conduct limited authorized scan analysis within the lab.
2. **Network characterization (SENTINEL phase 1).** Use a lab diagram, service inventory and Wireshark to explain expected traffic.
3. **[SENTINEL](#sentinel) phases 2–6.** Combine monitoring, digital network intelligence, CTI, hunting, DFIR and human-reviewed automation in one investigation.
4. **SPECTRE + web security:** Practice scoped adversary simulation and a tiny website/API with HTML/JavaScript/PHP/SQL; verify vulnerabilities and fixes inside a disposable lab.
5. **OSINT and CTI extension.** Revisit the SENTINEL assessment with a second independent source and document whether it changes the assessment.
6. **ORACLE security:** Test a deliberately limited local AI tool workflow for prompt injection, unsafe tool access and data leakage; then enforce mitigations and retest.
7. **Malware/reverse engineering — deliberately later:** First prepare strong VM isolation and rollback; then introduce C/C++/Assembly using harmless training binaries before any higher-risk specimen work.
8. **Breadth samplers:** Fit wireless/SDR and embedded mini-projects around interests; explore cloud IAM/logs once. Expand only when a use case earns it.
9. **Integrated capstone:** Red test → Blue detection → Hunt → DFIR → remediation/retest → sanitized write-up. ORACLE may tutor and explain evidence, never autonomously run privileged/offensive actions.

These numbered stages describe sensible dependencies, **not** fixed dates or a gate preventing curiosity-driven side projects. Keep the detailed tracks below as reference shelves; only pull down what the current experiment needs.

---

## Curriculum method

For each module, I document four things in GitHub:
1. **Understand:** I explain the technology in my own words and show where it fits in the architecture.
2. **Build:** I complete an exercise on my own hardware, an authorized system, or simulated/offline data.
3. **Observe:** I save sanitized commands, expected and actual results, failures, and fixes.
4. **Demonstrate:** I produce a working feature, reproducible test, diagram, detection, or explanation.

**Completion labels:** Not started → Exploring → Working demo → Documented → Revisited. A working demo is useful even if it is not a full polished project. Projects can overlap.

**My documentation template:** Objective; hardware/software; prerequisites; architecture; setup; tests; evidence; issues; lessons; security considerations; future improvements. I do not publish actual network addresses, MAC addresses, raw wireless captures, credentials, keys, sensitive local paths, or private data.

**My ethics and containment rules:** I practice offensive techniques only on systems and RF equipment I own or am authorized to test. I keep intentionally vulnerable targets away from personal devices and my production NAS. I do not transmit harmful interference or interact with third-party wireless networks without authorization. I prefer PCAP replays, emulators, contained test setups, and sanitized datasets.

---

## Track 0 — Core Home Infrastructure and NAS (working milestone)

**Purpose:** Understand how a real always-on service is built, reached, secured, maintained, and recovered.

**Topics**
- Raspberry Pi 5 hardware, power, cooling, Ethernet and headless operation.
- Raspberry Pi OS Lite, Debian releases, ARM64 compatibility, SSH, updates, services and logs.
- Storage buses and USB enclosures; GPT/partitions, EXT4, mounting, ownership, groups, ACLs and permissions.
- OpenMediaVault administration; SMB/Samba vs folders vs Windows mapped drives; separate shares and least privilege.
- IP addressing, subnet masks, ARP, DHCP reservations, DNS, mDNS, NAT, router/firewall concepts and remote-access troubleshooting.
- SMART indicators, short/extended self-tests, disk health vs actual backup.
- Docker Engine, Compose, volumes/bind mounts, persistent app data, image updates, service logs, container network modes.
- Plex as a self-hosted container: library mapping, Direct Play versus transcoding, local versus remote access, external port forwarding, risks of public services.

**Built and verified**
- Pi-NAS with IronWolf 4 TB and OMV 8.
- A main NAS SMB share (Media, Docs and Backups subfolders), and a separate CyberLabs share.
- Docker + Plex working from home and remotely.
- Windows SMB credential/identity troubleshooting, DHCP reservation and SMART testing.

**Remaining work / deliverables**
- [ ] Document restoration of OMV configuration and container data.
- [ ] Add an independent physical backup device **when obtained**; test actual restores, not just copying files.
- [ ] Review Plex patching, account security, remote exposure and eventual shutdown of the old Windows Plex server.
- [ ] Optional: NFS, UPS/power resilience, monitoring dashboards, email notifications.
- [ ] Draw a sanitized architecture diagram distinguishing NAS, router, clients, Docker and public Plex access.

**Proof of understanding:** From a different device, explain why an SMB share is not a directory, what an IP reservation does, what Docker persists, and why a single disk is not a backup.

## Track 1 — Finish ORACLE and the local AI model

**Purpose:** Build a private assistant that teaches networking, Linux, programming, and cybersecurity, and later helps with authorized lab work.

**Architecture preference:** Keep the Raspberry Pi dedicated to NAS/Plex. Use the Dell OptiPlex 7060 as the AI compute host **after checking its actual CPU model, RAM, GPU/iGPU, storage, power limits and OS**. Do not assume a particular model size or speed in advance.

**Learning objectives**
- Understand local inference, models vs runtimes, tokens, context length, quantization, CPU vs GPU inference, memory requirements, embeddings, retrieval-augmented generation (RAG), prompt design and model limitations.
- Compare possible runtimes (e.g., llama.cpp or Ollama) and local chat interfaces (e.g., Open WebUI) *based on available hardware*.
- Create a usable local chat interface; verify the model runs without a cloud AI API.
- Index a local study library: notes, sanitized homelab logs, networking references, Linux guides, certification study materials and self-written walkthroughs.
- Build learning modes: explain a concept; quiz me; give progressively stronger hints; review commands; compare tools; generate a study exercise; evaluate an exercise write-up.
- Make the tutor cite or link to indexed local notes, and distinguish known information from uncertain guesses.
- Learn basic Python integration, local HTTP APIs, prompts, embeddings, vector stores, and service management.
- Protect the system: local binding or authenticated LAN-only access first; protect indexed files; no default root credentials, blanket SSH access or write permissions to the NAS.

**Build sequence**
1. **Hardware audit:** Inventory the Dell and choose bare-metal Linux, Windows, or a lightweight virtualization approach. Do not make Proxmox a blocker unless it improves the AI deployment.
2. **Local model MVP:** Install a suitable runtime/model, run a simple interactive cybersecurity Q&A, record response time and RAM use.
3. **Usable interface:** Add a local chat UI and persistent conversations.
4. **Personal study library:** Index selected offline documents, validate retrieval, and keep sensitive NAS data outside the index.
5. **Tutor workflows:** Flashcards/quizzes, guided troubleshooting, Linux/networking practice, lab-plan review and Markdown notes.
6. **Offline test:** Disconnect upstream internet access temporarily while retaining necessary local connectivity; confirm tutoring and local documents continue to work.
7. **Optional agents later:** Read-only NAS/Proxmox health, media inventory, privacy tasks, recovery reminders, approved security telemetry. Tools should be allowlisted, logged, minimally privileged, and approval-gated for changes.

**Deliverables:** Hardware inventory, model-selection notes, architecture diagram, reproducible deployment notes, sample study sessions, offline test results and secure access controls.

**Done when:** The Dell can run a usable local tutor, answer cybersecurity questions, quiz from local notes and function without a cloud inference service.

## Track 2 — Linux, Networking and Virtualization Foundations

**Purpose:** Understand and operate the infrastructure that future labs depend upon. Some basics were already practiced in Track 0.

**Study**
- Linux shell/navigation, processes, systemd, users, groups, sudo, file permissions, cron/systemd timers, packages, logs, Bash.
- Windows administration: PowerShell, services, Event Viewer, users/groups, file shares, networking, basic Sysmon concepts.
- TCP/IP and OSI; IPv4/CIDR, subnetting, routing, ARP, TCP/UDP, ICMP, DNS, DHCP, HTTP(S), SSH, SMB, TLS and NAT.
- VLANs, bridges, firewalls, DNS filtering, VPN concepts, least privilege and network documentation.
- Hypervisors and virtualization: Proxmox VE if hardware and workload requirements make it suitable, KVM, VMs vs containers, virtual switches, disk images, snapshots and templates.
- Separating management, home, media, IoT and intentionally vulnerable lab traffic.

**Projects**
- Build a Linux VM and a Windows evaluation/test VM; practice SSH/PowerShell access and snapshot restoration.
- Draw traffic flow from client → switch/router → NAS and client → reverse proxy/service where applicable.
- Build an isolated virtual network for future lab targets; verify the lab cannot casually reach family devices or NAS shares.
- Create a repeatable base-image/template and a VM inventory.

**Deliverables:** Sanitized topology, VM inventory, networking notes, resource budget and snapshot/restore demonstration.

**Checkpoint:** Explain where packets go, why two machines can or cannot communicate, and how to restore a VM to a known state.

## Track 3 — Python, Bash, APIs and Practical Automation

**Purpose:** Turn repetitive infrastructure work into understandable, testable code. **Python is the recurring primary language; learn Bash, PowerShell and other languages only when the current project needs them.**

**Study**
- Python syntax, types, functions, modules, virtual environments, packages, exceptions, files, pathlib, JSON/CSV, regular expressions, argparse, logging and tests.
- Bash and PowerShell fundamentals; exit codes, pipes, scheduled jobs, environment variables.
- REST APIs, authentication, rate limits, pagination, webhooks, Git branches/commits and GitHub documentation.
- Input validation, safe credential handling, idempotency, retries, timeouts, structured logs and dry-run modes.

**Builds**
- NAS health and free-space report.
- Inventory of known devices/services using authorized data.
- Backup verification utility **after** independent backup media is available.
- Parser for sanitized system logs/PCAP metadata with summaries and alerts.
- Small API tools for Home Assistant, Proxmox or Plex using read-only credentials.
- CLI that writes a Markdown lab report with objective, evidence and lessons learned.

**Checkpoint:** Build one documented Python tool with tests, a README, safe configuration and reproducible output.

<a id="sentinel"></a>

## Track 4 — SENTINEL | Blue Team and Digital Network Intelligence

**Case question.** A lab service receives a familiar pattern of requests from a new IP address. Is this the same device after a lease change, a different device running the same software, or an event worth escalating? Carry the same case from packet analysis to a short decision brief.

Use isolated VMs on THE FORGE, benign traffic and synthetic records. Keep raw evidence, personal data and real network identifiers private. Publish only sanitized diagrams, fictional examples, queries and findings. Describe finished work as independent lab experience.

### First 30 days of SENTINEL, flexible pace

Day 1 begins after the homelab and ORACLE builds are complete.

| Window | Build | Checkpoint |
| --- | --- | --- |
| Week 1 | Draw the lab, verify isolation and snapshots, read Linux logs and use Python to count events by host | Explain the expected path from client to service |
| Week 2 | Compare idle and active traffic in Wireshark with the service inventory | Annotate a normal session and one unexpected observation |
| Week 3 | Use Bash to select logs and Python to normalize timestamps and summarize flows | Reproduce a timeline from two sources |
| Week 4 | Index Sysmon and Linux logs in Splunk Enterprise, write SPL searches, build a dashboard and test an alert | Explain one alert, a benign alternative and the next evidence needed |

The first month is a proposed investigation preview. I will reuse these artifacts across the six milestones and add tools only when a question calls for them.

### 1. Characterize the network

- [ ] Compare expected and observed DNS, TCP, HTTP and TLS activity. Use Wireshark for individual conversations and Zeek for summaries. Add tcpdump or TShark when repeated collection becomes useful.
- [ ] Deliver a topology, service inventory and baseline of timing, volume and dependencies. Identify a visibility gap and explain what encrypted traffic leaves observable.

### 2. Build the home SOC

- [ ] Start the 60-day Splunk Enterprise trial only when the SENTINEL logging lab is ready. Keep the lab isolated and limit ingestion to 500 MB per day. Send Windows Event Logs, Sysmon and Linux authentication events to Splunk Enterprise. Verify timestamps and trace a known test event from source to dashboard. Add Suricata for network alerts if useful.
- [ ] Write two detections, one for an unexpected service connection and one for a lab service stopping. Test each against a known event and a normal control. Document false positives and the triage decision.
- [ ] Save the telemetry map, rules and triage notes. Review patching, host firewalls, least privilege and MFA. Save the Search Processing Language (SPL) searches used to compare normal activity with the test event. Build a dashboard and verify the alert fires only under the intended conditions.
- [ ] After the initial training, set up Wazuh for ongoing endpoint monitoring and automated alerts. After the trial, use Splunk Free for manual SPL practice only in an isolated lab. It lacks authentication and automated alerting.

### 3. Analyze communications metadata and device continuity

- [ ] Use synthetic flow records or Zeek logs to compare frequency, duration, bytes and time of day across two periods. Use Pandas or SQL for aggregation and NetworkX or Gephi for a relationship graph.
- [ ] Introduce a simulated DHCP lease change and a second device with similar traffic. Compare lease records, endpoint identifiers and timing. Withhold one source and reassess confidence.
- [ ] Deliver a graph and continuity table with supporting evidence, contradictory evidence, confidence and unknowns. Explain why a shared IP or schedule alone cannot establish identity.

### 4. Turn threat intelligence into a testable question

- [ ] Review a public threat report. Separate reported behavior from observations in the lab. Map a supported behavior to MITRE ATT&CK and identify logs that could confirm or challenge it.
- [ ] Write a one-page assessment with sources, confidence, alternative explanations and one hunt hypothesis. Use Navigator for coverage or MISP/OpenCTI if managing multiple reports.

### 5. Hunt and reconstruct the incident

- [ ] Test the hypothesis against the baseline. Correlate network and host evidence in UTC. Preserve original records and document hashes, collection times and handling.
- [ ] Use a prepared training image for disk or memory triage when needed. Choose Autopsy, Volatility or Velociraptor based on the missing evidence. Practice Sigma on logs and YARA on harmless sample files.
- [ ] Walk through containment, remediation and recovery on a disposable VM. Restore a snapshot and verify service health and telemetry. Retest a detection and update the hardening checklist.
- [ ] Deliver the incident timeline, findings, unresolved questions and a short briefing recommending whether to close, monitor or escalate the case.

### 6. Automate the reviewed workflow

- [ ] Use n8n to pass sanitized event summaries to ORACLE for enrichment and a draft report. Require human review before distribution or response actions.
- [ ] Compare the draft with the manual timeline. Check every claim against an event ID, flag unsupported conclusions and verify that a rejected action stops.
- [ ] Save a sanitized workflow diagram, sample input and reviewed output. Record what automation missed.

**Capstone review.** Brief the case in five minutes. Show the network map, communications graph, continuity assessment, detection results and forensic timeline. Explain which evidence changed the decision and what would change it again.


## Track 5 — Red Team Foundations and Purple Team Exercises

**Purpose:** Understand attacker thinking *only inside an owned/authorized isolated range*, then translate observations into improvements.

**Study**
- Rules of engagement, scope/allowlists, threat modeling, attack surfaces, reconnaissance and enumeration.
- Kali Linux tooling, Nmap basics and service discovery against intentionally vulnerable VMs.
- Vulnerability validation, exploit concepts, web application testing and OWASP Top 10 labs.
- Authentication, password hashing and authorized offline password auditing.
- Windows/Active Directory concepts, identity misconfiguration, privilege separation and lateral movement theory.
- CTF and intentionally vulnerable practice targets; Metasploit familiarity in a contained range.
- Evidence capture, reporting, risk assessment, defensive recommendations and remediation testing.

**Purple team workflow**
1. Define scope and baseline a test system.
2. Perform an approved, controlled test.
3. Observe endpoint/network logs and detector visibility.
4. Explain the underlying weakness without treating exploitation as the finish line.
5. Harden or patch the target, retest and compare evidence.
6. Write a short attack → detect → improve report.

**Deliverables:** Lab scope document, recon notes, sanitized test evidence, detection gap analysis, remediation report.

## Track 6 — Pwnagotchi and Wi-Fi Security: Red / Blue / Purple

**Working-knowledge sampler.** The detailed sections below are a reference menu, **not** a checklist to complete in full. Aim for one authorized Wi-Fi/Pwnagotchi observation and one defensive analysis or mini-tool; expand only if interest grows. Start only when lab scope and isolated/authorized targets are ready.

### A. Foundations and hardware
- Pwnagotchi architecture, appropriate device/adapter selection, firmware, power, display and safe configuration.
- Linux and Python foundations for configuration and plugin work.
- Wi-Fi fundamentals: channels/bands, SSIDs/BSSIDs, beacon/probe/authentication frames, WPA2/WPA3, SAE, PMF, 802.11 management frames.
- Regulatory/ethical scope, test SSIDs, AP allowlists, privacy, capture retention and secure remote administration.

### B. Authorized red-team assessment
- I will inventory my **own** authorized test access points and clients.
- Understand what WPA handshakes and PMKID records represent, how capture files are structured and how to verify capture integrity.
- Perform scoped capture collection only on expressly authorized lab Wi-Fi; avoid collecting neighboring users' traffic.
- Learn **offline password auditing with Hashcat** against intentionally chosen test credentials/datasets; compare strong vs weak passphrases and produce remediation guidance.
- Maintain metadata for AP, band/channel, time, target authorization and capture validation.
- Treat disconnection/deauthentication techniques as protocol and detection concepts; don't disrupt real users.

### C. Blue-team wireless defense
- Use a **separate compatible monitoring adapter/sensor**; study Kismet and Wireshark for management-frame and RF-aware visibility.
- Establish a legitimate AP inventory and normal Wi-Fi baseline.
- Analyze safe traces for rogue-AP/evil-twin indicators, unexpected SSIDs/BSSIDs and suspicious disconnect/deauthentication patterns.
- Evaluate WPA2 vs WPA3, PMF support/enforcement, passphrase strength and network segmentation.
- Create a wireless posture scorecard, alert definitions and incident response checklist.

### D. Python and Pwnagotchi plugins
- **Handshake Organizer:** Organize captures by sanctioned AP, timestamp and metadata; deduplicate without logging actual secrets.
- **Capture Validator:** Detect corrupt or insufficient files and record test-only validation results.
- **Wireless Asset Inventory:** Maintain an allowlisted map of lab APs and observed configuration changes.
- **Security Alert Engine:** Produce alerts from passive or replayed monitoring data.
- **Safe Backup/Export:** Retain only needed artifacts; redact personal identifiers and avoid uploading captures to third parties.

### E. Plugin evaluation (review source code before enabling)
- Evaluate projects/plugins including **aircrackonly, hashie, quickdic, handshakes-dl, gps, auto_backup**, and **WireGuard/Tailscale** integrations.
- Document what each plugin does, required privileges, outbound connectivity, data-sharing behavior, dependency status and maintenance history.
- Do not enable auto-upload, automatic attacks or unknown third-party code without understanding its effects.

### F. Purple team integration
- Connect isolated Pwnagotchi exercises and a **separate** wireless monitoring sensor to the Dell analysis environment.
- Use the Raspberry Pi NAS as restricted storage for sanitized records, not as a direct target for experiments.
- Compare observed activity to Wireshark/Kismet logs and Wazuh or equivalent alerts.
- Run the full cycle: assess → detect → document → improve AP settings → retest.

**Five project milestones:** Handshake Organizer → Wireless Asset Inventory → Security Alert Engine → Pwnagotchi Plugin Development → Automated Purple Team Lab.

**Deliverables:** Hardware/firmware notes, authorized-scope checklist, capture validator, inventory and reports, detection rules, privacy review and wireless hardening scorecard.

## Advanced Cybersecurity Specializations — 12 Additional Modules (planned)

**Full practical syllabus:** [Red, Blue, and Purple Team Advanced Specializations](red-blue-purple-specializations.md). This adds explicit learning objectives, realistic test labs, recommended tools, deliverables, pass criteria, and a shared investigation capstone. Existing Tracks 4–6 remain the foundational Blue, Red/Purple, and Pwnagotchi/Wi-Fi curriculum; the following modules build on them.

| Module | Specialty | Team / emphasis |
| --- | --- | --- |
| A1 | Threat Hunting | Blue — proactive hypothesis-driven investigations |
| A2 | Adversary Emulation | Red / Purple — authorized MITRE ATT&CK simulations |
| A3 | Detection Engineering | Blue — Sigma, SIEM rules, alert quality and testing |
| A4 | Digital Forensics & Incident Response (DFIR) | Blue — evidence, timelines, triage and recovery |
| A5 | Malware Analysis & Reverse Engineering | Blue / Research — benign sample analysis, Ghidra, YARA |
| A6 | Active Directory & Identity Security | Red / Blue — Kerberos, policies, accounts, logging |
| A7 | Web & API Security Testing | Red / Blue — OWASP methodology on isolated apps |
| A8 | Cloud Security | Red / Blue — AWS IAM, cloud logging, least privilege |
| A9 | Deception Engineering | Blue — isolated honeypots and high-signal alerts |
| A10 | Cyber Threat Intelligence (CTI) | Blue / Purple — TTPs, source confidence, detection ideas |
| A11 | DevSecOps & Supply Chain Security | Red / Blue — scanning, SBOM, secure CI/CD |
| A12 | Breach & Attack Simulation (BAS) | Purple — recurring attack/detection validation |

**Personalized priority:** Go deep on A1 Threat Hunting, A2 adversary emulation as part of Red Team, A3 detection engineering as support for hunting, A4 DFIR, A5 malware/reversing **later**, A7 web/API security and A10 CTI/OSINT. A6 identity and A12 BAS are learned as needed for real lab projects. A8 cloud is an **introductory taste**, while A9/A11 are optional supporting modules. **AI security** and **network security/reconnaissance** are equally high-priority deep specializations covered in the personalized matrix above and Tracks 1–5.

**Formal methodologies to study:** MITRE ATT&CK and D3FEND; NIST SP 800-115 and NIST CSF; OWASP WSTG; hypothesis-driven hunting; threat intelligence / Pyramid of Pain; ATT&CK Navigator; repeatable detection-as-code and Purple Team feedback loops. Use [the detailed syllabus](red-blue-purple-specializations.md) for references and lab assessments.

**Integrated investigative capstone:**

1. **Red Team:** Safely simulate a defined ATT&CK-mapped technique on an owned isolated VM.
2. **Blue Team:** Record and correlate defensive telemetry; test detection coverage.
3. **Threat Hunting:** Investigate missed behavior independently using hypotheses and baselines.
4. **DFIR:** Reconstruct an evidence-based timeline from training artifacts.
5. **Purple Team:** Improve a control/detection, retest, and document before/after evidence.
6. **Optional CTI/BAS/AI:** Connect public reporting, repeated validation and local AI-assisted study.

I keep these future exercises scoped, consent-based, and isolated from household services. The advanced modules in this section are **planned**, not completed. I have already begun Stage 3 with an isolated network and a first packet capture, and I will use SENTINEL for deeper network-security/Blue Team study.

## Track 7 — Privacy, Personal Security and Self-Hosting

**Purpose:** Improve control over personal data and locally hosted services.

**Study**
- Digital footprint/data brokers, lawful removal requests, basic OSINT about one's own exposure and public records.
- Credential hygiene, passkeys/MFA, password managers, device encryption, threat modeling and private backups.
- DNS filtering with Pi-hole or AdGuard Home; browser/DNS privacy fundamentals.
- Self-hosting security: TLS, proxies, authenticated services, updates, service accounts and secure remote-access options.
- Understand the tradeoffs of cloud vs local service, reliability, maintenance and power consumption.

**Projects**
- Maintain a private privacy audit and removal-request tracker.
- Deploy a DNS filter in a test scope; compare allowed/blocked traffic and false positives.
- Create a sanitized security baseline for OMV, Plex and future containers.
- Consider Immich photo storage or a local documentation/knowledge server after evaluating hardware resources.
- Perform 3-2-1 backup planning; defer implementation until a second physical drive exists.

**Checkpoint:** Explain the threat model for each exposed service and demonstrate a repeatable privacy/security review.

## Track 8 — Home Automation, IoT and Smart Access

**Purpose:** Connect and automate home devices while keeping safety, privacy and availability central.

**Study**
- Home Assistant, integrations, automations, MQTT, REST/webhooks and event-driven rules.
- Ring integration capabilities and limitations; local vs cloud control; camera event privacy.
- ESP32/microcontrollers, GPIO, relays, sensors, power safety, BLE, NFC and RFID.
- PoE/IoT camera architecture, segmentation, device identity, monitoring, permissions and logs.
- Access-control principles: fail-safe vs fail-secure, lockout recovery, physical safety and mechanical override.

**Projects**
- Home Assistant dashboard showing permitted device/service states.
- Automation based on authorized Ring or local-camera events.
- ESP32 sensor feeding a local event/logging pipeline.
- Smart room-door access **prototype** using owned NFC/RFID/PIN components, secure enrollment, event logs, local fallback and physical emergency egress.
- Audit and harden an isolated IoT test device/network.

**Checkpoint:** An automation works predictably, can fail safely, and can be explained from trigger to action to log.

## Track 9 — SDR and RF Fundamentals

**Purpose:** Gain working knowledge of RF and software-defined radio through a small lawful receive-only project. The detailed study points are optional reference material, not required mastery.

**Study**
- Electromagnetic spectrum, wavelength/frequency, sampling, IQ data and waterfalls.
- Antennas, polarization, gain, impedance, bandwidth, link budgets and free-space path loss.
- Modulation: AM, FM, FSK, PSK, QAM and OFDM.
- Noise, SNR/SINR, filters, receiver dynamic range, sensitivity and selectivity.
- Legal passive reception, spectrum rules and responsible handling of received data.

**Projects**
- Begin with a receive-only RTL-SDR and a legal test or public signal source.
- Log spectrum observations with timestamp and receiver settings.
- Receive appropriate weather radio and public ADS-B aircraft transmissions, where permitted.
- Visualize and compare filters, antenna placement and signal quality.
- Create Python scripts for lawful passive RF measurements and graphs.

**Deliverables:** SDR setup notes, signal-identification notebook, waterfall examples and receiver measurement report.

## Track 10 — Weather Satellite Receiving Station

**Purpose:** Build a receive-only station that converts radio signals into weather imagery/data.

**Study**
- Satellite orbits/pass predictions, azimuth/elevation, Doppler shift and antenna choices.
- Satellite downlink frequency identification and legal reception rules.
- Receiver bandwidth, gain, timing, demodulation/decoding and image processing.
- Automation for pass scheduling, recording, decoding, metadata and archiving.

**Projects**
- Predict a pass and verify antenna/receiver preparation.
- Record and decode an appropriate currently receivable weather-satellite signal.
- Archive timestamped imagery and metadata on the NAS.
- Automate the permitted receive/decoding workflow and add status to a dashboard.

**Checkpoint:** Reproduce a satellite reception workflow and explain the signal path and main sources of error.

## Track 11 — Surveillance Technology Awareness and Detection

**Purpose:** Understand what modern surveillance infrastructure does, its technical limits and how to recognize it lawfully.

**Study**
- ALPR/LPR cameras (including Flock-type systems), camera optics, IR illumination, embedded compute, OCR and networking.
- PoE vs cellular backhaul, LTE/5G equipment, local storage vs cloud pipelines and typical camera security surfaces.
- Recognizing hardware by published specifications, public signage, photographs and public transparency data.
- Passive RF survey fundamentals and why signal source attribution is often uncertain.
- Public records, transparency reports and privacy implications; distinguish observations from conclusions.

**Projects**
- Build a **public-information / personally observed** equipment reference database, without exposing private location details.
- Compare hardware architecture of camera and IoT surveillance systems.
- Develop optional computer-vision classification from one's own images and approved datasets.
- Create an ethical/passive-survey note template: source, confidence, limitations and privacy safeguards.

**Boundary:** No tampering, evasion, interference, unauthorized access or attempts to defeat third-party surveillance systems.

## Track 12 — Controlled RF Interference and Resilience

**Purpose:** Understand the physics of interference and jamming **without radiating harmful signals**.

**Study**
- Narrowband/wideband interference, tones, swept signals, adjacent-channel effects and receiver overload.
- Link budgets, BER/PER, SNR, SINR, filtering, rejection, channel occupancy and spectrum interpretation.
- Controlled conducted setups using appropriate coax, attenuators, dummy loads, shielded enclosures and low-power test instruments.
- Anti-interference theory: filtering, robust coding, frequency diversity, spread-spectrum concepts, antenna orientation and shielding.

**Projects**
- Model interference mathematically or simulate it entirely in software.
- If suitable equipment is available, conduct a contained receiver impairment test with no over-the-air harmful emission.
- Record before/after link quality and investigate recovery.
- Write a short report comparing mitigation approaches.

**Checkpoint:** Explain which measurable parameters changed and why; do not build or operate a radiating jammer.

## Track 13 — RF Red / Blue / Purple Team

**Purpose:** Apply attack/defense thinking to RF reliability and monitoring in a lawful contained bench.

**Red-team-style characterization**
- Define safe test scope, characterize an owned receiver and document its limitations.
- Apply software-simulated or strictly conducted/shielded signal impairments.
- Measure reproducible performance changes and protocol behavior.

**Blue-team-style detection**
- Establish a noise floor and normal spectrum baseline.
- Detect anomalies in safe datasets and lab captures.
- Develop alerts based on occupancy, signal level and receiver error rates.
- Test filtering, shielding, placement or protocol configuration mitigations.

**Purple-team loop**
1. Record baseline.
2. Introduce a **contained/simulated** impairment.
3. Detect and characterize change.
4. Apply a mitigation.
5. Retest and compare.
6. Publish a sanitized analysis.

**Checkpoint:** A repeatable RF resilience test and detection/mitigation report.

## Track 14 — Wireless, Embedded Hardware and Cyberdeck

**Dedicated hands-on hardware syllabus:** [Cybersecurity Hardware & Tooling Curriculum](cybersecurity-hardware-toolkit.md). Includes Flipper Zero, Proxmark3, ChameleonUltra, Pwnagotchi, Wi-Fi monitoring adapters, WiFi Pineapple, RTL-SDR, HackRF/PortaPack, tinySA, YARD Stick One, USB Rubber Ducky, O.MG Cable, LAN Turtle, Bus Pirate, logic analyzers, USB-UART, JTAG tools, ChipWhisperer, ESP32, and cyberdecks. Hardware selections are **planned options, not an owned-equipment inventory**.

**Purpose:** Gain working knowledge of firmware, interfaces, wireless protocols and physical devices through one or two owned-hardware demos. Treat the full tooling list as optional exploration.

**Study**
- Microcontroller/embedded Linux fundamentals, UART, SPI, I2C, JTAG, flash storage and firmware images.
- Reading schematics, safe voltage/power practices, serial consoles and basic logic-analyzer traces.
- Bluetooth/BLE, RFID, NFC, IR and sub-GHz protocol concepts.
- Proxmark3, Flipper Zero and compatible tools for **owned test tags and systems only**.
- Firmware extraction/review of owned hardware, format inspection and common embedded security mistakes.
- HackRF-class hardware only after RF fundamentals and applicable legal/containment requirements are understood.

**Projects**
- Assemble a **cyberdeck** for learning, documentation and portable authorized diagnostics.
- Interrogate a self-built NFC/RFID access-control demo.
- Examine known/safe test firmware and document configuration/security findings.
- Make a sensor or accessory integration through GPIO/serial.
- Compare Bluetooth/BLE device behaviors with consent and privacy controls.

**Checkpoint:** Demonstrate one hardware protocol and one reproducible firmware or device-security analysis in a controlled environment.

## Track 15 — Local AI Agents and Infrastructure Operations (later expansion)

**Purpose:** Add useful capabilities to the local AI tutor **after** its basic offline tutoring function is stable.

**Study**
- Tool calling, structured JSON outputs, simple agent loops, task planning and constrained execution.
- Read-only service integrations for Proxmox, NAS, Plex, Home Assistant and eventually Wazuh.
- Secure API tokens, service identities, network isolation, audit logs, prompts as untrusted input, and approval gates.
- Evaluation: hallucinations, unsafe tool requests, permission failures, timeout handling and rollback.

**Possible agents**
- **Infrastructure:** NAS health, free disk space, VM state and host load.
- **Media:** Read-only Plex library inventory or metadata hygiene.
- **Automation:** Propose (do not silently perform) Home Assistant actions.
- **Privacy:** Summarize outstanding personal data/privacy tasks.
- **Security Analyst:** Explain approved alerts, correlate sanitized telemetry and quiz response decisions.
- **Recovery:** Remind about backup health and guide restore rehearsal when backup media exists.

**Checkpoint:** A useful read-only agent works with bounded permissions and a visible audit trail. Privileged changes require explicit human approval.

## Track 16 — Mission Control and Long-Term Integration

**Purpose:** Combine working services into one understandable picture of the homelab.

**Dashboard areas (as services actually become available)**
- Dell compute/Proxmox and lab VM status.
- Pi-NAS storage capacity, SMART tests and Docker container health.
- Plex availability and media/storage growth.
- Home Assistant, Ring/local cameras and smart access status.
- Home networking, authorized security sensors, SIEM and incident alerts.
- SDR activity and weather satellite receive jobs.
- Backup status **only after** real independent backups exist.
- AI tutor/agent summaries, explicit proposed actions and audit events.

**Projects**
- Define a structured inventory of services and their dependencies.
- Build a read-only status dashboard with a simple uptime/health history.
- Alert only on actionable changes; suppress duplicate/noisy alerts.
- Write an operator runbook for network outages, failing disks, stopped services and compromised lab VMs.
- Periodically validate security boundaries between home, NAS, media, IoT and test environments.

**Checkpoint:** A dashboard tells what is running, what is broken, why it matters and where to find the documented recovery steps.

---

## Optional certification crosswalk (not a requirement)

These tracks can reinforce knowledge for **CompTIA A+**, **Network+**, **Security+**, **Linux+**, and introductory **AWS** concepts. The projects are pursued for curiosity and hands-on understanding; certifications are optional reference points, not deadlines.

| Knowledge area | Related tracks |
| --- | --- |
| Hardware, operating systems, troubleshooting | 0, 2, 8, 14 |
| IP networking, wireless and protocols | 2, 6, 9 |
| Security controls, logs, risk, incident response | 4, 5, 6, 7 |
| Linux, automation and scripting | 0, 2, 3 |
| Services, virtualization and architecture | 1, 2, 15, 16 |
| RF/signal processing and hardware | 9–14 |

## Earlier infrastructure starting checklist (historical)

Before beginning Stage 3, I planned to compare the deployed systems with the intended homelab design, finish any necessary operational setup, and revisit the remaining ORACLE tutor work. I now maintain outstanding reliability and AI-tutor tasks separately rather than treating them as barriers to network-security training.

## My next SENTINEL session (planned)

1. I will diagram one test client, its DNS resolver, and a local test service, identifying the connections I expect.
2. I will record idle activity inside an authorized test environment, then make two controlled requests to a local test service and note their timing.
3. I will compare the captures in Wireshark, identifying source, destination, protocol, time, and supporting packets. I will check whether the second request required a fresh DNS query.
4. I will keep the raw capture private and document one observation, one explanation to test, and one open question in my [SENTINEL](#sentinel) notebook.


## Guiding principle

**Build something interesting → understand it → secure it → break it safely in an approved environment → observe what happened → improve it → document the process.**

I set no arbitrary deadline. My homelab is a place to experiment and learn.
