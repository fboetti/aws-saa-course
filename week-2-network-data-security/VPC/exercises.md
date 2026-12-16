# VPC Hands-On Exercises

Labs that go with the [VPC study path](README.md). Do each one after reading the matching note. VPCs, subnets, route tables, IGWs, SGs, NACLs, gateway endpoints and peering are **free**. **NAT Gateways, interface endpoints, Transit Gateways, public IPv4 addresses and EC2 instances cost money**: those labs are marked 💰, use `t3.micro`/free tier and delete everything at the end.

## Ground rules

- **Predict, then test.** Before every command, write down what you expect (reachable? which route wins? which layer drops it?).
- **Break things on purpose.** Remove one route or rule and watch what fails: those failures are the exam scenarios.
- **Use a sandbox account** and a lab Region; tag everything `lab-` so cleanup is easy.
- **Keep the IDs in a file** so a new terminal can continue:

```bash
export AWS_PAGER=""
export AWS_REGION=eu-north-1 AWS_DEFAULT_REGION=eu-north-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
save() { echo "export $1=$2" >> ~/vpc-lab.env; export "$1=$2"; }   # usage: save VPC_ID vpc-...
# later, in a new terminal: source ~/vpc-lab.env
```

Difficulty: 🟢 easy · 🟡 medium · 💰 costs money while running.

---

## A. Build the network

### Lab 1 🟢 CIDR planning on paper ([01](01-addressing-subnets.md))

Goal: plan before you build.

1. For `10.20.0.0/16`, plan **public, private and isolated** subnets in **3 AZs** with `/20` each. Write the nine CIDRs.
2. How many usable IPs per subnet? How many `/20` are left for growth?
3. Check your answers with Python:

```bash
python3 -c "
import ipaddress
vpc = ipaddress.ip_network('10.20.0.0/16')
for i, s in enumerate(vpc.subnets(new_prefix=20)):
    if i < 9: print(s, s.num_addresses - 5, 'usable')"
```

Questions:
- Why does `172.1.0.0/16` (used by the script in Lab 2) count as a bad choice outside a lab?
- Your company network is `10.0.0.0/8`. Which range would you pick for the VPC, and why?

### Lab 2 🟢 A minimal public network with the script ([02](02-route-tables.md), [03](03-internet-access.md))

Goal: create a VPC, IGW, subnet and default route, and see which piece makes the subnet public.

[`exercises/create-vpc`](exercises/create-vpc) builds one VPC, one IGW and **one** subnet routed to it:

| Script step | Concept |
|---|---|
| `create-vpc --cidr-block 172.1.0.0/16` | The network + implicit router + **main route table**, default NACL, default SG |
| `create-internet-gateway` | The IGW object (does nothing yet) |
| `attach-internet-gateway` | Condition 1 of internet access |
| `create-subnet --cidr-block 172.1.0.0/20` | A `/20` (4,091 usable); no `--availability-zone`, so AWS picks |
| `associate-route-table` with `RouteTables[0]` | The only table *is* the main one |
| `create-route 0.0.0.0/0 → $IGW_ID` | Condition 2: **this** makes the subnet public |

```bash
./exercises/create-vpc
```

Then answer, checking with `describe-*` commands:
- Before the `create-route` step, was the subnet public? (No: attaching the IGW changes no routes.)
- The IGW route went into the **main** table. What happens to the next subnet you create? Create one and check its routes.
- Condition 3 is still missing: what is `MapPublicIpOnLaunch` on the new subnet? (`false`.) Fix it with `aws ec2 modify-subnet-attribute --subnet-id … --map-public-ip-on-launch`.
- Is `enableDnsHostnames` on? (No, custom VPC.)

Clean up with [`exercises/delete-vpc`](exercises/delete-vpc) `<vpc-id>`: it detaches and deletes the IGW, deletes the subnet, then the VPC (the main route table, default NACL and default SG go with the VPC). The script deletes only the **first** subnet, so delete the extra subnet you created by hand first. Why does `delete-vpc` fail while a subnet still exists?

### Lab 3 🟢 The proper way: two AZs, public and private tables ([02](02-route-tables.md))

Goal: keep the main table private and build the design from the reference diagram.

```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.20.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc}]' --query Vpc.VpcId --output text); save VPC_ID $VPC_ID
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'
AZ1=${AWS_REGION}a; AZ2=${AWS_REGION}b
save PUB_A  $(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.20.0.0/20  --availability-zone $AZ1 --query Subnet.SubnetId --output text)
save PUB_B  $(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.20.16.0/20 --availability-zone $AZ2 --query Subnet.SubnetId --output text)
save PRIV_A $(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.20.48.0/20 --availability-zone $AZ1 --query Subnet.SubnetId --output text)
save PRIV_B $(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.20.64.0/20 --availability-zone $AZ2 --query Subnet.SubnetId --output text)

save IGW_ID $(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

save PUB_RTB $(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $PUB_RTB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $PUB_RTB --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $PUB_RTB --subnet-id $PUB_B
for s in $PUB_A $PUB_B; do aws ec2 modify-subnet-attribute --subnet-id $s --map-public-ip-on-launch; done
```

