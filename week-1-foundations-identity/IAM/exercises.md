# IAM Hands-On Exercises

Labs that go with the [IAM study path](README.md). Do each one after reading the matching note. IAM, Organizations and Identity Center are free; the only things that can cost money are the optional EC2 and Cognito labs (use a `t3.micro`/free tier and delete afterwards).

## Ground rules

- **Predict, then test.** Before every command, write down whether it will be allowed or denied and why. A wrong prediction is where the learning happens.
- **Break things on purpose.** Remove one half of a setup and read the `AccessDenied` message. Those errors are the exam scenarios.
- **Always check who you are:** `aws sts get-caller-identity --profile <name>`.
- **Use a sandbox account**, never one with real workloads. Prefix everything with `lab-` so cleanup is easy.
- **Never commit keys** to this repo.

Setup used by the labs:

```bash
export AWS_PAGER=""                       # no pager
aws sts get-caller-identity               # your admin identity
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=lab-iam-$ACCOUNT_ID                # bucket names are global, the account ID keeps it unique
aws s3 mb s3://$BUCKET
echo hello > hello.txt && aws s3 cp hello.txt s3://$BUCKET/reports/hello.txt
```

Difficulty: 🟢 easy · 🟡 medium · 🔴 needs a second account or extra services.

---

## A. Core model

### Lab 1 🟢 Default deny, users and groups ([01-identities](01-identities.md))

Goal: see that a new identity can do nothing, and that groups grant permissions in bulk.

```bash
aws iam create-user --user-name lab-alice
aws iam create-access-key --user-name lab-alice     # save the output as profile "alice"
aws configure --profile alice
aws s3 ls --profile alice                           # ❌ AccessDenied (implicit deny)

aws iam create-group --group-name lab-readers
aws iam add-user-to-group --user-name lab-alice --group-name lab-readers
aws iam attach-group-policy --group-name lab-readers \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws s3 ls --profile alice                           # ✅ works (wait a few seconds: eventual consistency)
```

Questions to answer:
- Why did the first call fail even though Alice exists?
- Look at `aws iam add-user-to-group help` and `aws iam get-group --group-name lab-readers`. Is there any parameter or output that lets a group contain another group? (No: groups hold only users, so there is no nesting.)
- Note that `add-user-to-group` prints nothing on success, and that IAM **paths** (`/team/app/`) are only labels, not hierarchy.
- Remove Alice from the group. How fast does access disappear? (Not instantly: IAM is eventually consistent, so expect a few seconds. Already-issued temporary credentials are not affected by group changes.)

### Lab 2 🟢 Roles, trust policy and temporary credentials ([01-identities](01-identities.md))

Goal: understand that a role has a trust policy (who) and a permissions policy (what), and that assuming it swaps your identity. Note that `assume-role` only *prints* credentials: to use them, export them or create a profile with `role_arn` + `source_profile`.

```bash
cat > trust.json <<EOF
{ "Version":"2012-10-17","Statement":[{
  "Effect":"Allow","Principal":{"AWS":"arn:aws:iam::$ACCOUNT_ID:user/lab-alice"},
  "Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name lab-s3-reader --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name lab-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Works even though Alice has no sts:AssumeRole: the trust policy names her exact ARN (same account):
aws sts assume-role --role-arn arn:aws:iam::$ACCOUNT_ID:role/lab-s3-reader \
  --role-session-name alice-test --profile alice
```

