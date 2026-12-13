# AWS API Hands-On Exercises

Labs that go with the [API study path](README.md). Do each one after reading the matching note. Run the commands from this folder. Everything here is free except a few S3 requests (pennies at most); delete what you create.

## Ground rules

- **Predict, then test.** Before every command, write down whether it will work and why.
- **Always check who you are:** `aws sts get-caller-identity --profile <name>`.
- **Use a sandbox account** and **never commit keys** to this repo.

Difficulty: 🟢 easy · 🟡 medium.

---

## A. Credentials

### Lab 1 🟢 Access keys and the credential chain ([01-access-keys](01-access-keys.md))

Goal: create a long-term key, see which credential the CLI really uses, and rotate a key with no downtime.

**1. A user with no permissions and an access key** (Lab 2 reuses it)

```bash
aws iam create-user --user-name sts-machine-user
aws iam create-access-key --user-name sts-machine-user --output table
```

The secret access key is shown **only now**. Store the pair in a dedicated profile:

```bash
aws configure --profile sts
```

The user has no policies, so every call is denied — but authentication works:

```bash
aws s3 ls --profile sts                    # AccessDenied: authenticated, not authorized
aws sts get-caller-identity --profile sts  # works: GetCallerIdentity needs no permissions
```

**2. Which credential is the CLI using?**

```bash
aws sts get-caller-identity                              # default chain: your admin
AWS_PROFILE=sts aws sts get-caller-identity              # env var overrides the default profile
aws configure list --profile sts                         # where each value came from (env, file, …)
```

**3. Zero-downtime rotation**

1. `aws iam create-access-key --user-name sts-machine-user` (second key ✅), then once more (❌ limit of 2).
2. Put the new key in profile `sts` (`aws configure --profile sts`) and check `get-caller-identity --profile sts` still works.
3. `aws iam update-access-key --user-name sts-machine-user --access-key-id <old AKIA...> --status Inactive`, then `delete-access-key` for it.
4. `aws iam get-access-key-last-used --access-key-id <new AKIA...>`.

### Lab 2 🟢 Assume a role from the CLI ([02-sts](02-sts.md))

Goal: take the permission-less `sts-machine-user` from Lab 1, let it assume a role that can use S3, and see the difference between long-term (`AKIA…`) and temporary (`ASIA…`) credentials.

Files are in [`exercises/sts-role/`](exercises/sts-role/): [`template.yaml`](exercises/sts-role/template.yaml) (S3 bucket + role `StsRole`), [`deploy-role`](exercises/sts-role/deploy-role) (deploys the stack; `CAPABILITY_NAMED_IAM` because the role has a fixed name), [`policy.json`](exercises/sts-role/policy.json) (inline user policy allowing **only** `sts:AssumeRole` on `StsRole`).

Replace the account ID `719623059777` in `policy.json`, `template.yaml` and the commands below with yours (`aws sts get-caller-identity --query Account --output text`).

#### 1. Create the role

```bash
./exercises/sts-role/deploy-role
```

The stack creates `StsRole` with two policies — the distinction the exam tests:

- **Trust policy** (`AssumeRolePolicyDocument`) — *who may assume the role*. Its principal is `arn:aws:iam::719623059777:root`, which means **the whole account**, not the root user: any identity in the account whose own IAM policy allows `sts:AssumeRole` on this role can assume it.
- **Permissions policy** (`s3-access-policy`) — *what the session may do*: here all actions on S3 resources. Fine for a lab; in real life scope it to the actions you need (least privilege).

#### 2. Allow the user to assume the role, then assume it

Trust policy alone is not enough — the caller needs permission too:

```bash
aws iam put-user-policy \
  --user-name sts-machine-user \
  --policy-name StsAssumePolicy \
  --policy-document file://exercises/sts-role/policy.json

aws sts assume-role \
  --role-arn arn:aws:iam::719623059777:role/StsRole \
  --role-session-name s3-sts-fun \
  --profile sts
```

The output contains `AccessKeyId` (`ASIA…`), `SecretAccessKey`, `SessionToken` and `Expiration` (1 hour by default). Put them in `~/.aws/credentials` under a new profile — **all three values**, the session token is mandatory:

