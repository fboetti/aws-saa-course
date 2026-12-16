# AWS Certificate Manager (ACM)

> **Week 2 · step 7 of 18.** Needs [KMS](../KMS/README.md) (protects ACM private keys). KMS covers encryption **at rest**; ACM covers encryption **in transit**. Next: [Secrets Manager](../SecretsManager/README.md).

**ACM** provisions, manages and **deploys TLS/SSL certificates** for AWS services. Public certificates are **free** and **renew automatically**.

> Exam shortcut: "**HTTPS / TLS certificate**", "**encrypt in transit**", "**auto-renew certificates**" → **ACM**. Certificate for **CloudFront** → ACM in **us-east-1**.

## Certificate types

| | **Public** | **Private** | **Imported** |
|---|---|---|---|
| Issued by | **Amazon's public CA** (browser-trusted) | **AWS Private CA** (your own CA hierarchy) | A third-party CA |
| Cost | **Free** | Private CA per month + per certificate (expensive) | Free to import |
| Trusted by | Browsers, public clients | Only clients that trust your CA | Depends on issuer |
| **Auto-renewal** | **Yes** | **Yes** | **No**: renew and re-import |
| Use case | Public websites and APIs | Internal services, mTLS, IoT | Existing certs, unsupported CA |

## Domain validation (public certificates)

| Method | Detail |
|---|---|
| **DNS** (recommended) | Add a **CNAME** once; enables hands-off **renewal**. One click in **Route 53** |
| **Email** | Mail to domain contacts; must be approved again at **every renewal** |

- **Wildcards** (`*.example.com`) cover **one level** only: not `a.b.example.com`, not the apex `example.com` (add it as a SAN).
- Multiple names per certificate via **SANs**.

## Where ACM certificates work

| Service | Note |
|---|---|
| **ALB, NLB, CLB** | **TLS termination** at the load balancer; several certs on one listener via **SNI** |
| **CloudFront** | Certificate must be in **us-east-1** |
| **API Gateway** | **Edge-optimized**: us-east-1. **Regional**: same Region |
| Elastic Beanstalk, App Runner, AppSync, Cognito custom domains | Through the integrated service |
| **Nitro Enclaves** | Supported |

- **Not directly on EC2**: ACM public certs' private keys are **non-exportable** (protected by KMS). For EC2: an **ALB in front**, an imported cert, or a paid **exportable** public cert.
- Certificates are **Regional** and can't be copied: request one per Region.
- The load balancer can forward **HTTP** to targets or **re-encrypt** to them.

## Renewal and monitoring

- ACM renews public (and ACM-issued private) certs from **~60 days before expiry**, if they are **in use** and validation still passes.
- **Imported** certs: no renewal. ACM sends **EventBridge** "approaching expiration" events (from **45 days**, configurable) and the CloudWatch metric `DaysToExpiry`; the **Config** rule `acm-certificate-expiration-check` flags them.
- **IAM server certificates** are the legacy store, only for Regions without ACM.

## Commands

```bash
aws acm request-certificate --domain-name example.com \
  --subject-alternative-names "*.example.com" --validation-method DNS
aws acm describe-certificate --certificate-arn $CERT_ARN     # validation CNAME + status
aws acm import-certificate --certificate fileb://cert.pem --private-key fileb://key.pem
aws acm list-certificates
aws acm delete-certificate --certificate-arn $CERT_ARN       # must not be in use
```

## Exam tips

| Requirement | Answer |
|---|---|
| HTTPS on an ALB with no certificate management | **ACM public cert**, DNS validation |
| HTTPS on CloudFront | ACM cert in **us-east-1** |
| Several domains on one HTTPS listener | **SNI** |
| TLS for internal services only | **AWS Private CA** |
| Imported certificate about to expire | **EventBridge / Config** alert, then re-import |
| TLS on a plain EC2 instance | ALB in front, or an imported/exportable cert |

**Practice:** [week 2 exercises, Lab 4](../exercises.md#lab-4--acm-certificates-and-their-renewal-acm).
