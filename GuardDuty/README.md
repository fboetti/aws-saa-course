# Amazon GuardDuty

**Amazon GuardDuty** is an **intelligent threat detection** service. It continuously analyzes **AWS logs and network activity** using **machine learning, anomaly detection and threat intelligence feeds** to find **malicious or unauthorized behavior** in your accounts and workloads.

> Exam shortcut: "**detect threats / compromised instances / malicious activity**", "**intelligent threat detection**", "**no agents, one click**", "**analyze CloudTrail, VPC Flow Logs and DNS logs**" -> **GuardDuty**. "**Investigate** the root cause" -> **Detective**. "**Aggregate** findings" -> **Security Hub**.

## Key points

- **Fully managed**, **no agents** or software to install, **no impact on performance** of your resources.
- **Enable with one click** and a **30-day free trial**, then **pay by volume of data analyzed**.
- **Regional** service: enable it in **each Region** you use.
- **Detective**, not preventive: it **finds** threats but does **not block** them. Use **EventBridge** to trigger a response.
- Works through **independent, duplicated data streams**: you **do not need to enable** CloudTrail, VPC Flow Logs or DNS logs yourself for GuardDuty to read them.

## Data sources

| Source | Detects |
|---|---|
| **CloudTrail management events** | **Unusual API calls**, **unauthorized deployments**, **disabled logging**, **password policy changes**, calls from **malicious IPs** |
| **CloudTrail S3 data events** | **Suspicious S3 access** (such as **GetObject, ListBucket, DeleteBucket**), data exfiltration |
| **VPC Flow Logs** | **Unusual network traffic**, **port scanning**, traffic with **known malicious IPs** |
| **DNS logs** | **Compromised instances** talking to **malicious domains**, **data exfiltration via DNS** (only for **Route 53 Resolver**) |
| **EKS audit logs** and **runtime monitoring** | **Suspicious activity** in **Kubernetes** clusters and containers |
| **EBS volumes (malware protection)** | **Malware scan** of EBS volumes when a finding suggests an infected **EC2** or **container** |
| **RDS login activity** | **Anomalous logins** to **Aurora** and **RDS** databases |
| **Lambda network activity** | **Suspicious network traffic** from **Lambda** functions |

Also uses **threat intelligence** feeds from **AWS**, **CrowdStrike** and **Proofpoint** (**malicious IPs and domains**), plus **your own** trusted IP lists and threat lists.

## Findings

- Each **finding** has a **severity** (**Low, Medium, High**), the **affected resource** and the **actor**.
- Finding types follow the pattern `ThreatPurpose:ResourceType/ThreatFamily` (for example **Backdoor:EC2/C&CActivity.B**, **UnauthorizedAccess:IAMUser/...**, **CryptoCurrency:EC2/BitcoinTool.B**).
- Findings are sent to the **GuardDuty console**, **EventBridge**, and can be exported to **S3**.
- **Suppression rules** hide **known false positives**, **trusted IP lists** and **threat IP lists** tune the detection.

## Automated response

**GuardDuty finding -> EventBridge rule -> target**

- **Lambda**: isolate an instance, **change a security group**, **revoke credentials**.
- **SNS**: notify the security team.
- **Step Functions / Systems Manager**: run a **remediation runbook**.
- Findings also flow into **Security Hub** and **Detective**.

## Multi-account

- Use **AWS Organizations** with a **delegated administrator** account to **enable GuardDuty across all accounts** and Regions.
- **Auto-enable** for **new accounts** joining the organization.
- **Findings** from member accounts are **aggregated** in the administrator account.

## Exam tips

- **Detect crypto-mining or compromised EC2** -> **GuardDuty** (DNS and flow log analysis).
- **Detect unusual API activity or leaked credentials** -> **GuardDuty** (CloudTrail analysis).
- **React automatically to a finding** -> **EventBridge** + **Lambda / SNS**.
- **GuardDuty does not prevent attacks**: use **WAF, Shield, security groups, NACLs** for prevention.
- **Scan for vulnerabilities in EC2 / ECR / Lambda** -> **Inspector**. **Discover sensitive data in S3** -> **Macie**.
