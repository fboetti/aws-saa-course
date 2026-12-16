# AWS Direct Connect (DX)

> **Step 16 of 17.** Needs [Site-to-Site VPN](15-vpn.md) (BGP, VGW, and the backup link) and [Transit Gateway](12-transit-gateway.md) (transit VIFs).

**Direct Connect** is a **dedicated private network link** between your data centre and AWS. Traffic runs over physical fibre instead of the internet: **consistent latency, high bandwidth** and **lower data-transfer-out** rates for large volumes.

```
 On-premises            Direct Connect location (colo)               AWS Region
 ┌─────────────┐       ┌───────────────────────────────┐        ┌──────────────────┐
 │ Customer    │─fibre─│ Customer/partner  │  AWS DX   │─AWS────│ VPC (private VIF)│
 │ router      │       │ router (cage)     │  router   │ backbone│ S3 (public VIF)  │
 └─────────────┘       └───────────────────────────────┘        │ TGW (transit VIF)│
                                                                 └──────────────────┘
```

## Components

| Component | What it is |
|---|---|
| **DX location** | Colocation facility where AWS has routers |
| **Dedicated connection** | Your own port: **1, 10, 100 or 400 Gbps**, ordered from AWS |
| **Hosted connection** | Capacity from a **DX Partner**: **50 Mbps to 25 Gbps**, faster to get |
| **LAG** | Bundle up to **4** same-speed connections at one location |
| **Virtual interface (VIF)** | A VLAN (802.1Q) + **BGP** session (mandatory) to one destination; many per connection |
| **Direct Connect gateway** | **Global** object linking a connection to VGWs/TGWs in **many Regions and accounts** |

## Virtual interfaces and paths

| VIF | Reaches | Notes |
|---|---|---|
| **Private VIF** | **VPC** private IPs, via a VGW (one VPC) or DX gateway (many VPCs) | Most common |
| **Public VIF** | AWS **public** endpoints (S3, DynamoDB…), **not** the internet | Needs public IPs |
| **Transit VIF** | **Transit Gateway**, via a DX gateway | Many VPCs + routing between them |

```
 Private VIF ──> VGW ─────────────> ONE VPC (same Region)
 Private VIF ──> DX gateway ──────> VGWs of MANY VPCs (any Region, any account)
 Transit VIF ──> DX gateway ──────> TGW ──> MANY VPCs (+ inter-VPC routing)
 Public VIF ──────────────────────> S3, DynamoDB, other AWS public endpoints
```

The **DX gateway does not route between the VPCs** it connects; for VPC-to-VPC use a TGW or peering. Site-to-site through AWS is **SiteLink**.

## Not encrypted by default

DX is **private**, not **encrypted**:

| Option | Layer | Notes |
|---|---|---|
| **MACsec** | L2 | On 10/100/400 Gbps **dedicated** connections |
| **Site-to-Site VPN over DX** | L3 (IPsec) | Over a public VIF or transit VIF |
| TLS in the application | L4+ | Always possible |

## Resilience

| Level | Design |
|---|---|
| Dev / non-critical | **One** connection: single point of failure |
| **High** | **Two** connections at **two DX locations** |
| **Maximum** | **Four**: two at each of two locations, separate devices |
| Cheap backup | **Site-to-Site VPN** failover |

DX routes beat VPN routes for the same prefix (BGP), so the VPN takes over only when DX fails (at internet bandwidth). **BFD** speeds up failure detection.

## Lead time and cost

- Provisioning takes **weeks to months** (LOA-CFA, cross-connect): use a **VPN meanwhile**.
- Cost = **port-hours + data transfer out** (cheaper than internet DTO). **Data in is free.**
- The cross-connect and last mile to the DX location are **your** responsibility.

## Direct Connect vs Site-to-Site VPN

| | **Direct Connect** | **Site-to-Site VPN** |
|---|---|---|
| Path | Dedicated fibre | **Internet** (IPsec) |
| Encryption | **No** by default | **Yes** |
| Bandwidth | 50 Mbps – 400 Gbps | ~**1.25 Gbps per tunnel** |
| Latency | Consistent | Variable |
| Setup | **Weeks – months** | **Minutes** |
| Best as | Primary hybrid link | Quick start, backup, encrypted overlay |

## Commands

```bash
aws directconnect describe-locations
aws directconnect create-direct-connect-gateway --direct-connect-gateway-name dxgw-main --amazon-side-asn 64512
aws directconnect create-direct-connect-gateway-association --direct-connect-gateway-id $DXGW_ID --gateway-id $VGW_ID
aws directconnect describe-virtual-interfaces \
  --query 'virtualInterfaces[].[virtualInterfaceName,virtualInterfaceType,virtualInterfaceState,bgpPeers[0].bgpStatus]' --output table
```

## Exam tips

| Requirement | Answer |
|---|---|
| Consistent latency, no internet transit allowed | **Direct Connect** |
| Need connectivity next week | **Site-to-Site VPN** (DX later) |
| DX primary, cheap backup | **VPN** failover |
| One DX link to VPCs in several Regions | **Direct Connect gateway** |
| One DX link to dozens of VPCs with routing between them | **Transit VIF + DX gateway + TGW** |
| Encrypt traffic over DX | **MACsec** or **VPN over DX** |
| S3 from on-prem privately over DX | **Public VIF** (or S3 interface endpoint over a private VIF) |
| Highest resiliency | **Two locations, two connections each** |
| Less than 1 Gbps | **Hosted connection** |
| One-off migration of many TB | **Snow family**, not DX |

- **"Private" ≠ "encrypted"**; a **single DX is a SPOF**; a **public VIF is not internet access**; laptops → **Client VPN**, not DX.

Next: [Exam Info and Tips](17-exam-tips.md).
