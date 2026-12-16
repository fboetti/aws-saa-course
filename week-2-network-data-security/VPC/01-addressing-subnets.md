# The VPC, CIDR and Subnets

> **Step 1 of 17.** Needs only [Regions and AZs](../../week-1-foundations-identity/concepts/README.md). Everything else in the VPC builds on the address plan made here; [Route Tables](02-route-tables.md) comes next.

A **VPC** is a logically isolated network in **one Region**, defined by an IP range (CIDR block). You carve it into **subnets**, one AZ each, and launch resources into the subnets. This note is about the address plan: the first design decision and the hardest one to undo.

## CIDR in five minutes

Everything in a VPC is written in **CIDR notation**: `address/prefix`. The prefix is how many leading bits are fixed (the network part); the rest are free (the hosts).

```
10.0.0.0/16   ->  16 bits fixed  ->  2^(32-16) = 65,536 addresses  10.0.0.0 – 10.0.255.255
10.0.1.0/24   ->  24 bits fixed  ->  2^(32-24) =    256 addresses  10.0.1.0 – 10.0.1.255
```

| Prefix | Addresses | Usable in a subnet (−5) | Typical use |
|---|---|---|---|
| `/16` | 65,536 | 65,531 | Whole VPC (largest allowed) |
| `/20` | 4,096 | 4,091 | Default VPC subnets, large subnets |
| `/24` | 256 | 251 | Common subnet size |
| `/26` | 64 | 59 | Small tier |
| `/28` | 16 | **11** | Smallest allowed (e.g. TGW attachment subnets) |

Shortcut: **every +1 on the prefix halves the block**. A `/16` splits into 16 × `/20` or 256 × `/24`.

### Which ranges to use

- **RFC 1918 private ranges**: `10.0.0.0/8`, `172.16.0.0/12` (172.16.x – 172.31.x), `192.168.0.0/16`. `100.64.0.0/10` is also accepted.
- AWS *accepts* publicly routable ranges, but then those addresses belong to someone else on the internet: your VPC routes them `local`, so you can never reach the real owners.
- **Never overlap** with on-premises or any VPC you may connect later. Overlap cannot be routed around: you re-IP, use **PrivateLink** ([step 10](10-vpc-endpoints.md)) or a **private NAT Gateway** ([step 3](03-internet-access.md)). **VPC IPAM** plans and allocates CIDRs across accounts.

## The VPC

- Lives in **one Region**, never spans Regions. Size: **/16 to /28**.
- Comes with an implicit **VPC router** in every AZ. You never see or manage it, but it applies the route tables. Through the **local route** every subnet can reach every other subnet in the VPC. Reachable is not the same as *allowed*: security groups and NACLs still filter ([steps 6–7](06-security-groups.md)).
- The **primary CIDR cannot be changed**. To grow, add **secondary CIDR blocks** (5 per VPC by default, up to 50) and create new subnets in them.
- A new VPC already contains a **main route table**, a **default NACL** and a **default security group**. A custom VPC has **no** subnets, no IGW and no internet access until you build them.

## Subnets

You never launch "into a VPC": you launch into a **subnet**, a contiguous slice of the VPC CIDR in **exactly one AZ**. Subnets in one VPC cannot overlap and **cannot be resized** (delete and recreate, or add another).

**5 addresses are reserved** in every subnet. For `10.0.0.0/24`:

| Address | Reserved for |
|---|---|
| `10.0.0.0` | Network address |
| `10.0.0.1` | VPC router |
| `10.0.0.2` | Amazon-provided DNS (the resolver sits at VPC base + 2) |
| `10.0.0.3` | Reserved for future use |
| `10.0.0.255` | Broadcast (VPCs do not support broadcast; reserved anyway) |

So the first address you can give an instance is `.4`, a `/24` has **251** usable addresses and a `/28` only **11**.

Subnet facts:

- **High availability = one subnet per tier per AZ.** A subnet cannot span AZs.
- **`MapPublicIpOnLaunch`** auto-assigns a public IPv4 to instances launched there: **on** in default subnets, **off** in subnets you create ([addresses: step 4](04-ip-addresses-eni-eip.md)).
- **Public / private / isolated are not settings.** There is no `isPublic` flag: the subnet's **route table** decides ([step 2](02-route-tables.md)).

