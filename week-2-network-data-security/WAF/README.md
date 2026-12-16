# AWS WAF

> **Week 2 · step 2 of 18.** Needs [VPC security groups and NACLs](../VPC/07-nacls.md): WAF picks up where they stop (they see IP/port, WAF sees the HTTP request). Next: [Shield](../Shield/README.md).

**AWS WAF** is a **Layer 7 web application firewall**. It inspects **HTTP/HTTPS requests** against a **Web ACL** (ordered rules) and **allows, blocks, counts** or challenges them (CAPTCHA / Challenge). It also mitigates **L7 DDoS (HTTP floods)**.

> Exam shortcut: "**SQL injection**", "**XSS**", "**block IPs / countries / headers**", "**rate limit per IP**", "**bots**" → **WAF**. "**DDoS at L3/L4**" → **Shield**. "**Enforce WAF across accounts**" → **Firewall Manager**.

## Where it attaches

| Resource | Supported |
|---|---|
| **CloudFront** | Yes (global; Web ACL managed in **us-east-1**) |
| **Application Load Balancer** | Yes (Regional) |
| **API Gateway** (REST) | Yes |
| **AppSync**, **Cognito user pools**, **App Runner**, **Verified Access** | Yes |
| **NLB, CLB, EC2** directly | **No**: put CloudFront or an ALB in front |

## Web ACLs and rules

- A **Web ACL** holds **rules** and **rule groups** evaluated by **priority**, plus a **default action** (allow or block). Each rule has an action: **Allow, Block, Count, CAPTCHA, Challenge**.
- Rules match on **IP address** (IP sets), **country** (geo match), **headers, body, URI, query string**, **size constraints**, **SQL injection**, **XSS**, regex pattern sets.
- **Rate-based rules** block an IP (or another key) that exceeds **N requests in a window** (e.g. 2,000 per 5 minutes): against **HTTP floods** and **brute force**.
- **Managed rule groups** from AWS (**Core rule set**/OWASP, **Known bad inputs**, **SQL database**, **IP reputation**) or Marketplace sellers. **Bot Control** and **Fraud Control** (account takeover/creation) are paid add-ons.
- **Capacity**: rules cost **WCUs**; a Web ACL has a limit (default **1,500**).
- Start new rules in **Count** mode to see what they would block.

## Logging and cost

- Logs to **CloudWatch Logs**, **S3** or **Kinesis Data Firehose**; **sampled requests** in the console; CloudWatch metrics per rule.
- Pricing: per **Web ACL**, per **rule**, per **million requests** (+ managed add-ons).

## Exam tips

| Requirement | Answer |
|---|---|
| Block SQL injection / XSS on an ALB, API Gateway or CloudFront | **WAF** (managed rule groups) |
| Block one IP or a range at the edge | **WAF IP set** (or a NACL inside the VPC) |
| Block or allow whole countries | **WAF geo match**, or **CloudFront geo restriction** for a simple allow/deny list |
| Limit requests per client IP | **Rate-based rule** |
| WAF in front of an NLB | Not supported → ALB or CloudFront in front |
| Fixed IPs in front of an ALB that uses WAF | **Global Accelerator** + ALB (WAF on the ALB) |

- **Security groups can't deny**; NACLs only see IP/port; **WAF sees the request content**.
- Rate limiting and geo blocking belong at the **edge** (CloudFront + WAF), not on the instance.

Related: [CloudFront](../../week-6-advanced-networking-data/CloudFront/README.md). **Practice:** [week 2 exercises, Lab 1](../exercises.md#lab-1--waf-web-acl-in-front-of-an-alb-waf).
