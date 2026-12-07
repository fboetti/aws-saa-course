# AWS Health (Service Health Dashboard and Personal Health Dashboard)

**AWS Health** provides information about **AWS service availability** and **events that affect your resources**. It has two views.

> Exam shortcut: "**is an AWS service down in a Region?**" -> **Service Health Dashboard**. "**is an AWS event affecting MY resources?**" / "**scheduled maintenance on my instances**" -> **Personal Health Dashboard (AWS Health Dashboard - Your account)**.

## Two views

| | **Service Health Dashboard** | **Personal Health Dashboard** |
|---|---|---|
| **Scope** | **General status** of **all AWS services** by **Region** | Events **specific to your account and resources** |
| **Login** | **Public**, **no login** required | **Requires** an AWS account |
| **Shows** | **Outages** and service issues, **RSS feeds** | **Alerts**, **remediation guidance**, **scheduled changes** (for example **EC2 retirement**, **RDS maintenance**) |
| **URL** | `health.aws.amazon.com/health/status` | AWS Console (**Health** icon) |

> AWS has merged both into the single **AWS Health Dashboard**: a **public status page** plus a **Your account** view.

## Key points

- **Personal view** gives **proactive notifications** and **guidance** to fix or prepare for an event.
- **EventBridge integration**: react to **AWS Health events** (for example **notify via SNS**, **trigger Lambda** to replace an instance on a scheduled retirement).
- **AWS Health API** (programmatic access) requires a **Business, Enterprise On-Ramp or Enterprise Support** plan.
- **Organizational view**: with **AWS Organizations**, see **health events across all accounts** in one place.
