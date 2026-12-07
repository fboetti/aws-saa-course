# AWS Shield

**AWS Shield** is a **managed DDoS (Distributed Denial of Service) protection** service. It **detects and mitigates attacks automatically** for applications running on AWS.

> Exam shortcut: "**free / always-on DDoS protection**" -> **Shield Standard**. "**Large or sophisticated DDoS**", "**24/7 response team**" or "**cost protection against DDoS scaling bills**" -> **Shield Advanced**.

## Two tiers

| | **Shield Standard** | **Shield Advanced** |
|---|---|---|
| **Cost** | **Free**, **enabled automatically** for all AWS customers | ~**$3,000/month** per organization + data transfer fees, **1-year commitment** |
| **Protects against** | Common **Layer 3/4** attacks: **SYN/UDP floods**, **reflection** attacks | Larger, more sophisticated attacks at **Layers 3, 4 and 7** |
| **Resources** | **All AWS resources**, best coverage on **CloudFront** and **Route 53** | **EC2 (Elastic IPs)**, **ELB (ALB, CLB, NLB)**, **CloudFront**, **Route 53**, **Global Accelerator** |
| **Support** | None | **24/7 Shield Response Team (SRT)** |
| **Cost protection** | No | **Credits** for scaling charges caused by a DDoS attack |
| **AWS WAF** | Not included | **WAF included at no extra charge** on protected resources |
| **Visibility** | Basic | **Real-time metrics**, attack diagnostics, **CloudWatch** integration |

## Shield Advanced features

- **Shield Response Team (SRT)**: AWS experts who help during an attack and can **write custom WAF rules** for you. Requires a **Business or Enterprise Support** plan.
- **Automatic application layer (L7) mitigation**: Shield Advanced **creates and manages WAF rules** to counter **HTTP floods**.
- **Proactive engagement**: the SRT **contacts you** when an attack is detected on a resource with a **health check**.
- **Advanced reporting**: **near real-time** attack visibility and **post-attack** analysis.
- **Firewall Manager integration**: apply protection **across accounts** in an AWS Organization.
- **DDoS cost protection**: request **credits** for usage spikes (EC2, ELB, CloudFront, Route 53) caused by an attack.

## DDoS-resilient architecture

**CloudFront + Route 53 + Shield**, with **ELB + Auto Scaling** behind them.

- **CloudFront** absorbs traffic at the **edge** and **hides the origin** from the attacker.
- **Route 53** and **Global Accelerator** provide **scale and availability**.
- **Minimize the attack surface**: restrictive **security groups**, **private subnets**, no direct public access to origins.
- **Auto Scaling** absorbs traffic spikes (Shield Advanced covers the cost).

## AWS WAF

**AWS WAF** is a **web application firewall** that filters **HTTP/HTTPS requests** at **Layer 7** using a **Web ACL** (a set of rules). It protects against common web exploits and **L7 DDoS (HTTP floods)**.

> Exam shortcut: "**block SQL injection / XSS**", "**rate limit by IP**", "**block by country / IP / header**" -> **AWS WAF**. It does **not** protect against L3/L4 attacks (that is **Shield**).

### Where it can be deployed

- **CloudFront**
- **Application Load Balancer (ALB)**
- **API Gateway** (REST)
- **AppSync** (GraphQL)
- **Cognito user pools**
- **App Runner** and **Verified Access**
- **Not** supported on **NLB** or **CLB** (use **Global Accelerator + Shield** or an ALB in front instead).
- **Regional** service, except **CloudFront** (Web ACL managed in **us-east-1**).

### Web ACL and rules

- A **Web ACL** contains **rules** and **rule groups**, evaluated by **priority**. Each rule has an **action**: **Allow**, **Block**, **Count** or **CAPTCHA / Challenge**.
- Rules can inspect: **IP address**, **country (geo match)**, **HTTP headers, body, URI, query string**, **size constraints**, **SQL injection**, **XSS**.
- **Rate-based rules**: block an IP that exceeds **N requests in a time window** (for example **2,000 per 5 minutes**), good against **HTTP floods** and **brute force**.
- **IP sets** and **regex pattern sets** are **reusable** across rules.
- **Managed rule groups**: prebuilt rules from **AWS** or **Marketplace sellers** (OWASP top 10, known bad inputs, bot control, IP reputation).
- **Bot Control** and **Fraud Control** (account takeover, account creation fraud) are **paid** managed features.
- **Capacity**: each Web ACL has a **WCU (Web ACL Capacity Unit)** limit (default **1,500**).

### Logging and integrations

- **Logs** to **S3**, **CloudWatch Logs** or **Kinesis Data Firehose** (**sampled requests** are also viewable in the console).
- **Firewall Manager** deploys WAF Web ACLs **across accounts**.
- **Shield Advanced** can **automatically create and manage WAF rules** for L7 mitigation.

### Exam tips

- **Block a specific country or IP range** -> **WAF** (geo match / IP set), or **CloudFront geo restriction** for a simple country allow/block.
- **Fixed IP needed in front of an ALB with WAF** -> **Global Accelerator** (static anycast IPs) + ALB, WAF on the ALB.
- **Pricing**: per **Web ACL**, per **rule**, and per **million requests**.

## Shield vs WAF vs Firewall Manager

| Service | Role |
|---|---|
| **Shield** | **DDoS** protection, mainly **L3/L4** (L7 with Advanced) |
| **AWS WAF** | Filters **web requests** at **L7**: **SQL injection**, **XSS**, **rate limiting**, geo/IP rules |
| **Firewall Manager** | **Centrally manages** WAF and Shield Advanced policies across accounts |

> **Layer 7 attacks (HTTP floods)** -> **AWS WAF** (with or without Shield Advanced).

## Quick mental model

- **Shield Standard** = free, automatic, basic.
- **Shield Advanced** = paid, **SRT**, **cost protection**, **L7 protection with WAF**.
