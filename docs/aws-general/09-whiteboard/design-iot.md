# Whiteboard: Design an IoT Platform

---

## Clarify

- Device count, message rate, protocol (MQTT/HTTP), offline buffer  
- Commands downlink? Firmware updates? Digital twin?  

---

## Reference AWS IoT stack

```
Devices → AWS IoT Core (MQTT)
        → Rules Engine → SQS/Kinesis/Lambda/S3/Timestream
        → Device Shadow / Device Management
        → Analytics (Timestream, OpenSearch, lake)
        → App APIs (ECS) for operators
```

| Need | Service |
|---|---|
| Ingest | IoT Core |
| Identity | X.509 certs per device; IoT policies |
| Twin | Device Shadow |
| Fleet | IoT Device Management / Jobs (OTA) |
| Hot analytics | Timestream / Managed Flink |
| Cold | S3 data lake |
| Edge | IoT Greengrass |

---

## Design hot spots

- Fan-in throttling & per-device auth  
- Rule fan-out cost  
- Command & control QoS  
- Certificate rotation at scale  
- Hot partitions if keys poor  

## Security

Least privilege IoT policies; encrypt; private VPC endpoints for rules targets where applicable; isolate device network from corporate.

## Follow-ups

- 10M devices — account limits / multi-account cells?  
- Anomaly detection on telemetry?
