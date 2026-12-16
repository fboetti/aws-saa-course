# VPC Sharing with AWS RAM

> **Step 13 of 17.** Needs [Subnets](01-addressing-subnets.md), [Security Groups](06-security-groups.md) and [Organizations](../../week-1-foundations-identity/Organizations/README.md). Unlike peering and TGW, sharing connects nothing: it puts several accounts **into one VPC**.

**AWS Resource Access Manager (RAM)** shares resources with other accounts, OUs or a whole Organization (Transit Gateways, Route 53 Resolver rules, License Manager configurations…). **VPC sharing** is the RAM feature that shares **subnets**. The VPC itself is **never shared**.

```
AWS Organization
├── Account A — VPC owner / network team
│   └── VPC 10.0.0.0/16
│       ├── subnet 10.0.1.0/24  ── RAM resource share ──> Account B
│       ├── subnet 10.0.2.0/24  ── RAM resource share ──> Account C
│       └── route tables, NACLs, IGW, NAT, TGW attachment, endpoints, flow logs (owner-managed)
├── Account B — participant: EC2, RDS, Lambda, ELB… in A's shared subnet
└── Account C — participant: its own resources in the same VPC
```

## Mental model: two planes, two owners

| Plane | Owned by | Contains |
|---|---|---|
| **Network** | VPC owner | VPC, subnets, CIDRs, route tables, NACLs, IGW, NAT, TGW attachment, endpoints |
| **Workload** | Each participant | Instances, databases, functions, load balancers, **their** ENIs and security groups |

Consequences that explain almost every exam question:

- **Routing is shared, filtering is per account.** Everything routes through `local`; isolation comes only from **SGs**, **NACLs** (owner) and **subnet placement**. Sharing is for accounts in the **same trust boundary**.
- **Cross-account SG references** work: `111122223333/sg-0abc…`.
- **IAM, billing and quotas stay per account**; the network is centralized.
- Nothing to connect: no peering, routes, attachments or per-GB TGW charges.

Why use it: a network team owns the CIDR plan and egress, app teams just deploy; fewer VPCs and fewer CIDR overlaps; shared NAT Gateways, interface endpoints and public IPv4 paid once.

## Prerequisites

| Requirement | Detail |
|---|---|
| **Same Organization** | Subnet sharing never works with external accounts |
| **RAM sharing enabled** | From the **management account** (`enable-sharing-with-aws-organization`) |
| **Same Region** | Resource shares are Regional |
| **Non-default VPC** | Default VPC subnets **can't** be shared |
| **Only the owner shares** | No transitive re-sharing by participants |

## Owner vs participant

| Capability | Owner | Participant |
|---|---|---|
| Create/modify VPC, subnets, route tables, NACLs, IGW, NAT, TGW attachments | **Yes** | **No** (NAT: not even describe) |
| Create VPC endpoints | **Yes** | **No** (create, describe, modify, delete all denied) |
| Create its own SGs and ENIs; launch EC2/RDS/Lambda/ELB… | Yes | **Yes** |
| Use the VPC's **default SG** | Yes | **No** |
| Use an owner's non-default SG | Yes | Only if the owner **shares it via RAM** |
| Flow logs | Subnets and any ENI | **Only its own ENIs** |
| See other accounts' resources | Participant ENIs/SGs, read-only | **No** |
| See VPC/resource tags | Yes | **No** |
| Delete the shared subnet/VPC | After participants remove their resources | No |

Visibility comes from **owning the resource**, not from a role: the owner can't manage participant instances without real access to that account.

Unsharing a subnet: existing participant resources **keep running**, no new ones can be launched, and the owner can't delete the subnet until they're gone.

## Who pays

| Cost | Who pays |
|---|---|
| NAT Gateway, TGW attachment, VGW, VPC endpoints / PrivateLink, **public IPv4** | **Owner** |
| Participant resources (EC2, RDS, Lambda…) | **Participant** |
| Participant inter-AZ, peering, IGW and DX gateway data transfer | **Participant** |
| Same-AZ traffic | Free |
| AWS RAM | **Free** |

Quotas: **100** participant accounts per VPC, **100** subnets shared with one account. Participant resources count against **participant** quotas.

## Design tips

- **Dedicated subnets per participant** (one per AZ) to limit blast radius and IP exhaustion; keep NAT/endpoint/firewall subnets unshared.
- Coordinate placement with **AZ IDs** (`use1-az1`), not AZ names (they differ per account).
- Restrict `ram:CreateResourceShare` to the network account with **SCPs**.

## Commands

```bash
# Management account: enable sharing in Organizations
aws ram enable-sharing-with-aws-organization

# Owner: share a subnet with an account (or an OU / the organization ARN)
aws ram create-resource-share --name shared-prod-subnets \
  --resource-arns arn:aws:ec2:$AWS_REGION:$OWNER_ID:subnet/$SUBNET_ID --principals 444455556666

# Participant: shares received and subnets owned by someone else
aws ram get-resource-shares --resource-owner OTHER-ACCOUNTS
aws ec2 describe-subnets --query "Subnets[].[SubnetId,OwnerId,VpcId,CidrBlock,AvailabilityZoneId]" --output table
```

## Exam tips

| Requirement | Answer |
|---|---|
| Central network account owns the VPC; 40 app accounts deploy into it | **VPC sharing via RAM** |
| Cut duplicate NAT / interface-endpoint costs across accounts | **Share subnets**; owner runs them |
| Share with an account outside the Organization / another Region | **Not supported** |
| Share default VPC subnets | **Not possible** |
| Participant wants to change a route table, NACL, NAT, endpoint | **Cannot**: the owner manages the network |
| Participant wants the owner's SG | Owner **shares the SG via RAM**, or participant creates its own |
| Isolate untrusted business units | **Separate VPCs**, not shared subnets |

Next: [VPC Lattice](14-vpc-lattice.md) and the comparison of every way to connect VPCs.
