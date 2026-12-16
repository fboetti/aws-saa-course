# Week 2 Hands-On Exercises (security services)

Labs for stages B–F of the [week 2 study path](README.md). VPC labs (stage A) are in [VPC/exercises.md](VPC/exercises.md). Do each lab after reading the linked note.

Costs: most services have a **free trial** (GuardDuty, Macie, Inspector, Detective, Security Hub: 15–30 days) and KMS, Secrets Manager and CloudTrail cost cents at lab scale. Labs marked 💰 create things billed by the hour (ALB, Config, customer managed keys at 1 USD/month): finish them in one sitting and run the cleanup at the end. **Disable the detection services** when you are done, or the trials turn into bills.

## Ground rules

- **Predict, then test**, as in the week 1 labs. Write down which call will fail and why.
- **Sandbox account only**; tag or prefix everything `lab-`.
- **Never put real personal data** in a bucket: use the generated test data below.
- Setup used by the labs:

```bash
export AWS_PAGER="" AWS_REGION=eu-north-1 AWS_DEFAULT_REGION=eu-north-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=lab-sec-$ACCOUNT_ID
aws s3 mb s3://$BUCKET
```

Difficulty: 🟢 easy · 🟡 medium · 🔴 needs Organizations or a second account · 💰 billed while running.

---

## B. Edge protection

### Lab 1 💰 WAF web ACL in front of an ALB ([WAF](WAF/README.md))

Goal: see L7 filtering that SGs and NACLs can't do. Needs an ALB with any target (reuse the VPC from [VPC Lab 3](VPC/exercises.md) and one instance serving HTTP).

1. Create a Regional Web ACL with default action **Allow** and three rules:
   - AWS managed **Core rule set** (`AWSManagedRulesCommonRuleSet`) in **Count** mode first;
   - a **rate-based** rule: block an IP above 100 requests / 5 minutes;
   - a **geo match** rule blocking one country that is not yours.
2. Associate it with the ALB: `aws wafv2 associate-web-acl --web-acl-arn <acl> --resource-arn <alb>`.
3. Send an XSS-looking request: `curl "http://<alb-dns>/?q=<script>alert(1)</script>"`. With the rule in Count mode it passes: find it in **sampled requests**. Switch the rule to Block and retry (403).
4. Trigger the rate rule: `for i in $(seq 300); do curl -s -o /dev/null -w "%{http_code}\n" http://<alb-dns>/; done | sort | uniq -c`.
5. Questions: why can't you attach this Web ACL to an NLB? What would you use to block one IP *inside* the VPC instead?

### Lab 2 🟢 Shield and Firewall Manager on paper ([Shield](Shield/README.md), [Firewall Manager](FirewallManager/README.md))

1. Check your Shield status without subscribing: `aws shield get-subscription-state` (expect `INACTIVE`: Standard is on anyway).
2. Draw a DDoS-resilient design for a public web app: Route 53 → CloudFront (+ WAF) → ALB in public subnets → ASG in private subnets. Mark where Shield Standard, Shield Advanced and WAF act, and what hides the origin.
3. 🔴 If you have an Organization: list what Firewall Manager needs before the first policy (admin account, Config in every account/Region). Write the policy you would create to remove `0.0.0.0/0` on port 22 from every SG in a `Workloads` OU. Which policy type is it? (Security group **content audit** with auto-remediation.)

---

## C. Data protection

### Lab 3 🟢 KMS: keys, envelope encryption and key policies ([KMS](KMS/README.md))

Goal: use a customer managed key directly, then the way services use it.

```bash
KEY_ID=$(aws kms create-key --description "lab key" --query KeyMetadata.KeyId --output text)
aws kms create-alias --alias-name alias/lab-key --target-key-id $KEY_ID
echo "top secret" > secret.txt
```

