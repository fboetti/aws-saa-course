# AWS CloudHSM

**AWS CloudHSM** is a **managed, dedicated, single-tenant Hardware Security Module (HSM)** in the AWS Cloud. You generate and use your **own encryption keys** on **FIPS 140-2 Level 3** validated hardware. AWS manages the **hardware** (provisioning, patching the device, backups), but **you manage the keys**.

> Exam shortcut: "**dedicated hardware**", "**single-tenant**", "**FIPS 140-2 Level 3**", "**you must manage the keys, AWS has no access**", "**SSL/TLS offload**", "**custom key store for KMS**" -> **CloudHSM**. "**Managed keys, integrated with AWS services, IAM-controlled**" -> **KMS**.

## CloudHSM vs KMS

| | **CloudHSM** | **KMS** |
|---|---|---|
| **Tenancy** | **Single-tenant**, dedicated HSM | **Multi-tenant** |
| **Compliance** | **FIPS 140-2 Level 3** | **FIPS 140-2 Level 3** (default, **HSMs validated**) |
| **Key control** | **You** create and manage keys, **AWS cannot see or recover them** | **AWS manages** the key infrastructure, you manage **policies** |
| **Access control** | **HSM users** (crypto officer, crypto user) created **inside the HSM**, **not IAM** | **IAM** + **key policies** |
| **Integration** | **PKCS#11**, **JCE**, **CNG/KSP** (OpenSSL Dynamic Engine) | **Native** AWS service integration, **CloudTrail** logging |
| **Algorithms** | **Symmetric and asymmetric**, hashing, **custom** | Symmetric, asymmetric, HMAC |
| **Cost** | **Hourly per HSM** (higher) | **Per key + per request** |

## Key points

- **Cluster** of HSMs: add HSMs in **multiple AZs** for **high availability** and **load balancing**. Keys are **replicated automatically** across HSMs in the cluster.
- **AWS has no access** to your keys. If you **lose your credentials**, **AWS cannot recover them**.
- **User management** is **in the HSM** (crypto officer, crypto user, appliance user), **not IAM**. **IAM** only controls **API actions** on the **cluster** (create cluster, add HSM).
- **No native integration** with AWS services for encryption (such as **EBS, S3**): use **KMS** with a **custom key store** backed by CloudHSM.
- **Backups** are **automatic**, encrypted and stored in **S3** (AWS-managed), and can be **copied across Regions**.
- Runs inside **your VPC** (ENI per HSM), so **no public access** by default.
- **Multi-AZ** high availability: **at least 2 HSMs in different AZs** recommended for production.

## Common use cases

- **SSL/TLS offload** for web servers (**NGINX, Apache**): store the **private key** in the HSM.
- **Oracle TDE** (Transparent Data Encryption) and **SQL Server TDE** master key storage.
- **Public Key Infrastructure (PKI)**: private keys for a **certificate authority**.
- **Digital signing** (documents, code signing).
- **KMS custom key store**: KMS keys whose **key material is generated and stored in your CloudHSM cluster**.
- **Regulatory or contractual requirements** for **dedicated, customer-controlled key storage**.

## Exam tips

- **Keys needed in multiple Regions with CloudHSM** -> **one cluster per Region**, using **cross-Region backup** to restore the same keys.
- **Need AWS service integration + control over key material** -> **KMS custom key store** backed by **CloudHSM**.
- **Key control with no AWS access** -> **CloudHSM**. **Simple managed encryption** -> **KMS**.
- **High availability** -> **cluster in at least 2 AZs**.
- **Auditing**: **CloudTrail** logs **cluster-level API calls**, while **key use** inside the HSM is logged to **CloudWatch Logs**.
