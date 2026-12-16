# VPC Peering

> **Step 11 of 17.** Needs [Route Tables](02-route-tables.md) and [Security Groups](06-security-groups.md). Its limits explain why [Transit Gateway](12-transit-gateway.md) exists.

A **VPC peering connection** (`pcx-…`) is a **private one-to-one link between two VPCs**. Instances talk over **private IPs** as if on the same network. Traffic stays on the **AWS backbone**; there is no gateway or appliance, so no single point of failure and no bandwidth bottleneck.

```
 VPC A 10.0.0.0/16 <───── pcx-123 ─────> VPC B 10.1.0.0/16
   route: 10.1.0.0/16 -> pcx-123          route: 10.0.0.0/16 -> pcx-123
```

Works **across accounts** and **across Regions** (inter-Region traffic is encrypted), for IPv4 and IPv6.

## Setting it up

1. The **requester** creates the request (accepter VPC ID, account, Region).
2. The **accepter** accepts it (always required; pending requests expire after **7 days**).
3. Add **routes in both VPCs**: peer CIDR → `pcx-…`. You can route only some subnets.
4. Open **SGs and NACLs** on both sides (same Region: reference the peer's SG).
5. Optional: enable **DNS resolution** so the peer's public DNS names resolve to private IPs.

> The connection alone does nothing. Forgetting the **second route table** is the classic failure.

## Rules and limits (heavily tested)

| Rule | Detail |
|---|---|
| **No overlapping CIDRs** | Primary or secondary CIDRs must not overlap, or the peering can't be created |
| **Not transitive** | A↔B and B↔C does **not** give A↔C: peer A↔C, or use a TGW |
| **No edge-to-edge routing** | A can't use B's **IGW, NAT Gateway, VPN, Direct Connect or gateway endpoint** |
| **One peering per VPC pair** | No duplicates |
| **Full mesh grows fast** | N VPCs = **N(N−1)/2** connections (50 VPCs = 1,225) |
| **SG referencing** | Same Region only |
| **Cost** | No hourly fee; data transfer billed (cross-AZ and cross-Region rates); same-AZ free |
| **NAU** | Peered VPCs in a Region **share a combined NAU quota** ([step 1](01-addressing-subnets.md#how-big-can-a-vpc-get-quotas-and-nau)) |
| **Quota** | 50 active peerings per VPC (up to 125) |

## Commands

```bash
PCX_ID=$(aws ec2 create-vpc-peering-connection --vpc-id $VPC_A --peer-vpc-id $VPC_B \
  --query VpcPeeringConnection.VpcPeeringConnectionId --output text)
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX_ID
aws ec2 create-route --route-table-id $RTB_A --destination-cidr-block 10.1.0.0/16 --vpc-peering-connection-id $PCX_ID
aws ec2 create-route --route-table-id $RTB_B --destination-cidr-block 10.0.0.0/16 --vpc-peering-connection-id $PCX_ID
aws ec2 describe-vpc-peering-connections --query "VpcPeeringConnections[].[VpcPeeringConnectionId,Status.Code]" --output table
```

## Exam tips

| Requirement | Answer |
|---|---|
| Connect two VPCs privately, simplest and cheapest | **VPC peering** |
| Peering active but instances can't talk | Missing **routes** on one side, or **SG/NACL** |
| A↔B and B↔C peered: can A reach C? | **No**: peer A↔C or use a **TGW** |
| VPC A wants B's NAT Gateway / VPN / S3 gateway endpoint | **Not possible** (no edge-to-edge) |
| Two VPCs with overlapping CIDRs | Peering impossible → **PrivateLink** or **VPC Lattice** |
| Private connectivity between VPCs in two Regions | **Inter-Region peering** (or TGW peering) |

Comparison with TGW, sharing, PrivateLink and Lattice: [step 14](14-vpc-lattice.md#choosing-how-to-connect-vpcs).

Next: [Transit Gateway](12-transit-gateway.md).
