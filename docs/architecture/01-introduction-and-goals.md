# 1. Introduction & Goals

## Table of Contents

- [Strategic Drivers](#strategic-drivers)
  - [Why do we need this?](#why-do-we-need-this)
  - [Business Benefits](#business-benefits)
- [Competitive Differentiation](#competitive-differentiation)
- [Stakeholders](#stakeholders)

---

**Catalyst Forge** is the centralized **Internal Developer Platform (IDP)** that powers our software delivery lifecycle. It acts as the unified control plane that sits between our Application Developers and the raw complexity of our cloud infrastructure (AWS, Kubernetes, Networking).

Engineers interact with Catalyst Forge primarily through a **Platform CLI** and **GitHub**: source code changes and release events originate in GitHub, while the CLI provides a consistent entry point to register services, environments, and deployments against the platform’s APIs.

Unlike a simple service catalog or a passive documentation portal, Catalyst Forge is an **active infrastructure engine**. It allows engineering teams to self-serve production-ready environments, databases, and CI/CD pipelines using high-level abstractions ("Golden Paths")—opinionated infrastructure and application templates published as reusable compositions in Git and enforced by the platform—that are pre-approved by Security and SRE.

At a high level, Catalyst Forge runs a **central Platform Cluster** that orchestrates CI/CD pipelines and GitOps workflows, and provisions **isolated Runtime Clusters** per team or environment. A GitOps operator and Crossplane control plane reconcile state from Git repositories into Kubernetes clusters—Crossplane generates the Kubernetes-native resources (Deployments, Services, storage) that run applications, and extends the same model to provision AWS resources when needed. Remote build workers execute heavy CI workloads over mTLS-secured channels. Network traffic for workloads is routed through a shared egress VPC and governed service mesh, as detailed in later deployment and network views.

## Strategic Drivers

### Why do we need this?
Modern cloud-native architectures require developers to manage a large amount of infrastructure detail. Without a platform, every product team must become experts in VPC peering, IAM policies, and Kubernetes ingress controllers just to ship a "Hello World" API. This fragmentation leads to:
*   **Slow Time-to-Market**: Teams spend weeks scaffolding infrastructure instead of building features.
*   **Security Drift**: Inconsistent configurations and manual "ClickOps" create unseen vulnerabilities.
*   **SRE Burnout**: Operations teams drown in repetitive tickets for basic provisioning tasks.

### Business Benefits
1.  **Velocity via Self-Service**: Developers can provision full environments in minutes, not days, without waiting for a ticket, directly addressing today’s slow time-to-market.
2.  **Compliance by Default**: Every resource deployed through the platform automatically inherits our strict security, logging, and backup policies, reducing configuration drift and security risk.
3.  **Cost Efficiency**: By centralizing the control plane, we enforce cost controls (e.g., ephemeral build runners, aggressive auto-scaling) globally rather than relying on individual team discipline.

These benefits are underpinned by explicit quality goals around **availability**, **scalability**, and **pipeline latency**, which are detailed in Section 2 (Architecture Constraints & Quality Goals).

## Competitive Differentiation

Commercial IDPs (like Backstage or Port) are an option, but they target a different problem space and primarily provide a portal and catalog layer—the frontend to underlying platform capabilities. Catalyst Forge is the backend engine that such portals can sit on top of: it encapsulates our GitOps control plane, multi-tenant runtime clusters, and hybrid build infrastructure in a way that matches our specific regulatory and operational constraints. It solves our specific, hard problems that generic tools cannot:
*   **Hybrid Build Infrastructure**: Seamlessly offloading expensive CI builds to bare-metal runners (Hetzner) while keeping production in AWS. Build pipelines are orchestrated from the platform cluster, but individual tasks are queued and executed on remote worker pools over mTLS-secured connections, as described in the CI/CD runtime view.
*   **Strict Multi-Tenancy**: Enforcing rigid network and policy isolation between teams using Capsule—each tenant owns one or more environments (namespaces) on shared runtime clusters, with Capsule enforcing resource quotas, network policies, and cross-tenant visibility rules.
*   **GitOps Native**: The entire state of the company's infrastructure and active releases is defined in Git—separate repositories track platform compositions, Crossplane XRs, and environment release manifests—which are continuously reconciled into Kubernetes clusters by GitOps and Crossplane operators (with Crossplane extending to AWS when cloud resources are required). This ensures auditability and disaster recovery are built in, not afterthoughts.

## Stakeholders

| Role | Primary Goal | Key Interactions |
| :--- | :--- | :--- |
| **Application Developer** | Ship business value without infrastructure friction. | Deploys code via Git push; self-provisions ephemeral environments for testing; monitors service health without needing kubectl access. |
| **Platform Engineer (SRE)** | Scale operations without scaling headcount. | Defines the "Golden Paths" (Infrastructure as Code templates); manages the Control Plane (Crossplane/ArgoCD); ensures the platform itself is highly available. |
| **Product Manager** | Accelerate feedback loops. | Validates features in on-demand preview environments; tracks release velocity and deployment history. |
| **QA Engineer** | Validate and promote releases with minimal coordination overhead. | Uses the Platform CLI to trigger or verify test environments, inspects deployment status, and participates in promotion workflows. |
| **Architect** | Ensure services are designed to run safely and consistently on the platform. | Designs service topologies and integration patterns that conform to platform “Golden Paths”; reviews architecture and runtime diagrams to validate fit. |

The following sections describe this platform in more detail: Section 2 defines architectural constraints and quality goals; Section 3 outlines the business and technical context; Sections 5–7 document the static building blocks, runtime flows, and deployment topology; Section 8 covers operational concerns; and Section 9 summarizes cross-cutting concepts such as identity, security, and cost management.