```ini
[assumed]
aws_access_key_id = ASIA...
aws_secret_access_key = ...
aws_session_token = ...
```

```bash
aws sts get-caller-identity --profile assumed   # arn:aws:sts::…:assumed-role/StsRole/s3-sts-fun
aws s3 ls --profile assumed                     # now allowed
```

The ARN shows the **role name and the session name** — this is what CloudTrail records, and why `--role-session-name` matters for auditing.

**Shortcut** instead of copying credentials by hand: let the CLI assume the role (and refresh it) for you in `~/.aws/config`:

```ini
[profile assumed]
role_arn = arn:aws:iam::719623059777:role/StsRole
source_profile = sts
```

#### 3. Clean up

```bash
# Empty the bucket first if you uploaded anything, then delete the stack (bucket + role)
aws cloudformation delete-stack --stack-name sts-aws-saa-course

# Remove the user: inline policy, access keys, then the user
aws iam delete-user-policy --user-name sts-machine-user --policy-name StsAssumePolicy
aws iam list-access-keys --user-name sts-machine-user
aws iam delete-access-key --user-name sts-machine-user --access-key-id AKIA...
aws iam delete-user --user-name sts-machine-user
```

Temporary credentials cannot be "deleted", but they are useless once the role is gone: permissions are evaluated on every request against the role's current policies. To cut off live sessions *without* deleting the role, use **Revoke active sessions** on the role in the IAM console (it adds a deny for tokens issued before now).

Extra: assume the role again with `--duration-seconds 43200` (❌ above the role's default 1 h `MaxSessionDuration`), and with `--policy` (a session policy allowing only `s3:ListAllMyBuckets`) to watch the session shrink.

---

## B. Making the request

### Lab 3 🟢 Presigned URLs ([03-sigv4](03-sigv4.md))

Goal: see a presigned URL act as a bearer token and die with its signer.

```bash
BUCKET=lab-api-$(aws sts get-caller-identity --query Account --output text)
aws s3 mb s3://$BUCKET && echo hello > hello.txt && aws s3 cp hello.txt s3://$BUCKET/
curl -s https://$BUCKET.s3.amazonaws.com/hello.txt | head -3      # ❌ AccessDenied: unsigned
URL=$(aws s3 presign s3://$BUCKET/hello.txt --expires-in 60)
curl -s "$URL"                                                    # ✅ hello
echo "$URL" | tr '&?' '\n\n' | grep X-Amz                         # credential scope, expiry, signature
sleep 65; curl -s "$URL" | head -3                                # ❌ Request has expired
curl -s "$(aws s3 presign s3://$BUCKET/hello.txt --expires-in 700000)" | head -3   # ❌ S3 rejects: over 7 days
```

Bonus: presign with the `assumed` profile from Lab 2 using `--expires-in 86400`, and note it stops working when the 1 h session ends.

### Lab 4 🟢 Retry modes ([04-exponential-backoff](04-exponential-backoff.md))

Goal: see where the CLI decides to retry, and that it does not retry client errors.

```bash
aws configure get retry_mode; aws configure get max_attempts    # empty = CLI v2 default (standard, 3)
AWS_RETRY_MODE=standard AWS_MAX_ATTEMPTS=5 \
  aws s3api get-object --bucket $BUCKET --key missing.txt out.txt --debug 2>&1 | grep -i retry
# 404 NoSuchKey → "No retry needed": a client error is final
```

Point a call at an endpoint that does not answer to see real retries (connection errors are retryable):

```bash
AWS_MAX_ATTEMPTS=3 aws sts get-caller-identity --endpoint-url https://10.255.255.1 \
  --cli-connect-timeout 2 --debug 2>&1 | grep -iE 'retry|sleeping'
```

Count the attempts and the growing waits between them, then set `retry_mode = adaptive` in a profile in `~/.aws/config` and read how it differs in [04-exponential-backoff](04-exponential-backoff.md#you-usually-dont-implement-it-yourself).

---

## Cleanup

```bash
aws s3 rb s3://$BUCKET --force
rm -f hello.txt out.txt
```

Plus the Lab 2 cleanup above (stack, user, keys).
