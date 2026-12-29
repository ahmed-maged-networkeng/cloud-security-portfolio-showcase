# Enterprise Cloud Network Security

**Ahmed Maged · IT Engineer | Network & Cloud Security**

[**Open the live interactive portfolio**](https://cloud-security-portfolio.ahmed-maged63770.workers.dev/) · [GitHub profile](https://github.com/ahmed-maged-networkeng) · [LinkedIn](https://www.linkedin.com/in/ahmed-maged-abdelrahman)

> An anonymized engineering case study documenting the design, staged implementation, troubleshooting, and validation of enterprise cloud network security.

## Project overview

The objective is to move application and database workloads behind controlled firewall and web application security layers, separate network zones, and establish a least-privilege traffic model without disrupting existing services.

**Current status:** staged implementation and pre-production validation. Production go-live remains pending until approvals and testing are verified.

## Architecture — conceptual publishing path

```mermaid
flowchart LR
    U[Internet] --> E[Cloud edge]
    E --> F[FortiGate firewall]
    F --> W[FortiWeb WAF]
    W --> A[Application tier]
    A --> D[Database tier]
```

This is a conceptual, anonymized illustration. The live portfolio documents the intended traffic paths and distinguishes staged, configured and validated controls.

## Engineering scope

| Workstream | Focus |
| --- | --- |
| Network segmentation | Separate application and database tiers, customer isolation, least-privilege rules |
| Perimeter security | FortiGate policies, NAT/DNAT, routing and controlled publishing |
| Web application security | FortiWeb WAF, backend reachability, TLS and application traffic |
| Network migration | Staged connectivity changes, dependency checks, rollback planning |
| Validation | Positive and negative tests, troubleshooting evidence, approvals and readiness gates |

## Explore the case study

The [interactive portfolio](https://cloud-security-portfolio.ahmed-maged63770.workers.dev/) includes architecture and traffic-flow diagrams, security configuration, network migration, troubleshooting, testing and validation, engineering decisions, the go-live roadmap, and the change log. It evolves alongside the project; work is marked complete only when implementation and tests are confirmed.

## Confidentiality

This repository is a public showcase, not the deployment source or internal operational documentation. Customer identities, real IP addresses, restricted screenshots, credentials, and sensitive configurations are excluded. The website's deployment repository remains private.
