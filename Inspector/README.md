# Amazon Inspector

**Amazon Inspector** is an **automated, continual vulnerability management service** that scans workloads for **software vulnerabilities (CVEs)** and **unintended network exposure**. It discovers resources automatically, scans them, and produces **prioritized findings**.

> Exam shortcut: "**vulnerability scanning**" / "**CVE**" / "**scan EC2, container images, Lambda**" / "**network reachability**" -> **Inspector**. "Detect threats / malicious activity" -> **GuardDuty**. "Sensitive data in S3" -> **Macie**.

## What it scans

| Resource | What is scanned |
|---|---|
| **EC2 instances** | **OS and programming-language package** vulnerabilities (CVEs) and **network reachability** |
| **ECR container images** | **OS and language package** vulnerabilities, on **push** and continuously |
| **Lambda functions** | **Code dependencies** (libraries) and, optionally, **code** vulnerabilities (injection, data leaks, weak crypto) |

> Inspector does **not** scan S3, RDS, or on-premises servers.

## How it works

1. **Enable** Inspector in the account (or via **Organizations** for all accounts).
2. It **automatically discovers** EC2 instances, ECR repositories and Lambda functions. **No manual scan scheduling.**
3. **Continual scanning**: rescans when a **new CVE** is published, a **package changes**, an instance is launched or an image is pushed.
4. Findings are scored and reported, with remediation guidance.

### EC2 scanning modes

| Mode | Detail |
|---|---|
| **Agent-based** | Uses the **SSM Agent** (Systems Manager) on the instance. Instance must be **SSM-managed** |
| **Agentless** | Scans **EBS snapshots** of the instance, **no agent** needed (for instances not SSM-managed) |
| **Hybrid** | Combination, agent where possible and agentless otherwise |

- **Network reachability** findings (open ports reachable from the internet, via **IGW, VPN, Direct Connect, peering**) need **no agent**, analyzed from the **VPC configuration**.

## Findings and risk score

- **Inspector risk score** (**1 to 10**): CVE score (**CVSS**) adjusted with **environment context** (network reachability, exploitability, exposure).
- Severity: **Critical, High, Medium, Low, Informational, Untriaged**.
- Finding detail: affected resource, vulnerable package, **fixed version**, remediation steps, exploit availability.
- **Suppression rules** hide findings that are accepted or irrelevant.
- **Software Bill of Materials (SBOM)** export of packages in your resources.

## Integrations

| Service | Use |
|---|---|
| **AWS Security Hub** | Findings sent automatically, **aggregated** view |
| **Amazon EventBridge** | Event for **each new finding** -> **Lambda, SNS, SSM Automation**, ticketing for **remediation** |
| **AWS Systems Manager** | **SSM Agent** for scans, **Patch Manager / Automation** to **fix** |
| **Amazon ECR** | **Enhanced scanning** (Inspector) instead of the **basic** (Clair-based) scanner |
| **AWS Organizations** | **Delegated administrator** manages all member accounts |
| **CI/CD** | **Inspector scan** of container images in the pipeline (Jenkins, TeamCity, CodeBuild plugin) |

## Multi-account and Regions

- **Delegated administrator** account activates Inspector for **all Organization members** and sees **aggregated findings**.
- Inspector is **Regional**: **enable per Region**.

## Pricing

- Pay **per resource scanned**: per **EC2 instance** per month, per **container image** scanned (initial push and rescan), per **Lambda function** per month.
- **15-day free trial**.

## Security

- **IAM** access control and **service-linked role**. **CloudTrail** logs API calls.
- Findings can be **encrypted** with a **KMS** key when exported.
- Inspector is **assessment only**: it **does not patch** or block anything.

## CLI commands

```bash
# Enable Inspector scanning for resource types
aws inspector2 enable --resource-types EC2 ECR LAMBDA

# Check account status
aws inspector2 batch-get-account-status

# List findings (filter by severity)
aws inspector2 list-findings \
  --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"}]}'

# Summary of findings by severity
aws inspector2 list-finding-aggregations --aggregation-type FINDING_TYPE

# Delegate administration (from Organizations management account)
aws inspector2 enable-delegated-admin-account --delegated-admin-account-id <account-id>

# Disable scanning
aws inspector2 disable --resource-types EC2
```

> The **current** CLI/API is `inspector2`. The older `inspector` namespace is **Inspector Classic** (**assessment templates and runs**), now **retired**.

## Inspector vs related services

| Service | Purpose |
|---|---|
| **Inspector** | **Vulnerability and exposure scanning** of EC2, ECR, Lambda |
| **GuardDuty** | **Threat detection** (malicious activity, anomalies) from logs |
| **Macie** | **Sensitive data (PII)** discovery in **S3** |
| **Security Hub** | **Aggregates** findings from Inspector, GuardDuty, Macie, etc. |
| **Detective** | **Investigates** and finds the **root cause** of findings |
| **Config** | Resource **configuration** compliance |
| **Trusted Advisor** | **Best-practice** checks (cost, security, limits), not CVE scanning |
| **ECR basic scanning** | Older **Clair-based** image scan on push, **less coverage** than Inspector |

## Quick reference (exam)

- Inspector = **automated vulnerability scanning** (**CVEs**) + **network reachability** for **EC2, ECR images, Lambda**.
- **Continual and automatic**: rescans on **new CVEs**, **new resources**, **changes**. No manual scheduling.
- EC2 needs the **SSM Agent** (or **agentless** snapshot scan). **Network reachability** needs **no agent**.
- **Risk score 1 to 10**, adjusted by **environment context**.
- Findings go to **Security Hub** and **EventBridge** (automate **remediation**).
- **Regional**, multi-account via **Organizations** delegated admin.
- Inspector **finds**, it does **not fix**. Remediate with **Systems Manager Patch Manager**.
- **ECR enhanced scanning** = **Inspector**. **Basic scanning** = older Clair-based.
