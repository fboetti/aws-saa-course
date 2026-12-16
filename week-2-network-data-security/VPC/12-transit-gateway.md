# Transit Gateway (TGW)

> **Step 12 of 17.** Needs [VPC Peering](11-vpc-peering.md) (the limits TGW removes). VPN and Direct Connect attachments are detailed in [steps 15–16](15-vpn.md).

A **Transit Gateway** is a **Regional, managed hub-and-spoke router** that connects VPCs, VPNs and Direct Connect gateways through one central point, with **transitive routing**. It replaces the N(N−1)/2 peering mesh with N attachments.

```
 VPC A ─┐                           ┌─ Site-to-Site VPN ── On-premises
 VPC B ─┼── attachments ──> [ TGW ] ┼─ DX gateway (transit VIF) ── Data centre
 VPC C ─┘   (route tables)          └─ TGW peering ── TGW in another Region
```

## Core concepts

| Concept | What it is |
|---|---|
| **Attachment** | A connection to the TGW: **VPC**, **VPN**, **Direct Connect gateway**, **TGW peering**, **Connect** (SD-WAN/GRE) |
| **TGW route table** | Routing between attachments. Each attachment is **associated** with one table and can **propagate** its routes into one or more |
| **Propagation vs static** | Propagation learns routes (VPC CIDRs, BGP from VPN/DX); static routes are manual |
| **Blackhole route** | Drops traffic to a CIDR (isolation) |
| **Appliance mode** | Keeps both directions of a flow in the **same AZ** appliance (stateful inspection) |

## Setting it up

1. Create the TGW (Amazon-side ASN, default route-table association/propagation).
2. Create a **VPC attachment** with **one subnet per AZ** (a TGW ENI goes there; a `/28` is enough). Traffic only reaches AZs that have one.
3. Update the **VPC route tables**: remote CIDR → `tgw-…`.
4. Configure **TGW route tables** (association + propagation) for segmentation.
5. Share with other accounts through **AWS RAM**.

> Routes are needed on **both** levels: the VPC table (to the TGW) **and** the TGW table (to the attachment). Forgetting the VPC side is the classic failure.

## Features and limits

- **Transitive routing**: the thing peering can't do.
- **Scale**: up to **5,000 attachments**; up to **50 Gbps burst per VPC attachment** per AZ.
- **VPN + ECMP**: a VPN tunnel is ~1.25 Gbps; TGW is the **only** option that spreads traffic over many tunnels with **ECMP** to scale VPN bandwidth.
- **Inter-Region TGW peering** (backbone, encrypted, **static routes**).
- **IP multicast**: the only native AWS multicast option.
- **No overlapping CIDRs** between attached VPCs; **SGs can't be referenced** across a TGW (use CIDRs).
- Attachments **don't add up** in the peered-VPC NAU quota.
- **Cost**: per attachment-hour + per GB processed, more than peering for 2–3 VPCs.

## Common architectures

| Pattern | Design |
|---|---|
| **Segmentation** | Separate TGW route tables (prod / dev / shared); propagate only allowed attachments |
| **Centralized egress** | Spokes send `0.0.0.0/0` to the TGW → egress VPC with NAT Gateways + IGW |
| **Centralized inspection** | Traffic through a VPC with **Network Firewall** or **GWLB** appliances (appliance mode on) |
| **Shared services** | Common VPC (DNS, AD, tooling) reachable from all spokes |
| **Hybrid hub** | One VPN or one **transit VIF** reaches every VPC |
| **Multi-Region** | One TGW per Region, connected by TGW peering |

## Commands

```bash
TGW_ID=$(aws ec2 create-transit-gateway --description hub --query TransitGateway.TransitGatewayId --output text)
aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id $TGW_ID --vpc-id $VPC_ID --subnet-ids $SUBNET_A $SUBNET_B
aws ec2 create-route --route-table-id $RTB_ID --destination-cidr-block 10.0.0.0/8 --transit-gateway-id $TGW_ID
aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $TGW_RTB --filters Name=state,Values=active
```

## Exam tips

| Requirement | Answer |
|---|---|
| Tens to thousands of VPCs + on-prem, transitive, simpler network | **Transit Gateway** (shared with RAM) |
| Two or three VPCs, lowest cost | **Peering**, not TGW |
| VPN throughput above one tunnel (1.25 Gbps) | **TGW + ECMP** over several VPN tunnels |
| One Direct Connect link to many VPCs with routing between them | **Transit VIF + DX gateway + TGW** |
| Multicast | **Transit Gateway** |
| Dev may reach shared services, never prod | Separate **TGW route tables** |
| All egress from 20 VPCs through one set of NAT Gateways | **Centralized egress** VPC behind the TGW |
| Overlapping CIDRs | TGW won't route them → **PrivateLink** / **Lattice** |

Next: [VPC Sharing](13-vpc-sharing.md), a different idea: put many accounts into one VPC instead of connecting VPCs.
