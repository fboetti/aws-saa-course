# AWS Global Infrastructure

Notes for the AWS Solutions Architect Associate course. This folder explains how AWS
organizes its infrastructure around the world, and how that layout drives the design
decisions you are tested on (high availability, disaster recovery, latency and compliance).

## Contents

- [Regions](regions/README.md) - what a region is, how they are named, and how to choose one.
- [Availability Zones](availability-zones/README.md) - what an AZ is and why multi-AZ is the default answer.
- [Resilience patterns](resilience/README.md) - how regions and AZs combine into HA and DR designs.

## The 10,000 ft view

```
AWS (global)
 └── Region (eu-north-1, us-east-1, ...)          isolated geographical area
      ├── Availability Zone A (eu-north-1a)       one or more data centres, own power/network
      ├── Availability Zone B (eu-north-1b)
      └── Availability Zone C (eu-north-1c)
           └── Edge locations / data caches        CloudFront, Route 53 (outside the region model)
```

Which services are regional and which are global: [Regions](regions/README.md#global-services-not-tied-to-one-region).
