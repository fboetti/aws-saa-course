# AWS Shield

> **Week 2 · step 3 of 18.** Needs [WAF](../WAF/README.md) (Shield Advanced uses it for L7). Next: [Firewall Manager](../FirewallManager/README.md).

**AWS Shield** is **managed DDoS (Distributed Denial of Service) protection**: it detects and mitigates attacks automatically.

> Exam shortcut: "**free / always-on DDoS protection**" → **Shield Standard**. "**Large or sophisticated DDoS**", "**24/7 response team**", "**cost protection against DDoS scaling bills**" → **Shield Advanced**. "**HTTP flood / L7**" → **WAF** (with or without Shield Advanced).

## Two tiers

| | **Shield Standard** | **Shield Advanced** |
|---|---|---|
| **Cost** | **Free**, on automatically for every account | ~**3,000 USD/month** per Organization + data transfer, **1-year commitment** |
| **Protects against** | Common **L3/L4** attacks: **SYN/UDP floods**, **reflection** | Larger, sophisticated attacks at **L3, L4 and L7** |
| **Resources** | All, best on **CloudFront** and **Route 53** | **EC2 (Elastic IPs)**, **ELB (ALB, CLB, NLB)**, **CloudFront**, **Route 53**, **Global Accelerator** |
| **Response team** | None | **24/7 Shield Response Team (SRT)** (needs Business or Enterprise Support) |
| **Cost protection** | No | **Credits** for scaling charges caused by an attack |
| **AWS WAF** | Paid separately | **Included** on protected resources |
| **Visibility** | Basic | Near real-time metrics, attack diagnostics, post-attack reports |

## Shield Advanced features

- **SRT**: AWS experts help during an attack and can **write WAF rules** for you.
- **Automatic L7 mitigation**: creates and manages **WAF rules** against HTTP floods.
- **Proactive engagement**: the SRT **contacts you** when a protected resource with a **Route 53 health check** is attacked.
- **Firewall Manager** integration to apply protection across accounts.

## DDoS-resilient architecture

**CloudFront + Route 53 + Shield** at the edge, **ELB + Auto Scaling** behind them.

- **CloudFront** absorbs traffic at the edge and **hides the origin**; **Route 53** and **Global Accelerator** add scale and availability.
- **Minimize the attack surface**: private subnets, restrictive security groups, no direct public access to origins.
- **Auto Scaling** absorbs spikes (Shield Advanced credits the cost).

## Exam tips

| Requirement | Answer |
|---|---|
| Basic DDoS protection at no cost | **Shield Standard** (already on) |
| 24/7 expert help during attacks | **Shield Advanced** (SRT) |
| Refund for scaling caused by a DDoS | **Shield Advanced** cost protection |
| Protect an NLB / Elastic IP against large DDoS | **Shield Advanced** (WAF can't attach to an NLB) |
| Protect against HTTP floods | **WAF rate-based rules** (Advanced automates them) |

**Practice:** [week 2 exercises, Lab 2](../exercises.md#lab-2--shield-and-firewall-manager-on-paper-shield-firewall-manager).
