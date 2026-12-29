# Local AI Assistant and Agents

I use this section to document the local AI infrastructure I've built and the agents I may develop as my cybersecurity projects create practical needs.

## Current status — deployed infrastructure

I deployed my local AI services on a Dell OptiPlex running Proxmox, separate from the Raspberry Pi NAS and Plex workload. My Ubuntu guest runs Ollama and Open WebUI. I previously tested a GPU-primary model route through my Windows workstation with a CPU fallback on the Dell.

I also deployed a separate n8n automation environment and completed scheduled health-check and Telegram notification exercises. Those results are documented in my [Stage 2.5 build log](../docs/build-log-2026-12-28-stage2-automation.md).

**What I have not yet verified:** I have not documented a successful end-to-end offline tutor using a private study library, or a working remote Ollama API integration from n8n. A healthy Open WebUI response is not proof that those functions work. I am not claiming that a full agent framework or autonomous remediation system is deployed.

I started the [Stage 3 isolated network lab](../docs/build-log-2026-12-28-stage3-isolated-lab.md) after reaching a useful infrastructure milestone. I no longer treat completion of every AI feature as a prerequisite for learning cybersecurity.

## My learning goals (planned)

I want to develop an offline-capable cybersecurity tutor that can:

- Explain Linux, networking, packet analysis, programming, and security concepts.
- Quiz me and provide progressively stronger hints instead of immediately giving answers.
- Reference my selected local notes and training documents, with clear attribution.
- Review sanitized lab notes and help me identify gaps in my reasoning.
- Operate without a cloud inference service once I have the required local models and documents.
- Use read-only access by default and request explicit approval for privileged changes.

I will test these capabilities independently and document actual evidence before labeling them complete. An offline test with local documents remains **planned**.

## Agent concepts (planned, not deployed)

### Infrastructure agent

I may give a narrowly scoped agent read-only access to selected Proxmox, NAS, and Docker health information.

### Home automation agent

I may integrate allowlisted Home Assistant actions and selected Ring or Home Assistant event summaries if I deploy those services.

### Media agent

I may add read-only Plex inventory and storage-growth reporting, and later consider Jellyfin or Immich metadata tools.

### Privacy agent

I may use local checklists and sanitized privacy logs without storing secrets in GitHub.

### Security analyst agent

I plan to experiment with reviewing permitted Wazuh, Sysmon, Suricata, or network telemetry as those tools enter my lab.

### Recovery agent

I may build backup-verification and recovery-assistance exercises. I will not give an AI model unrestricted remediation privileges.

## My safety rules

I keep agents narrowly permissioned. I will not give them blanket root or shell access, or expose personal NAS contents unnecessarily. I plan to use independent authorization and action-specific approval for any operation that changes data, permissions, network exposure, security settings, or service state.

Possible read-only/allowlisted tool interfaces **to evaluate later**:

```text
get_proxmox_status()
get_nas_health()
check_backups()
start_lab_vm()       # approval required
stop_lab_vm()        # approval required
```

These are **illustrative future interfaces**, not claims that these functions currently exist.

## Future technologies to evaluate

I may use Python services, narrowly scoped Proxmox and NAS APIs, Home Assistant, structured audit logs, and SIEM telemetry if a hands-on exercise requires them. My default approach is to implement the smallest working, verifiable tool rather than build an elaborate agent platform in advance.

I keep network addressing, API keys, access tokens, passwords, private source data, and operational recovery details outside this public repository.
