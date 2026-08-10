# PrivateLink

**Question:** What is it? When would you use it?

---

## One-sentence

**AWS PrivateLink** exposes a service through **interface VPC endpoints (ENIs)** in the consumer VPC so traffic stays on the AWS private network — no IGW, peering, or public IP required to reach that service.

---

## When to use

| Use case | Why PrivateLink |
|---|---|
| Consume AWS APIs privately | Interface endpoints (EC2 API, Secrets Manager, Bedrock, etc.) |
| Shared platform APIs | Provider VPC → NLB → Endpoint Service; many consumer accounts connect |
| SaaS in another account/org | Partner exposes PrivateLink service; you create endpoint |
| Avoid exposing services via public internet | Security + compliance |
| Avoid complex routing | Consumers don’t need routes into provider CIDRs |

---

## Vs alternatives

| Option | Works when | Limitation |
|---|---|---|
| **VPC peering** | Few VPCs, CIDRs don’t overlap | No transitive routing; IP overlap pain |
| **Transit Gateway** | Many VPCs + hybrid | Shared routing domain complexity; CIDRs still matter |
| **Gateway endpoints** | S3 & DynamoDB only | Not PrivateLink interface model; free |
| **Public + restrict** | Last resort | Public attack surface |

> Gateway endpoints (S3/DynamoDB) are **not** billed like interface endpoints — mention both.

---

## Provider / consumer model

```
Consumer VPC                         Provider VPC
[Interface Endpoint ENIs] ──PrivateLink──► [NLB] ► [Service fleet]
```

- Provider creates **Endpoint Service** (NLB/GWLB)  
- Consumer creates **Interface Endpoint** in chosen subnets  
- Optional: private DNS names for seamless SDK use  

---

## Security benefits

- No internet traversal for service calls  
- Fine-grained endpoint policies  
- Cross-account without flattening networks  
- Reduces NAT egress for AWS API calls  

## Cost awareness

Interface endpoints: **hourly per AZ ENI + data processing**. Idle endpoints across many AZs/accounts add up — centralize carefully.

---

## Interview answer (45–60s)

> “PrivateLink gives private connectivity to services via ENIs in my VPC. I use it for private AWS API access and for exposing shared internal or SaaS APIs across accounts without VPC peering or CIDR coordination. Versus TGW, I don’t need transitive routing into the provider network. Trade-off is interface endpoint cost and managing endpoints at scale.”

**See:** [transit-gateway.md](transit-gateway.md) · [hybrid-networking.md](hybrid-networking.md)
