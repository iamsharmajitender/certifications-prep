# Whiteboard: Design Airbnb

---

## Clarify

- Search volume, booking consistency, payments, reviews  
- Host calendar concurrency (double booking is fatal)  

---

## Core flows

1. **Search / browse** — eventually consistent OK; OpenSearch + cached listings  
2. **Book** — strong consistency / transactional inventory  
3. **Pay** — idempotent payment intent; outbox to confirm booking  
4. **Review** — async, moderated  

---

## Data

| Entity | Store idea |
|---|---|
| Listing documents | OpenSearch + S3 images via CloudFront |
| Inventory / calendar | Aurora row locks or DynamoDB conditional writes on date keys |
| Bookings | Aurora transactions |
| Users | Aurora / Cognito |
| Recommendations | Personalize / batch ML |

## Booking race control

- Conditional update: `IF status=AVAILABLE`  
- or DB transaction locking date range  
- Saga: hold → pay → confirm; compensate on fail  

## AWS sketch

CloudFront → APIGW/ALB → ECS services; OpenSearch; Aurora; Redis; SQS/SFN for booking saga; Stripe-like payments via PrivateLink.

## Follow-ups

- Dynamic pricing? Multi-currency? Fraud? Geo search ranking?
