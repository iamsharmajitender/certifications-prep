# API Gateway vs ALB

**Question:** When should each be used?

---

## One-sentence

**API Gateway** — managed **API front door** (auth, throttling, API keys, REST/HTTP/WebSocket products).  
**ALB** — **Layer-7 load balancer** for HTTP(S) microservices / containers / EC2 inside a VPC architecture.

---

## Comparison

| Dimension | API Gateway | ALB |
|---|---|---|
| Primary use | Public/private **API product** | Service load balancing |
| Protocols | HTTP APIs, REST APIs, WebSocket APIs | HTTP/HTTPS (gRPC on ALB too) |
| Auth | IAM, Cognito, Lambda authorizers, JWT (HTTP API) | OIDC / Cognito auth built-in; usually app-level |
| Throttling / usage plans | First-class (REST) | WAF rate rules / app |
| Transformations | VTL / integration mapping (REST) | Limited — app responsibility |
| VPC backends | Lambda, HTTP, AWS services; Private integrations | Native to ECS/EKS/EC2 targets |
| WebSockets | Native WS APIs | Not the WS product (use NLB/other patterns) |
| Cost at low TPS | Friendly | Idle ALB hourly cost |
| Cost at very high TPS | Can become expensive (per-million requests + data) | Often cheaper for bulk L7 |
| WAF | Associate WAF | Associate WAF |
| Timeout | Integration timeouts (limited) | Longer backend timeouts more natural for slow apps |

---

## Choose API Gateway when

- Exposing APIs to partners/customers with keys & usage plans  
- Heavy Lambda integration (especially HTTP API for lower cost/latency)  
- Need request validation, API versioning as a product  
- WebSocket APIs for chat/notifications control plane  
- Prefer not to run a reverse proxy fleet  

## Choose ALB when

- Routing to ECS/EKS/EC2 microservices (path/host-based)  
- Internal service-to-service HTTP inside VPC  
- High sustained request volume where APIGW unit economics hurt  
- Need gRPC, sticky features, slow streaming backends  
- Existing container platform already fronted by ALB  

## Common combination

```
Internet → API Gateway (edge auth/throttle) → VPC Link → ALB → ECS
```
or
```
Internet → CloudFront → ALB → ECS
```
or HTTP API → Lambda (no ALB)

---

## REST API vs HTTP API (API Gateway)

| | HTTP API | REST API |
|---|---|---|
| Cost/latency | Lower | Higher |
| Features | Leaner | Usage plans, API keys, rich transforms, more legacy features |
| Default today | Prefer for new Lambda APIs unless features need REST | When you need REST-only features |

---

## Interview answer (60s)

> “API Gateway when I’m productizing an API — authorization, throttling, API keys, Lambda integrations, WebSocket. ALB when I’m load-balancing HTTP services on ECS/EKS/EC2, especially at high sustained RPS or private microservice routing. I’ll put CloudFront/WAF in front where edge caching or DDoS posture matters. At high volume I check APIGW bill vs ALB and often prefer ALB+containers for the core traffic.”

**See also:** [load-balancing.md](../12-additional-topics/load-balancing.md) · [lambda-vs-ecs.md](lambda-vs-ecs.md)