Questions:
- Which table do `PRIV_A` and `PRIV_B` use? What routes does it have? Are they private or isolated right now?
- Add a route `10.20.48.0/24 → igw` to the public table. For a packet to `10.20.48.7`, which route wins and why does AWS reject it? (A route more specific than `local` may only target an ENI/GWLB endpoint.)
- Delete the IGW route and add it back: how fast does it apply?

### Lab 4 💰 🟡 NAT Gateway, one per AZ ([03](03-internet-access.md))

Goal: give the private subnets outbound internet and see the per-AZ design. A NAT Gateway costs ~0.05 USD/hour + data: finish in one sitting.

1. Allocate an EIP and create a NAT Gateway in `PUB_A` (commands in [note 3](03-internet-access.md#commands)).
2. Create `PRIV_RTB_A` with `0.0.0.0/0 → nat` and associate `PRIV_A`.
3. Launch a `t3.micro` in `PRIV_A` with no public IP and an instance profile with `AmazonSSMManagedInstanceCore`; connect with Session Manager (Lab 8) and run `curl -sI https://aws.amazon.com`.
4. Now associate `PRIV_B` with the **same** table. It works: why is it still a bad design? (AZ failure coupling, inter-AZ data cost.)
5. Delete the NAT Gateway and look at the route: `State: blackhole`. Does traffic fall back to anything?

### Lab 5 💰 🟢 Public IP vs Elastic IP ([04](04-ip-addresses-eni-eip.md))

1. Launch a `t3.micro` in `PUB_A` (auto-assigned public IP). Note the public and private IPs.
2. Stop and start it. Which address changed?
3. Allocate an EIP, associate it, stop/start again. What happened to the auto-assigned address?
4. Disassociate the EIP and check `describe-addresses`: is it still billed? Release it.
5. Bonus: create a secondary ENI, attach it, move it to a second instance in the same AZ. Which IPs and MAC did it keep?

### Lab 6 🟢 Inspect the default VPC ([05](05-default-vpc.md))

Without creating anything, run the commands in [note 5](05-default-vpc.md#delete-and-recreate) and the inspection commands below, then draw the default VPC from the output.

```bash
DEF_VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text)
aws ec2 describe-subnets --filters Name=vpc-id,Values=$DEF_VPC \
  --query "Subnets[].[SubnetId,CidrBlock,AvailabilityZone,DefaultForAz,MapPublicIpOnLaunch]" --output table
aws ec2 describe-security-groups --filters Name=vpc-id,Values=$DEF_VPC Name=group-name,Values=default \
  --query "SecurityGroups[0].IpPermissions"
```

Questions:
- Which Regions in your account have no default VPC?
- The default SG's inbound rule has a `UserIdGroupPairs` entry: what does it allow?
- Why can't `create-default-vpc` take a `--cidr-block`?

---

## B. Filter and operate

### Lab 7 💰 🟢 Security groups chained by reference ([06](06-security-groups.md))

Goal: allow traffic by group membership, not by IP.

1. Create `lab-web-sg` (inbound 80 from `0.0.0.0/0`) and `lab-db-sg` (inbound 3306 **from `lab-web-sg`**).
2. Launch two instances in `PUB_A`: `web` (with `lab-web-sg`) and `db` (with `lab-db-sg`). On `db`: `sudo dnf install -y nmap-ncat && nc -lk 3306`.
3. From `web`: `nc -zv <db-private-ip> 3306` ✅. From your laptop to `db`'s public IP ❌ (times out).
4. From `web`, try `db`'s **public** IP on 3306. ❌: an SG reference matches **private** IPs only.
5. Remove the outbound rule of `lab-web-sg` entirely. Does the HTTP reply to your browser still work? (Yes, stateful.)
6. Try to add a **deny** rule to an SG. What does the API offer?

### Lab 8 🟢 NACLs: block yourself, then break the return path ([07](07-nacls.md))

Goal: feel statelessness and rule order. Reuse the `web` instance from Lab 7 (or the Lab 3 VPC with an instance in `PUB_A`).

1. Create a custom NACL and associate it with `PUB_A`. Browse to `web`: ❌ (custom NACL denies all).
2. Add inbound 100 allow TCP 80 from `0.0.0.0/0`. Still ❌. Why? Add outbound 100 allow TCP 1024–65535. ✅
3. Find your IP (`curl -s https://checkip.amazonaws.com`). Add inbound **200** deny `<your-ip>/32`. Still ✅: why? Change it to rule **50**. ❌
4. From `web`, `curl https://aws.amazon.com` fails. Which two rules are missing? (Outbound 443, inbound 1024–65535.)
5. Restore the default NACL association before cleanup (the custom NACL can't be deleted while associated).

```bash
# Who is associated with what
aws ec2 describe-network-acls --filters Name=vpc-id,Values=$VPC_ID \
  --query 'NetworkAcls[].{Id:NetworkAclId,Default:IsDefault,Subnets:Associations[].SubnetId}' --output table
```

### Lab 9 🟢 No bastion, no open ports ([08](08-admin-access.md))

1. Give an instance in `PRIV_A` the instance profile with `AmazonSSMManagedInstanceCore` and **no** inbound SG rules.
2. If there is no NAT (Lab 4 deleted): create the interface endpoints `ssm`, `ssmmessages`, `ec2messages` 💰 in `PRIV_A`, with an SG allowing 443 from the VPC CIDR.
3. `aws ssm start-session --target <instance-id>` (needs the Session Manager plugin). Where is the session logged?
4. Alternative: create an **EC2 Instance Connect Endpoint** in `PRIV_A` and connect with `aws ec2-instance-connect ssh --instance-id <id> --connection-type eice`. Which SG rule does the instance need now?

### Lab 10 🟢 Flow logs: find the REJECT ([09](09-monitoring-troubleshooting.md))

1. Enable flow logs on `PUB_A` to S3 with traffic type `ALL` (command in [note 9](09-monitoring-troubleshooting.md#commands)).
2. Repeat step 2 of Lab 8 with the outbound ephemeral rule removed, and generate some requests.
3. After ~10 minutes, download the log and find the pair: request `ACCEPT`, response `REJECT`. Which layer is it?
4. Create a Reachability Analyzer path from your Lab 7 `web` to `db` on port 22 and read which component blocks it.

---

## C. Private access to AWS services

### Lab 11 🟢 S3 gateway endpoint + endpoint-only bucket ([10](10-vpc-endpoints.md))

1. Create a bucket `lab-vpce-$ACCOUNT_ID` and a gateway endpoint for S3 associated with the private route table.
2. Look at the private route table: which new route appeared? What is the `pl-…` prefix list (`aws ec2 describe-prefix-lists`)?
3. From the private instance (Lab 9), with **no NAT**: `aws s3 ls s3://lab-vpce-$ACCOUNT_ID` ✅. `curl https://aws.amazon.com` ❌. Why?
4. Add the bucket policy from [note 10](10-vpc-endpoints.md#endpoint-policies) with your `vpce-` ID. From your laptop: `aws s3 ls s3://lab-vpce-$ACCOUNT_ID` ❌ even as admin. (Careful: you need the endpoint path or the root user to remove that policy; use `aws s3api delete-bucket-policy` from the private instance.)
5. Change the endpoint policy to allow only `s3:GetObject`. Does `ls` still work from the instance?

---

## D. Connect VPCs

### Lab 12 🟢 Peering, both route tables ([11](11-vpc-peering.md))

1. Create a second VPC `10.30.0.0/16` with one subnet and an instance (or reuse an existing one).
2. Create and accept the peering. Ping between private IPs (allow ICMP from the peer CIDR in both SGs): ❌. Why?
3. Add the route in **one** VPC only: still ❌. Add the second: ✅.
4. Try to peer with a third VPC that uses `10.20.0.0/16`. Read the error.
5. Thought experiment: VPC B has a NAT Gateway. Point VPC A's `0.0.0.0/0` at the peering. Does A get internet? (No edge-to-edge.)

### Lab 13 🟡 Design drills on paper ([12](12-transit-gateway.md)–[16](16-direct-connect.md))

Draw each design, name every route you'd add, and check against the notes. Building them costs money (TGW, VPN, DX), so a drawing is enough.

1. 30 VPCs in 5 accounts, one on-prem data centre over VPN; dev must never reach prod. (TGW, RAM, two TGW route tables, VPN attachment.)
2. All 30 VPCs must leave the internet through one inspected egress point. (Centralized egress + Network Firewall, appliance mode.)
3. A SaaS vendor serves 200 customer VPCs whose CIDRs overlap with its own. (PrivateLink.)
4. A network team owns the VPC; 12 app accounts deploy into it; who pays for the NAT? (Sharing, owner pays.)
5. A bank needs a 10 Gbps link with maximum resiliency and encryption, available in 3 months, and connectivity next week. (VPN now; 2 DX locations × 2 connections; MACsec or VPN over DX; VPN backup.)
6. VPN throughput is capped at 1.25 Gbps. (TGW + ECMP.)

---

## Cleanup

Delete in reverse dependency order: instances → NAT Gateways (wait until deleted) → release EIPs → interface/gateway endpoints → peering → custom NACL associations and NACLs → subnets → route tables → detach and delete the IGW → VPC. Flow-log buckets and log groups too.

```bash
source ~/vpc-lab.env
aws ec2 describe-instances --filters Name=vpc-id,Values=$VPC_ID --query "Reservations[].Instances[].InstanceId" --output text
aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=$VPC_ID --query "NatGateways[?State!='deleted'].NatGatewayId" --output text
aws ec2 describe-addresses --query "Addresses[?AssociationId==null].AllocationId" --output text
aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=$VPC_ID --query "VpcEndpoints[].VpcEndpointId" --output text
```

If `delete-vpc` fails with `DependencyViolation`, something still holds an ENI: `aws ec2 describe-network-interfaces --filters Name=vpc-id,Values=$VPC_ID`.

[`exercises/ec2-instance-cnf.yaml`](exercises/ec2-instance-cnf.yaml) is an old CloudFormation sample (fixed AMI ID, `io1` volume) kept for reference; it is not used by these labs.
