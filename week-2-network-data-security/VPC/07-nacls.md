# Network ACLs, and How SGs and NACLs Combine

> **Step 7 of 17.** Needs [Security Groups](06-security-groups.md). This is the canonical place for the **SG vs NACL** comparison and the end-to-end packet walk.

A **network ACL (NACL)** is a **stateless firewall at the subnet boundary**. It checks every packet entering or leaving a subnet against an ordered list of **allow and deny** rules.

```
                     ┌──────────────── Subnet 10.0.1.0/24 ────────────────┐
 Internet / other    │   NACL (subnet edge)        SG (per ENI)           │
 subnets  ─────────> │ ─> inbound rules ──────> inbound rules ──> EC2     │
          <───────── │ <─ outbound rules <───── outbound rules <──        │
                     └────────────────────────────────────────────────────┘
```

## What NACLs are for

- **Explicit deny**: the only native VPC control that can block a specific IP or CIDR.
- **Subnet-wide guardrail**: one rule set covers every resource in the subnet, including ones launched later with a sloppy SG. Often owned by the network/security team while app teams own SGs.
- **Coarse isolation between tiers**, e.g. the DB subnet accepts only the app subnet's CIDR.

For fine-grained least privilege, SGs stay the main tool. AWS best practice: use NACLs sparingly.

## How NACLs work

| Property | Behaviour |
|---|---|
| **Scope** | A **subnet**: each subnet has **exactly one** NACL; one NACL can serve **many** subnets |
| **State** | **Stateless**: each direction is checked separately; return traffic needs its own rule |
| **Rules** | **Allow and deny**, separate inbound and outbound lists |
| **Evaluation** | Numbered **1–32766**, **lowest number first, first match wins** |
| **Catch-all** | The final `*` rule denies everything else; can't be edited or removed |
| **Matches on** | Protocol, port range, **CIDR** only (no SG references) |
| **Quota** | **20** rules per direction (up to 40); 200 NACLs per VPC |
| **Changes / cost** | Immediate; free |

| | **Default NACL** | **Custom NACL** |
|---|---|---|
| Created | With the VPC | By you |
| Rules | **Allow all** in and out | **Deny all** until you add rules |
| Used by | Subnets without an explicit association | Subnets you associate (replaces their current NACL) |

### Rule order matters

```
 Rule #   Protocol  Port range     Source             Action
 50       All       All            198.51.100.7/32    DENY    <- must be lower than the allow
 100      TCP       443            0.0.0.0/0          ALLOW
 120      TCP       1024-65535     0.0.0.0/0          ALLOW   (return traffic)
 *        All       All            0.0.0.0/0          DENY
```

Leave gaps (100, 110, 120…) to insert rules. A deny placed **after** a broader allow is never reached.

## Statelessness and ephemeral ports

A client connects *to* a well-known port (443) *from* a random **ephemeral port**, and the reply goes back to that port. A NACL doesn't remember the request, so the reply needs its own rule.

```
 Web server in the subnet (inbound HTTPS)       Instance calling an external API
   Inbound  allow TCP 443        (request)        Outbound allow TCP 443        (request)
   Outbound allow TCP 1024-65535 (response)       Inbound  allow TCP 1024-65535 (response)
```

Exam answer: **1024–65535** (Linux uses 32768–60999, Windows 49152–65535, NAT Gateways 1024–65535).

## Security group vs NACL

| | **Security group** | **NACL** |
|---|---|---|
| Level | ENI / instance | **Subnet** |
| Association | Up to 5 SGs per ENI (union) | **One NACL per subnet** |
| State | **Stateful** | **Stateless** |
| Rules | **Allow only** | Allow **and deny** |
| Evaluation | All rules together | Numbered, **first match wins** |
| Return traffic | Automatic | Must be allowed (**ephemeral ports**) |
| Source / destination | CIDR, prefix list, **another SG** | **CIDR only** |
| Default (new) | Inbound deny, outbound allow | Default NACL: allow all; custom: deny all |
| Applies to | Only resources it is attached to | **Everything** in the subnet |
| Same-subnet traffic | **Filtered** | **Not seen** |
| Blocking an IP | **Impossible** | **Yes** |
| Rules for a public web server | 1 (inbound 443) | 2 (inbound 443 + outbound 1024–65535) |
| Typical mistake | Forgot the inbound rule: nothing gets in | Forgot the return rule: **request arrives, reply dropped** |
| Flow Logs symptom | Whole connection times out | Request `ACCEPT`, response `REJECT` |

### Which one? Quick tells

