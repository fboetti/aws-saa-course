# VPC Lattice, and Choosing How to Connect VPCs

> **Step 14 of 17.** Needs [PrivateLink](10-vpc-endpoints.md), [Peering](11-vpc-peering.md), [Transit Gateway](12-transit-gateway.md) and [VPC Sharing](13-vpc-sharing.md). Ends with the one comparison table for all of them.

**VPC Lattice** is a managed **application-layer (L7) networking service** for **service-to-service** traffic across **VPCs and accounts**, without peering, TGW, PrivateLink or service-mesh sidecars.

```
 Client (VPC A) ──> Service network ──> Service (HTTP/HTTPS/gRPC) ──> Target group (VPC B)
                    auth policy + SG       listener + rules            EC2 / ECS / EKS / Lambda / ALB / IP
```

## Components

| Component | What it is |
|---|---|
| **Service** | An application with a DNS name, **listeners** (HTTP, HTTPS, gRPC) and **rules** |
| **Target group** | EC2/ASG, ECS, EKS pods, **Lambda**, **ALB**, IP addresses |
| **Service network** | Logical boundary grouping services; **client VPCs and services are associated** with it |
| **Auth policy** | **IAM resource policy** on a service or service network; callers sign with **SigV4** |
| **Monitoring** | Access logs to S3 / CloudWatch Logs / Firehose; CloudWatch metrics |

How it works: create services → group them in a service network → associate client VPCs (optionally with an SG) → clients resolve the service name (link-local `169.254.171.0/24`) and Lattice routes to targets. Share across accounts with **RAM**; **same Region** only.

## Features

- **Overlapping CIDRs are fine**: no IP routing between VPCs, no route tables.
- **L7 routing**: path / header / method rules, **weighted target groups** (canary, blue/green).
- **IAM auth policies + SigV4** per service, plus TLS with ACM certificates.
- **Mixed compute** behind one service (EC2, containers, Lambda).
- Pricing: per service-hour + per GB + per request.
- **Not** general IP connectivity: non-HTTP TCP (databases, custom protocols) and on-premises are not its fit.

## Choosing how to connect VPCs

The single comparison for steps 10–14:

| | **Peering** | **Transit Gateway** | **VPC sharing** | **PrivateLink** | **VPC Lattice** |
|---|---|---|---|---|---|
| Model | 1:1 link | Hub-and-spoke router | Many accounts **in one VPC** | One service, one-way | L7 service network |
| Layer | L3 | L3 | n/a (same network) | L4 (TCP) | **L7** (HTTP/HTTPS/gRPC) |
| Transitive | No | **Yes** | n/a | n/a | n/a |
| Overlapping CIDRs | No | No | n/a | **Yes** | **Yes** |
| Reaches on-prem | No (no edge-to-edge) | **Yes** (VPN/DX) | Through owner's VPN/DX | Via DX/VPN | No |
| Cross-account | Yes | Yes (RAM) | Same Organization | Yes | Yes (RAM) |
| Cost | Data transfer only | Attachment-hour + GB | Free (RAM) | Hour + GB | Service + GB + requests |
| Best for | **2–3 VPCs**, cheapest | **Many VPCs + on-prem** | Central network team | Expose **one service** | **Microservices**, IAM auth |

| Need | Choose |
|---|---|
| 2–3 VPCs, simple, cheapest | **VPC peering** |
| Many VPCs / accounts / on-prem, transitive, segmentation | **Transit Gateway** |
| Several accounts in **one** network managed centrally | **VPC sharing (RAM)** |
| Expose one service privately, overlapping CIDRs | **PrivateLink** (NLB + endpoint service) |
| Microservices across VPCs/accounts, IAM per-request auth | **VPC Lattice** |

## Exam tips

| Requirement | Answer |
|---|---|
| Dozens of microservices in different VPCs/accounts, overlapping CIDRs, IAM authorization, minimal ops | **VPC Lattice** |
| Expose one internal TCP service to customer VPCs | **PrivateLink** |
| Send 10% of traffic to a new service version across VPCs | Lattice **weighted target groups** |
| Hub for 50 VPCs plus on-prem over DX | **Transit Gateway**, not Lattice |

- Lattice ≠ ALB: an ALB is one load balancer inside a VPC; Lattice is a cross-VPC service network.

Next: [Site-to-Site VPN and Client VPN](15-vpn.md): connecting networks outside AWS.
