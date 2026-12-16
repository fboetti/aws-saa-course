# Amazon Cognito

> **Week 2 · step 17 of 18.** Needs [Identity Federation](../../week-1-foundations-identity/IAM/06-federation.md) (Example 3 introduces user pools and identity pools; this note goes deeper) and [ACM](../ACM/README.md) (custom domains). Next: [Directory Service](../DirectoryService/README.md).

**Amazon Cognito** provides **authentication, authorization and user management for web and mobile apps**. Users sign in with a username/password or a third party (Google, Facebook, Apple, SAML, OIDC), and you can give them temporary **AWS credentials**.

> Exam shortcut: "**sign-up / sign-in for app users**", "**social login**", "**millions of users**" → **Cognito**. "App users need **temporary AWS credentials**" → **Identity Pool**. "Employees accessing AWS accounts" → **IAM Identity Center**, not Cognito.

## Two components

| | **User Pools** | **Identity Pools** |
|---|---|---|
| Purpose | **Authentication**: who the user is | **Authorization** to **AWS resources** |
| What it is | Serverless **user directory** | Exchanges a token for **temporary AWS credentials** via STS |
| Returns | **JWTs** (ID, access, refresh) | Access key, secret key, session token |
| Use for | Login, MFA, social login, **API Gateway / ALB** auth | Direct client access to **S3, DynamoDB**… |
| Guests | No | **Yes** (unauthenticated role) |

```
User -> (login) -> User Pool -> JWT -> Identity Pool -> STS -> temp AWS credentials -> S3 / DynamoDB
```

## User Pools

- Sign-up/sign-in by username, email or phone; password policies, verification, forgot-password flows.
- **MFA** (SMS, TOTP, email); **threat protection** (adaptive auth, compromised-credential checks) in the Plus tier.
- **Federation** with social IdPs, **SAML** and **OIDC**; **groups** (can map to IAM roles) and custom attributes.
- **Managed login / hosted UI** with a custom domain (needs an **ACM certificate in us-east-1**); OAuth 2.0 flows, scopes, resource servers.
- **Lambda triggers**:

| Trigger | Use |
|---|---|
| **Pre sign-up** | Custom validation, auto-confirm |
| **Post confirmation** | Welcome email, write to a database |
| **Pre authentication** | Extra checks, block sign-in |
| **Pre token generation** | **Add or override token claims** |
| **Custom message** | Custom emails/SMS |
| **User migration** | Move users from a legacy system **on the fly** at first login |
| **Custom auth challenge** | Passwordless or custom flows |

| Token | Purpose |
|---|---|
| **ID token** | Identity claims (email, name, groups) |
| **Access token** | Authorization for APIs (scopes, groups) |
| **Refresh token** | New ID/access tokens without logging in again (default 30 days) |

Integrations: **API Gateway Cognito authorizer** validates the JWT with no code; **ALB authenticate action** offloads login before forwarding to targets; **WAF** can protect the user pool.

## Identity Pools

- Accept tokens from a user pool, social IdP, SAML, OIDC or **developer-authenticated** identities, call STS (`AssumeRoleWithWebIdentity`) and return temporary credentials.
- One IAM role for **authenticated** users, one for **guests**; rules or user-pool groups can pick different roles.
- **Per-user access** with policy variables, e.g. `s3://bucket/${cognito-identity.amazonaws.com:sub}/*` or a DynamoDB leading-key condition.

**Cognito Sync** is legacy, replaced by **AppSync**.

## Cognito vs other identity services

| | **Cognito** | **IAM Identity Center** | **Directory Service** |
|---|---|---|---|
| Users | **App customers** (millions) | **Employees**, SSO to AWS accounts and apps | **Active Directory** users |
| Protocols | OAuth 2.0, OIDC, SAML, JWT | SAML, OIDC | LDAP, Kerberos |

## Commands

```bash
POOL_ID=$(aws cognito-idp create-user-pool --pool-name lab-pool --auto-verified-attributes email --query UserPool.Id --output text)
CLIENT_ID=$(aws cognito-idp create-user-pool-client --user-pool-id $POOL_ID --client-name web \
  --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH --query UserPoolClient.ClientId --output text)
aws cognito-idp sign-up --client-id $CLIENT_ID --username user@example.com --password 'Lab-Passw0rd!'
aws cognito-idp admin-confirm-sign-up --user-pool-id $POOL_ID --username user@example.com
aws cognito-idp initiate-auth --client-id $CLIENT_ID --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME=user@example.com,PASSWORD='Lab-Passw0rd!'
```

## Exam tips

| Requirement | Answer |
|---|---|
| Mobile app sign-up with Google/Facebook | **Cognito user pool** |
| App users upload directly to their own S3 prefix | **Identity pool** + IAM role with `${cognito-identity.amazonaws.com:sub}` |
| Guest access to some AWS resources | Identity pool **unauthenticated role** |
| Protect an API with user logins, no custom code | **API Gateway Cognito authorizer** |
| Login in front of an ALB app | **ALB authenticate action** with Cognito |
| Add custom claims to tokens | **Pre token generation** trigger |
| Migrate users from a legacy DB without resetting passwords | **User migration** trigger |

**Practice:** [week 2 exercises, Lab 11](../exercises.md#lab-11--cognito-user-pool-tokens-and-a-trigger-cognito). The identity-pool half is in [week 1 IAM Lab 10](../../week-1-foundations-identity/IAM/exercises.md).
