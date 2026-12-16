# Route Tables

> **Step 2 of 17.** Needs [The VPC, CIDR and Subnets](01-addressing-subnets.md). Every gateway and connection in the later steps works by adding a route here.

A **route table** is a list of rules (**destination CIDR → target**) that tells the VPC router where to send a packet leaving a subnet. It decides **where traffic goes**; security groups and NACLs (steps 6–7) decide **whether it is allowed**.

```
 EC2 ──> SG (out) ──> subnet ──> ROUTE TABLE ──> target (local / igw / nat / pcx / tgw / vgw / vpce)
                                      └─ NACL (out) is checked at the subnet edge as well
```

## Destination → target

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Inside the VPC (auto-created, **cannot be deleted**) |
| `0.0.0.0/0` | `igw-…` | Everything else → the internet ([step 3](03-internet-access.md)) |
| `0.0.0.0/0` | `nat-…` | Everything else → the NAT Gateway ([step 3](03-internet-access.md)) |
| `::/0` | `eigw-…` | IPv6 outbound only ([step 3](03-internet-access.md)) |
| `pl-…` (S3 prefix list) | `vpce-…` | S3/DynamoDB through a gateway endpoint ([step 10](10-vpc-endpoints.md)) |
| `10.9.0.0/16` | `pcx-…` | Peered VPC ([step 11](11-vpc-peering.md)) |
| `10.0.0.0/8` | `tgw-…` | Transit Gateway ([step 12](12-transit-gateway.md)) |
| `192.168.0.0/16` | `vgw-…` | On-premises through VPN / Direct Connect ([steps 15–16](15-vpn.md)) |
| `0.0.0.0/0` | `eni-…` | Appliance, NAT instance or firewall |
| `0.0.0.0/0` | `vpce-…` (GWLB) | Steer traffic through third-party appliances |

`0.0.0.0/0` is the **default route**, the fallback when nothing more specific matches; `::/0` is the IPv6 version and is **separate**. **Interface endpoints need no route**: they are ENIs in the subnet, reached through `local` and DNS.

## How route tables work

| Property | Behaviour |
|---|---|
| **Association** | Each subnet has **exactly one** route table; one table can serve **many** subnets. Re-associating **replaces** the old table |
| **Main route table** | Created with the VPC; used by every subnet **without an explicit association**. You can edit it and change which table is main, but not delete it |
| **Custom route table** | Created by you; contains only the local route until you add more |
| **Local route** | `VPC CIDR → local`, one per CIDR block (secondary and IPv6 included); **cannot be deleted or changed** |
| **Selection** | **Longest prefix match** wins; row order is irrelevant |
| **Quota** | **200** tables per VPC; **50** static routes per table (up to 1,000); **100** BGP-propagated routes |
| **Effect / cost** | Changes apply **immediately**; free |

## Public, private, isolated

"Public" is not a property of the subnet: it is a consequence of its route table.

| Subnet | Route table has | Typical content |
|---|---|---|
| **Public** | `0.0.0.0/0 → igw-…` (and instances need a public IPv4/EIP) | ALB, NAT Gateway, bastion |
| **Private** | No IGW route; `0.0.0.0/0 → nat-…` for outbound only | App servers, Lambda in VPC |
| **Isolated** | No default route at all (endpoints only) | Databases, internal-only workloads |

**Best practice:** leave the **main** table private and give public subnets an explicit **custom** table with the IGW route. A subnet created later, and forgotten, is then private by default instead of public by accident.

### Multi-tier reference design

```
                     Internet
                        |
                      [IGW]
                        |
  public subnets   ALB, NAT GW (one per AZ), bastion       0.0.0.0/0 -> igw
                        |
  private subnets  EC2 / ECS / Lambda (app tier)           0.0.0.0/0 -> nat (same AZ)
                        |
  isolated subnets RDS / ElastiCache (data tier)           local only (+ endpoints)
```

Repeat each tier in **at least two AZs**, with **one private route table per AZ** pointing to the NAT in the same AZ.

## Route priority

1. **Longest prefix** wins: for `10.0.1.7`, a `10.0.1.0/24` route beats `10.0.0.0/16`, which beats `0.0.0.0/0`.
2. Same prefix: **local** → **static** → **propagated**. Among propagated routes: **Direct Connect** > **VPN static** > **VPN BGP**.
3. A route whose target was deleted becomes a **blackhole**: it drops traffic and never falls back to a broader route.

The local route always wins inside the VPC CIDR. The only way to divert intra-VPC traffic is a route **more specific** than the local one, pointing to an ENI or a GWLB endpoint (for inspection).

## Associations

| Type | Used for |
|---|---|
| **Subnet association** | Normal case: the table controls the subnet's **outbound** routing |
| **Main (implicit)** | Subnets with no explicit association |
| **Gateway (edge) association** | Table attached to an **IGW** or **VGW** to route **incoming** traffic, e.g. through a firewall appliance first |

## What each connection needs in the route table

Every later step adds a route here. Keep this table as the map; the details live in each note.

| Connection | Route(s) needed |
|---|---|
| Internet Gateway | `0.0.0.0/0 → igw` in the public subnet's table (+ public IP on the instance) |
| NAT Gateway | `0.0.0.0/0 → nat` in the private table; the NAT's own subnet routes to the IGW |
| Egress-only IGW | `::/0 → eigw` |
| Gateway endpoint | Prefix-list route added **automatically** to the tables you associate |
| Interface endpoint | **None** |
| VPC peering | Route to `pcx-…` in **both** VPCs |
| Transit Gateway | Route to `tgw-…` in the VPC **and** routes in the TGW route table |
| VPN / Direct Connect | **Route propagation** from the VGW (BGP), or static routes |
| Network Firewall / GWLB | Workload table → firewall endpoint; IGW **edge** table → firewall for inbound |
| Shared VPC (RAM) | Only the **owner** can edit routes |

## Commands

```bash
# Tables of a VPC with routes and associated subnets
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
  --query 'RouteTables[].{Id:RouteTableId,Main:Associations[?Main].Main|[0],Subnets:Associations[].SubnetId,Routes:Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId,State]}'

# Custom table, a default route, associate a subnet (replaces its current table)
aws ec2 create-route-table --vpc-id $VPC_ID
aws ec2 create-route --route-table-id $RTB_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RTB_ID --subnet-id $SUBNET_ID
aws ec2 replace-route --route-table-id $RTB_ID --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID

# VGW route propagation
aws ec2 enable-vgw-route-propagation --route-table-id $RTB_ID --gateway-id $VGW_ID

# Find blackhole routes
aws ec2 describe-route-tables --query 'RouteTables[].Routes[?State==`blackhole`]'
```

## Exam tips

- **Routes ≠ permission.** A route to the IGW opens nothing; SG and NACL must allow it and the instance needs a public IP.
- **The main table is a trap door**: with an IGW route in it, every unassociated subnet, new ones included, is public.
- **One table per subnet**; **longest prefix** wins; the **local route** can't be deleted.
- **Both sides of a peering need routes**, not just the requester.
- **Blackholes are silent**: deleting a NAT, peering or TGW attachment leaves a stale route that drops traffic.
- **Propagated routes lose to static** ones with the same prefix.
- Only **gateway endpoints** use route tables; interface endpoints don't.
- Subnet in AZ-B using a NAT in AZ-A → cross-AZ cost and failure coupling → **one NAT and one table per AZ**.

Next: [Internet Access](03-internet-access.md), the first targets you route to.
