# VPC Endpoints and PrivateLink

> **Step 10 of 17.** Needs [Route Tables](02-route-tables.md) (gateway endpoints), [Internet Access](03-internet-access.md) (what endpoints replace) and [Security Groups](06-security-groups.md) (interface endpoints). Endpoint and bucket policies reuse [IAM policies](../../week-1-foundations-identity/IAM/02-policies.md).

A **VPC endpoint** lets resources in a VPC reach an AWS service (or someone else's service) **privately**, over the AWS network, **without** IGW, NAT, VPN, Direct Connect or public IPs.

```
 Without endpoint:  EC2 (private) ──> NAT GW ──> IGW ──> internet ──> S3
 With endpoint:     EC2 (private) ───────────── AWS network ────────> S3
```

Why: **security** (no internet path, no public IPs), **cost** (a gateway endpoint is free and removes NAT per-GB charges), **control** (endpoint policies), **compliance** (data stays on the backbone), **service sharing** (PrivateLink).

## The three endpoint types

| | **Gateway endpoint** | **Interface endpoint** (PrivateLink) | **Gateway Load Balancer endpoint** |
|---|---|---|---|
| Services | **S3 and DynamoDB** only | 100+ AWS services (S3 and DynamoDB too), your own, SaaS | Third-party inspection appliances |
| Mechanism | **Route table** entry: prefix list → `vpce-…` | **ENI** with a private IP in each chosen subnet/AZ | Endpoint used as a route **target** |
| Security | **Endpoint policy** (+ bucket policy) | Endpoint policy **+ security group** | Route tables, NACLs |
| DNS | Normal public service name; routing does the work | **Private DNS** resolves the service name to the ENI IPs | n/a |
| Reachable from on-premises / peered VPC / other Region | **No**, only from inside its VPC, same Region | **Yes** (DX, VPN, peering, TGW) | Inspection path inside AWS |
| Cost | **Free** | Per **hour per AZ** + per **GB** | Per hour + per GB |

## Gateway endpoints (S3 and DynamoDB)

- Created in a VPC and **associated with route tables**: AWS adds `pl-… (service prefix list) → vpce-…`. Without the association, traffic still goes through the NAT.
- Free, highly available, scaled by AWS; uses the service's normal DNS name.
- **Same Region** as the bucket/table; not usable from on-premises, peered VPCs or other Regions.

```
 Private subnet route table
   10.0.0.0/16      → local
   pl-68a54001 (S3) → vpce-0abc1234      ← added by the gateway endpoint
```

## Interface endpoints (PrivateLink)

- An **ENI** with a private IP in each subnet (AZ) you select; deploy in **several AZs** for resilience (each ENI is billed per hour).
- **Private DNS** (needs `enableDnsSupport` + `enableDnsHostnames`) makes the usual name, e.g. `sqs.eu-west-1.amazonaws.com`, resolve to the endpoint ENIs, so apps need no change.
- A **security group** on the ENI must allow 443 from the clients. **No route** is needed.
- Reachable from **on-premises**, **peered VPCs** and **TGW**: the answer for "S3 privately from on-prem over DX/VPN" (an **S3 interface endpoint**).

## PrivateLink for your own services

```
 Provider VPC                            Consumer VPC(s)
 ┌────────────────────────┐            ┌─────────────────────┐
 │ service ◄─ NLB/GWLB ◄──┼─ endpoint ─┤ interface endpoint  │
 └────────────────────────┘   service  └─────────────────────┘
```

- The provider puts an **NLB** (or GWLB) in front of the service and creates an **endpoint service**; consumers create interface endpoints to it, optionally after provider approval.
- **One-directional** (consumer → provider), **no peering, no route tables, no IGW**.
- **Overlapping CIDRs are fine**: only the ENI IP in the consumer VPC is used.
- The answer for "expose **one** service to hundreds of VPCs or customers" without exposing the whole network.

## Endpoint policies

- A **resource-based policy** on the endpoint limiting what can be done **through it** (e.g. only `s3:GetObject` on one bucket). The **default policy allows everything**.
- It never grants on its own: effective access is the intersection with IAM and bucket policies ([policy evaluation](../../week-1-foundations-identity/IAM/04-policy-evaluation.md)).
- The other side: a **bucket policy** with `aws:SourceVpce` (or `aws:SourceVpc`) makes the bucket reachable **only** through that endpoint:

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
  "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-0abc1234" } }
}
```

## Commands

```bash
# Gateway endpoint for S3, associated with the private route table
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.$AWS_REGION.s3 --route-table-ids $PRIVATE_RTB

# Interface endpoint for SQS with private DNS
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Interface \
  --service-name com.amazonaws.$AWS_REGION.sqs --subnet-ids $SUBNET_A $SUBNET_B \
  --security-group-ids $SG_ENDPOINT --private-dns-enabled

# Restrict with a policy; list endpoints and service names
aws ec2 modify-vpc-endpoint --vpc-endpoint-id $VPCE_ID --policy-document file://endpoint-policy.json
aws ec2 describe-vpc-endpoints --query 'VpcEndpoints[].[VpcEndpointId,VpcEndpointType,ServiceName,State]' --output table
aws ec2 describe-vpc-endpoint-services --query 'ServiceNames' --output text
```

## Exam tips

| Requirement | Answer |
|---|---|
| Private instances write to S3, no internet, lowest cost | **S3 gateway endpoint** |
| Cut NAT data-processing charges for S3/DynamoDB | **Gateway endpoint** |
| On-premises reaches S3 over DX/VPN without the internet | **S3 interface endpoint** (or a public VIF) |
| Lambda in a VPC calls SQS/KMS/Secrets Manager without NAT | **Interface endpoint** |
| Only one bucket reachable from the VPC | **Endpoint policy** |
| Bucket accepts requests only from the VPC | Bucket policy with **`aws:SourceVpce`** |
| SaaS vendor serves customers' VPCs privately, overlapping CIDRs | **PrivateLink** (NLB + endpoint service) |
| Route all egress through a third-party firewall | **GWLB endpoint** |
| Gateway endpoint exists but traffic still goes via NAT | Missing **route table association** |

- **"S3 and DynamoDB" = gateway endpoint (free)**; anything else = interface endpoint (paid).
- Endpoints reach AWS/partner services, **not the internet**: arbitrary websites still need a NAT.
- Security groups apply to **interface** endpoints only.

Next: [VPC Peering](11-vpc-peering.md), the first way to connect whole VPCs.
