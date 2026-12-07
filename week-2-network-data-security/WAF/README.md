# AWS WAF

**AWS WAF** is a **Layer 7 web application firewall**. It inspects **HTTP/HTTPS requests** against a **Web ACL** (ordered rules) and **allows, blocks, counts** or challenges them (CAPTCHA).

> Exam shortcut: "**SQL injection**", "**XSS**", "**block IPs / countries**", "**rate limit per IP**", "**bots**" -> **WAF**. "**DDoS at L3/L4**" -> **Shield**. "**Enforce WAF across accounts**" -> **Firewall Manager**.

## Where it attaches

| Resource | Supported |
|---|---|
| **CloudFront** distribution | Yes (global, Web ACL created in **us-east-1**) |
| **ALB** | Yes (regional) |
| **API Gateway** (REST) | Yes |
| **AppSync**, **Cognito user pool** | Yes |
| **NLB**, **EC2** directly | **No** (put CloudFront/ALB in front) |

## Building blocks

- **Web ACL**: container with rules, a **default action** (allow/block) and **capacity (WCU)** limit.
- **Rule types**: **IP set** match, **geo match**, **string/regex** match, **size** constraint, **SQLi/XSS** match, **rate-based rule** (requests per 5 min per IP).
- **Managed rule groups**: AWS-maintained (**Core rule set, SQL database, Known bad inputs, IP reputation, Bot Control**) or from AWS Marketplace.
- **Logging**: to **Kinesis Data Firehose**, **S3** or **CloudWatch Logs**.

## Related

- [Shield](../Shield/README.md): DDoS protection (Advanced includes WAF at no extra charge).
- [FirewallManager](../FirewallManager/README.md): central WAF policies across an Organization.
- [CloudFront](../../week-6-advanced-networking-data/CloudFront/README.md): edge delivery + geo restriction.
- Rate limit/geo-block at the **edge** (CloudFront + WAF) rather than on the instance. **Security groups cannot deny**; to block a single IP use **NACL** or **WAF**.
