# Compute Selection Decision Tree

**Deep dives:** [lambda-vs-ecs.md](../02-service-deep-dive/lambda-vs-ecs.md) · [ecs-vs-eks.md](../02-service-deep-dive/ecs-vs-eks.md)

```
Event-driven, short, spiky? ──yes──► Lambda
            │no
Need containers?
            │yes
Need Kubernetes ecosystem / portability? ──yes──► EKS (± Fargate)
            │no
            ECS (± Fargate)
Need full OS / specialty / legacy? ──► EC2 (+ ASG)
Batch / HPC? ──► Batch / Parallel Cluster / Spot fleets
```

---

## ASG scaling policies (know names)

Target tracking · step · scheduled · predictive  

## Spot patterns

Stateless ASG mixed instances; Batch; Spark; encoding — always handle interruption.

## Graviton

Ask “can we run ARM?” for 20%+ price/perf commonly.

## Default senior bias

**Fargate ECS** for new HTTP services unless constraints say otherwise.
