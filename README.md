# Network Design Lab — Healthcare Facility

A documented network design for **Serenity Springs Assisted Living** (the same 150-bed facility modeled in my [Active Directory Home Lab](https://github.com/KRB2075/Active-Directory-Home-Lab)). This project applies the fundamentals from the *Bits and Bytes of Computer Networking* course — the OSI/TCP-IP model, subnetting, VLANs, DNS/DHCP, and structured troubleshooting — to a realistic clinical environment.

The goal isn't just "draw a network." It's to show the reasoning: why the network is segmented the way it is, how addresses are planned, and how to troubleshoot it methodically when something breaks.

---

## Contents

| File | What's inside |
|------|---------------|
| [`01-network-design.md`](./01-network-design.md) | Topology, VLAN segmentation strategy, and the labeled diagram |
| [`02-ip-addressing-plan.md`](./02-ip-addressing-plan.md) | Subnetting plan (VLSM), per-VLAN address allocation, DHCP scopes |
| [`03-dns-dhcp.md`](./03-dns-dhcp.md) | How DNS and DHCP work and how they're configured here |
| [`04-osi-troubleshooting.md`](./04-osi-troubleshooting.md) | The OSI model as a troubleshooting framework, with worked examples |

---

## The scenario

Serenity Springs needs a network that:

- Keeps **clinical systems** (EHR, nursing stations) isolated from **guest Wi-Fi** and **medical devices**
- Segments traffic for security and to limit the blast radius of any one compromise (HIPAA-relevant)
- Provides reliable automatic addressing (DHCP) and name resolution (DNS)
- Can be troubleshot quickly when a workstation or a whole floor loses connectivity

---

## Network at a glance

```
                          Internet
                              |
                       [ Firewall / Router ]
                              |
                       [ Core L3 Switch ]  (inter-VLAN routing)
        ______________________|______________________________
       |            |             |            |              |
   VLAN 10      VLAN 20       VLAN 30      VLAN 40        VLAN 99
   Clinical     Admin/Back    Medical      Guest          Management
   Workstations Office        Devices      Wi-Fi          (switches,
   + Nursing                  (IoT)                         APs, iLO)
```

Each VLAN is its own subnet (details in the [IP plan](./02-ip-addressing-plan.md)). Inter-VLAN traffic is routed and filtered at the core switch / firewall — e.g., Guest cannot reach Clinical, and Medical Devices are tightly restricted.

---

## Skills demonstrated

- **TCP/IP & OSI model** — applied to design and troubleshooting, not just memorized
- **Subnetting / VLSM** — right-sizing subnets to each department instead of one flat network
- **VLAN segmentation** — isolating clinical, guest, and device traffic for security
- **DNS & DHCP** — automatic addressing and name resolution, including scope options
- **Structured troubleshooting** — isolating faults layer by layer
- **Network documentation** — the diagrams and address plans a real IT team maintains

---

## Related projects

- [Active-Directory-Home-Lab](https://github.com/KRB2075/Active-Directory-Home-Lab) — the AD/DNS/DHCP environment that lives on this network
- [IT-Support-Knowledge-Base](https://github.com/KRB2075/IT-Support-Knowledge-Base) — the connectivity troubleshooting runbook

## License

MIT — see [LICENSE](./LICENSE).
