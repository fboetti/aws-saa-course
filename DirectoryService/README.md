# Directory Service

## What is a directory service (general)

A **directory service** is a central database of **identities and resources** (users, groups, computers, printers, policies) plus the services to **authenticate** and **authorize** them. Apps and machines ask the directory "who is this user and what may they do?" instead of each keeping its own user list.

- Organizes objects in a **hierarchical tree** (domains, organizational units, objects).
- Gives **single sign-on (SSO)** and **centralized policy** management (for example **Group Policy**).
- Common protocols: **LDAP** (query/modify directory), **Kerberos** and **NTLM** (authentication), **DNS** (locate domain controllers).
- Best-known implementation: **Microsoft Active Directory (AD)**, run on **Domain Controllers (DCs)** inside a **domain**. Domains can be linked by **trust relationships** (one-way or two-way).

## AWS Directory Service

**AWS Directory Service** provides **managed directories** in AWS so that **Windows workloads, AWS services and apps** can use AD-style authentication, without you running domain controllers on EC2.

> Exam shortcut: "**Active Directory** in AWS" / "**domain-join EC2 Windows**" / "**SSO with on-prem AD**" / "**LDAP**" -> **Directory Service**. Choose the **type** by the scenario (see below).

- Deployed in a **VPC**, across **two AZs** (high availability), AWS manages **patching, monitoring, snapshots and replacement** of failed DCs.
- Supports **domain-joining** EC2 (Windows and Linux), **Seamless Domain Join**, **Group Policy**, **Kerberos / NTLM / LDAP**.
- Can be **registered** as an identity source for **IAM Identity Center**, **WorkSpaces, WorkDocs, QuickSight, Amazon RDS for SQL Server / Oracle / MySQL / PostgreSQL, FSx for Windows**, **EC2**, **Amazon Connect** and the **AWS Management Console**.

## The three directory types

| | **AWS Managed Microsoft AD** | **AD Connector** | **Simple AD** |
|---|---|---|---|
| What it is | **Real Microsoft AD** (Windows Server) managed by AWS | **Proxy** that redirects requests to your **on-prem AD** | **Standalone**, Samba-based, **AD-compatible** directory |
| Where users live | In **AWS** (can also **trust** on-prem AD) | **On-premises** only (nothing stored in AWS) | In AWS |
| Needs on-prem AD | Optional | **Yes** (required) | No |
| **Trust relationships** | **Yes** (one-way and two-way, forest trust) | N/A (it is a proxy) | **No** |
| **MFA** | **Yes** (RADIUS) | **Yes** (RADIUS) | No |
| Size | Standard (~**30,000** objects) / Enterprise (~**500,000**) | Small (up to 500 users) / Large (up to 5,000) | Small (**500** users) / Large (**5,000**) |
| Feature level | **Full AD** (Group Policy, schema extensions, LDAPS, **multi-Region replication**) | Pass-through only | **Basic** AD features, **no** AD trust, no MFA |
| Typical use | Windows apps in AWS, SQL Server, **hybrid with trust** | **Use existing on-prem AD**, no data in the cloud | **Small / basic** need, low cost, Linux + a few Windows |

### AWS Managed Microsoft AD

- Runs real **Windows Server AD** domain controllers (**Standard** or **Enterprise** edition), **two DCs** across **2 AZs** by default, add more for scale.
- **Create a trust** with your **on-prem AD** (one-way or two-way) so users authenticate from either side. Needs **VPN or Direct Connect** connectivity.
- Supports **MFA** (RADIUS), **LDAPS**, **schema extensions**, **Group Policy**, **automatic backups**, and **multi-Region replication** (Enterprise) so DCs sit close to workloads.
- AWS **manages the infrastructure**, you **manage the directory content** (users, groups, GPO). You do **not** get **Domain Admin** or **Enterprise Admin** rights (delegated **admin** account instead).
- Best for **migrating or running AD-aware workloads** in AWS (**SharePoint, SQL Server**, .NET apps, **FSx for Windows**).

### AD Connector

