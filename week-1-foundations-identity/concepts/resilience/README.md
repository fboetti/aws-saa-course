# Resilience patterns with Regions and AZs

How the building blocks from [Regions](../regions/README.md) and
[Availability Zones](../availability-zones/README.md) combine into designs the SAA exam
asks about.

## RPO and RTO

Two numbers that define a disaster recovery (DR) requirement.

| Term | Full name | Question it answers | Measured |
|---|---|---|---|
| **RPO** | Recovery **Point** Objective | How much **data** can I afford to lose? | Backwards from the disaster to the last good copy of the data |
| **RTO** | Recovery **Time** Objective | How long can the system be **down**? | Forwards from the disaster until service is restored |

```text
  last backup /          DISASTER            service
  replica                   │                restored
      │◄──────  RPO  ──────►│◄──────  RTO  ──────►│
 ─────●─────────────────────✕─────────────────────●────────► time
   data lost = everything written in this gap      downtime = this gap
```

Example: backups every hour means **RPO = 1 hour** (up to 1 hour of data lost). If it takes
4 hours to rebuild and bring the app back, **RTO = 4 hours**.

**Smaller is better, and costs more.** Lower RPO/RTO means more replication and more
standing infrastructure.

| Strategy | RPO | RTO | Cost |
|---|---|---|---|
| **Backup and restore** | Hours | Hours (24h+) | $ |
| **Pilot light** (data replicated, core resources off) | Minutes | Tens of minutes to hours | $$ |
| **Warm standby** (scaled-down copy running) | Seconds to minutes | Minutes | $$$ |
| **Multi-site active-active** | Near zero | Near zero | $$$$ |

What drives each number:
- **RPO** is set by **how often data is copied**: backup frequency, replication lag
  (synchronous = ~0, asynchronous = seconds or more).
- **RTO** is set by **how fast you can bring the stack back**: pre-provisioned or not,
  automated or manual failover, DNS TTL.

Exam tips:
- "Can lose **no data**" → low RPO → synchronous replication (Multi-AZ RDS, Aurora, DynamoDB Global Tables).
- "Must be back in **minutes**" → low RTO → warm standby or active-active, automated failover.
- "**Cheapest**, can tolerate hours" → backup and restore.
- RPO and RTO are **independent**: you can have a tight RPO with a loose RTO, and vice versa.

## Picking the right scope

| Requirement wording                                        | Scope        | Example tools |
|------------------------------------------------------------|--------------|---------------|
| Survive a data centre / AZ failure                         | Multi-AZ     | ALB + EC2 in 2 AZs, RDS Multi-AZ, Auto Scaling across AZ subnets |
| Survive a whole region failure                             | Multi-region | Route 53 health checks + failover, S3 CRR, DynamoDB Global Tables |
| Low latency for global users                               | Global edge  | CloudFront, Global Accelerator, Route 53 latency routing |
| Data must not leave a country / EU                         | Single region| Choose an `eu-*` region, block replication elsewhere |
| RPO in seconds/minutes, RTO in minutes                     | Pilot light / warm standby across regions | Snapshot copy, replicated database |
| RPO/RTO near zero                                          | Active-active multi-region | Global Tables, Route 53 weighted/latency routing |

## Multi-AZ blueprint (the everyday answer)

```text
                 Route 53
                    │
                    ▼
            ┌── Load balancer (regional, nodes in each AZ) ──┐
            │                     │                           │
      ┌─────▼─────┐         ┌─────▼─────┐              ┌──────▼────┐
      │  AZ a     │         │  AZ b     │              │  AZ c     │
      │  EC2/ASG  │         │  EC2/ASG  │              │  EC2/ASG  │
      │  RDS      │◄─sync──►│  RDS      │              │           │
      │  primary  │  standby│  standby  │              │           │
      └───────────┘         └───────────┘              └───────────┘
```

Deployment steps in Terraform / CDK terms:

1. Create **one subnet per AZ** (or use existing ones).
2. Put the Auto Scaling group's `vpc_zone_identifier` across those subnets.
3. Attach **all** subnets to the load balancer's target group / ALB.
4. Enable **RDS Multi-AZ** (or Aurora, which replicates across three AZs by design).
5. Store static state in **S3 / EFS / DynamoDB** so instances stay stateless.

## Multi-region blueprint (disaster recovery)

- **Backup and restore:** snapshots copied to a second region; cheapest, longest RTO.
- **Pilot light:** data continuously replicated, but compute is switched off (or minimal)
  until a failover.
- **Warm standby:** a scaled-down copy of the stack running in the second region; failover
  by scaling up and shifting traffic.
- **Active-active:** Route 53 latency or weighted routing to both regions, data replicated
  with DynamoDB Global Tables / S3 cross-region replication; lowest RTO, highest cost.

## Global services that tie it together

- **Route 53** - health checks and routing policies (latency, failover, weighted) decide
  which region users hit.
- **CloudFront** - caches at edge locations, origin can be a region or S3.
- **Global Accelerator** - anycast IP routing to the closest healthy region.
- **AWS Organizations** - separate accounts per environment/region when isolation matters.

## Exam decision flow

1. Does it need to survive an **AZ** failure? → multi-AZ (near-zero extra cost for most
   designs, and the exam expects it).
2. Does it need to survive a **region** failure? → multi-region + Route 53 failover.
3. Does it need **low latency worldwide**? → CloudFront / Global Accelerator / latency
   routing.
4. Does data have to **stay in one place**? → single region, no cross-region replication.

Related reading: [Regions](../regions/README.md) ·
[Availability Zones](../availability-zones/README.md)
