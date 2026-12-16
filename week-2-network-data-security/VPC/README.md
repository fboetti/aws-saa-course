# Amazon VPC — Theoretical Overview

Notes on **Amazon Virtual Private Cloud (VPC)**, the networking layer everything else in AWS runs on. Follows the VPC section of the [freeCodeCamp AWS SAA course](https://www.youtube.com/watch?v=c3Cn4xYfxJY&t=63222s) (section starts around **12:19:52**, right after the AWS API chapter), refined for the **SAA-C03** exam.

## Study path

Read in this order: each note builds on the previous ones. The steps follow a packet outward: build the network, let it reach the internet, filter it, then connect it to AWS services, other VPCs and on-premises.

| # | Note | Question it answers |
|---|---|---|
| **A. Build the network** | | |
| 1 | [The VPC, CIDR and Subnets](01-addressing-subnets.md) | How do I plan addresses? CIDR maths, reserved IPs, IPv6, DNS attributes, quotas, NAU |
| 2 | [Route Tables](02-route-tables.md) | Where does traffic go? Main vs custom, longest prefix, public/private/isolated subnets |
| 3 | [Internet Access](03-internet-access.md) | How does a subnet reach the internet? IGW, NAT Gateway vs instance, egress-only IGW |
| 4 | [IP Addresses, ENIs and Elastic IPs](04-ip-addresses-eni-eip.md) | Which addresses survive a stop? ENI, EIP, public IPv4 cost, IPv6 |
| 5 | [Default VPC](05-default-vpc.md) | Recap: steps 1–4 pre-assembled by AWS, and why production differs |
| **B. Filter and operate** | | |
| 6 | [Security Groups](06-security-groups.md) | Stateful ENI firewall, SG references, defaults |
| 7 | [Network ACLs, and SG vs NACL](07-nacls.md) | Stateless subnet firewall, ephemeral ports, end-to-end packet walk, Network Firewall |
| 8 | [Admin Access: Bastion and Alternatives](08-admin-access.md) | How do admins reach private instances? Bastion, Session Manager, Instance Connect Endpoint |
| 9 | [Monitoring and Troubleshooting](09-monitoring-troubleshooting.md) | Flow Logs, Reachability Analyzer, Traffic Mirroring, debugging order |
| **C. Private access to AWS services** | | |
| 10 | [VPC Endpoints and PrivateLink](10-vpc-endpoints.md) | Gateway vs interface endpoints, endpoint policies, PrivateLink for your own services |
| **D. Connect VPCs and accounts** | | |
| 11 | [VPC Peering](11-vpc-peering.md) | 1:1 links, not transitive, no edge-to-edge |
| 12 | [Transit Gateway](12-transit-gateway.md) | Hub-and-spoke, route tables, ECMP, centralized egress/inspection |
| 13 | [VPC Sharing with AWS RAM](13-vpc-sharing.md) | Many accounts in one VPC: who owns, controls and pays |
| 14 | [VPC Lattice, and Choosing How to Connect](14-vpc-lattice.md) | L7 service network; the one comparison table for steps 10–14 |
| **E. Hybrid connectivity** | | |
| 15 | [Site-to-Site VPN, Client VPN, Hybrid DNS](15-vpn.md) | IPsec to on-prem, ASNs, remote users, Resolver endpoints |
| 16 | [Direct Connect](16-direct-connect.md) | Dedicated links, VIFs, DX gateway, encryption, resilience, DX vs VPN |
| **F. Revision** | | |
| 17 | [Exam Info and Tips](17-exam-tips.md) | Scenario → answer sheet, gateway map, numbers, wrong-answer patterns |

Related notes elsewhere: [Regions and AZs](../../week-1-foundations-identity/concepts/README.md), [Availability Zones](../../week-1-foundations-identity/concepts/availability-zones/README.md), [Resilience patterns](../../week-1-foundations-identity/concepts/resilience/README.md), [IAM policies](../../week-1-foundations-identity/IAM/02-policies.md) (endpoint and bucket policies).

**Practice:** hands-on labs for every step are in [Exercises](exercises.md).

**Short on time?** Steps 2, 3, 6, 7, 10, 12 and 17 cover the most-tested material.

## What is a VPC?

A **VPC** is a **logically isolated virtual network** inside **one AWS Region**. You choose its IP range, carve it into **subnets** (one AZ each), decide where traffic goes with **route tables** and **gateways**, and filter it with **security groups** and **network ACLs**.

It is a traditional data-centre network rebuilt in software:

| On-premises | In a VPC | Step |
|---|---|---|
| Private address plan | VPC **CIDR block** (e.g. `10.0.0.0/16`) | 1 |
| VLAN / network segment | **Subnet** (pinned to one AZ) | 1 |
| Router + routing table | Implicit **VPC router** + **route tables** | 2 |
| Edge router to the ISP | **Internet Gateway** | 3 |
| NAT box for outbound traffic | **NAT Gateway** | 3 |
| Network card | **ENI** | 4 |
| Host firewall | **Security group** (stateful, per ENI) | 6 |
| ACL on a switch/router | **Network ACL** (stateless, per subnet) | 7 |
| Leased line / IPsec VPN to a branch | **Direct Connect** / **Site-to-Site VPN** | 15–16 |

```
AWS account / Region
└── VPC 10.0.0.0/16                          logically isolated network
     ├── Availability Zone A
     │    ├── public subnet  10.0.1.0/24      route 0.0.0.0/0 -> igw
     │    └── private subnet 10.0.11.0/24     route 0.0.0.0/0 -> nat-gw-a
     ├── Availability Zone B
     │    ├── public subnet  10.0.2.0/24      route 0.0.0.0/0 -> igw
     │    └── private subnet 10.0.12.0/24     route 0.0.0.0/0 -> nat-gw-b
     └── AZ C ...
```

## What VPC costs

| Free | Paid |
|---|---|
| VPC, subnets, route tables, NACLs, security groups | **NAT Gateway**: per hour **+ per GB processed** |
| Internet Gateway, egress-only IGW | **Interface endpoints**: per hour per AZ + per GB |
| **Gateway endpoints** (S3, DynamoDB) | **Transit Gateway**: per attachment-hour + per GB |
| VPC peering connection (no hourly fee) | **Site-to-Site VPN**, **Client VPN** |
| Virtual private gateway object, AWS RAM | **Direct Connect**: port-hours + data out |
| Same-AZ traffic over private IPs | **Public IPv4** (EIPs included); **inter-AZ, inter-Region and internet data transfer** |

Cost levers the exam loves: **gateway endpoint instead of NAT for S3/DynamoDB**, **keep chatty traffic in one AZ**, **peering instead of TGW for a few VPCs**, **release unused public IPv4/EIPs**.

## Exam Info (SAA-C03)

VPC sits in **Domain 1: Design Secure Architectures** but is touched by all four domains.

Most-tested ideas:

- A subnet is **public because of its route** to an IGW; NAT Gateways go in public subnets, **one per AZ**.
- **SG = stateful, allow-only, ENI; NACL = stateless, ordered allow + deny, subnet.** Block an IP with a NACL.
- **Gateway endpoint** (S3/DynamoDB, free, VPC-only) vs **interface endpoint** (paid, works from on-prem).
- **Peering is not transitive**; **Transit Gateway** is the hub; **PrivateLink** handles overlapping CIDRs.
- **VPN** = quick and encrypted; **Direct Connect** = dedicated, not encrypted, weeks to provision.

More: [Exam Info and Tips](17-exam-tips.md).
