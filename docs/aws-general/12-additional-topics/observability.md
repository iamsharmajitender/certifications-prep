# Observability

---

## Pillars

| Signal | AWS / industry |
|---|---|
| Metrics | CloudWatch Metrics, EMF |
| Logs | CloudWatch Logs, OpenSearch |
| Traces | AWS X-Ray, OpenTelemetry |
| UX | CloudWatch RUM |

---

## Interview angle — latency incident

1. SLI/SLO: p99 latency / error budget  
2. RED/USE metrics on edge and services  
3. Trace the slow span → dependency  
4. Correlate deploy markers  
5. Narrow AZ/instance/partition  

## Alarms that matter

- ALB `TargetResponseTime` / 5XX  
- DLQ depth  
- DynamoDB throttles  
- Aurora CPU / connections  
- Error budget burn alerts  

## Senior line

> “You can’t improve what you don’t measure — I’d define SLOs before debating premature multi-region.”
