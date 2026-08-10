# Hybrid Networking (Large Enterprise)

**Interview type:** Capstone networking — combine DX, VPN, TGW, DNS, shared services.

---

## Clarify

- Number of DCs / regions / AWS accounts  
- Throughput & latency SLOs to mainframe/core  
- Overlapping RFC1918?  
- Centralized vs distributed egress  
- Who owns DNS (on-prem AD / Route 53)  

---

## Reference pattern

```
                     ┌─ Inspection VPC (Firewall/GWLB)
On-prem DCs          │
  │                  ▼
  ├─ DX (dual) ──► TGW ──► Spoke VPCs (prod/nonprod per account)
  └─ VPN backup ──►┘   └──► Shared Services VPC
                              (Directory, repositories, tooling)

DNS: Route 53 Resolver inbound/outbound endpoints + forwarding rules
IAM/SSO: Identity Center; no long-lived keys over the wire
```

---

## Shared Services VPC

Host: directory services, CI runners (carefully), patch repos, logging agents endpoints, common PrivateLink endpoints (sometimes centralized).

Spokes use **TGW** or **PrivateLink** rather than peering every spoke to shared.

---

## Overlapping CIDRs

Options ranked:
1. **Renumber** (best long-term)  
2. **PrivateLink** for service access without routing entire CIDRs  
3. Private NAT / proxies (complexity)  
4. Avoid TGW meshes that require unique routes  

---

## DNS design

| Need | Tool |
|---|---|
| Resolve AWS names from on-prem | Resolver **inbound** endpoints |
| Resolve on-prem names from VPC | Resolver **outbound** + forwarding rules |
| Hybrid split-horizon | Careful dual zones / views |

---

## Cloud WAN (mention for senior polish)

**AWS Cloud WAN** — managed global network for multi-region enterprise WAN-on-AWS use cases. Compare to many TGWs + peering when global policy centralization matters. Know it exists; go deep on TGW unless they ask Cloud WAN.

---

## Security overlays

- Centralized egress proxy + SCP restrictions  
- Flow Logs + Traffic Mirroring selectively  
- Segment TGW route tables (prod isolation)  

---

## Interview answer structure

1. Dual DX + VPN backup  
2. DXGW + TGW hub  
3. Segmentation + optional inspection  
4. Shared services + PrivateLink  
5. Resolver DNS  
6. Call out CIDR uniqueness as a prerequisite  

**See:** [enterprise-banking.md](../01-architecture-design/enterprise-banking.md)
