# Admin Access to Private Instances: Bastion and Alternatives

> **Step 8 of 17.** Needs [Security Groups](06-security-groups.md) and [NACLs](07-nacls.md). Applies them to a real design question: how do admins reach instances that have no public IP?

## Bastion host (jump box)

A hardened EC2 instance in a **public subnet**: the single, controlled entry point for SSH (22) or RDP (3389) to instances in **private subnets**.

```
 Admin ──SSH──> Bastion (public subnet, public IP/EIP) ──SSH──> Private EC2 (no public IP)
        internet           IGW                         private IP, local route
```

1. Launch it in a **public subnet** with a public IPv4 / EIP.
2. **Bastion SG**: inbound 22 **only from the admin/corporate CIDR**, never `0.0.0.0/0`.
3. **Private instance SG**: inbound 22 with **the bastion SG as source** (SG reference).
4. Keep the private key **off the bastion**: `ssh -J ec2-user@BASTION ec2-user@PRIVATE_IP` (ProxyJump) or agent forwarding (`ssh -A`).
5. If the public subnet has a custom NACL: inbound 22 **and** outbound **1024–65535** (stateless).

Hardening: minimal patched AMI, keys only, session logging, IAM role instead of stored credentials. **HA**: an ASG (min = max = 1) that re-attaches an EIP, or one bastion per AZ behind an **NLB**. A single bastion is a single point of failure.

## Modern alternatives (often the better exam answer)

| Option | How it works | Pick it when the question says |
|---|---|---|
| **SSM Session Manager** | SSM Agent calls **out** to Systems Manager; **no inbound ports, no SSH keys, no public IP**; IAM-controlled; sessions logged to S3/CloudWatch | "no open ports", "no bastion", "audit every session", "least operational overhead" |
| **EC2 Instance Connect Endpoint** | An endpoint in the VPC tunnels SSH/RDP to private instances; IAM-controlled, CloudTrail-logged | "SSH to a private instance **without a public IP or bastion**" |
| **EC2 Instance Connect** | Pushes a temporary (60 s) public key through the API | "no long-lived SSH keys" |
| **Site-to-Site VPN / Direct Connect** | Admins on-premises reach private IPs directly | "admins already connected to the VPC" ([steps 15–16](15-vpn.md)) |
| **AWS Client VPN** | Remote users get a VPN into the VPC | "remote admins need private access" ([step 15](15-vpn.md)) |

Session Manager needs the SSM Agent (preinstalled on Amazon Linux/Windows AMIs), an **instance profile** with `AmazonSSMManagedInstanceCore` ([IAM roles](../../week-1-foundations-identity/IAM/01-identities.md)), and outbound HTTPS to SSM through a NAT **or** the interface endpoints `ssm`, `ssmmessages`, `ec2messages` ([step 10](10-vpc-endpoints.md)) in a fully private VPC.

## Bastion vs NAT: don't confuse them

| | **Bastion** | **NAT Gateway / instance** |
|---|---|---|
| Direction | **Inbound** admin access | **Outbound** internet from private instances |
| Protocol | SSH / RDP | Any outbound IPv4 |
| Both live in | Public subnet | Public subnet |

## Exam tips

| Requirement | Answer |
|---|---|
| No inbound ports open to the internet, every session logged | **SSM Session Manager** |
| SSH only from the office `203.0.113.0/24` (classic design) | Bastion SG 22 from `203.0.113.0/24`; private SG 22 from the **bastion SG** |
| SSH to a private instance with no bastion and no public IP | **EC2 Instance Connect Endpoint** |
| Bastion must survive an AZ failure | Bastions in 2 AZs (ASG) behind an **NLB** |

- A bastion is **not** a NAT; a bastion in a **private** subnet can't be reached.

Next: [Monitoring and Troubleshooting](09-monitoring-troubleshooting.md).
