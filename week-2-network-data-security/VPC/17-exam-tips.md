# VPC — Exam Info and Tips (SAA-C03)

> **Step 17 of 17.** Revision sheet: read after the other notes. Each line links back to the note that explains it.

VPC appears in **every domain**: security (SG/NACL, private subnets, endpoints, Network Firewall), resilience (multi-AZ subnets, NAT per AZ, DX + VPN), performance (DX, TGW, same-AZ placement) and cost (gateway endpoint vs NAT, peering vs TGW, public IPv4, inter-AZ traffic). Exam format and domain weights: [STUDY-PLAN](../../STUDY-PLAN.md).

## Which gateway? (quick map)

| Need | Gateway | Note |
|---|---|---|
| Two-way internet for public subnets | **Internet Gateway** | [3](03-internet-access.md) |
| Outbound-only IPv4 from private subnets | **NAT Gateway** | [3](03-internet-access.md) |
| Outbound-only IPv6 | **Egress-only IGW** | [3](03-internet-access.md) |
| Private, free S3 / DynamoDB | **Gateway endpoint** | [10](10-vpc-endpoints.md) |
| Private access to other AWS services or SaaS | **Interface endpoint** | [10](10-vpc-endpoints.md) |
| Traffic through third-party appliances | **GWLB endpoint** | [7](07-nacls.md) |
| Two VPCs, simple | **Peering** (`pcx-`) | [11](11-vpc-peering.md) |
| Many VPCs + on-prem, transitive | **Transit Gateway** | [12](12-transit-gateway.md) |
| IPsec from the office to one VPC | **VGW + Customer Gateway** | [15](15-vpn.md) |
| Dedicated line, many Regions | **Direct Connect + DX gateway** | [16](16-direct-connect.md) |

A VPC has at most **one IGW** and **one VGW**. IGW, egress-only IGW, gateway endpoints, peering (hourly) and RAM are **free**; NAT, TGW, interface endpoints, VPN, DX and public IPv4 are **paid**. **API Gateway** and **Storage Gateway** are not VPC gateways.

## Scenario → answer

| Requirement | Answer |
|---|---|
| Private subnet instances need OS updates, no inbound | **NAT Gateway** in a public subnet, one per AZ |
| Private IPv6 instances need outbound-only internet | **Egress-only IGW** |
| New subnet unexpectedly public | IGW route in the **main** route table |
| VPC running out of IPs | **Secondary CIDR** + new subnets (or IPv6) |
| Instances get no DNS names / private hosted zone not resolving | Enable **`enableDnsHostnames` + `enableDnsSupport`** |
| Static public IP that can move to a standby | **Elastic IP** |
| Only the web tier may reach the database | DB SG allows the **web-tier SG** |
| Block one malicious IP for a subnet | **NACL deny** |
| Return traffic dropped although the SG allows it | NACL missing **ephemeral ports** |
| Admin access, no open inbound ports, audited | **SSM Session Manager** |
| SSH to private instance, no bastion, no public IP | **EC2 Instance Connect Endpoint** |
| Why can't A reach B, without sending traffic | **Reachability Analyzer** |
| Full packets for an IDS | **Traffic Mirroring** |
| Cheapest private S3 access; cut NAT costs | **Gateway endpoint** |
| S3 privately **from on-premises** | **S3 interface endpoint** |
| Bucket reachable only from one endpoint | Bucket policy **`aws:SourceVpce`** |
| Expose one service to many VPCs, overlapping CIDRs | **PrivateLink** |
| Two VPCs in different Regions | **Inter-Region peering** |
| A↔B↔C peered, A can't reach C | Not transitive → **TGW** or A↔C peering |
| VPC A wants peer B's NAT / VPN | **Not possible** (no edge-to-edge) |
| Dozens of VPCs + on-prem, any-to-any | **Transit Gateway** |
| Central network team, many accounts deploy into one VPC | **VPC sharing (RAM)** |
| Microservices across VPCs with IAM auth | **VPC Lattice** |
| Encrypted link this week; DX takes months | **VPN** now, DX later with VPN backup |
| VPN throughput above one tunnel | **TGW + ECMP** |
| Remote employees need VPC access | **Client VPN** |
| Encrypt traffic over DX | **MACsec** or **VPN over DX** |
| One DX to VPCs in several Regions | **DX gateway** |
| On-prem resolves AWS private DNS names | **Route 53 Resolver inbound endpoint** |
| Inspect/filter all egress, domain filtering | **AWS Network Firewall** |
| Insert third-party firewalls transparently | **Gateway Load Balancer** |

