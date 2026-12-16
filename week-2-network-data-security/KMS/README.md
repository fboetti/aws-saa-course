# AWS KMS (Key Management Service)

> **Week 2 · step 5 of 18.** Needs [IAM policies and evaluation](../../week-1-foundations-identity/IAM/04-policy-evaluation.md) (key policies are resource-based policies) and [cross-account roles](../../week-1-foundations-identity/IAM/05-cross-account-roles.md). Almost every later service encrypts with KMS. Next: [CloudHSM](../CloudHSM/README.md).

**AWS KMS** is a **managed service to create and control encryption keys**. It runs on AWS-managed, multi-tenant **FIPS-validated HSMs**, integrates with almost every AWS service, uses **IAM + key policies** for authorization and logs every key use in **CloudTrail**.

> Exam shortcut: "**encrypt data at rest**", "**manage encryption keys**", "**audit key usage**", "**rotate keys automatically**" → **KMS**. "**Dedicated single-tenant HSM, you control the keys**" → **CloudHSM**.

## Core concepts

- **KMS key** (formerly *CMK*): a logical key whose material **never leaves KMS unencrypted**. Holds key material, metadata and state.
- **Regional**: a key lives in one Region (its ARN contains the Region).
- Every key has a **key policy** (required) and may also be used through IAM policies and **grants**.
- Direct `Encrypt`/`Decrypt` handles **up to 4 KB**; larger data uses **envelope encryption**.
- **Aliases** (`alias/my-key`) keep key IDs out of application code.

## Key types and ownership

| Type | Description |
|---|---|
| **Symmetric** (default) | **AES-256-GCM**, one key for encrypt and decrypt, never leaves KMS. Used by all integrated services |
| **Asymmetric** | **RSA** or **ECC** pair. Public key downloadable; encrypt/decrypt or **sign/verify** for users outside AWS who can't call KMS |
| **HMAC** | Generate and verify MACs |

| | **AWS owned keys** | **AWS managed keys** | **Customer managed keys** |
|---|---|---|---|
| Visible in your account | No | Yes (`aws/s3`, `aws/ebs`…) | Yes |
| Created by | AWS | AWS, on first use by a service | **You** |
| Rotation | AWS decides | **Automatic, yearly** (fixed) | Optional automatic or manual |
| Key policy | Not accessible | Read-only | **Full control** |
| Cross-account use | No | **No** | **Yes** |
| Cost | Free | Free (API calls billed) | **1 USD/month** per key + API calls |

> Need **cross-account sharing**, a custom key policy, disabling or deleting the key → **customer managed key**.

### Where the key material comes from

| Origin | Detail |
|---|---|
| **KMS** (default) | KMS generates it |
| **External (BYOK)** | You **import** it: manual rotation only, you handle availability, optional expiry |
| **CloudHSM custom key store** | Generated and stored in **your CloudHSM cluster** ([step 6](../CloudHSM/README.md)) |
| **External key store (XKS)** | Stays in an **HSM outside AWS**; KMS proxies the calls |

## Envelope encryption

1. **`GenerateDataKey`** → a **plaintext data key** + the same key **encrypted** under the KMS key.
2. Encrypt the data **locally** with the plaintext key, then discard it from memory.
3. Store the **encrypted data key** next to the encrypted data.
4. To read: **`Decrypt`** the data key, then decrypt the data locally.

No 4 KB limit, little network traffic, only the small key travels. The **AWS Encryption SDK** does this for you; S3, EBS and the other services do it internally.

## Access control

- **The key policy is the primary control.** Unlike most resources, IAM policies alone are not enough: the key policy must allow the account (the default policy delegates to IAM with `"Principal": {"AWS": "arn:aws:iam::<account>:root"}`) or the principal directly.
- Access = **key policy** (+ **IAM policy** if the key policy delegates) (+ **grants**).
- **Grants**: temporary, programmatic delegation, used by services such as EBS and RDS to use your key.
- Separate **key administrators** (manage) from **key users** (crypto operations).
- Conditions: `kms:ViaService` (only through e.g. `s3.eu-west-1.amazonaws.com`), `kms:EncryptionContext:*`, `kms:CallerAccount`.

**Cross-account** (same two-sided rule as [cross-account roles](../../week-1-foundations-identity/IAM/05-cross-account-roles.md)): the **key policy** in the owner account allows the other account, **and** an **IAM policy** in the other account allows its principal to use the key ARN. Only with a **customer managed key**.

**Encryption context**: optional non-secret key-value pairs bound to the ciphertext (additional authenticated data). The same context must be supplied to decrypt; it appears in CloudTrail and can be used in policy conditions.

## Rotation

| Key | Rotation |
|---|---|
| **AWS managed** | Automatic, yearly, can't be disabled |
| **Customer managed** (KMS origin) | Optional automatic, **90–2560 days** (default 365). **Same key ID/ARN**; old material kept to decrypt old data |
| **Imported material / custom key stores** | **Manual only**: new key + **repoint the alias** |
| **Asymmetric / HMAC** | No automatic rotation |

