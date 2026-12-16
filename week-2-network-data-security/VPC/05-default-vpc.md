# The Default VPC

> **Step 5 of 17.** A recap of steps 1–4: the default VPC is those pieces pre-assembled. Read it to check you can explain each component and why production reverses most of its choices.

The **default VPC** is the VPC AWS builds in every Region so you can launch internet-reachable resources without designing a network. It is not a special kind of VPC: it is a normal VPC with `IsDefault = true` and a pre-built set of subnets, routes and gateways.

```
Region eu-north-1
└── default VPC  172.31.0.0/16              IsDefault = true
    ├── default subnet  172.31.0.0/20       AZ #1   public, auto-assign public IPv4
    ├── default subnet  172.31.16.0/20      AZ #2   public, auto-assign public IPv4
    ├── default subnet  172.31.32.0/20      AZ #3   public, auto-assign public IPv4
    ├── internet gateway (attached)
    ├── main route table: 172.31.0.0/16 -> local, 0.0.0.0/0 -> igw
    ├── default security group  (inbound from same SG, all outbound)
    ├── default network ACL     (allow all)
    └── default DHCP options set; DNS support + DNS hostnames on
```

The CIDR-to-AZ mapping is account-specific. Each default subnet has `DefaultForAz = true`, `MapPublicIpOnLaunch = true` and **4,091** usable IPs.

> At creation it is **IPv4-only**: no IPv6 CIDR, no NAT Gateway, no private subnet, no VPN, no peering, no endpoints.

## Reading the design

Every choice optimizes for **"works on the first try"**, and each is a trade-off production usually reverses:

| Choice | Why it helps a beginner | Why production avoids it |
|---|---|---|
| `172.31.0.0/16`, the largest block | Never runs out of addresses | Same CIDR in **every account and Region** → overlaps break peering, VPN, TGW |
| One `/20` per AZ, all in the main table | Any AZ works | No public/private split, no tiers |
| `0.0.0.0/0 → igw` in the **main** table | Every subnet is public | A forgotten new subnet is internet-routable |
| `MapPublicIpOnLaunch = true` | Instances reachable at once | Every instance gets a **billed** public IPv4 |
| Default NACL allows all | No stateless surprises | No subnet guardrail |

## Why it exists

An onboarding feature: launch an EC2 instance immediately, use services that expect subnets (**ELB, RDS, EMR**) without building a network, and historically ease the move off EC2-Classic (retired 2022–2023).

Exam framing: **"get started quickly / minimal setup / no networking configuration"** → default VPC. **Secure, isolated, multi-tier production** → **custom VPC**.

## Default VPC vs custom VPC

| | **Default VPC** | **Custom VPC** |
|---|---|---|
| Created | Automatically, one per Region | By you |
| CIDR | Fixed `172.31.0.0/16` | You choose `/16`–`/28` |
| Subnets | One public `/20` per AZ | None until you create them |
| IGW + default route | Present | You add them |
| `enableDnsHostnames` | **On** | **Off** |
| Auto-assign public IPv4 | On in default subnets | Off in new subnets |
| `IsDefault` | `true` | `false`, **cannot be promoted** |

Every VPC, default or custom, has a **default SG**, a **default NACL** and a **main route table**. The default VPC differs only by its pre-built subnets, IGW, route and public-IP settings.

## Delete and recreate

- **Delete** like any VPC (`delete-vpc`), after removing resources holding ENIs (instances, LBs, NAT, interface endpoints) and detaching/deleting the IGW. The default SG, NACL and main route table go with it.
- **Recreate** with `aws ec2 create-default-vpc`, which takes **no parameters**: always `172.31.0.0/16`, a `/20` per AZ, **new IDs**, possibly a **different AZ mapping**, none of the old resources. It fails if a default VPC already exists (one per Region).
- **One default subnet** deleted: `aws ec2 create-default-subnet --availability-zone <az>` (you can't choose its CIDR; only in the default VPC).
- **Blocking recreation**: deny `ec2:CreateDefaultVpc` with an SCP. Denying `ec2:CreateInternetGateway` does **not** stop it (AWS creates the parts on your behalf). Control Tower can remove default VPCs in governed Regions.

```bash
# Find the default VPC in every Region (None = no default VPC there)
for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
  printf '%-16s ' "$r"; aws ec2 describe-vpcs --region "$r" --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text
done

# Recreate (only if the Region has none)
aws ec2 create-default-vpc --region eu-north-1
```

## Exam tips

| Requirement | Answer |
|---|---|
| Launch a public instance immediately, no VPC setup | **Default VPC** |
| Restore a deleted default VPC exactly as before | **Not possible**: `create-default-vpc` builds a new one |
| Make a custom VPC the default / have two defaults | **Not possible** |
| Production must be isolated, not publicly reachable | **Custom VPC** with private subnets |
| Remove default VPCs everywhere and keep them gone | Delete per Region + **SCP denying `ec2:CreateDefaultVpc`** |
| Default VPC overlaps the corporate network | Primary CIDR is fixed → **custom VPC** |
| Cannot delete the default VPC | Dependent ENIs / attached IGW still exist |

- **Default VPC ≠ default subnet ≠ default SG ≠ default NACL**; the last two exist in every VPC.
- The default VPC is public, but the **default SG is not open to the internet** (inbound from itself only).
- Spanning every AZ does **not** make an app highly available: you still place instances in several AZs behind a load balancer.
- The default VPC is **free** and counts toward the **5 VPCs per Region** quota.

Next: [Security Groups](06-security-groups.md), the first filtering layer.
