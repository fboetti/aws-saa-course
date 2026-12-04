# AWS ACM (Certificate Manager)

**AWS Certificate Manager (ACM)** provisions, manages and **deploys TLS/SSL certificates** for use with AWS services and internal resources. Public certificates are **free** and **renew automatically**.

> Exam shortcut: "**HTTPS / TLS certificate**" / "**encrypt in transit**" / "**auto-renew certificates**" -> **ACM**. "Certificate on **CloudFront**" -> ACM in **us-east-1**.

## Certificate types

| | **Public certificate** | **Private certificate** | **Imported certificate** |
|---|---|---|---|
| Issued by | **Amazon's public CA** (trusted by browsers) | **AWS Private CA** (your own CA hierarchy) | **Third-party CA** (you bring it) |
| Cost | **Free** | Pay for the **Private CA** and per certificate (very expensive!!) | Free to import |
| Trusted by | Browsers, public clients | Only clients that **trust your private CA** (internal apps, services) | Depends on the issuer |
| **Auto-renewal** | **Yes** | **Yes** (ACM-issued, integrated service) | **No**, you renew and re-import. ACM sends **expiry events** |
| Use case | Public websites and APIs | Internal microservices, VPN, IoT | Existing certificates, unsupported CA |

## Domain validation (public certificates)

| Method | Detail |
|---|---|
| **DNS validation** (recommended) | Add a **CNAME** record to your domain. **One-time**, enables **automatic renewal**. One click if the domain is in **Route 53** |
| **Email validation** | Email sent to domain contacts (WHOIS, `admin@`, `hostmaster@`...). Must approve again at **renewal** |

- Supports **wildcard** certificates (`*.example.com`) and **multiple names** (SAN).
- Wildcard covers **one level** only (`*.example.com` does **not** cover `a.b.example.com` nor the apex `example.com`).
- Certificate is issued only after domain validation succeeds (DNS validation must stay in place for renewal).

## Where you can use ACM certificates

| Integrated service | Note |
|---|---|
| **Elastic Load Balancing** (ALB, NLB, Classic) | **TLS termination** at the load balancer, multiple certs via **SNI** |
| **CloudFront** | Certificate must be in **us-east-1** (N. Virginia) |
| **API Gateway** | **Edge-optimized** endpoint: cert in **us-east-1**. **Regional** endpoint: cert in the **same Region** |
| **Elastic Beanstalk**, **CloudFormation**, **App Runner**, **AppSync** custom domains | Via the integrated load balancer / distribution |
| **Nitro Enclaves** | Exportable ACM certs |

- **Cannot** be installed directly on **EC2** instances (public ACM certs are not exportable). For EC2 use an **imported cert**, an **ALB** in front, or an **exportable public cert** (paid).
- Certificates are **Regional**: you need **one per Region**. They **cannot be copied** across Regions.
- Private keys of ACM-managed certs **never leave** ACM (non-exportable), protected by **KMS**.

## Renewal

- ACM **renews automatically** public certificates (and private ones issued by ACM) starting **~60 days before expiry**, if still **in use** and validation still passes.
- **DNS validation**: renewal is hands-off as long as the **CNAME** remains.
- **Imported** certificates: **no** auto-renewal. ACM publishes events to **EventBridge** ("ACM Certificate Approaching Expiration", starts **45 days** before by default, configurable) and metrics to **CloudWatch** (`DaysToExpiry`).
- **AWS Config** rule `acm-certificate-expiration-check` flags certificates close to expiry.

## Monitoring

- **EventBridge**: expiry, renewal and status events -> SNS, Lambda, etc.
- **CloudTrail**: logs ACM API calls.
- **Config**: certificate expiration and other compliance rules.

## AWS Private CA (related)

- Managed **private certificate authority**: root and subordinate CAs, issue **private** certificates.
- Use for **internal TLS**, **mutual TLS**, code signing, IoT devices.
- Billed **monthly per CA** + per certificate issued.

## CLI commands

```bash
# Request a public certificate with DNS validation
aws acm request-certificate --domain-name example.com \
  --subject-alternative-names "*.example.com" --validation-method DNS

# Show validation CNAME and status
aws acm describe-certificate --certificate-arn <arn>

# List certificates
aws acm list-certificates

# Import a third-party certificate
aws acm import-certificate --certificate fileb://cert.pem \
  --private-key fileb://key.pem --certificate-chain fileb://chain.pem

# Delete (must not be in use)
aws acm delete-certificate --certificate-arn <arn>
```

## ACM vs similar services

| | **ACM** | **IAM server certificates** | **Secrets Manager** | **KMS** |
|---|---|---|---|---|
| Purpose | **TLS certificates**, auto-renew | Legacy cert store | Secrets (passwords, keys) | Encryption **keys** |
| Use when | Almost always | Only in **Regions where ACM is unsupported** | Store credentials | Encrypt data at rest |
| Renewal | **Automatic** | Manual | Rotation of secrets | Key rotation |

## Quick reference (exam)

- **Public ACM certs are free** and **auto-renew** (DNS or email validated). **DNS validation** is preferred.
- ACM certs are **Regional**. **CloudFront** and **edge-optimized API Gateway** need the cert in **us-east-1**.
- Supported on **ELB, CloudFront, API Gateway**, **not directly on EC2**.
- **Imported certs** do **not** auto-renew: use **EventBridge / Config** to alert on expiry.
- **Private** internal certs -> **AWS Private CA**.
- **Wildcard** `*.example.com` covers one subdomain level, not the apex.
- ELB terminates TLS with the ACM cert and can forward **HTTP** or re-encrypt to targets. Multiple domains on one listener -> **SNI**.
- Certificates **cannot be moved** between Regions: request/import a new one in each Region.
