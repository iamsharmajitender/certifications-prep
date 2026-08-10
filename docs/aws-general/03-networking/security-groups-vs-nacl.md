# Security Group vs NACL

---

## Quick table

| | Security Group (SG) | NACL |
|---|---|---|
| Scope | ENI / instance / task / ENI-like | Subnet |
| State | **Stateful** | **Stateless** |
| Rules | Allow only | Allow **and deny** |
| Evaluation | All rules considered; allow if any matches | Rules numbered; first match wins |
| Default | Deny inbound; allow outbound (customizable) | Default NACL allows all; custom often tighter |
| Typical use | Primary microsegmentation | Coarse boundary / explicit deny |

---

## Stateful vs stateless (must explain)

**SG stateful:** If inbound allow on 443, return traffic allowed automatically.  
**NACL stateless:** Must allow inbound **and** outbound ephemeral ports for return traffic (e.g., 1024–65535) or connections break.

---

## Practical patterns

| Pattern | Approach |
|---|---|
| App ← ALB only | App SG: inbound 8080 **from ALB SG** (reference SG ID, not CIDR) |
| App → DB | DB SG: inbound 5432 from App SG |
| Explicit block bad IP at edge | NACL deny (or WAF/Shield — usually better at edge) |
| Default deny subnet | Custom NACL (careful with ephemeral ports + DNS) |

Prefer **SG referencing** over CIDR when possible — tracks ASG scaling.

---

## Evaluation order (conceptual)

Traffic must be allowed by **both** NACL (subnet) and SG (ENI) on the path. Misconfigured NACL is a classic “everything timed out after hardening” outage.

---

## Interview answer (45s)

> “Security Groups are stateful, attach to ENIs, and are my primary control — allow rules only, ideally referencing other SGs. NACLs are stateless subnet firewalls that support explicit deny and numbered rule order. I use NACLs sparingly for coarse controls because ephemeral port management is error-prone. Day-to-day microsegmentation is Security Groups.”

---

## Traps

- Opening `0.0.0.0/0` on DB SG “temporarily”  
- Forgetting ephemeral outbound in NACL  
- Using NACLs as the only app segmentation strategy  

**See:** [vpc-fundamentals.md](vpc-fundamentals.md)
