# 03 - DNS & DHCP

These two services are what make a network usable to humans and clients. DHCP hands out addresses automatically; DNS turns names into addresses. This doc explains both at a fundamentals level and shows how they're configured for Serenity Springs (and how they connect to the [AD lab](https://github.com/KRB2075/Active-Directory-Home-Lab)).

---

## DHCP — automatic addressing

**What it does:** assigns IP address, subnet mask, default gateway, and DNS servers to clients so nobody configures them by hand.

**The DORA exchange** (worth knowing cold for interviews):

1. **Discover** — client broadcasts "is there a DHCP server?"
2. **Offer** — server offers an available address.
3. **Request** — client requests that offered address.
4. **Acknowledge** — server confirms and records the lease.

**Lease:** an address is "leased" for a set time (e.g., 8 days). The client renews at ~50% of the lease. This lets addresses recycle as devices come and go.

**Scope options** delivered with the address:
- `003` Router (default gateway)
- `006` DNS servers
- `015` DNS domain name

**Cross-VLAN DHCP (relay).** DHCP Discover is a *broadcast*, and broadcasts don't cross subnets. Since our DHCP server sits on VLAN 10, each other VLAN's gateway runs an **IP helper-address** that relays client requests to `10.20.10.10`. Without the relay, clients on VLANs 20/30/40 would get no lease and fall back to APIPA (`169.254.x.x`).

---

## DNS — name resolution

**What it does:** resolves names (`dc01.serenitysprings.local`, `google.com`) to IP addresses so users and apps don't deal in numbers.

**Resolution order (simplified):**

1. Check local **cache** / hosts file
2. Ask the configured **DNS server** (here, the AD DC at `10.20.10.10`)
3. The DNS server answers from its **own zones** if authoritative, otherwise **forwards** the query upstream (recursion) and caches the result

**Record types you'll actually use:**

| Record | Maps | Example |
|--------|------|---------|
| `A` | name → IPv4 | `dc01 → 10.20.10.10` |
| `AAAA` | name → IPv6 | — |
| `PTR` | IP → name (reverse) | `10.20.10.10 → dc01` |
| `CNAME` | alias → name | `intranet → portal.serenitysprings.local` |
| `MX` | mail routing | — |
| `SRV` | locates services | `_ldap._tcp...` (how clients find domain controllers) |

**Internal vs. external.** The AD DC is authoritative for `serenitysprings.local` (internal). For anything else it uses **forwarders** (e.g., `1.1.1.1`, `8.8.8.8`) so internal resolution works *and* the internet resolves. This is exactly the forwarder fix documented in the [AD lab troubleshooting](https://github.com/KRB2075/Active-Directory-Home-Lab/blob/main/06-Troubleshooting/README.md).

---

## How it ties together here

- The **AD domain controller** (`10.20.10.10`, VLAN 10) runs both DNS and DHCP for the facility.
- Every client must use `10.20.10.10` as its DNS server — pointing at a public resolver breaks domain logon (clients can't find the DC's SRV records).
- Other VLANs reach DHCP via relay; DNS queries route normally to the DC.

**The single most common failure:** wrong DNS server on the client. If a machine can't join the domain or reach internal resources, check DNS first — it's the cause far more often than anything else.

---

## Next

See [04-osi-troubleshooting.md](./04-osi-troubleshooting.md) for using the OSI model to diagnose problems systematically.
