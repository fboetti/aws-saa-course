# Amazon FSx

**Amazon FSx** provides **fully managed third-party file systems**. Pick it when **EFS (NFS/Linux)** is not enough.

> Exam shortcut: "**Windows file server / SMB / Active Directory**" -> **FSx for Windows**. "**HPC / ML, S3-linked, sub-ms**" -> **FSx for Lustre**. "**NFS + SMB + iSCSI, multi-protocol, ONTAP**" -> **FSx for NetApp ONTAP**. "**ZFS, NFS, snapshots**" -> **FSx for OpenZFS**.

| Flavor | Protocol | Use case | Key points |
|---|---|---|---|
| **FSx for Windows File Server** | **SMB**, NTFS | Windows apps, home dirs | **AD integration**, **DFS**, **Multi-AZ**, ACLs, shadow copies, VSS |
| **FSx for Lustre** | POSIX, Lustre | **HPC, ML, media, EDA** | **Hundreds of GB/s**, **sub-ms**, **S3 integration** (lazy-load, write back), **Scratch** (temp, no replication) vs **Persistent** (HA) |
| **FSx for NetApp ONTAP** | NFS, SMB, iSCSI | Migrate **on-prem NetApp**, multi-protocol | Snapshots, **dedup**, tiering, **Multi-AZ** |
| **FSx for OpenZFS** | NFS | Migrate **ZFS** workloads | Snapshots, clones, low latency |

## Compared with EFS / EBS / S3

| | **EBS** | **EFS** | **FSx** | **S3** |
|---|---|---|---|---|
| Type | Block | NFS file (Linux) | Managed file (SMB/Lustre/...) | Object |
| Scope | **Single AZ**, 1 instance (Multi-Attach io1/io2) | **Multi-AZ**, thousands of instances | Single or Multi-AZ | Regional |
| Windows | Yes (as disk) | **No** | **Yes (FSx Windows)** | No |

- Access from on-prem over **Direct Connect/VPN**. Data in transit and at rest encrypted with **KMS**.
- **Backups** daily to S3 (incremental); **DataSync** to migrate data in.
- See [EC2/ebs-efs.md](../../week-4-compute-decoupling/EC2/ebs-efs.md), [StorageGateway](../../week-6-advanced-networking-data/StorageGateway/README.md) (FSx File Gateway for on-prem SMB caching).
