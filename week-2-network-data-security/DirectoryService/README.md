# AWS Directory Service

> **Week 2 · step 18 of 18.** Needs [Identity Federation](../../week-1-foundations-identity/IAM/06-federation.md) (Example 5 lists the three types) and hybrid connectivity ([VPN](../VPC/15-vpn.md) / [Direct Connect](../VPC/16-direct-connect.md)), which AD Connector and trusts depend on.

## What a directory service is

A **directory** is a central database of **identities and resources** (users, groups, computers, policies) plus the services that **authenticate** and **authorize** them, so apps don't keep their own user lists.

- Hierarchical tree (domains, OUs, objects); **SSO** and central policy (**Group Policy**).
- Protocols: **LDAP** (query/modify), **Kerberos** and **NTLM** (authentication), **DNS** (find domain controllers).
- Best-known: **Microsoft Active Directory (AD)**, run on **domain controllers (DCs)**; domains are linked by **trusts** (one- or two-way).

## AWS Directory Service

**Managed directories** so Windows workloads, AWS services and apps can use AD-style authentication without you running DCs on EC2.

> Exam shortcut: "**Active Directory** in AWS", "**domain-join EC2**", "**SSO with on-prem AD**", "**LDAP**" → **Directory Service**; pick the **type** from the scenario.

- Deployed in a **VPC across two AZs**; AWS handles patching, monitoring, snapshots and DC replacement.
- Domain-join EC2 (Windows and Linux, **seamless domain join**), Group Policy, Kerberos/NTLM/LDAP.
- Identity source for **IAM Identity Center**, **WorkSpaces**, **QuickSight**, **RDS for SQL Server** (and Oracle/MySQL/PostgreSQL Kerberos auth), **FSx for Windows**, **Client VPN**, **Amazon Connect** and console access.

## The three types

| | **AWS Managed Microsoft AD** | **AD Connector** | **Simple AD** |
|---|---|---|---|
| What it is | **Real Microsoft AD** managed by AWS | **Proxy** to your **on-prem AD** | Samba-based, **AD-compatible** |
| Where users live | In AWS (can **trust** on-prem AD) | **On-premises only**, nothing stored in AWS | In AWS |
| Needs on-prem AD | Optional | **Yes** (+ VPN/DX) | No |
| **Trusts** | **Yes** (one-way, two-way, forest) | n/a | **No** |
| **MFA** | **Yes** (RADIUS) | **Yes** (on-prem RADIUS) | No |
| Size | Standard ~30,000 objects / Enterprise ~500,000 | Small / Large | Small 500 users / Large 5,000 |
| Extras | Group Policy, schema extensions, LDAPS, **multi-Region replication** (Enterprise) | Pass-through only | Basic features only |
| Typical use | AD-aware apps in AWS (SQL Server, SharePoint, .NET, FSx), **hybrid with trust** | **Use existing corporate AD**, keep data on-prem | Small, cheap, Linux + a few Windows |

- **Managed AD**: two DCs by default; you manage users/groups/GPOs with a delegated admin account but **no Domain Admin / Enterprise Admin**. AWS recommends it for most new deployments.
- **AD Connector**: no caching; if the link to on-prem goes down, **authentication fails**.
- **Simple AD**: no trust, no MFA, no schema extensions; can't be migrated to Managed AD.

## Hybrid patterns

| Pattern | Trade-off |
|---|---|
| **Managed AD + trust** with on-prem AD | Own directory in AWS; logins keep working if the link fails; best performance |
| **AD Connector** | Nothing stored in AWS, simplest; depends on on-prem availability |
| **Self-managed AD on EC2** | Full control, you patch, back up and scale |

## Commands

```bash
aws ds create-microsoft-ad --name corp.example.com --short-name CORP --password '<admin-pw>' --edition Standard \
  --vpc-settings VpcId=$VPC_ID,SubnetIds=$SUBNET_A,$SUBNET_B
aws ds describe-directories
aws ds create-trust --directory-id <dir-id> --remote-domain-name onprem.example.com \
  --trust-password '<pw>' --trust-direction Two-Way --trust-type Forest
```

## Exam tips

| Requirement | Answer |
|---|---|
| Full AD in AWS, trust with on-prem, MFA, SQL Server / SharePoint | **Managed Microsoft AD** |
| Keep users only on-prem; AWS services use corporate logins | **AD Connector** (needs VPN/DX) |
| Small, cheap, no on-prem AD, Linux | **Simple AD** |
| AD close to workloads in several Regions | **Managed AD multi-Region replication** |
| Employees SSO to many AWS accounts | **IAM Identity Center** (AD as identity source) |
| App customers | **Cognito** |

**Practice:** [week 2 exercises, Lab 12](../exercises.md#lab-12--identity-design-drills-cognito-directory-service).
