# AWS SAA-C03 — 8-week plan mapped to this repo

Exam: **50 scored + 15 unscored** questions, pass **720/1000**. Domains: **Security 30%**, **Resilience 26%**, **High performance 24%**, **Cost 20%**.
~8-10 h/week. At the end of each week do **20-30 practice questions** and log the wrong answers.

Service folders are grouped by week (`week-1-…` to `week-7-…`, plus `extra-out-of-scope/`). Week 8 is revision only, so it has no folder.
A service that spans weeks stays in the first week that introduces it. For example, all of `VPC/` sits in week 2, but its endpoints, peering, transit-gateway, sharing and lattice notes (steps 10–14) are studied in week 6. 🆕 = added to fill a gap.

## Week 1 — Foundations & identity (D1 · 1.1)
| Topic | Notes |
|---|---|
| Regions, AZs, shared responsibility | [concepts](week-1-foundations-identity/concepts/README.md), [regions](week-1-foundations-identity/concepts/regions/README.md), [availability-zones](week-1-foundations-identity/concepts/availability-zones/README.md) |
| IAM: users, groups, roles, policies, MFA | [IAM](week-1-foundations-identity/IAM/README.md), [policies](week-1-foundations-identity/IAM/02-policies.md), [policy-evaluation](week-1-foundations-identity/IAM/04-policy-evaluation.md), [mfa](week-1-foundations-identity/IAM/10-mfa-passwords-credentials.md), [root-user](week-1-foundations-identity/IAM/09-root-user.md), [exam-tips](week-1-foundations-identity/IAM/13-exam-tips.md) |
| STS, cross-account, federation, Identity Center | [API/sts](week-1-foundations-identity/API/02-sts.md), [cross-account-roles](week-1-foundations-identity/IAM/05-cross-account-roles.md), [federation](week-1-foundations-identity/IAM/06-federation.md), [identity-center](week-1-foundations-identity/IAM/07-identity-center.md) |
| Multi-account | 🆕 [Organizations](week-1-foundations-identity/Organizations/README.md), [SCPs](week-1-foundations-identity/IAM/03-permission-boundaries-scps.md) |
| API basics | [API](week-1-foundations-identity/API/README.md), [access-keys](week-1-foundations-identity/API/01-access-keys.md), [sigv4](week-1-foundations-identity/API/03-sigv4.md), [exponential-backoff](week-1-foundations-identity/API/04-exponential-backoff.md), [exam-tips](week-1-foundations-identity/API/05-exam-tips.md), [exercises](week-1-foundations-identity/API/exercises.md) |
| Labs | 1 secure account, 2 least-privilege policy, 3 cross-account STS, 4 Organizations + SCP |

## Week 2 — Network & data security (D1 · 1.2, 1.3)
Start from the [week 2 study path](week-2-network-data-security/README.md): it orders the services below and compares the security services in one table.

| Topic | Notes |
|---|---|
| VPC build: CIDR, subnets, route tables, IGW/NAT, IPs | [VPC](week-2-network-data-security/VPC/README.md) steps [1](week-2-network-data-security/VPC/01-addressing-subnets.md), [2](week-2-network-data-security/VPC/02-route-tables.md), [3](week-2-network-data-security/VPC/03-internet-access.md), [4](week-2-network-data-security/VPC/04-ip-addresses-eni-eip.md), [5](week-2-network-data-security/VPC/05-default-vpc.md) |
| SG & NACL, admin access, troubleshooting | [security-groups](week-2-network-data-security/VPC/06-security-groups.md), [nacls](week-2-network-data-security/VPC/07-nacls.md), [admin-access](week-2-network-data-security/VPC/08-admin-access.md), [monitoring](week-2-network-data-security/VPC/09-monitoring-troubleshooting.md) |
| Hybrid connectivity | [VPN](week-2-network-data-security/VPC/15-vpn.md), [Direct Connect](week-2-network-data-security/VPC/16-direct-connect.md), [VPC exam tips](week-2-network-data-security/VPC/17-exam-tips.md) |
| Edge protection | 🆕 [WAF](week-2-network-data-security/WAF/README.md), [Shield](week-2-network-data-security/Shield/README.md), [FirewallManager](week-2-network-data-security/FirewallManager/README.md) |
| Encryption & secrets | [KMS](week-2-network-data-security/KMS/README.md), [CloudHSM](week-2-network-data-security/CloudHSM/README.md), [ACM](week-2-network-data-security/ACM/README.md), [SecretsManager](week-2-network-data-security/SecretsManager/README.md) |
| Logging & threat detection | [CloudTrail](week-2-network-data-security/CloudTrail/README.md), [GuardDuty](week-2-network-data-security/GuardDuty/README.md), [Inspector](week-2-network-data-security/Inspector/README.md), [Macie](week-2-network-data-security/Macie/README.md), [Detective](week-2-network-data-security/Detective/README.md), [SecurityHub](week-2-network-data-security/SecurityHub/README.md) |
| Compliance | [Artifact](week-2-network-data-security/Artifact/README.md), [AuditManager](week-2-network-data-security/AuditManager/README.md) |
| Auth for apps | [Cognito](week-2-network-data-security/Cognito/README.md), [DirectoryService](week-2-network-data-security/DirectoryService/README.md) |
| Labs | 5 VPC: [VPC exercises](week-2-network-data-security/VPC/exercises.md) · 6 KMS + ACM, 7 Secrets Manager, 8 CloudTrail/GuardDuty/Macie: [week 2 exercises](week-2-network-data-security/exercises.md) |