1. **Direct encryption with a context** (commands in [KMS → Commands](KMS/README.md#commands)). Decrypt without `--encryption-context`: what happens? Try encrypting a 5 KB file: what error?
2. **Envelope encryption by hand**:

   ```bash
   aws kms generate-data-key --key-id alias/lab-key --key-spec AES_256 > dk.json
   jq -r .Plaintext dk.json | base64 -d > dk.bin                  # plaintext data key
   jq -r .CiphertextBlob dk.json | base64 -d > dk.enc             # encrypted data key, keep it
   head -c 5000000 /dev/urandom > big.bin
   openssl enc -aes-256-cbc -pbkdf2 -in big.bin -out big.bin.enc -pass file:dk.bin
   rm dk.bin                                                      # discard the plaintext key
   # later: recover the key from KMS and decrypt locally
   aws kms decrypt --ciphertext-blob fileb://dk.enc --query Plaintext --output text | base64 -d > dk.bin
   openssl enc -d -aes-256-cbc -pbkdf2 -in big.bin.enc -out big.out -pass file:dk.bin && cmp big.bin big.out && echo OK
   ```

   Which part ever left your machine? (Only the small encrypted data key.)
3. **Key policy beats IAM**: create user `lab-kms` with an IAM policy allowing `kms:Decrypt` on `*`. Read the key's default policy (`get-key-policy`): does it delegate to IAM (`:root` principal)? It does, so decrypt works. Now replace the policy with one that names only your admin role, and retry as `lab-kms` ❌. Restore the default policy afterwards (keep the admin statement or you lock yourself out).
4. **S3 SSE-KMS with a Bucket Key**: `aws s3api put-bucket-encryption --bucket $BUCKET --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"alias/lab-key"},"BucketKeyEnabled":true}]}'`. Upload a file and check `aws s3api head-object` for `SSEKMSKeyId`.
5. **Rotation and deletion**: `enable-key-rotation`, `get-key-rotation-status`. `schedule-key-deletion --pending-window-in-days 7`, try to decrypt (❌ `KMSInvalidStateException`), then `cancel-key-deletion` and `enable-key`.
6. Questions: why couldn't you share an EBS snapshot encrypted with `aws/ebs`? What would a CloudHSM custom key store change in step 3?

### Lab 4 🟢 ACM: certificates and their renewal ([ACM](ACM/README.md))

1. Request a public certificate for a domain you own with DNS validation; if it's in Route 53, create the CNAME from the console in one click. No domain? Request one for `lab.example.com` anyway, look at `describe-certificate` (`PENDING_VALIDATION`, the CNAME to add) and delete it.
2. Import a self-signed certificate:

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=lab.internal" -keyout key.pem -out cert.pem
   aws acm import-certificate --certificate fileb://cert.pem --private-key fileb://key.pem
   ```

   What does `describe-certificate` say under `RenewalEligibility`? Why?
3. Create an EventBridge rule for `ACM Certificate Approaching Expiration` that targets an SNS topic (see Lab 6 for SNS).
4. 💰 Optional: add an HTTPS listener with the public cert to the Lab 1 ALB. Which Region would the cert need for CloudFront?

### Lab 5 🟢 Secrets Manager and a Lambda that reads the secret ([Secrets Manager](SecretsManager/README.md))

1. Create `lab/db/credentials` and read it (commands in the note). Update it with `put-secret-value` and run `list-secret-version-ids`: where are `AWSCURRENT` and `AWSPREVIOUS` now?
2. Create a Lambda that reads the secret at runtime:

   ```bash
   cat > app.py <<'EOF'
   import boto3, json
   sm = boto3.client("secretsmanager")
   def handler(event, context):
       s = json.loads(sm.get_secret_value(SecretId="lab/db/credentials")["SecretString"])
       return {"user": s["username"], "password_length": len(s["password"])}
   EOF
   zip fn.zip app.py
   aws iam create-role --role-name lab-secret-reader --assume-role-policy-document \
     '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
   aws iam attach-role-policy --role-name lab-secret-reader \
     --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
   sleep 10
   aws lambda create-function --function-name lab-secret-reader --runtime python3.12 --handler app.handler \
     --zip-file fileb://fn.zip --role arn:aws:iam::$ACCOUNT_ID:role/lab-secret-reader
   aws lambda invoke --function-name lab-secret-reader out.json; cat out.json
   ```

   It fails with `AccessDenied`. Add an inline policy allowing `secretsmanager:GetSecretValue` on the secret's ARN only, and invoke again ✅.
3. Recreate the secret encrypted with `alias/lab-key` from Lab 3 (`--kms-key-id`). The Lambda fails again: which extra permission does the role need? (`kms:Decrypt` on that key.)
4. Delete the secret with a 7-day window, then restore it.
5. Thought question: the Lambda runs in a private subnet with no NAT. What do you add? ([VPC step 10](VPC/10-vpc-endpoints.md).)
6. 💰 Optional: create a small RDS instance with `--manage-master-user-password` and look at the secret RDS creates and rotates.

---

## D. Logging, detection and response

### Lab 6 🟢 CloudTrail: trail, integrity and an alert on an API call ([CloudTrail](CloudTrail/README.md))

1. **Event history, free**: who created the `lab-kms` user in Lab 3? `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=CreateUser`. Read `userIdentity` and `sourceIPAddress`.
2. **A trail**: create a bucket `lab-trail-$ACCOUNT_ID` with the bucket policy CloudTrail needs (the console's *Create trail* wizard writes it for you), then create a multi-Region trail with `--enable-log-file-validation` and start logging.
3. **An alert**: when anyone opens a security group to the world, send an email.

   ```bash
   TOPIC=$(aws sns create-topic --name lab-alerts --query TopicArn --output text)
   aws sns subscribe --topic-arn $TOPIC --protocol email --notification-endpoint <your-email>   # confirm the mail
   aws events put-rule --name lab-sg-opened --event-pattern '{
     "source":["aws.ec2"],"detail-type":["AWS API Call via CloudTrail"],
     "detail":{"eventName":["AuthorizeSecurityGroupIngress"]}}'
   aws events put-targets --rule lab-sg-opened --targets Id=1,Arn=$TOPIC
   ```

   Give EventBridge permission to publish (topic access policy allowing `events.amazonaws.com`, or create the target from the console, which adds it). Add an inbound rule to any lab SG and wait for the mail.
4. Refine the pattern so it fires only for `0.0.0.0/0`. Test it with `aws events test-event-pattern` against a sample event before changing the rule.
5. After an hour: `aws cloudtrail validate-logs --trail-arn <arn> --start-time <1h ago>`. Delete one log object in the bucket and validate again.
6. Questions: why did step 3 work without data events? Which events would a `PutObject` alert need?

### Lab 7 🟢 GuardDuty findings and an automated alert ([GuardDuty](GuardDuty/README.md))

1. Enable GuardDuty and generate sample findings (`create-detector`, `create-sample-findings`).
2. Browse them in the console; pick one EC2, one IAM and one S3 finding and explain the type name (`ThreatPurpose:ResourceType/ThreatFamily`).
3. Route **High** findings to the Lab 6 SNS topic with an EventBridge rule:

   ```json
   {"source":["aws.guardduty"],"detail-type":["GuardDuty Finding"],"detail":{"severity":[{"numeric":[">=",7]}]}}
   ```

   Re-run `create-sample-findings` and check your mail.
4. Create a **suppression rule** for one sample finding type and confirm it stops appearing.
5. Questions: you never enabled Flow Logs or DNS logging; where does GuardDuty get them? Which Lambda action would you take for `CryptoCurrency:EC2/BitcoinTool.B`?

### Lab 8 🟡 Inspector and Macie: find what is wrong before an attacker does ([Inspector](Inspector/README.md), [Macie](Macie/README.md))

**Inspector**

1. `aws inspector2 enable --resource-types ECR`.
2. Push an old image with known CVEs to a private ECR repo:

   ```bash
   aws ecr create-repository --repository-name lab-old-image
   aws ecr get-login-password | docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
   docker pull python:3.6-slim && docker tag python:3.6-slim $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/lab-old-image:3.6
   docker push $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/lab-old-image:3.6
   ```

3. After a few minutes, list Critical findings. For one CVE note the CVSS score, the Inspector score and the **fixed version**. Why can they differ?

**Macie**

1. Upload fake sensitive data (test card numbers and a fake AWS key from the AWS docs, no real data):

   ```bash
   cat > customers.csv <<'EOF'
   name,email,card
   Jane Test,jane@example.com,4111111111111111
   John Test,john@example.com,5555555555554444
   EOF
   echo "aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY" > config.txt
   echo "employee EMP-123456 on leave" > hr.txt
   aws s3 cp customers.csv s3://$BUCKET/data/ && aws s3 cp config.txt s3://$BUCKET/data/ && aws s3 cp hr.txt s3://$BUCKET/data/
   ```

2. Enable Macie, create the custom identifier `EMP-[0-9]{6}`, run a one-time job on `$BUCKET` including it.
3. Read the findings: which file produced which type? The bucket uses SSE-KMS with `alias/lab-key` from Lab 3: did Macie read it? If not, what must the key policy allow?
4. Turn off Block Public Access on a scratch bucket (don't add any public policy) and look for the **policy finding**.

### Lab 9 💰 Security Hub as the single pane, and Detective ([Security Hub](SecurityHub/README.md), [Detective](Detective/README.md))

Security Hub checks need **AWS Config** (billed per configuration item recorded): run this lab in one day, then turn both off.

1. Enable Config (console *1-click setup*), then `aws securityhub enable-security-hub --enable-default-standards`.
2. After the first checks run (can take hours), open the **FSBP** standard: list three failed controls on your lab resources and fix one (e.g. enable KMS key rotation, block public access on the scratch bucket). Watch the score change.
3. Confirm the GuardDuty sample findings and the Inspector/Macie findings from Labs 7–8 appear, normalized. Filter by product name.
4. Create an **automation rule** that sets workflow status `SUPPRESSED` for one sample finding type.
5. Detective (needs GuardDuty running **48 hours**): enable it, open a GuardDuty sample finding and use *Investigate in Detective*. Which entities can you pivot to?

---

## E. Compliance

### Lab 10 🟢 Artifact and Audit Manager: whose compliance? ([Artifact](Artifact/README.md), [Audit Manager](AuditManager/README.md))

1. In the console, open **Artifact → Reports** and download the **SOC 2** (or ISO 27001) report. What did you have to accept first?
2. Look at **Artifact → Agreements**: what is the BAA for, and at which scopes can you accept it?
3. List Audit Manager's prebuilt frameworks (`list-assessment-frameworks --framework-type Standard`) and open the controls of one (PCI DSS or CIS). For three controls, name the evidence source (CloudTrail, Config, Security Hub, manual).
4. Write one sentence each: what does Artifact prove, what does Audit Manager prove, what does Config tell you?

---

## F. Identity for applications

### Lab 11 🟢 Cognito user pool, tokens and a trigger ([Cognito](Cognito/README.md))

1. Create the user pool, app client and user with the commands in the note; sign in with `initiate-auth`.
2. Decode the ID token's payload and read its claims:

   ```bash
   ID_TOKEN=$(aws cognito-idp initiate-auth --client-id $CLIENT_ID --auth-flow USER_PASSWORD_AUTH \
     --auth-parameters USERNAME=user@example.com,PASSWORD='Lab-Passw0rd!' --query AuthenticationResult.IdToken --output text)
   echo "$ID_TOKEN" | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null; echo
   ```

   Which claims tell you the user and the pool? How long is the token valid?
3. Add the user to a group `admins` and sign in again: which new claim appears?
4. Add a **pre token generation** Lambda trigger that inserts `"tenant": "lab"` into the ID token; sign in and decode again.
5. Continue with the identity-pool half in [week 1 IAM Lab 10](../week-1-foundations-identity/IAM/exercises.md) (per-user S3 prefix with `${cognito-identity.amazonaws.com:sub}`).

### Lab 12 🟢 Identity design drills ([Cognito](Cognito/README.md), [Directory Service](DirectoryService/README.md))

Managed AD costs money by the hour, so this lab is on paper. For each scenario name the service (and the Directory Service type), then check against the notes:

1. 2 million mobile users sign in with Apple and Google and upload photos to their own S3 prefix.
2. 300 employees use Okta and need SSO into 40 AWS accounts.
3. A SQL Server and SharePoint estate moves to AWS; users must keep logging in with on-prem AD accounts even if the VPN goes down.
4. WorkSpaces for 200 staff; the company refuses to store any directory data in AWS.
5. A 20-person startup needs LDAP for a few Linux servers, as cheaply as possible.
6. Remote contractors need VPN access to the VPC, authenticated against AD with MFA. ([VPC 15](VPC/15-vpn.md).)

---

## Cleanup

```bash
# Detection services: stop the trials
aws guardduty delete-detector --detector-id $(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
aws macie2 disable-macie
aws inspector2 disable --resource-types EC2 ECR LAMBDA
aws securityhub disable-security-hub
aws detective delete-graph --graph-arn $(aws detective list-graphs --query 'GraphList[0].Arn' --output text)
# Config: stop and delete the recorder (console: Settings → stop recording)

# Logging and alerting
aws cloudtrail delete-trail --name lab-trail
aws events remove-targets --rule lab-sg-opened --ids 1 && aws events delete-rule --name lab-sg-opened
aws sns delete-topic --topic-arn $TOPIC

# Data protection
aws secretsmanager delete-secret --secret-id lab/db/credentials --force-delete-without-recovery
aws lambda delete-function --function-name lab-secret-reader
aws kms schedule-key-deletion --key-id alias/lab-key --pending-window-in-days 7
aws acm list-certificates --query 'CertificateSummaryList[].CertificateArn'   # delete the lab ones

# Edge, ECR, Cognito, buckets
aws wafv2 list-web-acls --scope REGIONAL                                       # disassociate, then delete
aws ecr delete-repository --repository-name lab-old-image --force
aws cognito-idp delete-user-pool --user-pool-id $POOL_ID
aws s3 rb s3://$BUCKET --force
```

Also delete the IAM users and roles created here (`lab-kms`, `lab-secret-reader`) and the ALB from Lab 1.