## IPv6

- A VPC can add an IPv6 **/56** (Amazon-provided or your own via BYOIP/IPAM); each subnet gets a **/64**.
- IPv6 addresses are **globally unique and public**. "Private" for IPv6 means *no inbound route*, which an **egress-only Internet Gateway** gives you ([step 3](03-internet-access.md)).
- **IPv4 cannot be disabled** on a VPC, but subnets can be **dual-stack** or **IPv6-only**. Running out of IPv4 is a reason to add IPv6.

## DNS attributes

| Attribute | Does | Default VPC | Custom VPC |
|---|---|---|---|
| `enableDnsSupport` | The Amazon DNS resolver (base + 2) answers queries | On | **On** |
| `enableDnsHostnames` | Instances get DNS names (`ip-10-0-1-5.eu-north-1.compute.internal`, public DNS names) | On | **Off** |

Route 53 private hosted zones and interface-endpoint private DNS need **both on**.

## Scope of each object

Most "can I do X?" questions reduce to this table:

| Object | Scope |
|---|---|
| VPC, Internet Gateway, route table, security group, NACL, gateway endpoint, Transit Gateway, Elastic IP | **Region** |
| Subnet, ENI, NAT Gateway, interface endpoint ENI, EC2 instance, EBS volume | **One AZ** |

## How big can a VPC get? Quotas and NAU

| Quota | Default | Adjustable |
|---|---|---|
| VPCs per Region | **5** | Yes |
| Subnets per VPC | **200** | Yes |
| IPv4 / IPv6 CIDR blocks per VPC | **5** each | Yes, up to 50 |
| CIDR size (VPC and subnet) | **/16 – /28** | No |

Besides the address count, AWS caps the size of a VPC with **Network Address Usage (NAU)**, a weighted unit count used for quota planning (not billing):

- Each **IP address** on an ENI and each **ENI** = 1 unit; an IP **prefix** = 1 unit (not one per address). **NAT gateways, interface endpoints, TGW attachments, GWLB and Network Firewall endpoints** weigh more (≈6).
- Quota: **64,000** per VPC (up to 256,000) and **128,000** for directly **peered** VPCs in the same Region combined (up to 512,000). **Transit Gateway attachments are not summed**, a reason to prefer TGW for large networks.
- Metrics are **off by default**: enable them (`--enable-network-address-usage-metrics`) and alarm on `NetworkAddressUsage` in CloudWatch.
- Symptom: "can't create new ENIs although subnets have free IPs". A secondary CIDR adds addresses but does **not** raise the NAU quota; **prefix delegation** (EKS pods) reduces NAU.

## Commands

```bash
# VPCs and their CIDR blocks
aws ec2 describe-vpcs --query "Vpcs[].[VpcId,CidrBlock,IsDefault]" --output table

# Subnets with AZ, free IPs and public-IP auto-assign
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "Subnets[].[SubnetId,CidrBlock,AvailabilityZone,AvailableIpAddressCount,MapPublicIpOnLaunch]" --output table

# Grow the VPC
aws ec2 associate-vpc-cidr-block --vpc-id "$VPC_ID" --cidr-block 10.1.0.0/16

# DNS attributes (one per call) and turning hostnames on
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsHostnames
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames '{"Value":true}'
```

## Exam tips

- A subnet lives in **exactly one AZ**; multi-AZ means one subnet per AZ.
- **5 reserved IPs** per subnet: a `/24` gives 251, a `/28` gives 11.
- VPC/subnet size **/16 to /28**; use **RFC 1918**; **no overlaps** with anything you may connect.
- **Primary CIDR is permanent, subnets can't be resized**: "running out of IPs" → **secondary CIDR** + new subnets (or IPv6).
- **Custom VPCs have `enableDnsHostnames` off**.
- **IPv6 addresses are public**; IPv4 cannot be removed from a VPC.
- "Metric that measures the size of a VPC" → **NAU**; peering sums it, TGW does not.

Next: [Route Tables](02-route-tables.md) decide where traffic from a subnet goes.
