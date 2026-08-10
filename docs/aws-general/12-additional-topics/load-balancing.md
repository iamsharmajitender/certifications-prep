# Load Balancing — ALB vs NLB vs GWLB

**API product vs ALB:** [api-gateway-vs-alb.md](../02-service-deep-dive/api-gateway-vs-alb.md)

| LB | Layer | Use |
|---|---|---|
| **ALB** | L7 HTTP/HTTPS/gRPC | Microservices path/host routing, WAF, OIDC |
| **NLB** | L4 TCP/UDP/TLS | Extreme performance, static IPs, preserve source IP |
| **GWLB** | L3/L4 bump-in-wire | Insert firewalls/IDS appliances transparently |
| CLB | Legacy | Avoid for new designs |

## Patterns

- Public ALB → ECS  
- NLB → PrivateLink endpoint services  
- GWLB → inspection VPC for TGW east-west  

## Pick sentence

> “ALB for HTTP apps; NLB for raw TCP or PrivateLink provider; GWLB when we must force traffic through virtual appliances.”
