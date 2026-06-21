# 02 - IP Addressing Plan

This is the subnetting plan for Serenity Springs. Rather than one flat `/24`, each VLAN gets its own subnet sized to its host count — this is **VLSM (Variable Length Subnet Masking)**: give each segment only as many addresses as it needs.

The facility uses the private block **`10.20.0.0/16`** (RFC 1918), carved into per-VLAN subnets.

---

## Subnet allocation

| VLAN | Name | Subnet (CIDR) | Mask | Usable range | Usable hosts | Gateway |
|------|------|---------------|------|--------------|--------------|---------|
| 10 | Clinical | `10.20.10.0/24` | 255.255.255.0 | .1 – .254 | 254 | `10.20.10.1` |
| 20 | Admin | `10.20.20.0/25` | 255.255.255.128 | .1 – .126 | 126 | `10.20.20.1` |
| 30 | Medical Devices | `10.20.30.0/24` | 255.255.255.0 | .1 – .254 | 254 | `10.20.30.1` |
| 40 | Guest Wi-Fi | `10.20.40.0/23` | 255.255.254.0 | .1 – 41.254 | 510 | `10.20.40.1` |
| 99 | Management | `10.20.99.0/28` | 255.255.255.240 | .1 – .14 | 14 | `10.20.99.1` |

**Sizing rationale**

- **Clinical /24 (254 hosts):** plenty of headroom for workstations, nursing stations, and staff laptops.
- **Admin /25 (126 hosts):** the back office is smaller; a /25 avoids wasting a full /24.
- **Devices /24:** networked medical/IoT devices add up fast; room to grow.
- **Guest /23 (510 hosts):** residents + visitors bring multiple personal devices each; the larger pool prevents DHCP exhaustion.
- **Management /28 (14 hosts):** only switches, APs, and management interfaces — tiny by design.

---

## How the /25 and /28 break down (the subnetting math)

**Admin `/25`** — borrowing 1 bit from the last octet splits a /24 into two /25s:
- Block size = `256 − 128 = 128` addresses per subnet
- `10.20.20.0/25` → network `.0`, first host `.1`, last host `.126`, broadcast `.127`
- (`10.20.20.128/25` is reserved/free for a future split)

**Management `/28`** — 4 host bits (`2^4 = 16` addresses, 14 usable):
- Block size = `256 − 240 = 16`
- `10.20.99.0/28` → network `.0`, hosts `.1–.14`, broadcast `.15`

This is the core VLSM skill: pick a mask whose block size ≥ (hosts + 2 for network/broadcast), then walk the blocks.

---

## Static vs. DHCP within each subnet

A consistent convention across all VLANs:

| Range | Use |
|-------|-----|
| `.1` | Default gateway (VLAN interface on the core switch) |
| `.2 – .9` | Network infrastructure (DNS, DHCP relay, etc.) |
| `.10 – .49` | Static servers / printers / fixed devices |
| `.100 – .200` (or scope max) | **DHCP pool** for clients |
| `.201 – .254` | Reserved for future static assignments |

---

## DHCP scopes

| VLAN | Scope range | Options handed out |
|------|-------------|--------------------|
| 10 Clinical | `10.20.10.100 – .200` | GW `10.20.10.1`, DNS `10.20.10.10`, domain `serenitysprings.local` |
| 20 Admin | `10.20.20.50 – .120` | GW `10.20.20.1`, DNS `10.20.10.10` |
| 30 Devices | `10.20.30.100 – .200` | GW `10.20.30.1` (reservations preferred for devices) |
| 40 Guest | `10.20.40.10 – 41.250` | GW `10.20.40.1`, public DNS, captive portal |

Because the DHCP server (the AD DC at `10.20.10.10`) lives on VLAN 10, the other VLANs use an **IP helper / DHCP relay** on their gateway interfaces to forward DHCP requests across the subnet boundary. (Medical devices ideally use DHCP **reservations** so each device always gets the same address — easier to firewall and audit.)

---

## Next

See [03-dns-dhcp.md](./03-dns-dhcp.md) for how DNS and DHCP actually work and tie into the AD lab.