## Numbers to memorise

| Number | What |
|---|---|
| **/16 – /28** | VPC and subnet size |
| **5** | Reserved IPs per subnet (`.0` `.1` `.2` `.3` last) |
| **251 / 11** | Usable IPs in a `/24` / `/28` |
| **172.31.0.0/16**, `/20` | Default VPC CIDR and subnet size |
| **5** | VPCs per Region, CIDR blocks per VPC, EIPs per Region, SGs per ENI |
| **200** | Subnets per VPC, route tables per VPC |
| **60 / 60** | Inbound / outbound rules per SG |
| **20** | NACL rules per direction (up to 40) |
| **1–32766** | NACL rule numbers |
| **1024–65535** | Ephemeral ports to open in NACLs |
| **5 – 100 Gbps** | NAT Gateway bandwidth |
| **N(N−1)/2** | Full-mesh peering connections |
| **~1.25 Gbps** | Per VPN tunnel; **2** tunnels per connection |
| **64512** | Default Amazon-side ASN |
| **/22** | Minimum Client VPN client CIDR |
| **1/10/100/400 Gbps**; **50 Mbps–25 Gbps** | Dedicated / hosted DX |
| **64,000 / 128,000** | NAU per VPC / per peered group |

## Wrong-answer patterns

- **"Public subnet" by name or auto-assign IP**: it is the **route to the IGW** (plus a public IP).
- **Attaching an IGW** without adding the route.
- **One NAT Gateway** for all AZs, or a NAT in a **private** subnet.
- **An SG rule to deny** an IP; forgetting that **NACLs are stateless**.
- **Default SG = wide open** (it isn't); **custom NACL = allow all** (it denies all).
- **Gateway endpoint from on-prem / a peered VPC / another Region** (only interface endpoints work there).
- **Interface endpoint for plain in-VPC S3** when the free gateway endpoint is enough.
- **Peering chains**, or borrowing a peer's IGW/NAT/VPN.
- **Overlapping CIDRs** with peering, VPN or TGW.
- **DX as encrypted**, or a **single DX as resilient**.
- **Adding VPN tunnels to a VGW** to aggregate bandwidth.
- **Flow logs** as real-time or containing payloads.
- **Default VPC** for production.
- **EIPs as free**: every public IPv4 is billed.

## Study checklist

- [ ] Draw a 3-tier, 2-AZ VPC: CIDR → subnets per AZ → IGW → route tables → NAT per AZ → SGs chained by reference.
- [ ] Compute usable IPs for `/24`, `/20`, `/28` and name the 5 reserved addresses.
- [ ] Explain SG vs NACL (state, rules, order, scope) without notes.
- [ ] Walk a packet in and out of a public instance, naming each check.
- [ ] Compare peering, TGW, sharing, PrivateLink and Lattice for a topology.
- [ ] Compare gateway vs interface endpoints on cost, DNS, reachability and services.
- [ ] Compare VPN and Direct Connect on speed, cost, encryption, setup time and resilience.
- [ ] Read a flow log record and say whether an SG or a NACL blocked it.
- [ ] Do the labs in [exercises.md](exercises.md).

## References

- AWS VPC documentation: https://docs.aws.amazon.com/vpc/
- VPC quotas: https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html
- VPC pricing: https://aws.amazon.com/vpc/pricing/
- Whitepaper, Building a Scalable and Secure Multi-VPC AWS Network Infrastructure: https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/welcome.html
- ExamPro SAA-C03 cheat sheet: https://www.exampro.co/saa-c03
