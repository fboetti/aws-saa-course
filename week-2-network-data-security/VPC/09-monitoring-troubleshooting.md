# Monitoring and Troubleshooting a VPC

> **Step 9 of 17.** Needs [Route Tables](02-route-tables.md), [Security Groups](06-security-groups.md) and [NACLs](07-nacls.md): every tool here answers "which of those dropped my traffic?". Flow Logs feed [GuardDuty](../GuardDuty/README.md) and [Detective](../Detective/README.md) later this week.

## VPC Flow Logs

Records **metadata** of IP traffic (not packet contents) at the **VPC, subnet or ENI** level.

- Fields: source/destination IP and port, protocol, packets, bytes, start/end time, **`ACCEPT` / `REJECT`**, ENI, and more in custom formats.
- Destinations: **CloudWatch Logs**, **S3** or **Kinesis Data Firehose**. Query with **CloudWatch Logs Insights** or **Athena** (S3).
- **Not real-time** (aggregation window 1 or 10 minutes) and **no payloads**.
- **Not captured**: traffic to the Amazon DNS resolver, instance metadata (`169.254.169.254`), Amazon Time Sync, DHCP, Windows license activation.
- Can capture `ACCEPT`, `REJECT` or `ALL`. Enabling them doesn't affect network performance.

```
version account eni-id         srcaddr      dstaddr   srcport dstport proto packets bytes start end action log-status
2       1111..  eni-0abc1234   203.0.113.9  10.0.1.5  51544   443     6     10      840   ...   ... ACCEPT OK
2       1111..  eni-0abc1234   10.0.1.5     203.0.113.9 443   51544   6     8       5200  ...   ... REJECT OK
```

**Reading it:** request `ACCEPT` but response `REJECT` → a **NACL** is blocking the return (an SG is stateful and would have allowed it). Both directions `REJECT`, or just the request → SG or NACL inbound.

## Other tools

| Tool | What it does | Sends traffic? |
|---|---|---|
| **Reachability Analyzer** | Static analysis of whether a path between two resources *would* work and **which component blocks it** | **No** |
| **Network Access Analyzer** | Finds **unintended access paths** ("is any database reachable from the internet?") | No |
| **Traffic Mirroring** | Copies **actual packets** from an ENI to an IDS / analysis appliance | Copies real traffic |
| **CloudWatch metrics** | NAT Gateway, TGW, VPN tunnel metrics (bytes, dropped packets, tunnel state) | No |

## Debugging "A can't reach B"

1. **Route table** of A's subnet: is there a route to B? Blackhole?
2. **NACL** of A's subnet (outbound) and B's subnet (inbound), **plus the return direction** on ephemeral ports.
3. **Security groups**: B inbound from A (CIDR or SG reference); A outbound.
4. **OS firewall / service**: is something listening?

A missing route and a blocking SG look the same from the client: a **timeout**. **"Connection refused"** means the network path works and nothing listens on the port.

## Commands

```bash
# Flow logs for a VPC to CloudWatch Logs (the role lets the service write the logs)
aws ec2 create-flow-logs --resource-type VPC --resource-ids $VPC_ID --traffic-type ALL \
  --log-destination-type cloud-watch-logs --log-group-name vpc-flow-logs \
  --deliver-logs-permission-arn arn:aws:iam::$ACCOUNT_ID:role/flow-logs-role

# Or straight to S3 (no role needed)
aws ec2 create-flow-logs --resource-type Subnet --resource-ids $SUBNET_ID --traffic-type REJECT \
  --log-destination-type s3 --log-destination arn:aws:s3:::$BUCKET/flow-logs/

aws ec2 describe-flow-logs --query "FlowLogs[].[FlowLogId,ResourceId,TrafficType,LogDestinationType]" --output table

# Reachability Analyzer: define a path, analyze it
PATH_ID=$(aws ec2 create-network-insights-path --source $INSTANCE_A --destination $INSTANCE_B \
  --protocol tcp --destination-port 22 --query NetworkInsightsPath.NetworkInsightsPathId --output text)
aws ec2 start-network-insights-analysis --network-insights-path-id $PATH_ID
```

## Exam tips

| Requirement | Answer |
|---|---|
| Record accepted/rejected traffic metadata | **VPC Flow Logs** |
| Find out why A can't reach B without sending traffic | **Reachability Analyzer** |
| Capture full packets for an IDS | **Traffic Mirroring** |
| Is any database reachable from the internet? | **Network Access Analyzer** |
| Query months of flow logs cheaply | Flow logs to **S3** + **Athena** |

- Flow logs are **not real-time**, contain **no payloads**, and skip DNS-resolver and metadata traffic.

Next: [VPC Endpoints and PrivateLink](10-vpc-endpoints.md).
