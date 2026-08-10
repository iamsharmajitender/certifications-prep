# Direct Connect vs VPN

---

## Comparison

| Dimension | Site-to-Site VPN | Direct Connect (DX) |
|---|---|---|
| Path | Encrypted tunnels over **internet** | Dedicated / private connectivity to AWS |
| Setup time | Minutes–hours | Days–weeks (circuit provisioning) |
| Bandwidth | Typically lower / variable | 1/10/100 Gbps ports; aggregate higher |
| Latency / jitter | Variable | More consistent |
| Cost | Low entry (VPN + data out) | Port hours + circuit from carrier + data |
| Encryption | IPsec by default | Optional (MACsec on supported); often + VPN overlay |
| Resilience | Dual tunnels common | Need dual DX / diverse paths for HA |

---

## Trade-offs — how to recommend

| Requirement | Lean toward |
|---|---|
| Fast POC / bursty low volume | VPN |
| Stable high throughput to on-prem | DX |
| Consistent latency for trading/core banking | DX (+ redundant) |
| Temporary DR / backup path | VPN |
| Encryption mandate with DX | MACsec and/or VPN over DX |

---

## Enterprise pattern (gold answer)

> **Dual Direct Connect** in diverse locations/locations, plus **Site-to-Site VPN as backup**. Connect into **Direct Connect Gateway** → **Transit Gateway** for multi-VPC/multi-region spokes.

```
DC1 ══ DX ══╗
            ╠══ DX Gateway ══ TGW ══ VPCs
DC2 ══ DX ══╝
Internet VPN ─────────────── TGW (failover)
```

---

## Interview answer (45s)

> “VPN is quick, encrypted, and great for low volume or backup. Direct Connect gives dedicated capacity and more predictable performance for hybrid production, at higher lead time and cost. In enterprises I design redundant DX with VPN failover into Transit Gateway, and I’m explicit about encryption — IPsec and/or MACsec — based on policy.”

**See:** [hybrid-networking.md](hybrid-networking.md) · [transit-gateway.md](transit-gateway.md)
