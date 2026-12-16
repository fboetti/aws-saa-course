# Security Groups

> **Step 6 of 17.** Needs [ENIs](04-ip-addresses-eni-eip.md) (SGs attach to them). The second layer, NACLs, and the full SG vs NACL comparison are in [step 7](07-nacls.md).

A **security group (SG)** is a **stateful, allow-only firewall attached to an ENI**. It is the main traffic control of a VPC: what may reach (inbound) and leave (outbound) an instance, RDS database, ALB, Lambda function in a VPC or interface endpoint.

## How security groups work

| Property | Behaviour |
|---|---|
| **Attached to** | **ENIs** (so instances, RDS, ALB, Lambda-in-VPC, interface endpoints…); the SG itself belongs to **one VPC** |
| **State** | **Stateful**: the reply to an allowed request is allowed automatically, in both directions |
| **Rules** | **Allow only**: no deny rules; anything not allowed is dropped |
| **Evaluation** | **All rules together**, no order or priority |
| **Source / destination** | CIDR (IPv4/IPv6), **managed prefix list**, or **another security group** |
| **New SG** | **No inbound rules** (deny all), **all outbound allowed** |
| **Multiple SGs** | Up to **5 per ENI** (adjustable to 16); effective rules are the **union** |
| **Quotas** | **60** inbound + **60** outbound rules per SG; 2,500 SGs per Region |
| **Changes** | Apply **immediately**, no restart; existing tracked connections are not cut |
| **Cost** | Free |

### Default security group

Every VPC has one **default SG** that cannot be deleted: inbound **from members of the same SG**, outbound all. Instances launched without an explicit SG get it. Resources in it can talk to each other, but nothing external can reach them.

### Rule anatomy

```
 Inbound
 Type    Protocol  Port   Source              Purpose
 HTTPS   TCP       443    0.0.0.0/0           public web traffic
 SSH     TCP       22     203.0.113.10/32     admin from the office IP only
 MySQL   TCP       3306   sg-0app1234         only members of the app SG
```

Inbound rules have a **source**, outbound rules a **destination**. `0.0.0.0/0` does not cover IPv6: add `::/0` separately.

## Referencing other security groups

A rule can name another SG as the source: every ENI **in** that SG is allowed, whatever its IP.

```
 Internet ──443──> [ALB SG] ──8080──> [App SG] ──3306──> [DB SG]
                    src: 0.0.0.0/0     src: ALB SG       src: App SG
```

- Survives scaling, replacement and IP changes: no CIDR to maintain. **This is how you chain tiers.**
- Works across **peered VPCs in the same Region** (`account/sg-id`) and inside a **shared VPC**; **not** across a Transit Gateway or inter-Region peering.
- Matches the members' **private IPs** only: traffic to their public IP/EIP is not matched. It does **not** import the other SG's rules.
- A rule that references **its own SG** lets members talk to each other (the default SG does this; new SGs don't).

## Stateful means one rule per flow

- Inbound request allowed → the response leaves **regardless of outbound rules**. Outbound request allowed → the response returns **regardless of inbound rules**.
- So SGs never need **ephemeral port** rules (that is a NACL concern, [step 7](07-nacls.md)).
- Tracked connections survive rule removal until they close. Untracked flows (all-open rules both ways) are re-evaluated per packet, so removing the rule cuts them at once.

## Traffic SGs don't filter

DHCP, the Amazon DNS resolver, instance metadata (`169.254.169.254`), Amazon Time Sync, the VPC router and Windows license activation are never blocked by SGs (or NACLs).

## Commands

```bash
# Create an SG (no inbound, all outbound)
SG_WEB=$(aws ec2 create-security-group --group-name web-sg --description "Web tier" --vpc-id $VPC_ID --query GroupId --output text)

# Allow HTTPS from anywhere; allow MySQL only from the app SG
aws ec2 authorize-security-group-ingress --group-id $SG_WEB --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_DB --protocol tcp --port 3306 --source-group $SG_APP

# Inspect rules
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG_WEB \
  --query 'SecurityGroupRules[].[IsEgress,IpProtocol,FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]' --output table

# Remove a rule; replace the SGs of a running instance
aws ec2 revoke-security-group-ingress --group-id $SG_WEB --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 modify-instance-attribute --instance-id $INSTANCE_ID --groups $SG_WEB $SG_ADMIN
```

## Exam tips

| Requirement | Answer |
|---|---|
| Only the web tier may reach the database | DB SG inbound 3306, **source = web SG** |
| App-tier IPs change constantly (Auto Scaling) | **Reference the SG**, not a CIDR |
| Allow SSH only from the corporate network | Inbound TCP 22 from the **office CIDR** |
| Block one IP | **NACL deny** ([step 7](07-nacls.md)): SGs can't deny |
| Many SGs share the same CIDR list | **Managed prefix list** |
| Instances in the same SG can't talk to each other | Add a rule with **the SG itself** as source |
| Change rules without restarting | Yes, **immediately** |

- **SGs cannot deny.** Any "block this IP" answer using an SG is wrong.
- **New SG: no inbound, all outbound. Default SG: inbound from itself.**
- **Don't open 0.0.0.0/0 on SSH/RDP**: restrict to a CIDR or use Session Manager ([step 8](08-admin-access.md)).
- SGs filter **ports, not content**: SQLi/XSS → WAF; domains → Network Firewall.
- A blocked connection **times out** (dropped silently); **"connection refused"** means traffic got through and nothing listens.

Next: [Network ACLs](07-nacls.md), the stateless subnet layer, and how the two layers combine.