- **Directory gateway** (proxy): forwards **sign-in and lookup** requests to the **on-prem AD**, **no caching** of data in AWS.
- Requires **VPN or Direct Connect** to the on-prem network.
- Lets AWS services (**WorkSpaces, IAM Identity Center, console access, EC2 domain join**) use **existing corporate credentials**.
- Supports **MFA** through your on-prem RADIUS. **Does not** extend or replace AD, **no** AD-aware workloads that need their own directory in AWS.
- If the link to on-prem goes down, authentication through AD Connector **fails**.

### Simple AD

- **Samba 4** based, **AD-compatible**, **managed** and **low-cost** (no trust, no MFA, no schema extensions, no PowerShell AD module, no AD replication).
- Supports basic features: **user accounts**, **groups**, **domain-join EC2**, **Kerberos SSO**, Group Policy basics, **automatic daily snapshots**.
- Good for **small teams, Linux workloads, apps needing LDAP**, no need to connect to on-prem AD.
- **Cannot join** an on-prem AD (no trust). **Cannot migrate** Simple AD to Managed AD.

> AWS recommends **AWS Managed Microsoft AD** for most new deployments. Simple AD has limited features and is in **maintenance-style** status for new workloads.

## Other directory-related offerings

| Option | Description |
|---|---|
| **Cognito User Pools** | **Application** (customer) users with OAuth/OIDC, **not** AD. See [Cognito](../Cognito/README.md) |
| **IAM Identity Center** | **Workforce SSO** to AWS accounts and apps, can use **Managed AD / AD Connector / external IdP** as source |
| **Amazon Cloud Directory** | **Hierarchical, cloud-native** directory for **non-AD data** (org charts, device registries). **Discontinued** for new use |
| **Self-managed AD on EC2** | Run your own DCs on EC2. **Full control**, but you **patch, back up and scale** them |

## Hybrid patterns

- **Trust relationship** (Managed AD <-> on-prem AD): AWS keeps its **own directory** and users from both sides can sign in. Best **performance and resilience** (no dependence on on-prem for every login).
- **AD Connector**: **no data in AWS**, simple proxy, depends on **on-prem availability**.
- **Self-managed AD** replicated to EC2 domain controllers: you operate it.

## Monitoring and security

- **CloudWatch** metrics and **SNS** notifications for directory health, **CloudTrail** for API calls.
- **LDAPS**, **MFA (RADIUS)**, **security groups** controlling DC traffic, **snapshots** (manual and automatic) for **Managed AD** restore.
- Directory is **Regional** (Managed AD supports **multi-Region replication**).

## CLI commands

```bash
# Create an AWS Managed Microsoft AD
aws ds create-microsoft-ad --name corp.example.com --short-name CORP \
  --password '<admin-pw>' --edition Standard \
  --vpc-settings VpcId=<vpc-id>,SubnetIds=<subnet-a>,<subnet-b>

# Create an AD Connector
aws ds connect-directory --name corp.example.com --password '<svc-pw>' --size Small \
  --connect-settings VpcId=<vpc-id>,SubnetIds=<subnet-a>,<subnet-b>,CustomerDnsIps=<dns-ip>,CustomerUserName=<svc-user>

# List / inspect directories
aws ds describe-directories

# Create a trust with on-prem AD
aws ds create-trust --directory-id <dir-id> --remote-domain-name onprem.example.com \
  --trust-password '<pw>' --trust-direction Two-Way --trust-type Forest

# Delete a directory
aws ds delete-directory --directory-id <dir-id>
```

## Quick reference (exam)

- **Directory Service** = managed **Active Directory** in AWS. Three types: **Managed Microsoft AD**, **AD Connector**, **Simple AD**.
- Need **full AD**, **trust with on-prem**, **MFA**, **SQL Server / SharePoint** -> **Managed Microsoft AD**.
- Want to keep users **only on-prem** and just **proxy** to AWS -> **AD Connector** (needs **VPN / Direct Connect**).
- **Small / cheap / basic**, **no on-prem AD**, **Linux** -> **Simple AD**.
- **Trust relationships** and **multi-Region replication** -> **Managed Microsoft AD** only.
- **Domain-join EC2**, **WorkSpaces, FSx for Windows, RDS SQL Server** authenticate against Directory Service.
- **Workforce SSO** -> **IAM Identity Center** (can use AD as source). **App end users** -> **Cognito**.
- Directories run in a **VPC across 2 AZs**. AWS does **patching and DC replacement**.
