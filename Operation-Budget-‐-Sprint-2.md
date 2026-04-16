### Operations Budget

#### Fixed Costs

Costs that remain constant regardless of the number of users — estimated monthly value.

| LINE ITEM | DESCRIPTION | MONTHLY VALUE (COP) |
|---|---|---|
| AWS infrastructure (serverless) | Lambda, DynamoDB, API Gateway, S3, CloudWatch — pay-per-use base cost at low user volume | $150,000 |
| Web domain (.com) | Annual domain renewal prorated monthly | $7,000 |
| SSL certificate | Annual SSL certificate prorated monthly | $4,200 |
| GitHub Teams (repository & project management) | Version control, CI/CD, wiki, and project board | $80,000 |
| Email service — SendGrid / Mailgun (base plan) | Transactional email for workout and supplement reminders | $50,000 |
| Redis (managed instance — Upstash or Railway) | Message broker for Celery async task queue | $40,000 |
| Figma (maintenance & design updates) | Ongoing UI/UX iterations post-launch | $50,000 |
| Technical support / maintenance (part-time) | Bug fixes, monitoring, minor improvements — 1 developer, part-time | $800,000 |
| **Total monthly fixed costs** | | **$1,181,200** |

---

#### Variable Costs

Costs associated with the number of users or active records.

| LINE ITEM | DESCRIPTION | VALUE PER USER / UNIT (COP) |
|---|---|---|
| AWS compute — extra Lambda invocations | Additional cost per active user generating API calls (workout plans, supplement logs, reminders) | $5,000 / user / month |
| DynamoDB read/write units | Database operations scale with user activity and stored records | $3,000 / user / month |
| Email notifications (transactional) | Cost per reminder email sent (workout + supplement alerts), avg. 30 emails/user/month | $2,000 / user / month |
| S3 storage (user-generated content) | Profile photos and any uploaded assets per user | $500 / user / month |
| Customer support | Estimated time cost per support ticket resolved | $10,000 / ticket |

---

#### Budget Notes

- Fixed costs assume the application is live and serving its MVP user base (1–50 users). AWS serverless keeps the base infrastructure cost minimal.
- Variable costs scale gracefully — the serverless architecture means cost growth is proportional to actual usage, with no idle server fees.
- At 50 active users, estimated total monthly cost: $1,181,200 (fixed) + 50 × $10,500 (variable) = approx. $1,706,200 COP/month.
- Technical support is the largest fixed cost driver and can be reduced once the product stabilizes post-launch.