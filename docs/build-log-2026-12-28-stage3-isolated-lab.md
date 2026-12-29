# TECHIE — Stage 3, Lesson 1: Isolated Network Lab

**Date:** December 28, 2026  
**Status:** Complete  
**Focus:** Network isolation, Linux networking, ARP, ICMP, and packet capture

## Objective

I built an isolated two-machine virtual network using Proxmox VE to establish a controlled environment for cybersecurity training. My goals were to verify connectivity and isolation, observe known network traffic, and practice evidence-based packet analysis.

## Environment and architecture

I preserved the existing Proxmox management bridge (`vmbr0`). Before making changes, I backed up and compared the network configuration to avoid disrupting management access.

I then added `vmbr1`, an isolated Linux bridge with no physical uplink, configured host IP address, gateway, or NAT. The bridge received an automatic IPv6 link-local address, which I recorded as a consideration for future isolation reviews. After the network reload, Proxmox and the services I checked were still responsive.

```text
Proxmox host
├── vmbr0 — existing management bridge and physical uplink
└── vmbr1 — isolated lab bridge, no physical uplink
    ├── Analyst VM — Debian
    └── Target VM  — Debian
```

I kept the actual internal addressing and management details in my private infrastructure notes, not in this public report.

I installed **Debian 13.8 AMD64** on two minimal VMs, one for analysis and one for generating controlled test traffic.

| Resource | Each VM |
| --- | --- |
| CPU | 1 vCPU |
| RAM | 1 GiB |
| Storage | 16 GiB |
| Network | VirtIO interface (`ens18`) on `vmbr1` |
| Gateway / default route | None |
| DNS | Not configured |
| Access | Console-only; no desktop or SSH server |

## Tools and offline installation

I verified that `iproute2` and `iputils-ping` were available. The local Debian DVD package index did not provide tcpdump, so I installed tcpdump and libpcap using Debian packages transferred on temporary offline media. I then detached that media.

Both VMs reported:

| Tool | Version |
| --- | --- |
| tcpdump | 4.99.5 |
| libpcap | 1.10.5 |

During setup, I also used `sha256sum -c` to verify the Debian installation image (OK), `sudo apt-cdrom add` to register the installation media, and `tcpdump --version` to confirm the installed tool versions.

## Connectivity and isolation validation

I verified that both machines booted with their intended addresses and no default route.

| Validation | Observed result |
| --- | --- |
| Analyst-to-target connectivity | 3 of 3 ping replies |
| Routes toward management and external test networks | Network is unreachable |
| External ping | Unreachable |
| Host forwarding | Disabled |
| Inspected NAT and bridge rules | No unexpected rules found |
| Proxmox and checked services after reload | Responsive |

I confirmed that `vmbr1` had only the expected guest firewall interfaces. These results established a useful baseline for my isolated lab, although they do not establish that every possible network path or future configuration is safe.

## Packet-capture exercise

I ran tcpdump on the analyst VM to save only ARP and ICMP frames:

```bash
sudo tcpdump -i ens18 -n -e -w lesson1-arp-icmp.pcap 'arp or icmp'
```

I generated **three ICMP echo requests** from the target to the analyst. All three replies arrived with **0% packet loss**. I stopped the capture with Ctrl+C and read it back with numeric addresses and Ethernet headers:

```bash
tcpdump -nn -e -r lesson1-arp-icmp.pcap
```

My recorded results were:

- **10 packets captured, 0 dropped**
- **3 ICMP echo request/reply pairs** (6 packets)
- **2 ARP request/reply pairs** (4 packets)

I paired the ICMP echoes using their sequence numbers. ARP showed the relationship between local IPv4 addresses and Ethernet MAC addresses.

In this trace, the ARP frames appeared **after** the ICMP exchanges. I recorded that ordering without assigning a cause because the capture alone does not explain it.

I retained the PCAP privately. The packet counts here are based on my saved lesson notes; the raw capture is not published or independently reviewed in this repository.

## Evidence, snapshots, and recovery

I created a `lesson1-baseline` snapshot for each VM after the capture and validation steps. Both Proxmox snapshot tasks reported **OK**, and both snapshots included guest RAM.

These snapshots are **local restore points, not independent backups**. I also retained my detailed setup notes and evidence in my private environment.

To resume the lab, I start the two VMs through Proxmox and use their console sessions. When finished, I shut them down gracefully instead of forcing them off.

## Skills practiced

Through this lesson, I practiced:

- Proxmox Linux bridges and virtual-network segmentation
- Minimal Debian VM deployment and console administration
- Static addressing, routing inspection, and connectivity tests
- Offline software installation and integrity verification
- tcpdump capture filters, PCAP recording, and readback
- ARP, Ethernet addressing, and ICMP echo analysis
- Verification, documentation, and local VM rollback

## Lessons learned

I learned to verify network isolation with observed behavior and configuration checks rather than assuming a private bridge is sufficient by itself. I also practiced separating **what I observed** from **why I think it happened**—a distinction that matters in security investigations.

My isolated lab is ready for controlled follow-up exercises without altering the existing household network.

## Next: Lesson 2 (planned)

I plan to inspect saved traffic with Wireshark, generate and analyze TCP/UDP connections, introduce bounded Nmap discovery against the two owned lab guests, and reinforce the concepts through authorized TryHackMe and Hack The Box Academy exercises.

These activities are **planned**, not claimed as completed in this report.
