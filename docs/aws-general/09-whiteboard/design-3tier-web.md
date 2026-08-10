# Whiteboard: Multi-AZ Three-Tier Web

Classic cold starter: ALB → app tier → data tier, always multi-AZ.

---

## Clarify

- Users / RPS / read:write ratio; peak vs steady  
- Auth (public / SSO / Cognito); sessions  
- RTO/RPO; compliance (PII, encryption)  
- Static assets? Admin UI? Background jobs?  

### Back-of-envelope (example)

- 5k RPS peak; mostly reads → cache + read replicas  
- Sessions sticky? Prefer **stateless app + Redis** over sticky ALB  

---

## High-level

```
Internet → CloudFront → ALB (public subnets, multi-AZ)
              → ECS/EC2 ASG (private app subnets)
              → Aurora Multi-AZ (+ reader) · ElastiCache Redis
              → S3 (static / uploads) via VPC endpoint
```

| Tier | Building blocks |
|---|---|
| Edge | Route53, CloudFront, WAF, ACM |
| Compute | ECS Fargate or EC2 ASG behind ALB |
| Data | Aurora Multi-AZ; Redis for sessions/cache |
| Async | SQS + workers for email, reports |
| Secrets | Secrets Manager / SSM; IAM roles (no keys) |

---

## Defaults to say out loud

1. **Multi-AZ** for ALB targets, DB, cache  
2. Private app/data subnets; NAT only if needed (prefer VPC endpoints for S3/ECR)  
3. Security groups: ALB→app→DB only; no 0.0.0.0/0 on DB  
4. Health checks + ASG / ECS desired count ≥ 2  
5. Backups: Aurora PITR; S3 versioning for uploads  

## Trade-offs

| Choice | Trade-off |
|---|---|
| ECS Fargate vs EC2 | Ops simplicity vs cost at steady high load |
| Aurora vs RDS | Failover / storage auto-scale vs price |
| Redis sessions vs JWT | Revocation / sticky-free vs simpler tokens |

## Follow-ups

- Blue/green deploys? Multi-region? Observability (CW + X-Ray)? Cost levers (RI/SP, CF caching)?

**Related:** [load-balancing.md](../12-additional-topics/load-balancing.md) · [lambda-vs-ecs.md](../02-service-deep-dive/lambda-vs-ecs.md) · [vpc-fundamentals.md](../03-networking/vpc-fundamentals.md)
