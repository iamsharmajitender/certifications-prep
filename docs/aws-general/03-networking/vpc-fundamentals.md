# VPC Fundamentals

**Interview opener:** “Explain a VPC.” Then they go deep on CIDR, routing, NAT, IGW, NACLs, SGs.

---

## One-sentence

A **VPC** is your isolated virtual network in an AWS Region where you control IP addressing, subnets, routing, and gateways — the foundation for almost every private workload.

---

## Walkthrough script (2–3 min)

> “I’d create a VPC with a non-overlapping CIDR, e.g. `10.0.0.0/16`. I’d split into public and private subnets **across at least two AZs**. Public subnets have a route `0.0.0.0/0 → Internet Gateway` for ALB/bastion-like needs. Private subnets route `0.0.0.0/0 → NAT Gateway` for outbound patches without inbound from internet. Security Groups protect ENIs; NACLs are optional subnet guards. I’d use VPC endpoints for S3/DynamoDB and interface endpoints for APIs to keep traffic private. For many VPCs, I’d connect via Transit Gateway rather than full mesh peering.”

---

## Building blocks

| Component | Role |
|---|---|
| **CIDR** | IP range for VPC (plan growth; avoid overlaps with on-prem) |
| **Subnet** | AZ-scoped IP slice; public vs private is **route table**, not a magic flag |
| **Route table** | Where packets go next (local, IGW, NAT, TGW, peering, endpoint) |
| **Internet Gateway (IGW)** | Horizontal scale public internet ingress/egress for public subnets |
| **NAT Gateway** | Managed egress for private subnets (per-AZ HA pattern) |
| **NACL** | Stateless subnet firewall |
| **Security Group** | Stateful ENI firewall |
| **VPC endpoints** | Private access to AWS services |
| **Egress-only IGW** | IPv6 private subnet egress |

**SG vs NACL:** [security-groups-vs-nacl.md](security-groups-vs-nacl.md)

---

## CIDR planning tips

- Reserve space for more accounts/VPCs (`10.0.0.0/8` corporate plan common)  
- Don’t use `10.0.0.0/16` everywhere — collisions kill hybrid  
- `/24` subnets often fine; size by expected ENIs (ECS/EKS burns IPs)  
- Leave spare `/20`s for future expansion  

---

## Classic 3-tier layout

```
AZ-a                          AZ-b
public-a (ALB)                public-b (ALB)
private-app-a (ECS)           private-app-b
private-db-a (Aurora)         private-db-b
```

Routes:
- Public RT: `0.0.0.0/0 → IGW`
- Private RT: `0.0.0.0/0 → NAT-a` / `NAT-b` respectively (don’t HA-hack one NAT for both without accepting risk)

---

## Public vs private subnet

| | Public | Private |
|---|---|---|
| Route to internet | Via **IGW** | Via **NAT** (outbound only) |
| Public IPs | Often yes (ALB nodes aside) | No |
| Typical | ALB, NAT, bastion (prefer SSM) | Apps, DB, caches |

Prefer **SSM Session Manager** over bastion hosts.

---

## Endpoints (cost + security win)

| Type | Targets | Notes |
|---|---|---|
| Gateway | S3, DynamoDB | Free; route table entries |
| Interface (PrivateLink) | Most AWS APIs | Hourly + GB; ENIs in subnets |

**See:** [privatelink.md](privatelink.md)

---

## Follow-up drills

- Why NAT per AZ? (AZ isolation)  
- Can NACL deny beat SG allow? (NACL evaluated on subnet path; design carefully)  
- How many IPs does EKS need? (plan large subnets / prefix delegation)  
- Overlapping CIDR with HQ? (TGW + NAT, PrivateLink, or renumber — renumber best)

**See:** [hybrid-networking.md](hybrid-networking.md) · [transit-gateway.md](transit-gateway.md)
