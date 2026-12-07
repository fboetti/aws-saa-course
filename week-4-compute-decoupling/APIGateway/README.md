# Amazon API Gateway

**Amazon API Gateway** is a fully managed, serverless service to **create, publish, secure, monitor, and scale APIs** at any size. It is the front door that exposes your backend (Lambda, EC2/ALB, any HTTP endpoint, other AWS services) to clients.

## Why use it

- **Serverless and auto-scaling**: No servers to manage. Pay per API call plus data transfer.
- **Lambda integration**: Together they give a fully serverless backend (API Gateway -> Lambda -> DynamoDB).
- **Built-in features**: Authentication, throttling, caching, request/response transformation, API keys and usage plans, versioning, stages, and CloudWatch logging.
- **Protocols**: REST, HTTP, and WebSocket APIs.

## API types

| Type | Use it for | Notes |
|---|---|---|
| **REST API** | Full-featured APIs | The original, feature-rich flavor. Higher cost. |
| **HTTP API** | Simple, low-latency proxy to Lambda or HTTP backends | Newer, **cheaper** (up to ~70% less) and faster, with fewer features. |
| **WebSocket API** | **Two-way, real-time** apps (chat, dashboards, games) | Persistent connections with routes (`$connect`, `$disconnect`, `$default`). |

## REST API vs HTTP API

This is the comparison that matters most. Rule of thumb: **HTTP API unless you need a REST-only feature**.

| Feature | REST API | HTTP API |
|---|---|---|
| **Price** | Higher (~$3.50 per million) | **Lower** (~$1.00 per million) |
| **Latency** | Higher | **Lower** |
| **Endpoint types** | Edge-optimized, Regional, **Private** | **Regional only** |
| **IAM (SigV4) auth** | Yes | Yes |
| **Cognito authorizer** | **Native** Cognito user pools authorizer | Via the **JWT authorizer** (Cognito is an OIDC issuer) |
| **JWT / OIDC / OAuth 2.0 authorizer** | No (use a Lambda authorizer) | **Yes, native** |
| **Lambda authorizer** | Yes (token or request) | Yes (request only, simple responses supported) |
| **API keys + usage plans** | **Yes** | No |
| **Per-client throttling** | **Yes** (usage plans) | No (stage/route throttling only) |
| **Resource policies** | **Yes** | No |
| **AWS WAF** | **Yes** | No |
| **Client certificates / backend mTLS** | Yes | No |
| **Mutual TLS (custom domain)** | Yes | Yes |
| **Caching** | **Yes** | No |
| **Request validation** | **Yes** | No |
| **Request/response transformation (VTL)** | **Yes** | Limited (parameter mapping only) |
| **Canary deployments** | **Yes** | No |
| **Private integrations** | VPC Link to **NLB** | VPC Link to **ALB, NLB, Cloud Map** |
| **Direct AWS service integrations** | Many (any AWS API) | A few (SQS, Kinesis, Step Functions, EventBridge, AppConfig) |
| **CORS** | Manual configuration | **Built-in** one-click setting |
| **Auto-deploy stages** | No (explicit deployment) | **Yes** (`$default` stage) |
| **X-Ray tracing** | Yes | No |
| **Usage / monetization** | Yes | No |

### Endpoint types

| Endpoint | REST | HTTP | Description |
|---|---|---|---|
| **Edge-optimized** (REST default) | Yes | No | Requests enter through **CloudFront** edge locations. Best for geographically spread clients. The CloudFront distribution is AWS-managed, not visible to you. |
| **Regional** | Yes | **Yes** (only option) | For clients in the same Region. You can put **your own CloudFront** in front. |
| **Private** | **Yes** | No | Reachable only from inside a VPC through an **interface VPC endpoint** (`execute-api`). Control access with a resource policy. |

### Security and authorization

