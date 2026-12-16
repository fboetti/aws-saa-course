# AWS CloudHSM

> **Week 2 · step 6 of 18.** Needs [KMS](../KMS/README.md): CloudHSM is best understood as "KMS without the shared, AWS-managed part". Next: [ACM](../ACM/README.md).

**AWS CloudHSM** gives you **dedicated, single-tenant Hardware Security Modules** (**FIPS 140-2 Level 3**) inside **your VPC**. AWS manages the **hardware** (provisioning, device patching, backups); **you manage the keys and the HSM users**, and AWS cannot see or recover them.

> Exam shortcut: "**dedicated hardware**", "**single-tenant**", "**you manage the keys, AWS has no access**", "**SSL/TLS offload**", "**Oracle TDE**", "**custom key store for KMS**" → **CloudHSM**. "Managed keys integrated with AWS services, IAM-controlled" → **KMS**.

## CloudHSM vs KMS

This is the canonical comparison of the two.

| | **CloudHSM** | **KMS** |
|---|---|---|
| Tenancy | **Single-tenant**, dedicated HSMs | **Multi-tenant** |
| Validation | FIPS 140-2 **Level 3** | FIPS-validated HSMs (Level 3) |
| Key control | **You** create and manage keys; **AWS can't see or recover them** | AWS runs the key infrastructure; you manage **policies** |
| Access control | **HSM users** (crypto officer, crypto user) inside the HSM, **not IAM**. IAM only controls cluster API actions | **IAM + key policies** |
| Interfaces | **PKCS#11, JCE, CNG/KSP**, OpenSSL engine | AWS API, native service integration |
| Algorithms | Symmetric, asymmetric, hashing, more custom options | Symmetric, asymmetric, HMAC |
| AWS service integration (S3, EBS…) | **None directly**: use a **KMS custom key store** | **Native** |
| Logging | CloudTrail for cluster API calls; **key use** to CloudWatch Logs | **CloudTrail** for every key use |
| Cost | **Per HSM per hour** (high) | Per key + per request |

## Key points

- A **cluster** of HSMs across **multiple AZs** (at least **2** for production): keys replicate automatically, requests load-balance.
- Lose your HSM credentials and **AWS cannot recover** them.
- **Backups** are automatic, encrypted, stored in AWS-managed S3, and can be **copied to other Regions**. Keys in several Regions = **one cluster per Region**, restored from a cross-Region backup.
- Each HSM has an **ENI** in your subnets: no public access.

## Use cases

- **SSL/TLS offload** for NGINX/Apache: the private key stays in the HSM.
- **Oracle TDE** and **SQL Server TDE** master keys.
- **PKI**: private keys of a certificate authority; document and code signing.
- **KMS custom key store**: KMS keys whose material lives in your cluster, giving AWS service integration **and** dedicated hardware.
- Regulatory or contractual demands for **customer-controlled, dedicated** key storage.

## Exam tips

| Requirement | Answer |
|---|---|
| Keys on dedicated hardware, AWS must not have access | **CloudHSM** |
| S3/EBS encryption but key material in my own HSM | **KMS custom key store** backed by CloudHSM |
| High availability | Cluster in **at least 2 AZs** |
| Same keys in another Region | Second cluster, **cross-Region backup** restore |
| Who used a key inside the HSM | **CloudWatch Logs** (CloudTrail only sees cluster API calls) |

**Practice:** [week 2 exercises, Lab 3](../exercises.md#lab-3--kms-keys-envelope-encryption-and-key-policies-kms) (question on custom key stores).