## Week 3 — Storage & databases (D3 · 3.1, 3.3; D2)
| Topic | Notes |
|---|---|
| S3 (classes, lifecycle, replication, security) | [S3](week-3-storage-databases/S3/README.md), [storage-classes](week-3-storage-databases/S3/storage-classes.md), [lifecycle](week-3-storage-databases/S3/lifecycle.md), [replication](week-3-storage-databases/S3/replication.md), [security](week-3-storage-databases/S3/security.md), [encryption](week-3-storage-databases/S3/encryption) |
| Block / file | [EC2 storage](week-4-compute-decoupling/EC2/storage.md), [EBS & EFS](week-4-compute-decoupling/EC2/ebs-efs.md), 🆕 [FSx](week-3-storage-databases/FSx/README.md) |
| Relational | [RDS](week-3-storage-databases/RDS/README.md) (read replicas, Multi-AZ, RDS Proxy), [Aurora](week-3-storage-databases/Aurora/README.md) |
| NoSQL & others | [DynamoDB](week-3-storage-databases/DynamoDB/README.md), [DocumentDB](week-3-storage-databases/DocumentDB/README.md), [Keyspaces](week-3-storage-databases/Keyspaces/README.md), [Neptune](week-3-storage-databases/Neptune/README.md), [MemoryDB](week-3-storage-databases/MemoryDB/README.md), [QLDB](week-3-storage-databases/QLDB%20(discontinued)/README.md) |
| Caching | [ElastiCache](week-3-storage-databases/ElastiCache/README.md) |
| Analytics DBs | [Redshift](week-3-storage-databases/Redshift/README.md), [OpenSearch](week-3-storage-databases/OpenSearch/README.md) |
| Labs | 14 RDS + ElastiCache, 18 S3 lifecycle |

## Week 4 — Compute & decoupled architectures (D2 · 2.1; D3 · 3.2)
| Topic | Notes |
|---|---|
| EC2 | [EC2](week-4-compute-decoupling/EC2/README.md), [instance-types](week-4-compute-decoupling/EC2/instance-types.md), [AMIs](week-4-compute-decoupling/EC2/amis.md), [lifecycle](week-4-compute-decoupling/EC2/lifecycle.md), [user-data](week-4-compute-decoupling/EC2/user-data-metadata.md), [security](week-4-compute-decoupling/EC2/security.md) |
| Scaling | [auto-scaling-groups](week-4-compute-decoupling/EC2/auto-scaling-groups.md), [application-auto-scaling](week-4-compute-decoupling/EC2/application-auto-scaling.md), [scaling-load-balancing](week-4-compute-decoupling/EC2/scaling-load-balancing.md) |
| Serverless compute | [Lambda](week-4-compute-decoupling/Lambda/README.md), [Batch](week-4-compute-decoupling/Batch/README.md), [ElasticBeanstalk](week-4-compute-decoupling/ElasticBeanstalk/README.md) |
| Containers | [ECS](week-4-compute-decoupling/ECS/README.md), [EKS](week-4-compute-decoupling/EKS/README.md), [ECR](week-4-compute-decoupling/ECR/README.md) |
| Messaging & orchestration | [SQS](week-4-compute-decoupling/SQS/README.md), [SNS](week-4-compute-decoupling/SNS/README.md), [EventBridge](week-4-compute-decoupling/EventBridge/README.md), [StepFunctions](week-4-compute-decoupling/StepFunctions/README.md), [AmazonMQ](week-4-compute-decoupling/AmazonMQ/README.md) |
| APIs | [APIGateway](week-4-compute-decoupling/APIGateway/README.md), [AppSync](week-4-compute-decoupling/AppSync/README.md), [Amplify](week-4-compute-decoupling/Amplify/README.md) |
| IaC | 🆕 [CloudFormation](week-4-compute-decoupling/CloudFormation/README.md), [ServiceCatalog](week-4-compute-decoupling/ServiceCatalog/README.md) |
| Labs | 9 ALB+ASG, 10 SQS/SNS, 11 serverless API, 17 ECS Fargate |

## Week 5 — High availability & DR (D2 · 2.2)
| Topic | Notes |
|---|---|
| Resilience concepts, RPO/RTO, DR strategies | [concepts/resilience](week-1-foundations-identity/concepts/resilience/README.md) |
| DNS & routing policies | [Route53](week-5-high-availability-dr/Route53/README.md) |
| Load balancing | [elastic-load-balancing](week-4-compute-decoupling/EC2/elastic-load-balancing.md) (ALB/NLB/GWLB) |
| Backup & monitoring | [Backup](week-5-high-availability-dr/Backup/README.md), [CloudWatch](week-5-high-availability-dr/CloudWatch/README.md), [Health](week-5-high-availability-dr/Health/README.md) |
| Labs | 12 Route 53 failover + cross-Region RDS backup |

