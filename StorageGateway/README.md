# AWS Storage Gateway

**AWS Storage Gateway** is a **hybrid cloud storage service** that connects **on-premises** applications to **AWS cloud storage**. It runs as a **gateway appliance** (**virtual machine**, **hardware appliance** or **EC2**) on-premises and exposes **standard storage protocols** (**NFS, SMB, iSCSI, iSCSI-VTL**), while **storing data in AWS** (**S3, FSx, EBS snapshots, Glacier**).

> Exam shortcut: "**hybrid cloud storage**", "**extend on-premises storage to AWS**", "**low-latency local access with cached data**", "**on-premises backup to AWS**", "**replace tape library**" -> **Storage Gateway**. "**One-time or scheduled bulk transfer**" -> **DataSync**. "**Migrate offline, large volumes**" -> **Snow Family**.

## Gateway types

| Type | Protocol | Backed by | Use case |
|---|---|---|---|
| **S3 File Gateway** | **NFS, SMB** | **S3** (**Standard, Standard-IA, One Zone-IA, Intelligent-Tiering**) | **File shares** backed by S3, **recently used data cached** locally, **lifecycle policies** to Glacier |
| **FSx File Gateway** | **SMB** | **Amazon FSx for Windows File Server** | **Low-latency local access** to **FSx** file shares, **Windows-native** (**AD**, **ACLs**) |
| **Volume Gateway** | **iSCSI** | **S3** + **EBS snapshots** | **Block storage** for on-premises apps, **cloud backups** as **EBS snapshots** |
| **Tape Gateway** | **iSCSI VTL** | **S3** and **S3 Glacier / Deep Archive** | **Replace physical tapes** with **virtual tapes**, works with **existing backup software** (**Veeam, NetBackup**) |

## Volume Gateway modes

| Mode | Primary data | Cache | Use case |
|---|---|---|---|
| **Cached volumes** | **S3** (cloud) | **Frequently accessed data** cached locally | **Low-latency** access to **hot data**, minimize **on-premises storage** |
| **Stored volumes** | **On-premises** (entire dataset) | Full copy local | **Low-latency access to the whole dataset**, **asynchronous backup** to S3 as **EBS snapshots** |

## Key points

- **Local cache** gives **low-latency** access to **recently used** data.
- Data **in transit** is **encrypted with SSL/TLS**, data **at rest** in S3 is **encrypted** (**SSE-S3** by default, or **KMS**).
- Needs **network connectivity** to AWS: **Internet**, **Direct Connect** or **VPN** (can use a **VPC endpoint** and **private** connectivity).
- Gateway can run as a **VM** (**VMware ESXi, Hyper-V, KVM**), a **hardware appliance**, or an **EC2 instance** (useful for **cloud-side** testing or **DR**).
- **Active Directory** integration for **SMB** access (**File Gateways**).
- Monitor with **CloudWatch** and log **API calls** with **CloudTrail**.

## Exam tips

- **NFS / SMB file share backed by S3** -> **S3 File Gateway**.
- **Windows file shares (SMB) with AD, on FSx** -> **FSx File Gateway**.
- **iSCSI block volumes** -> **Volume Gateway** (**cached** for **hot data in cloud**, **stored** for **full local dataset**).
- **Backup software and tapes** -> **Tape Gateway**.
- **Corporate data center needs low-latency access to S3 data** -> **Storage Gateway** with **local cache**.
- **Storage Gateway** (**ongoing hybrid access**) vs **DataSync** (**transfer / migration**) vs **Snow Family** (**offline, large volumes**).
