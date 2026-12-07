# AWS KMS (Key Management Service)

**AWS KMS** is a **managed service to create and control cryptographic keys** used to encrypt your data. It is integrated with almost every AWS service and with **IAM** (authorization) and **CloudTrail** (every key use is logged).

**AWS KMS** is a **multi-tenant HSM (Hardware Security Module)**.

> Exam shortcut: "**encrypt data at rest**" / "**manage encryption keys**" / "**audit key usage**" / "**rotate keys automatically**" -> **KMS**. "**Dedicated single-tenant HSM, you manage the keys**" -> **CloudHSM**.

## Core concepts

- **KMS key** (formerly *Customer Master Key, CMK*): logical key that never leaves KMS **unencrypted**. Holds key material, metadata, state.
- KMS keys are **Regional** (a key lives in one Region, ARN contains the Region).
- Each KMS key has a **key policy** (resource-based, **required**) and can be used with IAM policies and **grants**.
- Direct `Encrypt` / `Decrypt` calls work on payloads up to **4 KB** only. For larger data use **envelope encryption**.
- Keys have an **alias** (`alias/my-key`) so apps do not hardcode key IDs.

## Key types

| Type | Description |
|---|---|
| **Symmetric** (default) | **AES-256-GCM**, single key for encrypt and decrypt, **key material never leaves KMS**. Used by all integrated AWS services |
| **Asymmetric** | **RSA** or **ECC** key pair. Public key downloadable, private key never leaves KMS. Encrypt/decrypt or **sign/verify**. For use **outside AWS** by users who cannot call KMS |
| **HMAC** | Generate and verify **HMAC** MACs |

## Key ownership

| | **AWS owned keys** | **AWS managed keys** | **Customer managed keys** |
|---|---|---|---|
| Visible in your account | No | Yes (`aws/<service>`, e.g. `aws/s3`) | Yes |
| Created by | AWS | AWS, on first use by a service | **You** |
| Rotation | AWS decides | **Automatic, every 1 year** (not changeable) | Optional auto-rotation (configurable, default 1 year) or manual |
| Key policy | Not accessible | Read-only, managed by AWS | **Full control** |
| Cross-account use | No | No | **Yes** |
| Cost | Free | Free (pay per API call) | **$1/month** per key + per API call |
| CloudTrail logs | No | Yes | Yes |

> Need **cross-account sharing**, custom key policy, disabling, or deleting the key -> **customer managed key**.

## Key material origin

| Origin | Detail |
|---|---|
| **KMS** (default) | KMS generates the key material |
| **External (BYOK)** | You **import** your own key material. You are responsible for rotation (manual only) and availability. Can set an expiry |
| **AWS CloudHSM** (custom key store) | Key material generated and stored in **your CloudHSM cluster** |
| **External key store (XKS)** | Key material stays in an **HSM outside AWS**, KMS proxies the calls |

## Envelope encryption

KMS only encrypts small payloads directly, so large data uses **envelope encryption**:

1. Call **`GenerateDataKey`** -> KMS returns a **plaintext data key** and the same key **encrypted** under the KMS key.
2. Encrypt the data **locally** with the plaintext data key, then **discard** it from memory.
3. Store the **encrypted data key** next to the encrypted data.
4. To read: call **`Decrypt`** on the encrypted data key, then decrypt the data locally.

- Benefits: no 4 KB limit, less network traffic, only the small data key travels to KMS.
- The **AWS Encryption SDK** implements this pattern for you.
- `GenerateDataKeyWithoutPlaintext` returns only the encrypted data key (for later use).

## Key policies and access control

- **Key policy is the primary access control**. Unlike most AWS resources, **IAM policies alone are not enough**: the key policy must allow the account (default key policy delegates to IAM with `"Principal": {"AWS": "arn:aws:iam::<account>:root"}`) or grant access directly.
- Access = **key policy** (+ **IAM policy** if the key policy enables it) (+ **grants**).
- **Grants**: temporary, programmatic delegation of permissions to a principal (used by services such as EBS, RDS to use your key).
- **Key administrators vs key users**: separate who can **manage** the key from who can **use** it for crypto operations.
- **Condition keys**: `kms:ViaService` (limit use to a given service, e.g. `ec2.us-east-1.amazonaws.com`), `kms:EncryptionContext:*`, `kms:CallerAccount`.

