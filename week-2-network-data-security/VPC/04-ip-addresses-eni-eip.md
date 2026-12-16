# IP Addresses, ENIs and Elastic IPs

> **Step 4 of 17.** Needs [Internet Access](03-internet-access.md) (the IGW maps public to private IPs). Security groups in [step 6](06-security-groups.md) attach to the ENIs described here.

## The ENI: where addresses live

An **ENI (Elastic Network Interface)** is a virtual network card. Addresses, security groups and the source/dest-check flag belong to the ENI, not to the instance.

- Holds a primary private IPv4, optional secondary private IPs, a public IPv4 or EIP, IPv6 addresses, a MAC address and up to 5 security groups.
- **AZ-bound** (it lives in one subnet).
- The primary ENI (`eth0`) cannot be detached. A **secondary ENI can be moved** to another instance in the same AZ, keeping its IPs and MAC: a classic low-cost failover and licensing pattern.
- Many managed services place ENIs in your subnets: RDS, Lambda in a VPC, ALB, interface endpoints, NAT Gateway.

## Address types

| Address type | Survives stop/start? | Notes |
|---|---|---|
| **Private IPv4** | Yes (kept until the ENI is deleted) | The primary private IP never changes |
| **Auto-assigned public IPv4** | **No**: a new one after stop/start | From the subnet setting `MapPublicIpOnLaunch` or the launch option; cannot be moved |
| **Elastic IP** | Yes | Static, Regional, remappable |
| **IPv6** | Yes | Public, globally unique, stays on the ENI |

A **reboot** never changes any IP. Associating an EIP **replaces** the auto-assigned public IP, which is lost for good.

## Elastic IP (EIP)

A **static public IPv4** allocated to your account. It stays yours until you release it and can be remapped between instances or ENIs, so the public address no longer depends on one instance.

| Property | Behaviour |
|---|---|
| **Type** | Public **IPv4** only |
| **Scope** | **Regional**: usable on any ENI in the Region (it can follow an instance to another AZ), not across Regions |
| **Attached to** | An ENI; **one EIP per private IP** (more EIPs need secondary private IPs or more ENIs) |
| **Remapping** | Seconds → failover without DNS changes |
| **Source** | Amazon's pool, your own range (**BYOIP**) or a customer-owned pool (Outposts) |
| **Quota** | **5 per Region** (adjustable) |
| **Transfer** | Between accounts in the same Region, never between Regions |
| **Cost** | Billed **hourly like every public IPv4**, attached or idle |

Common uses: a fixed IP that partners **whitelist**, **failover** to a standby instance, the public address of a **NAT Gateway**.

An EIP alone gives no internet access: the subnet still needs the IGW route ([step 3](03-internet-access.md)).

### Prefer something else when you can

| Need | Better than an EIP |
|---|---|
| Stable name for users | **Route 53 / DNS** to an ALB or CloudFront |
| Scale across several instances | **ALB / NLB** (NLB can take one EIP per AZ) |
| Global static anycast IPs, multi-Region | **AWS Global Accelerator** |
| Admin access without a public IP | **SSM Session Manager** ([step 8](08-admin-access.md)) |
| IPv6 | Nothing: addresses are already stable and public |

## Public IPv4 costs money

Since 2024 **every public IPv4 address is billed** (about 0.005 USD/hour), including EIPs attached to running instances and auto-assigned public IPs. Cost levers: release unused EIPs, keep instances private behind a load balancer, move to IPv6.

## IPv6 needs no Elastic IPs

- Every IPv6 address is **globally unique and public** and **stays with the ENI**: nothing to allocate, associate or release, no per-address charge, no quota.
- Reachability is decided by **routing and filtering**, not by the address: `::/0 → igw` for two-way, `::/0 → eigw` for outbound-only, plus IPv6 rules in SGs and NACLs.
- For a fixed IPv6 across failover, move the ENI (or use BYOIP).
- **NAT Gateway is IPv4-only**; **NAT64/DNS64** lets IPv6-only workloads reach IPv4 services.

## Commands

```bash
# Allocate an EIP and associate it (or --network-interface-id)
aws ec2 allocate-address --domain vpc
aws ec2 associate-address --allocation-id $ALLOC_ID --instance-id $INSTANCE_ID

# Failover: move it to a standby instance
aws ec2 associate-address --allocation-id $ALLOC_ID --instance-id $STANDBY_ID --allow-reassociation

# Spot unused EIPs (no AssociationId), then release
aws ec2 describe-addresses --query 'Addresses[].[PublicIp,AllocationId,InstanceId,AssociationId]' --output table
aws ec2 disassociate-address --association-id $ASSOC_ID
aws ec2 release-address --allocation-id $ALLOC_ID
```

## Exam tips

| Requirement | Answer |
|---|---|
| A partner needs a fixed IP to whitelist | **Elastic IP** |
| Public IP changes after every stop/start | Use an **Elastic IP** |
| Fail over to a standby keeping the same public IP | **Re-associate the EIP** (or move a secondary ENI) |
| Bill for unattached IPs | **Release** unused EIPs |
| Fixed global IPs for a multi-Region app | **Global Accelerator**, not EIPs |
| Bring existing public IPs into AWS | **BYOIP** |
| Fixed outbound source IP, resilient | **NAT Gateway** with an EIP, per AZ |

- EIP = **static, public, IPv4, Regional**; **no EIPs for IPv6**.
- An EIP in a subnet without an IGW route gives **no** internet access.

Next: [Default VPC](05-default-vpc.md), where AWS has already assembled steps 1–4 for you.
