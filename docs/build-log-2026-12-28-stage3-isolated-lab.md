# Build Log — 2026-12-28: Stage 3 Lesson 1 — Isolated Network Lab

**Status:** **Lesson 1 complete — lab setup, initial isolation checks, packet capture, baseline snapshots and local documentation.** Packet-capture results and snapshot completion are recorded from the owner's December 28, 2026 setup notes; the raw PCAP has not been independently reviewed in this repository.

## Objective
Prepare a small, safely segmented Proxmox training network to practice traffic generation, packet capture, protocol analysis, authorized reconnaissance, and incident investigation.

## Architecture (sanitized)

```text
                       Proxmox host (THE FORGE)
                      /                         \
         vmbr0: existing management          vmbr1: isolated lab switch
         physical NIC + existing LAN         no physical uplink, NAT or gateway
                 |                             /             \
         Existing services              VM 102 Analyst      VM 103 Target
                                     private lab subnet (addresses withheld)
```

All actual LAN addresses and guest IP assignments are intentionally omitted from this public repository. Refer to the owner's private infrastructure inventory for those details.

## Configuration and observed results
- Preserved the existing physical-interface/management bridge and backed up the network configuration before editing.
- Added a standalone Proxmox Linux bridge (`vmbr1`) with no physical port, configured IPv4 host address, configured gateway, or NAT.
- A kernel-assigned **IPv6 link-local address** appeared on the bridge; this is distinct from a configured routable management address and should be considered in future isolation reviews.
- Created **VM 102 (stage3-analyst)** and **VM 103 (stage3-target)** on the isolated bridge.
- Each guest runs **Debian 13.8 amd64**, with **1 vCPU, 1 GiB RAM, and 16 GiB disk**.
- Each uses one VirtIO guest network interface; there is **no default route or configured DNS**.
- Minimal console-only installation: no desktop environment or SSH server. A non-root user is available; root login is disabled.
- Verified `iproute2`, `iputils-ping`, and `tcpdump` on **both guests**. tcpdump version reported **4.99.5** with libpcap **1.10.5**.
- Transferred required packages from an offline installation medium, which was then unmounted and detached.
- Guest-to-guest ping succeeded **3/3**. Routes toward the home gateway and an Internet test address were unreachable; the single external ping also failed.
- At validation time, host IP forwarding was off, inspected NAT/bridge rules were empty, and the new bridge had only the intended guest firewall interfaces.
- Existing Proxmox management and local services remained responsive after the network configuration reload.

## Isolation limits
A private Linux bridge without an uplink is a good first training boundary, **not a universal security guarantee**. Neither guest should be dual-homed or configured to forward traffic. The hypervisor and its console still have management access; automatic IPv6 behavior, host firewall policies, guest privileges, and any future network changes should be reviewed before higher-risk experiments.

## Lesson 1 — Packet capture completed

According to the December 28 local lesson record:

- On **VM 102 (`stage3-analyst`)**, `tcpdump` recorded ARP and ICMP traffic on the guest's `ens18` interface into a `.pcap` under the lab user's home directory.
- **VM 103 (`stage3-target`)** sent **three ICMP echo requests** to the analyst. All three echo replies arrived (**0% loss**).
- `tcpdump` reported **10 packets captured, 0 dropped**.
- The saved trace was reported to contain **three ICMP request/reply pairs** (six frames) and **two ARP request/reply pairs** (four frames).
- ARP maps local IPv4 addresses to Ethernet MAC addresses. In this capture, the ARP frames were observed **after the ping packets**; the capture by itself does **not** explain why. Do not present an unverified explanation as established fact.
- The observed flow remained between the two isolated training guests, not the real home network.

Representative capture command (run on the analyst VM):

```bash
sudo tcpdump -i ens18 -n -e -w lesson1-arp-icmp.pcap 'arp or icmp'
```

**Evidence note:** The PCAP is stored in the private lab, not this public repository. Reported packet counts are transcribed from the owner's setup record; no packet-level source evidence has been uploaded or audited here.

## Snapshots and completion checklist

- [x] Standalone isolated bridge created; management bridge left intact.
- [x] Two lightweight Debian VMs boot and communicate inside the lab.
- [x] Guest routes, host forwarding, bridge attachments and basic IPv4 isolation checks completed.
- [x] ARP/ICMP traffic captured and summarized in the owner's local notes.
- [x] Proxmox baseline snapshots named `lesson1-baseline` created for both VMs; both reported **OK**. Snapshots **include RAM**.
- [x] Local Lesson 1 text documentation created.
- [ ] Optional: independently review saved `.pcap` in Wireshark and include sanitized annotated evidence in a future portfolio write-up.

Snapshots are **local rollback points, not independent backups**. Preserve offline copies before any future high-impact lab experiments.

### How to resume the lab

Start VM 102 and VM 103 in Proxmox, then sign in using their console sessions. Neither VM runs SSH or a desktop by default. When finished, use a **graceful guest shutdown**; avoid forced stops unless necessary.

## Tools and next lesson
Only the three verified packages above are claimed as installed. **Wireshark/TShark, Nmap, curl, Python, and other tools were not confirmed installed** during this lesson. Prefer examining the exported PCAP in Wireshark on a trusted workstation rather than introducing a desktop into the minimal Debian VMs. Introduce Nmap, TShark, Netcat, and Python only when a project needs them.

**Next lesson:** Build on the completed capture by characterizing ARP/ICMP/TCP/UDP traffic, performing limited Nmap discovery against the explicitly owned lab guests, and investigating the resulting packet captures. Optional TryHackMe/HTB Academy reinforcement is separate from the isolated lab and should run in the platforms' own authorized environments.

## Credential hygiene
A password-like string appeared in an earlier planning document and was removed. If it was a real password, rotate it; removing text from a document does not guarantee removal from revision history. Do not commit credentials or actual network topology to this repository.