### Cross-account access

1. In the **key's account**: key policy allows the **other account** (or its principals).
2. In the **other account**: IAM policy allows the principal to call the KMS actions on the key ARN.

> Cross-account use requires a **customer managed key** (AWS managed keys cannot be shared).

### Encryption context

- Optional **key-value pairs** of non-secret data bound to the ciphertext as **additional authenticated data (AAD)**.
- The **same context** must be supplied on decrypt, otherwise it fails.
- Appears in **CloudTrail** logs, useful for auditing and for policy conditions.

## Key rotation

| Key | Rotation |
|---|---|
| **AWS managed** | Automatic, every **1 year**, cannot be disabled |
| **Customer managed** (KMS origin) | Optional automatic (**90 to 2560 days**, default 365). **Same key ID/ARN**, old key material kept to decrypt old data |
| **Imported key material / custom key store** | **No** automatic rotation, rotate **manually** by creating a new key and **repointing the alias** |
| **Asymmetric / HMAC** | No automatic rotation |

- Rotation is **transparent**: no need to re-encrypt data or change the application.
- Manual rotation = new KMS key (new key ID) + **update the alias**.

## Key lifecycle and deletion

- **Disable** a key: temporary, reversible, cannot be used for crypto operations.
- **Schedule deletion**: mandatory **waiting period 7 to 30 days** (default 30). During the wait the key is **unusable** and deletion can be **cancelled**.
- Deleting a key makes all data encrypted with it **permanently unrecoverable**.
- Alternative to deletion: **disable** the key. Set a **CloudWatch alarm** on use of a pending-deletion key (via CloudTrail).

## Multi-Region keys

- Set of **KMS keys in different Regions** with the **same key ID and key material** (prefix `mrk-`).
- One **primary** and **replica** keys, rotation of the primary is propagated.
- Use cases: **disaster recovery**, **global DynamoDB tables**, **Aurora Global Database**, client-side encryption in one Region and decryption in another **without cross-Region call**.
- Each replica is **managed independently** (own key policy), **not** a global service.

> Normal KMS keys: ciphertext **cannot** be decrypted in another Region. To copy encrypted snapshots across Regions, the data is **re-encrypted** with a key of the destination Region.

## Encrypted snapshot sharing (classic exam scenario)

- **EBS / RDS snapshot encrypted with the default AWS managed key** -> **cannot be shared**.
- To share an encrypted snapshot with another account: encrypt it with a **customer managed key**, then **share the snapshot AND grant the other account access to the key**.
- **Copy an encrypted snapshot to another Region**: re-encrypted with a KMS key in the destination Region.
- **Encrypt an unencrypted snapshot/DB**: **copy** the snapshot and enable encryption on the copy, then restore.

## Integrations

| Service | How KMS is used |
|---|---|
| **S3** | **SSE-KMS** (per-object data key, audit via CloudTrail). **S3 Bucket Keys** reduce KMS request cost up to **99%** |
| **EBS** | Volume and snapshot encryption (`aws/ebs` or CMK). Transparent, same latency |
| **RDS / Aurora** | Encryption at rest incl. snapshots, replicas, backups. **Set at creation time** |
| **DynamoDB** | Always encrypted at rest (AWS owned, AWS managed or customer managed key) |
| **Lambda** | Encrypt **environment variables** |
| **Secrets Manager / SSM Parameter Store** | Encrypt secrets and `SecureString` parameters |
| **CloudTrail** | Encrypt log files (SSE-KMS) |
| **EFS, Redshift, SQS, SNS, Kinesis, ECR, ...** | Encryption at rest with KMS |

## AWS CLI main commands

