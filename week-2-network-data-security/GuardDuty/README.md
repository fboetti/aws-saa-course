# Amazon GuardDuty

> **Week 2 · step 10 of 18.** Needs [CloudTrail](../CloudTrail/README.md) and [VPC Flow Logs](../VPC/09-monitoring-troubleshooting.md): GuardDuty reads them for you. First of the detection services; the pattern they share is in the [week overview](../README.md#how-the-detection-services-work-together). Next: [Inspector](../Inspector/README.md).

**Amazon GuardDuty** is **intelligent threat detection**: it continuously analyzes **AWS logs and network activity** with **machine learning, anomaly detection and threat intelligence** to find **malicious or unauthorized behaviour**.

> Exam shortcut: "**detect threats / compromised instances / malicious activity**", "**crypto-mining**", "**leaked credentials used from a strange IP**", "**no agents, one click**" → **GuardDuty**.

## Key points

- **Fully managed, no agents**, no performance impact. One click, **30-day free trial**, then **pay per volume analyzed**.
- Reads **independent copies** of the logs: you **don't need to enable** CloudTrail trails, Flow Logs or DNS logging for GuardDuty.
- **Detects, doesn't prevent**: response goes through **EventBridge**.

## Data sources

| Source | Detects |
|---|---|
| **CloudTrail management events** | Unusual API calls, **disabled logging**, calls from **malicious IPs**, credential misuse |
| **CloudTrail S3 data events** | Suspicious S3 access, exfiltration |
| **VPC Flow Logs** | Port scanning, unusual traffic, traffic to known bad IPs |
| **DNS logs** (Route 53 Resolver) | Instances talking to **malicious domains**, **DNS exfiltration**, crypto-mining pools |
| **EKS audit logs / runtime monitoring** | Suspicious Kubernetes and container activity |
| **Malware protection** | Scans **EBS volumes** (and S3 uploads) when a finding suggests malware |
| **RDS login activity** | Anomalous logins to Aurora/RDS |
| **Lambda network activity** | Suspicious traffic from functions |

Plus threat-intelligence feeds (AWS, CrowdStrike, Proofpoint) and **your own** trusted-IP and threat lists.

## Findings

- **Severity** Low / Medium / High, affected **resource** and **actor**.
- Type format `ThreatPurpose:ResourceType/ThreatFamily`, e.g. `Backdoor:EC2/C&CActivity.B`, `CryptoCurrency:EC2/BitcoinTool.B`, `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration`.
- **Suppression rules** hide known false positives. Findings export to S3 and flow to **Security Hub** and **Detective**.

## Automated response

**GuardDuty finding → EventBridge rule → target**: Lambda (isolate the instance by swapping its SG, revoke a session, block an IP in a NACL/WAF), SNS (notify), Step Functions / SSM Automation (runbook).

## Commands

```bash
DETECTOR_ID=$(aws guardduty create-detector --enable --query DetectorId --output text)
aws guardduty create-sample-findings --detector-id $DETECTOR_ID     # fake findings to test alerting
aws guardduty list-findings --detector-id $DETECTOR_ID \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}'
aws guardduty enable-organization-admin-account --admin-account-id <account-id>
```

## Exam tips

| Requirement | Answer |
|---|---|
| Detect a compromised EC2 instance / crypto-mining | **GuardDuty** |
| Detect credentials used from an unusual location | **GuardDuty** |
| Respond automatically to a finding | **EventBridge** + Lambda / SNS |
| Enable for every account, including new ones | **Delegated admin** + auto-enable |
| *Prevent* the attack | WAF, Shield, SGs, NACLs, not GuardDuty |

**Practice:** [week 2 exercises, Lab 7](../exercises.md#lab-7--guardduty-findings-and-an-automated-alert-guardduty).
