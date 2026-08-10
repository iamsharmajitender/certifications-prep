# Transit Gateway

**Question:** Why not just VPC peering?

---

## One-sentence

**Transit Gateway (TGW)** is a regional **hub-and-spoke** network transit that connects VPCs, VPNs, and Direct Connect gateways with centralized routing — avoiding mesh peering chaos.

---

## VPC peering vs TGW

| | VPC peering | Transit Gateway |
|---|---|---|
| Topology | Point-to-point mesh | Hub-and-spoke |
| Transitive routing | **No** (A–B, B–C ≠ A–C) | **Yes** |
| Scale | Painful beyond small N | Hundreds of attachments |
| Hybrid | Separate per VPC typically | Centralize via TGW |
| Segmentation | Per peer | **Multiple route tables** (domains) |
| Cost | No TGW attachment fees | Attachment + data processing |
| Overlapping CIDRs | Hard | Still hard — design needed |

### When peering still OK

2–3 VPCs, static relationship, no hybrid hub, cost sensitivity.

### When TGW

Enterprise multi-VPC, shared services, hybrid DX/VPN, inspection patterns, many accounts.

---

## Segmentation pattern (say this)

```
TGW Route Tables:
  - prod-rt: prod VPC attachments only + shared services
  - nonprod-rt: nonprod + shared (maybe)
  - shared-rt: shared services spokes
  - inspec-rt: force traffic through inspection VPC
```

**Inspection VPC:** spoke attaches; routes send traffic to Network Firewall / GWLB appliances then back — bank-favorite design.

---

## Inter-region

TGW **inter-region peering** for multi-region hub connectivity (latency/cost aware). Often combined with regional app stacks.

---

## Hybrid

```
On-prem ── Direct Connect ── DX Gateway ── TGW ── VPC spokes
                └── VPN backup ─────────────┘
```

**See:** [direct-connect-vs-vpn.md](direct-connect-vs-vpn.md)

---

## Interview answer (60s)

> “Peering is fine for a few VPCs but doesn’t transit and becomes an N² mesh. Transit Gateway gives hub-and-spoke, transitive routing, and separate route tables so I can isolate prod from sandbox while still sharing services. I’d attach hybrid connectivity once at the hub. I accept attachment and data-processing cost in exchange for operability. For pure private consumption of one service, I might prefer PrivateLink instead of opening full network paths.”

**See:** [privatelink.md](privatelink.md) · [hybrid-networking.md](hybrid-networking.md)
