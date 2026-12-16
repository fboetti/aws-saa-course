# Site-to-Site VPN, Client VPN and Hybrid DNS

> **Step 15 of 17.** Needs [Route Tables](02-route-tables.md) (route propagation) and [Transit Gateway](12-transit-gateway.md) (VPN attachments, ECMP). [Direct Connect](16-direct-connect.md) is the dedicated-line alternative.

Site-to-Site VPN connects **networks**; Client VPN connects **people**.

## Site-to-Site VPN

**IPsec tunnels over the internet** between your on-premises device and AWS.

```
 On-premises router (Customer Gateway) ══ IPsec tunnel 1 (AZ a) ══╗
                                       ══ IPsec tunnel 2 (AZ b) ══╩══ VGW (one VPC)  or  TGW (many VPCs)
```

| Piece | What it is |
|---|---|
| **Customer Gateway (CGW)** | AWS object describing **your** device: public IP + BGP ASN |
| **Virtual Private Gateway (VGW)** | AWS-side VPN endpoint for **one VPC** (one VGW per VPC); supports route propagation |
| **Transit Gateway** | AWS-side endpoint for **many VPCs** ([step 12](12-transit-gateway.md)) |

- Every connection has **two tunnels** in different AZs: configure both for HA.
- Routing: **static** or **dynamic (BGP)**. Enable **route propagation** on subnet route tables so the VGW injects on-prem prefixes.
- About **1.25 Gbps per tunnel**. Adding tunnels to a VGW doesn't aggregate: scale with **TGW + ECMP**.
- **Accelerated VPN** (TGW only) enters AWS at the nearest edge through Global Accelerator.
- **VPN CloudHub**: several branch sites connect to one VGW and reach each other (hub-and-spoke over VPN).
- Set up in **minutes**, encrypted, cheap (~0.05 USD/hour per connection + data out), but latency and throughput depend on the internet.

### ASNs and BGP

- An **ASN** identifies a network in **BGP**; each side of the session has one, and they must be **different** (eBGP).
- **Amazon-side ASN**: chosen when creating the VGW (default **64512**); private ranges **64512–65534** or **4200000000–4294967294**. **Cannot be changed** later: recreate the VGW. A TGW has its own Amazon-side ASN.
- **Customer-side ASN**: set on the CGW (required even for static VPNs).
- Used by dynamic VPNs and Direct Connect VIFs.

## AWS Client VPN

A managed **OpenVPN-based** (TLS, port 443) VPN for individual **users/laptops** to reach the VPC, and on-prem or peered VPCs through it.

- Create a **Client VPN endpoint** and **associate it with subnets** (ENIs); several AZs for HA.
- **Authentication**: **mutual certificates (ACM)**, **Active Directory** ([Directory Service](../DirectoryService/README.md), supports MFA) or **SAML** (IAM Identity Center, Okta).
- **Authorization rules** decide which CIDRs each user/group reaches; the **endpoint route table** decides where traffic goes.
- **Client CIDR**: at least **/22**, must **not overlap** the VPC.
- **Split tunnel**: only VPC traffic uses the VPN; full tunnel sends internet traffic through AWS too.
- SGs on the endpoint ENIs; connection logs to CloudWatch Logs. Billed per subnet association-hour + per active connection-hour.

## Hybrid DNS

| Need | Use |
|---|---|
| On-prem servers resolve AWS private names (private hosted zones, `*.compute.internal`) | **Route 53 Resolver inbound endpoint** |
| VPC resources resolve on-prem names | **Route 53 Resolver outbound endpoint** + forwarding rules (share rules with RAM) |
| Custom DNS servers / domain name for a VPC | **DHCP option set** |

## Exam tips

| Requirement | Answer |
|---|---|
| Encrypted link to the data centre needed this week | **Site-to-Site VPN** |
| VPN throughput above one tunnel | **TGW + ECMP** |
| Branch offices must reach each other through AWS | **VPN CloudHub** |
| Remote employees need access to the VPC | **AWS Client VPN** |
| On-prem must resolve AWS private DNS names | **Resolver inbound endpoint** |
| Static VPN, on-prem routes not learned | Add static routes, or switch to BGP + **route propagation** |

Next: [Direct Connect](16-direct-connect.md).