Automatic rotation is transparent: no re-encryption, no application change.

## Lifecycle and deletion

- **Disable**: temporary, reversible.
- **Schedule deletion**: waiting period **7–30 days** (default 30); the key is unusable and deletion can be **cancelled**. After deletion, data encrypted with it is **unrecoverable**.
- Safer alternative: disable, and alarm (CloudTrail → CloudWatch) on any attempt to use a key pending deletion.

## Multi-Region keys and cross-Region data

- **Multi-Region keys** (`mrk-` prefix): keys in several Regions with the **same key ID and material**; one primary and replicas, each with its own key policy. For DR, **DynamoDB global tables**, **Aurora Global Database**, encrypting in one Region and decrypting in another without a cross-Region call.
- A normal key's ciphertext **can't** be decrypted in another Region: copying an encrypted snapshot across Regions **re-encrypts** it with a key of the destination Region.

## Encrypted snapshots (classic scenario)

- Snapshot encrypted with the **AWS managed key** → **can't be shared**.
- To share: re-encrypt with a **customer managed key**, then share **the snapshot and the key**.
- Encrypt an unencrypted volume/DB: **copy** the snapshot with encryption enabled, then restore from the copy.

## Integrations

| Service | How KMS is used |
|---|---|
| **S3** | **SSE-KMS** (per-object data key, CloudTrail audit). **S3 Bucket Keys** cut KMS requests up to **99%** |
| **EBS** | Volume and snapshot encryption, transparent |
| **RDS / Aurora** | At rest incl. snapshots, replicas, backups; **set at creation** |
| **DynamoDB** | Always encrypted (AWS owned, AWS managed or customer managed key) |
| **Lambda** | Environment variables |
| **Secrets Manager / Parameter Store** | Secrets and `SecureString` parameters ([step 8](../SecretsManager/README.md)) |
| **CloudTrail** | Log files (SSE-KMS) ([step 9](../CloudTrail/README.md)) |
| **EFS, Redshift, SQS, SNS, Kinesis, ECR…** | Encryption at rest |

## Quotas and monitoring

- Crypto API calls are **throttled** per Region (5,500–30,000+ req/s depending on Region/operation). `ThrottlingException` → **exponential backoff** ([week 1](../../week-1-foundations-identity/API/04-exponential-backoff.md)), quota increase, **S3 Bucket Keys** or data-key caching. High-throughput S3 with SSE-KMS is the usual victim.
- **CloudTrail** logs **every** KMS call (who, when, key, encryption context); **EventBridge** events for rotation, import expiry and scheduled deletion; **Config** rules check rotation.

## Commands

```bash
# Key + alias
KEY_ID=$(aws kms create-key --description "lab key" --query KeyMetadata.KeyId --output text)
aws kms create-alias --alias-name alias/lab-key --target-key-id $KEY_ID

# Encrypt / decrypt (max 4 KB; decrypt of symmetric ciphertext needs no --key-id)
aws kms encrypt --key-id alias/lab-key --plaintext fileb://secret.txt --encryption-context app=lab \
  --query CiphertextBlob --output text | base64 --decode > secret.enc
aws kms decrypt --ciphertext-blob fileb://secret.enc --encryption-context app=lab \
  --query Plaintext --output text | base64 --decode

# Envelope encryption: plaintext + encrypted data key
aws kms generate-data-key --key-id alias/lab-key --key-spec AES_256

# Rotation, policy, grants, lifecycle
aws kms enable-key-rotation --key-id $KEY_ID
aws kms get-key-policy --key-id $KEY_ID --policy-name default
aws kms create-grant --key-id $KEY_ID --grantee-principal <role-arn> --operations Decrypt
aws kms schedule-key-deletion --key-id $KEY_ID --pending-window-in-days 7
aws kms cancel-key-deletion --key-id $KEY_ID
```

## Exam tips

| Requirement | Answer |
|---|---|
| Encrypt data larger than 4 KB with KMS | **Envelope encryption** (`GenerateDataKey`) |
| Share an encrypted snapshot with another account | **Customer managed key**; share snapshot **and** key |
| Use a key from another account | Key policy (owner) **+** IAM policy (caller) |
| Rotate imported key material | **Manual**: new key + alias update |
| Who used this key, when? | **CloudTrail** |
| Reduce SSE-KMS cost / throttling on S3 | **S3 Bucket Keys** |
| Decrypt in another Region without a cross-Region call | **Multi-Region key** |
| Key deleted by mistake 3 days ago | **Cancel deletion** (7–30 day window) |
| Single-tenant HSM, AWS can't access keys | **CloudHSM** |

**Practice:** [week 2 exercises, Lab 3](../exercises.md#lab-3--kms-keys-envelope-encryption-and-key-policies-kms).