Questions to answer:
- It succeeds without `sts:AssumeRole` on Alice. Why? (Same account + the trust policy names her exact ARN, so the trust policy alone allows it.)
- Now change the trust policy `Principal` to `arn:aws:iam::$ACCOUNT_ID:root` (`aws iam update-assume-role-policy`). The call fails. Add `sts:AssumeRole` on the role ARN to Alice and it works again. What does `:root` in a trust policy mean? (The whole account: it only delegates to that account's IAM policies.)

  Commands (run as admin, not as Alice):

  ```bash
  # trust the whole account instead of Alice's exact ARN
  sed "s#user/lab-alice#root#" trust.json > trust-root.json
  aws iam update-assume-role-policy --role-name lab-s3-reader --policy-document file://trust-root.json

  # then allow Alice to assume the role
  aws iam put-user-policy --user-name lab-alice --policy-name lab-assume-s3-reader --policy-document '{
    "Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"sts:AssumeRole",
    "Resource":"arn:aws:iam::'"$ACCOUNT_ID"':role/lab-s3-reader"}]}'
  ```
- Look at the output: which prefix does the `AccessKeyId` have? Which third value is new?
- With the returned credentials exported, run `aws sts get-caller-identity`. What ARN do you see (`assumed-role/...`)?

Optional 🟡: launch an EC2 instance with an **instance profile**. `lab-s3-reader` cannot be used for this: its trust policy trusts Alice, not `ec2.amazonaws.com`. Create a new role (console: *Create role → AWS service → EC2*, which also creates the instance profile; or CLI):

```bash
cat > trust-ec2.json <<EOF
{ "Version":"2012-10-17","Statement":[{"Effect":"Allow",
  "Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name lab-ec2-s3-reader --assume-role-policy-document file://trust-ec2.json
aws iam attach-role-policy --role-name lab-ec2-s3-reader --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam attach-role-policy --role-name lab-ec2-s3-reader --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore   # for Session Manager
aws iam create-instance-profile --instance-profile-name lab-ec2-s3-reader
aws iam add-role-to-instance-profile --instance-profile-name lab-ec2-s3-reader --role-name lab-ec2-s3-reader
```

Launch the instance with *Advanced details → IAM instance profile → `lab-ec2-s3-reader`*, connect (Session Manager or EC2 Instance Connect) and run:

```bash
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -sH "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
aws s3 ls        # works with no keys on the box
```

### Lab 3 🟢 Writing policies and the classic S3 mistake ([02-policies](02-policies.md))

Goal: get comfortable with `Action`, `Resource` and `Condition`.

1. Create a **customer managed** policy that allows only `s3:GetObject` on `arn:aws:s3:::$BUCKET/reports/*`. Attach it to Alice (remove the group first). Test `aws s3 cp s3://$BUCKET/reports/hello.txt - --profile alice` ✅ and `aws s3 ls s3://$BUCKET --profile alice` ❌.
2. Add `s3:ListBucket` on `arn:aws:s3:::$BUCKET/*`. Does listing work? No: bucket-level actions need the **bucket** ARN without `/*`. Fix it.
3. Add a `Condition` with `"Bool": {"aws:SecureTransport": "true"}`, then try the call with `--endpoint-url http://s3.amazonaws.com`.
4. Compare the three packaging types for the **same** JSON: AWS managed (`ReadOnlyAccess`), customer managed, and inline (`aws iam put-user-policy`). Delete the user afterwards and check which policies are still in `aws iam list-policies --scope Local`.
5. Validate with the console **Policy Simulator** (or `aws iam simulate-principal-policy`) before running real calls.

Questions to answer:
- Why can't an identity policy contain `Principal`? Try it and read the error.
- What does `NotAction` + `Allow` do?
- What is the ARN of an AWS managed policy and why does it have `aws` where the account ID normally goes?

### Lab 4 🟢 Resource-based policy ([02-policies](02-policies.md))

Goal: grant access from the *resource* side.

Add a bucket policy that names `lab-alice` as `Principal` with `s3:GetObject` and detach all of Alice's identity policies. Same-account access now works from the bucket policy alone. Then add an explicit `Deny` for `s3:DeleteObject` and confirm it beats a broad Allow.

### Lab 5 🟢 Permission boundary ([03-permission-boundaries-scps](03-permission-boundaries-scps.md))

Goal: see that a boundary caps permissions without granting any.

```bash
# Boundary that allows only S3
aws iam create-policy --policy-name lab-s3-boundary --policy-document '{
 "Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:*","Resource":"*"}]}'
aws iam put-user-permissions-boundary --user-name lab-alice \
  --permissions-boundary arn:aws:iam::$ACCOUNT_ID:policy/lab-s3-boundary
aws iam attach-user-policy --user-name lab-alice \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

Predict, then run: `aws s3 ls` ✅, `aws ec2 describe-instances` ❌ (admin, but capped), `aws iam list-users` ❌.
Then **remove** `AdministratorAccess` and keep only the boundary: is `aws s3 ls` still allowed? (No, a boundary alone grants nothing.)

### Lab 6 🔴 SCP in a second account ([03-permission-boundaries-scps](03-permission-boundaries-scps.md))

Goal: see an SCP block even an admin and even root, and not touch the management account.

1. Create an Organization and a member account (use an email alias such as `you+lab2@...`).
2. Attach an SCP denying every Region except `eu-west-1` (the JSON is in the note).
3. In the member account run `aws ec2 describe-instances --region us-east-1` as an admin ❌, then in `eu-west-1` ✅.
4. Run the same call from the **management** account in `us-east-1`: not affected.
5. Detach `FullAWSAccess` from the OU. What breaks, and why does that make it an *allow-list*?

### Lab 7 🟢 Policy evaluation drills ([04-policy-evaluation](04-policy-evaluation.md))

Goal: predict allow/deny before you run it.

For each row, write your prediction, then check with `simulate-principal-policy` (add `--resource-policy-input-list` where a resource policy is involved):

| Setup | Predict |
|---|---|
| Identity Allow `s3:*`, bucket Deny `s3:DeleteObject` | |
| Identity Allow `ec2:*`, boundary Allow only `s3:*` | |
| Nothing mentions `sqs:SendMessage` | |
| Bucket policy Allow for account B principal, B's user has no S3 permission | |
| Identity Allow + SCP that does not mention the action | |

Add your own five scenarios. Keep the ones you got wrong as flashcards.

---

## B. Access beyond one account

### Lab 8 🔴 Cross-account role, both sides ([05-cross-account-roles](05-cross-account-roles.md))

Goal: prove both sides must agree.

1. In account **B**, create role `lab-readprod` with a trust policy naming account **A** and a read-only permission policy.
2. In **A**, call `aws sts assume-role` and fail (A's identity has no `sts:AssumeRole`). Add it and succeed.
3. Break the trust policy (change the account ID) and read the error.
4. Add `"Bool": {"aws:MultiFactorAuthPresent": "true"}` to the trust policy and watch the call fail without MFA.
5. Add `sts:ExternalId` and test with and without `--external-id`.
6. Share a bucket in B with A **two ways** (bucket policy vs role). With the bucket policy you keep your own identity; with the role you drop it. Check with `get-caller-identity` each time.
7. Put `aws:PrincipalOrgID` in the trust policy and confirm only members of your Organization can assume it.

Single-account shortcut 🟢: create a role in your own account trusting `...:root` and assume it from `lab-alice`.

### Lab 9 🟡 GitHub Actions to AWS with OIDC, no keys ([06-federation](06-federation.md))

Goal: federation with no stored secrets.

1. Create the OIDC provider for `token.actions.githubusercontent.com`.
2. Create a role with the trust policy from the note, restricting `sub` to `repo:<you>/<repo>:ref:refs/heads/main`.
3. Add a workflow using `aws-actions/configure-aws-credentials` with `role-to-assume` and run `aws sts get-caller-identity`.
4. Run it from another branch or change `sub` to a wrong value: it must fail. This shows why the `sub` condition is the real security control.

### Lab 10 🟡 Cognito: user pool then identity pool ([06-federation](06-federation.md))

Goal: understand authentication vs AWS credentials.

Create a user pool and sign up a test user (`aws cognito-idp admin-create-user`). Create an identity pool linked to it with an authenticated role that can read only `s3://$BUCKET/${cognito-identity.amazonaws.com:sub}/*`. Exchange the JWT for credentials (`get-id` then `get-credentials-for-identity`) and check you can read your own prefix but no one else's.

### Lab 11 🟡 IAM Identity Center ([07-identity-center](07-identity-center.md))

Goal: workforce SSO with no IAM users.

Enable it (needs Organizations), create a user and group, make a permission set (e.g. `ReadOnlyAccess`, 1 h session) and assign it to an account.

```bash
aws configure sso
aws sso login --profile my-sso
aws sts get-caller-identity --profile my-sso   # note the assumed-role/AWSReservedSSO_... ARN
```

Look in IAM → Roles for the `AWSReservedSSO_...` role that Identity Center created for you.

### Lab 12 🟡 ABAC with tags ([08-abac](08-abac.md))

Goal: one policy, many projects.

1. Create two roles `lab-blue` and `lab-red`, tagged `Project=Blue` / `Project=Red`.
2. Tag two EC2 instances (or any taggable resource) the same way.
3. Give both roles **the same** policy allowing `ec2:StartInstances`/`StopInstances` when `aws:ResourceTag/Project` equals `${aws:PrincipalTag/Project}`.
4. Confirm `lab-blue` can stop the Blue instance but not the Red one.
5. Try to let the role retag its own instance and see how that breaks the model, then deny `ec2:CreateTags`/`DeleteTags` to fix it.

---

## C. Securing credentials

### Lab 13 🟢 Root user hardening ([09-root-user](09-root-user.md))

Checklist on a sandbox account:

- [ ] Root MFA enabled (ideally a passkey)
- [ ] No root access keys (check in *Security credentials*)
- [ ] Alternate contacts set
- [ ] EventBridge rule on CloudTrail events with `userIdentity.type = "Root"` that notifies an SNS topic; sign in as root once and confirm the alert
- [ ] Write down five root-only tasks from memory, then check the note

### Lab 14 🟢 MFA enforcement and session tokens ([10-mfa-passwords-credentials](10-mfa-passwords-credentials.md))

1. Add a virtual MFA device to `lab-alice`.
2. Attach a policy that denies everything except IAM self-service when `aws:MultiFactorAuthPresent` is `false` (use `BoolIfExists`).
3. Without MFA `aws s3 ls --profile alice` ❌. Then:

```bash
aws sts get-session-token --serial-number arn:aws:iam::$ACCOUNT_ID:mfa/lab-alice --token-code 123456 --profile alice
```

Export the returned values and retry ✅. Note the `ASIA…` key and the session token.

### Lab 15 🟢 Password policy ([10-mfa-passwords-credentials](10-mfa-passwords-credentials.md))

```bash
aws iam update-account-password-policy --minimum-password-length 14 --require-numbers --max-password-age 90 --password-reuse-prevention 12
aws iam get-account-password-policy
aws iam create-login-profile --user-name lab-alice --password 'short' --password-reset-required   # ❌ violates policy
```

Confirm it does **not** apply to the root user or to access keys.

### Lab 16 🟢 Access-key rotation and leak response ([10-mfa-passwords-credentials](10-mfa-passwords-credentials.md))

1. Create a second key for Alice. Try a third (❌ limit of 2).
2. Rotate with zero downtime: create 2nd → test → `update-access-key --status Inactive` on the old one → test again → `delete-access-key`.
3. Simulate a leak: deactivate the key, then find every call it made in **CloudTrail** (`lookup-events --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIA...`).

---

## D. Operating it well

### Lab 17 🟢 Audit tools ([11-monitoring-auditing](11-monitoring-auditing.md))

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode > report.csv
aws iam generate-service-last-accessed-details --arn arn:aws:iam::$ACCOUNT_ID:user/lab-alice
```

- Read the credential report: which users have no MFA or old keys?
- Open **Access Advisor** for Alice: which services did she actually use?
- Create an **Access Analyzer** (zone of trust: account). Make the bucket public-readable or give it a bucket policy naming another account, and wait for the **external access finding**. Fix it and archive the finding.
- In **CloudTrail → Event history**, find your own `CreateUser`, `AssumeRole` and `AccessDenied` events.

### Lab 18 🟡 Generate a least-privilege policy ([12-least-privilege](12-least-privilege.md))

1. Give `lab-s3-reader` a broad policy and run a few realistic S3 calls.
2. In Access Analyzer use **Generate policy** from CloudTrail activity.
3. Replace the broad policy with the generated one and re-run: the same calls still work, everything else is denied.
4. Add an `aws:RequestedRegion` and an `aws:SourceIp` condition and test from outside the range.

### Lab 19 🟡 JIT access with a short session ([12-least-privilege](12-least-privilege.md))

Set the role's `MaxSessionDuration` to 1 h, assume it with `--duration-seconds 900`, and wait for expiry (`ExpiredToken`). Then add a deny on `aws:TokenIssueTime` ("Revoke active sessions" in the console) and prove already-issued credentials stop working.

---

## E. Consolidation

### Capstone: build a small multi-role setup 🔴

Design and build, then tear down, this scenario from the notes alone:

> Developers may create their own roles but must never exceed an S3-and-DynamoDB limit. A contractor needs temporary read-only access for one day. A SaaS vendor needs audit access to a role in your account. Nobody uses root, all humans sign in through SSO, and every API call is traceable.

You need: a permission boundary + a policy that forces it on `iam:CreateRole`; a role with a short session for the contractor; a cross-account role with External ID for the vendor; Identity Center for the humans; CloudTrail on. Then run Lab 7-style predictions against it.

### Turn the labs into memory

- Make flashcards from every prediction you got wrong, and from the scenario table in [13-exam-tips](13-exam-tips.md).
- Redo three random labs a week later **without** opening the notes.
- Optional: script each lab in Terraform/CDK under `infra/` so you can build and destroy it in one command.

## Cleanup (do this every time)

```bash
# Users
for u in lab-alice; do
  aws iam list-access-keys --user-name $u --query 'AccessKeyMetadata[].AccessKeyId' --output text | xargs -n1 -I{} aws iam delete-access-key --user-name $u --access-key-id {}
  aws iam list-attached-user-policies --user-name $u --query 'AttachedPolicies[].PolicyArn' --output text | xargs -n1 -I{} aws iam detach-user-policy --user-name $u --policy-arn {}
  aws iam list-user-policies --user-name $u --query 'PolicyNames[]' --output text | xargs -n1 -I{} aws iam delete-user-policy --user-name $u --policy-name {}
  aws iam delete-user-permissions-boundary --user-name $u 2>/dev/null
  aws iam remove-user-from-group --user-name $u --group-name lab-readers 2>/dev/null
  aws iam delete-user --user-name $u
done
aws iam detach-group-policy --group-name lab-readers --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-group --group-name lab-readers
# Roles, customer managed policies and the bucket
aws iam detach-role-policy --role-name lab-s3-reader --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name lab-s3-reader
aws iam delete-policy --policy-arn arn:aws:iam::$ACCOUNT_ID:policy/lab-s3-boundary
aws s3 rb s3://$BUCKET --force
```

Also delete: EC2 instances and instance profiles, Cognito pools, the OIDC provider, Access Analyzer, any Identity Center assignments, and the extra Organization account (closing an account has a waiting period). The EventBridge/SNS root alert is free to keep.
