# Build Log — 2026-12-28: Stage 3 Lesson 1 — Isolated Network Lab

**Status:** Lab setup and baseline IPv4 isolation checks complete. **User packet-capture exercise pending.**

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

## Lesson 1 — Learner-owned exercise (not yet completed)
1. Open the analyst VM's Proxmox console.
2. Use `tcpdump` on its guest NIC to capture **ARP and ICMP** traffic to a `.pcap` file (requires capture privileges).
3. From the second VM, send a small number of ICMP echo requests to the analyst VM.
4. Stop capture, read the `.pcap` with `tcpdump -r`, and identify source/destination addresses, ARP resolution (if not already cached), ICMP echo requests, and echo replies.
5. Explain the difference between a MAC address and an IP address, and why ARP resolution is needed on an IPv4 LAN.
6. Write a brief evidence-based summary. Save only a **synthetic lab capture** with no personal or home-network traffic.

Suggested example (run **on the analyst VM**, replacing only the output filename):

```bash
sudo tcpdump -i ens18 -n -e -w lesson1-arp-icmp.pcap 'arp or icmp'
```

The capture requires suitable privilege; if `sudo` is not configured, use the administrator-approved console privilege mechanism. If ARP is absent, the neighbor entry may already be cached. Do not disrupt existing connectivity just to force ARP traffic.

## Remaining checklist
- [x] Standalone isolated bridge created and management bridge left intact.
- [x] Two lightweight VMs boot and communicate across the lab.
- [x] Basic routes, host forwarding, bridge attachments, and intended isolation checked.
- [ ] User captures and analyzes traffic, including ARP and ICMP when observable.
- [ ] Save sanitized evidence, training notes, and baseline snapshot(s) if supported.
- [ ] Confirm snapshots and any guest changes after the initial setup.

## Tools and next lesson
Only the three verified packages above are claimed as installed. **Wireshark/TShark, Nmap, curl, Python, and other tools were not confirmed installed** during this lesson. Prefer examining the exported PCAP in Wireshark on a trusted workstation rather than introducing a desktop into the minimal Debian VMs. Introduce Nmap, TShark, Netcat, and Python only when a project needs them.

**Next lesson:** Characterize ARP/ICMP/TCP/UDP traffic, perform limited Nmap discovery against the explicitly owned lab guests, and investigate the resulting packet captures. Optional TryHackMe/HTB Academy reinforcement is separate from the isolated lab and should run in the platforms' own authorized environments.

## Credential hygiene
A password-like string appeared in an earlier planning document and was removed. If it was a real password, rotate it; removing text from a document does not guarantee removal from revision history. Do not commit credentials or actual network topology to this repository.
