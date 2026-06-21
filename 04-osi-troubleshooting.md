# 04 - The OSI Model as a Troubleshooting Framework

The OSI model isn't just exam trivia — it's the most useful mental checklist for diagnosing network problems. Work it **bottom-up**: confirm each layer before moving up. The problem reveals itself at the lowest layer that's broken.

---

## The 7 layers (with what breaks at each)

| # | Layer | Job | Common failure | Check with |
|---|-------|-----|----------------|------------|
| 7 | Application | The app/protocol (HTTP, SMTP, EHR) | App misconfig, service down | App logs, browser |
| 6 | Presentation | Format/encryption (TLS) | Cert errors, encoding | Cert details |
| 5 | Session | Maintains connections | Session timeouts | App behavior |
| 4 | Transport | TCP/UDP, ports | Port blocked, firewall | `Test-NetConnection -Port` |
| 3 | Network | IP, routing | Wrong IP/subnet/gateway, no route | `ipconfig`, `ping`, `tracert` |
| 2 | Data Link | MAC, switching, VLAN | Wrong VLAN, switch port, ARP | switch port, `arp -a` |
| 1 | Physical | Cables, signal, NIC | Unplugged, dead port, bad NIC | link lights, swap cable |

> Mnemonic (layer 1→7): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.

---

## The method: bottom-up

```
Layer 1 → cable plugged in? link light? right port?
Layer 2 → on the correct VLAN? switch port up? MAC learned?
Layer 3 → valid IP/mask/gateway? can you ping the gateway?
Layer 4 → is the destination port open / not firewalled?
Layer 7 → is the actual service/app up and configured?
```

Fix at the **lowest** broken layer — everything above depends on it.

---

## Worked example 1 — "I can't reach the EHR"

A nurse on VLAN 10 reports the EHR won't load.

1. **L1:** link light is on, cable seated. ✓
2. **L2:** switch port shows the right VLAN (10). ✓
3. **L3:** `ipconfig` shows `169.254.x.x` — **APIPA**. ✗ No DHCP lease.
   - Root cause: the DHCP relay (IP helper) on the VLAN 10 gateway was missing after a config change, so Discover broadcasts never reached the DC.
   - Fix: restore the helper-address; `ipconfig /renew` → client gets `10.20.10.137`.
4. **L3 recheck:** `ping 10.20.10.1` (gateway) ✓, `ping 10.20.10.10` (DC/EHR DNS) ✓
5. **L4/L7:** EHR loads. ✓

**Lesson:** the symptom was at the app layer, but the fault was at Layer 3. Bottom-up found it in one pass.

---

## Worked example 2 — "Whole admin wing is down"

Multiple users on VLAN 20 lose access at once.

1. **Scope first:** many users, one VLAN → not a single PC, look at shared infrastructure.
2. **L1/L2:** the access switch's trunk uplink to the core is down (no link light on the uplink port).
3. Fix: reseat/replace the uplink; VLAN 20 traffic resumes.

**Lesson:** "one vs. many" instantly tells you whether to troubleshoot a device or the infrastructure. Many users + one segment = look at the switch/uplink, not the clients.

---

## Quick command reference

| Command | Layer | Use |
|---------|-------|-----|
| `ipconfig /all` | 3 | IP, mask, gateway, DNS, DHCP |
| `ping <gateway>` | 3 | Local reachability |
| `ping 8.8.8.8` | 3 | Internet by IP (routing) |
| `ping google.com` | 3+7 | DNS resolution working |
| `tracert <dest>` | 3 | Where the path breaks |
| `Test-NetConnection <host> -Port <n>` | 4 | Is the port open / firewalled |
| `arp -a` | 2 | MAC ↔ IP mappings |
| `nslookup <name>` | 7 | DNS query test |
| `ipconfig /flushdns` | 7 | Clear stale DNS cache |

---

## Related

- [IT-Support-Knowledge-Base — network connectivity runbook](https://github.com/KRB2075/IT-Support-Knowledge-Base/blob/main/runbooks/network-connectivity.md)
- [Active-Directory-Home-Lab — troubleshooting](https://github.com/KRB2075/Active-Directory-Home-Lab/tree/main/06-Troubleshooting)