| Mechanism | What it does | REST | HTTP |
|---|---|---|---|
| **IAM (SigV4)** | Caller signs the request with AWS credentials. Best for AWS identities and internal services. | Yes | Yes |
| **Cognito user pools** | Validates a Cognito-issued token for app users. | **Native authorizer** | Through JWT authorizer |
| **JWT authorizer** | Validates a JWT against any OIDC/OAuth 2.0 issuer (Cognito, Auth0, Okta). | No | **Yes** |
| **Lambda authorizer** | Your own code returns an IAM policy (or simple allow/deny) for bearer tokens (OAuth, SAML) or request parameters. Results can be **cached** (TTL). | Token or request | Request only |
| **Resource policy** | Allow or deny by account, source IP/CIDR, or VPC/VPC endpoint. Also used for **cross-account** access. | **Yes** | No |
| **API keys + usage plans** | Meter and throttle **third-party** consumers. **Not** authentication. Always combine with a real authorizer. | **Yes** | No |
| **AWS WAF** | Blocks SQL injection, XSS, and bad IPs, with rate-based rules. | **Yes** | No |
| **Mutual TLS** | Client certificate required on a custom domain (truststore in S3). | Yes | Yes |

Always HTTPS. Use **ACM** certificates and **custom domain names** with a Route 53 alias.

### Choosing

- Pick **HTTP API** for: simple Lambda or HTTP proxy, JWT/OIDC auth, low cost, low latency, ALB private integration.
- Pick **REST API** for: **API keys / usage plans**, **WAF**, **caching**, **private endpoints**, **edge-optimized**, **resource policies**, request validation or transformation, canary deployments, X-Ray.

## Integration types

- **Lambda function** (proxy or non-proxy): The most common option.
- **HTTP**: Any public HTTP endpoint, such as an ALB or on-prem service.
- **AWS service**: Call other AWS APIs directly (for example, SQS, Step Functions, Kinesis) with no Lambda in between.
- **Mock**: Returns a response without a backend (testing).
- **VPC Link**: Reaches **private resources** in a VPC (NLB, or ALB for HTTP APIs) without exposing them publicly.

## Operations

- **Stages and deployments**: Versions like `dev`, `test`, `prod`, with **stage variables** and **canary deployments** (route a percentage of traffic to a new version).
- **Caching**: Per-stage cache (0.5 to 237 GB, TTL default 300 s) reduces backend calls and latency (REST only).
- **Throttling**: Default **10,000 requests/second** per account per Region (5,000 burst). Excess requests return **429 Too Many Requests**.
- **CORS**: Must be enabled for browser calls from other origins.
- **Monitoring**: CloudWatch metrics and logs, access logging, and **X-Ray** tracing.
- **Timeout**: Max integration timeout is **29 seconds**.
- **Payload limit**: 10 MB for REST and HTTP APIs.
- **Import/export**: OpenAPI (Swagger) definitions.

## Common error codes

| Code | Meaning |
|---|---|
| **400** | Bad request (generic client error) |
| **403** | Access denied (authorizer, WAF, or resource policy) |
| **429** | Throttled (too many requests) |
| **502** | Bad gateway (invalid response from the backend, such as a malformed Lambda proxy response) |
| **503** | Service unavailable |
| **504** | **Integration timeout** (backend took more than 29 s) |

## Exam tips (SAA)

- **Serverless REST API in front of Lambda** -> **API Gateway**.
- **Cheap, simple, low-latency API** -> **HTTP API**. Need **API keys, caching, WAF, private endpoint, or resource policy** -> **REST API**.
- **JWT/OIDC authorizer** -> **HTTP API**. **Private API (VPC only)** or **edge-optimized** -> **REST API**.
- **Real-time two-way communication** -> **WebSocket API**.
- **Throttle or monetize third-party users** -> **API keys + usage plans**.
- **Authenticate app users** -> **Cognito authorizer**. **Custom token validation** -> **Lambda authorizer**. **AWS callers** -> **IAM (SigV4)**.
- **Expose a private ALB/NLB or EC2 service** -> **VPC Link**.
- **API only reachable inside a VPC** -> **Private endpoint**.
- **Reduce backend load and latency** -> **API Gateway caching** (REST).
- **Long-running jobs (> 29 s)** -> don't wait synchronously. Use async patterns (SQS, Step Functions, or return a job ID).
- **504** means the integration timed out. **429** means throttled. **502** means a bad backend response.
- Don't confuse with **AppSync** (managed **GraphQL**) or **ALB** (load balancer, no built-in auth/throttling/API management).