| Clue in the question | Pick |
|---|---|
| "Deny", "block", "blacklist" an IP or CIDR | **NACL** |
| "Stateful", "instance level" | **SG** |
| "Subnet level", "rule numbers", "all instances in the subnet" | **NACL** |
| "Only from the web tier / another group" | **SG** (reference) |
| "Ephemeral ports", "return traffic" | **NACL** |
| "Defense in depth" | **SG + NACL** |

## Packet flow end to end

This walk combines steps 2–7. Order: **inbound NACL → SG → instance**, **outbound SG → NACL**. A flow needs **NACL allow AND SG allow**.

**Outbound** (instance `10.0.0.5` with a public IP → `93.184.216.34:443`):

1. **SG** outbound: allow-all by default → allowed; the reply will be let back in automatically.
2. **NACL** outbound: TCP 443 must be allowed.
3. **Route table**: longest match `0.0.0.0/0 → igw`.
4. **IGW** rewrites source `10.0.0.5` to the public IP.
5. The **reply** is mapped back to `10.0.0.5` and must pass the **NACL inbound** rules on **1024–65535**. The SG lets it in without a rule.

**Inbound** (`93.184.216.34` → the instance's public IP on 443):

1. **IGW** maps the public IP to the private one (only if the instance **has** one).
2. **NACL inbound** allows 443 → **SG inbound** allows 443 from the source.
3. The reply passes the SG automatically, but the **NACL outbound** must allow 1024–65535.

Traffic between **different subnets** crosses **both** subnets' NACLs; traffic in the **same subnet** crosses only SGs.

## Beyond SG and NACL

| Need | Service |
|---|---|
| Stateful inspection, IDS/IPS, **domain filtering** for all traffic leaving the VPC | **AWS Network Firewall** (own subnets; traffic steered by route tables) |
| Insert **third-party appliances** transparently | **Gateway Load Balancer** (GENEVE, port 6081) + GWLB endpoints |
| SQLi, XSS, HTTP rate limiting on ALB / API Gateway / CloudFront | **AWS WAF** ([WAF](../WAF/README.md)) |
| DDoS | **AWS Shield** ([Shield](../Shield/README.md)) |
| Same SG/NACL/WAF rules across all accounts | **Firewall Manager** ([Firewall Manager](../FirewallManager/README.md)) |

## Commands

```bash
# NACLs of a VPC with their subnets; rules in evaluation order
aws ec2 describe-network-acls --filters Name=vpc-id,Values=$VPC_ID \
  --query 'NetworkAcls[].{Id:NetworkAclId,Default:IsDefault,Subnets:Associations[].SubnetId}' --output table
aws ec2 describe-network-acls --network-acl-ids $ACL_ID \
  --query 'NetworkAcls[0].Entries[].[RuleNumber,Egress,Protocol,RuleAction,CidrBlock,PortRange]' --output table

# Custom NACL (denies all), allow 443 in and ephemeral out, block one IP
ACL_ID=$(aws ec2 create-network-acl --vpc-id $VPC_ID --query NetworkAcl.NetworkAclId --output text)
aws ec2 create-network-acl-entry --network-acl-id $ACL_ID --ingress --rule-number 100 \
  --protocol tcp --port-range From=443,To=443 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $ACL_ID --egress --rule-number 100 \
  --protocol tcp --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $ACL_ID --ingress --rule-number 50 \
  --protocol -1 --cidr-block 198.51.100.7/32 --rule-action deny

# Associate a subnet (replaces its current NACL)
ASSOC_ID=$(aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=$SUBNET_ID \
  --query "NetworkAcls[0].Associations[?SubnetId=='$SUBNET_ID'].NetworkAclAssociationId" --output text)
aws ec2 replace-network-acl-association --association-id $ASSOC_ID --network-acl-id $ACL_ID
```

## Exam tips

| Requirement | Answer |
|---|---|
| Block one malicious IP for a whole subnet | **NACL deny** with a low number |
| Requests arrive (SG allows) but responses never return | NACL missing the **ephemeral port** rule |
| No instance in a subnet may ever accept SSH, whatever its SG | **NACL** deny TCP 22 inbound |
| New custom NACL, nothing works | Custom NACLs **deny all**: add rules both ways |
| Filter by domain name / deep inspection | **Network Firewall**, not NACL |

- **Stateless = two rules** per flow; **order beats intent**; **default allows all, custom denies all**.
- NACLs can't reference SGs and don't see **same-subnet** traffic.
- 20-rule limit: summarise CIDRs or move long deny lists to Network Firewall/WAF.
- IPv4 and IPv6 rules are **separate entries**.

Next: [Admin Access to Private Instances](08-admin-access.md).
