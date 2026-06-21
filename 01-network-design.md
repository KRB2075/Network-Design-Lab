# 01 - Network Design

This document covers the physical/logical topology and the VLAN segmentation strategy for Serenity Springs. The driving principle is **segmentation**: separate traffic by function so a problem (or a breach) in one zone doesn't spill into the others — which is both good networking and a HIPAA-relevant security control.

---

## Logical topology

```
                                Internet
                                    |
                          +---------------------+
                          |  Edge Firewall /    |
                          |  Router (gateway)   |
                          +---------------------+
                                    |
                          +---------------------+
                          |  Core Layer-3 Switch |  <- inter-VLAN routing + ACLs
                          +---------------------+
              ______________________|________________________________
             |          |            |              |                 |
        +---------+ +---------+ +-----------+ +-------------+ +---------------+
        | VLAN 10 | | VLAN 20 | |  VLAN 30  | |   VLAN 40   | |    VLAN 99    |
        | Clinical| | Admin   | |  Medical  | |  Guest WiFi | |  Management   |
        |  + RNs  | | office  | |  devices  | |  (isolated) | | (switch/AP mgmt)|
        +---------+ +---------+ +-----------+ +-------------+ +---------------+
             |          |            |              |                 |
        Access switches / wireless APs (802.1Q trunks to core)
```

---

## VLAN segmentation strategy

| VLAN | Name | Purpose | Who/what | Key restriction |
|------|------|---------|----------|-----------------|
| 10 | Clinical | EHR access, nursing stations, clinical workstations | RNs, LPNs, providers | Can reach EHR servers; **no** inbound from Guest |
| 20 | Admin | Billing, scheduling, front office | Administration staff | Separate from clinical; limited cross-talk |
| 30 | Medical Devices | Networked clinical/IoT devices | Monitors, imaging, infusion, etc. | Locked down — only talks to specific servers, no internet |
| 40 | Guest Wi-Fi | Resident/visitor internet | Personal devices | **Internet only** — fully isolated from all internal VLANs |
| 99 | Management | Switch/AP/console management | Network gear, IT only | Reachable only from IT / VLAN 99 |

**Why segment this way**

- **Least privilege at the network layer.** Guest devices physically cannot route to clinical systems. Medical devices (often unpatched and hard to secure) are quarantined so a compromised device can't pivot to the EHR.
- **Containment.** If ransomware lands on an admin PC, VLAN boundaries + ACLs slow or stop lateral movement.
- **Performance & clarity.** Broadcast domains stay small; troubleshooting is scoped to a department.
- **Compliance.** Isolating systems that touch ePHI supports HIPAA's "minimum necessary" and access-control expectations.

---

## Inter-VLAN access policy (high level)

Enforced with ACLs on the core switch / firewall:

| From → To | Clinical | Admin | Devices | Guest | Mgmt |
|-----------|----------|-------|---------|-------|------|
| **Clinical** | — | limited | to device servers | ✗ | ✗ |
| **Admin** | limited | — | ✗ | ✗ | ✗ |
| **Devices** | to specific servers only | ✗ | — | ✗ | ✗ |
| **Guest** | ✗ | ✗ | ✗ | — | ✗ |
| **Mgmt (IT)** | ✓ | ✓ | ✓ | ✓ | — |

`✓` allowed · `✗` blocked · "limited" = only required ports/hosts.

---

## Physical notes

- **Core/distribution:** one Layer-3 switch handles inter-VLAN routing; the edge firewall handles internet + perimeter filtering.
- **Access layer:** access switches per floor/wing, 802.1Q trunk uplinks carrying all VLANs to the core.
- **Wireless:** APs broadcast separate SSIDs mapped to VLAN 10 (staff, WPA2/3-Enterprise) and VLAN 40 (Guest, isolated portal).
- **Redundancy (future):** dual uplinks + a second core switch would remove the single point of failure; noted as a roadmap item.

---

## Next

See [02-ip-addressing-plan.md](./02-ip-addressing-plan.md) for the subnetting math and per-VLAN address allocation.
