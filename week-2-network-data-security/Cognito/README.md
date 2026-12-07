# Amazon Cognito

**Amazon Cognito** provides **authentication, authorization and user management** for **web and mobile apps**. Users sign in directly with a username/password or through a third party (Google, Facebook, Apple, SAML, OIDC), and you can grant them temporary **AWS credentials**.

> Exam shortcut: "**sign-up / sign-in for app users**" / "**mobile or web app users**" / "**social login**" / "**millions of users**" -> **Cognito**. "Give app users **temporary AWS credentials**" -> **Cognito Identity Pools**. "Workforce / employees accessing AWS accounts" -> **IAM Identity Center** (not Cognito).

## Two main components

| | **User Pools (CUP)** | **Identity Pools (Federated Identities)** |
|---|---|---|
| Purpose | **Authentication**: who the user is | **Authorization**: access to **AWS resources** |
| What it is | **User directory** (sign-up, sign-in) | Exchanges a token for **temporary AWS credentials** (via **STS**) |
| Returns | **JWT tokens** (ID, access, refresh) | **AWS access key, secret key, session token** |
| Use for | Login, MFA, social login, **API Gateway / ALB** auth | Direct access to **S3, DynamoDB**, etc. from the client |
| Guests | No | **Yes**, **unauthenticated (guest) identities** |

> They are often **combined**: user signs in with a **User Pool**, then exchanges the JWT with an **Identity Pool** for AWS credentials.

## Cognito User Pools

A **serverless user directory** with a **hosted UI** and built-in features:

- **Sign-up and sign-in** with username, email or phone number.
- **Password policies**, **email/phone verification**, **forgot password** flows.
- **MFA** (SMS, TOTP authenticator apps, email) and **adaptive authentication** (risk-based, blocks **compromised credentials**) with **Plus** tier.
- **Federation** with **social IdPs** (Google, Facebook, Amazon, Apple), **SAML** and **OIDC** providers.
- **Groups** (map to IAM roles, include in token claims) and **custom attributes**.
- **Hosted UI** and **managed login** with custom domain (needs an **ACM** cert in **us-east-1**).
- **App clients**, **OAuth 2.0 flows** (authorization code, implicit, client credentials), **scopes** and **resource servers**.
- **Lambda triggers** to customize the flow:

| Trigger | Use |
|---|---|
| **Pre sign-up** | Custom validation, auto-confirm |
| **Post confirmation** | Welcome email, write to a database |
| **Pre authentication** | Custom checks, block sign-in |
| **Pre token generation** | **Add/override claims** in the token |
| **Custom message** | Custom emails / SMS |
| **User migration** | Migrate users from a legacy system **on the fly** |
| **Custom auth challenge** | Build **passwordless** or custom flows |

### Tokens (JWT)

| Token | Content / purpose |
|---|---|
| **ID token** | User **identity** claims (email, name, groups) |
| **Access token** | **Authorization** for API calls, scopes and groups |
| **Refresh token** | Get new ID/access tokens without logging in again (long-lived, default 30 days) |

### Integrations

- **API Gateway**: **Cognito authorizer** validates the token (no custom code).
- **Application Load Balancer**: **authenticate action** on a listener rule, offloads login to Cognito before forwarding to targets.
- **AWS WAF** can protect the User Pool.

## Cognito Identity Pools

- Receive a token from an **identity provider**: User Pool, social IdP, SAML, OIDC, or **developer authenticated identities**.
- Call **STS** and return **temporary AWS credentials**.
- Credentials get permissions from **IAM roles**: one for **authenticated** users and one for **guests (unauthenticated)**.
- **Rules** or **user pool groups** can map users to **different IAM roles**.
- Use **IAM policy variables** (`${cognito-identity.amazonaws.com:sub}`) for **per-user** access, for example a prefix `s3://bucket/<user-id>/*` or a DynamoDB **leading key** condition (**fine-grained access**).

```
User -> (login) -> Cognito User Pool -> JWT -> Cognito Identity Pool -> STS -> temp AWS credentials -> S3 / DynamoDB
```

## Cognito Sync (legacy)

- Older service to sync user data across devices. **Replaced by AWS AppSync** for new apps.

## Security

- **Encryption** in transit (TLS) and at rest.
- **MFA**, **adaptive authentication**, **compromised credentials check** and **advanced security** features.
- **WAF** integration, **CloudTrail** logging, **CloudWatch** metrics.
- **User Pools are Regional**.

## CLI commands

```bash
# Create a user pool and an app client
aws cognito-idp create-user-pool --pool-name my-pool --auto-verified-attributes email
aws cognito-idp create-user-pool-client --user-pool-id <pool-id> --client-name web \
  --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH

# Sign up and confirm a user
aws cognito-idp sign-up --client-id <client-id> --username user@example.com --password '<pw>'
aws cognito-idp admin-confirm-sign-up --user-pool-id <pool-id> --username user@example.com

# Sign in (returns ID, access and refresh tokens)
aws cognito-idp initiate-auth --client-id <client-id> --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME=user@example.com,PASSWORD='<pw>'

# Identity pool: get credentials for a logged-in user
aws cognito-identity get-id --identity-pool-id <identity-pool-id> --logins <provider>=<token>
aws cognito-identity get-credentials-for-identity --identity-id <identity-id> --logins <provider>=<token>
```

## Cognito vs similar services

| | **Cognito** | **IAM** | **IAM Identity Center** | **Directory Service** |
|---|---|---|---|---|
| Users | **App / customer** users (millions) | AWS account principals | **Workforce** SSO to AWS accounts and apps | **Active Directory** for AWS and on-prem |
| Protocol | OAuth 2.0, OIDC, SAML, JWT | AWS sigv4 | SAML | LDAP, Kerberos |
| Typical use | Mobile/web app login | Admins, services | Employees | Windows workloads |

## Quick reference (exam)

- **User Pool** = **authentication** (login, JWT). **Identity Pool** = **authorization** to **AWS resources** (temporary credentials).
- App users with **social/SAML/OIDC login** -> **Cognito**. Employees -> **IAM Identity Center**.
- Protect **API Gateway** with a **Cognito authorizer** (JWT). Authenticate users at an **ALB** with the **Cognito action**.
- Direct client access to **S3/DynamoDB** with temp credentials -> **Identity Pool** (+ **IAM roles**, policy variables for per-user access).
- **Guest access** -> Identity Pool **unauthenticated role**.
- Customize flows with **Lambda triggers**, **migrate users** with the **user migration** trigger.
- **Pre token generation** trigger to **modify token claims**.
- Cognito Sync is **legacy** -> **AppSync**.
- Hosted UI custom domain needs an **ACM certificate in us-east-1**.