```bash
# Create a symmetric key and an alias
aws kms create-key --description "app key"
aws kms create-alias --alias-name alias/my-key --target-key-id <key-id>

# List / inspect
aws kms list-keys
aws kms list-aliases
aws kms describe-key --key-id alias/my-key

# Encrypt / decrypt (max 4 KB, ciphertext is base64 in the CLI)
aws kms encrypt --key-id alias/my-key --plaintext fileb://secret.txt \
  --query CiphertextBlob --output text | base64 --decode > secret.enc
aws kms decrypt --ciphertext-blob fileb://secret.enc \
  --query Plaintext --output text | base64 --decode

# Envelope encryption: data key (plaintext + encrypted copy)
aws kms generate-data-key --key-id alias/my-key --key-spec AES_256
aws kms generate-data-key-without-plaintext --key-id alias/my-key --key-spec AES_256

# Re-encrypt under another key without exposing plaintext
aws kms re-encrypt --ciphertext-blob fileb://secret.enc --destination-key-id alias/other-key

# Rotation
aws kms enable-key-rotation --key-id <key-id>
aws kms get-key-rotation-status --key-id <key-id>

# Key policy and grants
aws kms get-key-policy --key-id <key-id> --policy-name default
aws kms put-key-policy --key-id <key-id> --policy-name default --policy file://policy.json
aws kms create-grant --key-id <key-id> --grantee-principal <arn> --operations Decrypt

# Lifecycle
aws kms disable-key --key-id <key-id>
aws kms enable-key --key-id <key-id>
aws kms schedule-key-deletion --key-id <key-id> --pending-window-in-days 7
aws kms cancel-key-deletion --key-id <key-id>

# Multi-Region key replica
aws kms replicate-key --key-id <mrk-id> --replica-region eu-west-1
```

- `encrypt` / `decrypt` / `generate-data-key` are the **data-plane** calls, the rest manage the key.
- `decrypt` of symmetric ciphertext does **not** need `--key-id` (the key is embedded in the ciphertext).
- Use `fileb://` for binary input, and `--encryption-context k=v` on encrypt and decrypt when used.

## Quotas and throttling

- KMS API calls are **throttled** per Region (shared request quota, varies by operation and Region, e.g. 5,500 to 30,000 req/s for cryptographic operations).
- `ThrottlingException` -> use **exponential backoff**, request a quota increase, or reduce calls with **S3 Bucket Keys** / **data key caching**.
- Since all S3 SSE-KMS requests hit KMS, **high-throughput S3** workloads can be throttled.

## Monitoring and auditing

- **CloudTrail** logs **every** KMS API call (who, when, which key, encryption context).
- **CloudWatch** metrics and alarms, **EventBridge** events (rotation, import expiry, deletion scheduled).
- **AWS Config** rules to check that key rotation is enabled.

## KMS vs similar services

| | **KMS** | **CloudHSM** | **Secrets Manager** | **ACM** |
|---|---|---|---|---|
| Purpose | Manage encryption **keys** | **Dedicated HSM** hardware | Store and rotate **secrets** (passwords, API keys) | **TLS certificates** |
| Tenancy | Multi-tenant (FIPS 140-3 L3 HSMs managed by AWS) | **Single-tenant**, FIPS 140-2 **L3** | Managed | Managed |
| Key control | AWS manages hardware, you manage key policy | **You** manage keys, AWS manages hardware | Uses **KMS** to encrypt secrets | Public cert free |
| IAM integration | **Yes** | No (own users, credentials) | Yes | Yes |

## Quick reference (exam)

- Symmetric KMS key material **never leaves KMS** unencrypted. Max **4 KB** direct encrypt -> **envelope encryption** with `GenerateDataKey`.
- KMS keys are **Regional**. Multi-Region keys have the **same key ID** (`mrk-`) in several Regions.
- **Cross-account** -> **customer managed key** + key policy on the owner side + IAM policy on the other side.
- **AWS managed key** (`aws/xxx`): free, auto-rotated every year, **cannot be shared** or have its policy edited.
- **Imported key material** -> **manual rotation** only (new key + **alias** update).
- Deletion: **7 to 30 days** waiting period. Safer option: **disable**.
- **Key policy** is mandatory and the primary access control.
- Share encrypted EBS/RDS snapshot: **customer managed key** + share **snapshot and key**.
- Audit "who used the key" -> **CloudTrail**.
- Reduce S3 SSE-KMS cost and throttling -> **S3 Bucket Keys**.
- Need **single-tenant HSM**, keys fully under your control -> **CloudHSM** (not KMS).