## Week 6 — Advanced networking & data pipelines (D3 · 3.4, 3.5)
| Topic | Notes |
|---|---|
| Edge & acceleration | [CloudFront](week-6-advanced-networking-data/CloudFront/README.md), [GlobalAccelerator](week-6-advanced-networking-data/GlobalAccelerator/README.md) |
| VPC connectivity | [vpc-endpoints](week-2-network-data-security/VPC/10-vpc-endpoints.md) (PrivateLink), [vpc-peering](week-2-network-data-security/VPC/11-vpc-peering.md), [transit-gateway](week-2-network-data-security/VPC/12-transit-gateway.md), [vpc-sharing](week-2-network-data-security/VPC/13-vpc-sharing.md), [vpc-lattice](week-2-network-data-security/VPC/14-vpc-lattice.md) (includes the connectivity comparison), [elastic-ip](week-2-network-data-security/VPC/04-ip-addresses-eni-eip.md) |
| Streaming & ETL | [Kinesis](week-6-advanced-networking-data/Kinesis/README.md), [MSK](week-6-advanced-networking-data/MSK/README.md), [Glue](week-6-advanced-networking-data/Glue/README.md), [Athena](week-6-advanced-networking-data/Athena/README.md), [DataLake](week-6-advanced-networking-data/DataLake/README.md) (Lake Formation) |
| Data transfer / migration | [DataSync](week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/DataSync/README.md), [DMS](week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/DMS/README.md), [SnowFamily](week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/SnowFamily/README.md), [TransferFamily](week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/TransferFamily/README.md), [AppFlow](week-6-advanced-networking-data/DataTransfer%20(services%20aggregator)/AppFlow/README.md), [StorageGateway](week-6-advanced-networking-data/StorageGateway/README.md), [MigrationHub](week-6-advanced-networking-data/MigrationHub/README.md) |
| Labs | 13 S3 + CloudFront OAC, 15 endpoints + peering, 16 Firehose→S3→Glue→Athena |

## Week 7 — Cost optimization & Well-Architected (D4)
| Topic | Notes |
|---|---|
| Cost tools & pricing models | 🆕 [CostManagement](week-7-cost-well-architected/CostManagement/README.md), [purchasing-options](week-4-compute-decoupling/EC2/purchasing-options.md), [ComputeOptimizer](week-7-cost-well-architected/ComputeOptimizer/README.md) |
| Storage tiering | [S3 storage classes](week-3-storage-databases/S3/storage-classes.md), [lifecycle](week-3-storage-databases/S3/lifecycle.md) |
| Network cost | NAT gateway, endpoints, data transfer: [CostManagement](week-7-cost-well-architected/CostManagement/README.md) |
| Well-Architected (6 pillars) | 🆕 [WellArchitected](week-7-cost-well-architected/WellArchitected/README.md) |
| Labs | 18 lifecycle/tiering, 19 Budgets + Cost Explorer + tags, 20 Pricing Calculator |

## Week 8 — Full mock exams & weak spots
- 2-3 **timed** practice exams (130 min / 65 questions); review every wrong answer.
- Compare commonly confused services:
  - ALB vs NLB vs GWLB · SQS vs SNS vs EventBridge · Kinesis Streams vs Firehose vs MSK
  - SG vs NACL · Gateway vs Interface endpoint · Peering vs Transit Gateway vs PrivateLink
  - EBS vs EFS vs FSx vs S3 · RDS Multi-AZ vs Read Replica · Secrets Manager vs Parameter Store
  - KMS vs CloudHSM · WAF vs Shield vs Firewall Manager · CloudFront vs Global Accelerator
- Per-service cheat sheets: [EC2/exam-tips](week-4-compute-decoupling/EC2/exam-tips.md), [IAM/exam-tips](week-1-foundations-identity/IAM/13-exam-tips.md), [VPC/exam-tips](week-2-network-data-security/VPC/17-exam-tips.md), [week 2 confused pairs](week-2-network-data-security/README.md#commonly-confused-pairs-week-2).

## Out-of-exam / extra reading (not in the weekly plan)
[AIDevTools](extra-out-of-scope/AIDevTools%20(services%20aggregator)/README.md), [MachineLearning](extra-out-of-scope/MachineLearning/README.md), [MediaConvert](extra-out-of-scope/MediaConvert/README.md), [ElasticTranscoder](extra-out-of-scope/ElasticTranscoder%20(discontinued)/README.md), [DeviceFarm](extra-out-of-scope/DeviceFarm/README.md), [Lambda labs](week-4-compute-decoupling/Lambda/basic/README.md).

## Lab safety
NAT gateway, ALB and RDS cost money while running. Define labs with CloudFormation/Terraform/CDK and **destroy** them afterwards; keep a Budget alert enabled.
