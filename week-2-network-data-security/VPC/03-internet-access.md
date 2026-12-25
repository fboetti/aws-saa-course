# Internet Access: IGW, NAT Gateway, Egress-only IGW

> **Step 3 of 17.** Needs [Subnets](01-addressing-subnets.md) and [Route Tables](02-route-tables.md). Public IPs and Elastic IPs, which the IGW maps to, are in [step 4](04-ip-addresses-eni-eip.md).

Three gateways give a VPC internet access, each in one direction:

| Gateway | Direction | IP version | Cost |
|---|---|---|---|
| **Internet Gateway (IGW)** | **Two-way** (for resources with a public IP) | IPv4 + IPv6 | Free |
| **NAT Gateway** | **Outbound only** from private subnets | **IPv4 only** | Per hour + per GB |
| **Egress-only IGW** | **Outbound only** | **IPv6 only** | Free |

```
                  internet
                     │
                [ igw-0123 ]                  attached to the VPC
                     │
┌ VPC 10.0.0.0/16 ───┼───────────────────────────────────────────┐
│                    │                                           │
│  ┌ public subnet ──┴──────────────┐   ┌ private subnet ──────┐ │
│  │ 10.0.0.0/20                    │   │ 10.0.16.0/20         │ │
│  │ rtb-public:                    │   │ rtb-private:         │ │
│  │ 10.0.0.0/16 -> local           │   │ 10.0.0.0/16 -> local │ │
│  │ 0.0.0.0/0   -> igw-0123        │   │ 0.0.0.0/0 -> nat-0456│ │
│  │                                │   │                      │ │
│  │ [ EC2 A ]        [ nat-0456 ]◄─┼───┼── [ EC2 B ]          │ │
│  │ public IP        EIP           │   │   private IP only    │ │
│  └────────────────────────────────┘   └──────────────────────┘ │
└────────────────────────────────────────────────────────────────┘

EC2 A ──────────────────► IGW ──► internet
EC2 B ──► NAT Gateway ──► IGW ──► internet
```

Each resource follows the route table of **the subnet it is in**. The NAT Gateway sits in the public subnet because it needs the route to the IGW itself.

## Internet Gateway

- Must be **created and then attached** to the VPC: two separate API calls; an unattached IGW does nothing. **One per VPC** (and one VPC per IGW).
- Horizontally scaled and redundant, **no bandwidth limit, free**.
- Does **1:1 NAT**: swaps the instance's private IPv4 for its **public IPv4 / EIP** on the way out, and back on the way in. The instance's OS only ever sees its private IP. For IPv6 it just routes (addresses are already public).
- Is **not a firewall**: SGs and NACLs still decide.

### The three conditions for internet access

A resource reaches the internet only if **all** hold:

1. the VPC has an IGW **attached**,
2. the subnet's route table has **`0.0.0.0/0 → igw-…`**,
3. the resource has a **public IPv4 / Elastic IP** (or an IPv6 address).

Miss one and traffic goes nowhere. **Attaching the IGW changes no routes.** On top of that, SG and NACL must allow the traffic.

## NAT Gateway

Private instances still need *outbound* internet (patches, package repos, external APIs) while staying unreachable from outside. NAT does **source NAT**: many private IPs behind one public IP, and only replies to connections started from inside come back.

Flow: private instance → route `0.0.0.0/0 → nat` → NAT Gateway (rewrites the source to its EIP) → IGW → internet. Connections started from the internet have nowhere to land.

### NAT Gateway vs NAT instance

| | **NAT Gateway** | **NAT instance** (legacy) |
|---|---|---|
| Managed by | AWS | You (EC2 + AMI + patching) |
| Placement | **Public subnet**, with an **Elastic IP** | Public subnet, with public IP/EIP |
| Availability | Redundant **inside one AZ** → **one per AZ** | Single instance; HA is DIY (scripts, ASG) |
| Bandwidth | Scales automatically, **5 → 100 Gbps** | Limited by instance type |
| Security groups | **Cannot** be attached (NACLs still apply) | Yes |
| Extra config | None | **Disable source/destination check** |
| Port forwarding / bastion | No | Possible |
| Cost | Per hour + **per GB processed** | EC2 cost; cheaper at very low volume |

Rule of thumb: **"managed, highly available, scales" → NAT Gateway**; **"cheapest, low traffic, single point of failure acceptable" → NAT instance**.

### Design rules

- **One NAT Gateway per AZ**, each private subnet routed to the NAT **in its own AZ**. With a single NAT, losing its AZ cuts internet for every AZ, and cross-AZ NAT traffic also pays inter-AZ data transfer.
- A **NAT Gateway in a private subnet** has no route to the IGW and does nothing.
- A **private NAT Gateway** (no EIP, no internet) translates between networks with **overlapping CIDRs**, e.g. VPC ↔ on-premises through a TGW.
- A newer **regional NAT Gateway** mode spans AZs automatically; the exam model is still the zonal "one per AZ" design.
- **Cost lever:** S3 and DynamoDB traffic through a NAT pays per GB; a free **gateway endpoint** removes it ([step 10](10-vpc-endpoints.md)).

## Egress-only Internet Gateway

- **IPv6 has no NAT**, and IPv6 addresses are public. The egress-only IGW lets IPv6 instances **start** connections out while blocking inbound ones.
- Stateful, free, route `::/0 → eigw-…`. The IPv6 counterpart of a NAT Gateway.

## Commands

```bash
# IGW: create, attach (two steps), route
IGW_ID=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 create-route --route-table-id $PUBLIC_RTB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

# IGW and the VPC it is attached to (empty Attachments = not attached)
aws ec2 describe-internet-gateways --query "InternetGateways[].[InternetGatewayId,Attachments[].VpcId]" --output table

# NAT Gateway in a PUBLIC subnet with an EIP, then the private route
ALLOC_ID=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUBLIC_SUBNET --allocation-id $ALLOC_ID --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID
aws ec2 create-route --route-table-id $PRIVATE_RTB --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID

# Egress-only IGW for IPv6
aws ec2 create-egress-only-internet-gateway --vpc-id $VPC_ID
```

## Exam tips

| Requirement | Answer |
|---|---|
| Private instances need OS updates, no inbound internet | **NAT Gateway** in a public subnet, one per AZ |
| Private IPv6 instances need outbound-only internet | **Egress-only IGW** |
| Cheapest NAT, low traffic, SPOF acceptable | **NAT instance** (disable source/dest check) |
| Private subnets lost internet after an AZ failure | Single NAT → **one NAT per AZ** |
| Overlapping CIDRs between VPC and on-prem | **Private NAT Gateway** |

- **Public subnet = route to the IGW** plus a public IP on the instance; auto-assign alone isn't enough.
- The IGW is **free and not a firewall**; NAT Gateways are neither.
- **NAT Gateway: public subnet + EIP, zonal, IPv4 only, no SGs.**

Next: [IP Addresses, ENIs and Elastic IPs](04-ip-addresses-eni-eip.md).
