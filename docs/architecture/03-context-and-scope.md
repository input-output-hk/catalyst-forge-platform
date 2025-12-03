# 3. Context & Scope

## Table of Contents

- [Business Context](#business-context)
  - [Platform Positioning](#platform-positioning)
  - [Key Stakeholders and Value Exchange](#key-stakeholders-and-value-exchange)
  - [Business Scope and Boundaries](#business-scope-and-boundaries)
- [Technical Context](#technical-context)
  - [High-Level System Context](#high-level-system-context)
  - [In-Scope Technical Subsystems](#in-scope-technical-subsystems)
  - [Out-of-Scope or Peripheral Systems](#out-of-scope-or-peripheral-systems)
- [External Interfaces](#external-interfaces)
  - [Human-Facing Interfaces](#human-facing-interfaces)
  - [System-to-System Interfaces (Trusted but External)](#system-to-system-interfaces-trusted-but-external)
  - [Public Edge and Security-Related Interfaces](#public-edge-and-security-related-interfaces)
  - [Interface Scope Statement](#interface-scope-statement)

---

This section describes how Catalyst Forge fits into its broader business and technical environment.
It clarifies what is inside the scope of the platform versus what is considered external, and
identifies the key interfaces at the boundaries. Use this section together with the L1 and L2
diagrams (especially `L1_System_Overview` and `L2_Platform_Services`) when reasoning about
responsibilities and integration points.

## Business Context

### Platform Positioning

Catalyst Forge is the **central Internal Developer Platform (IDP)** that sits between product teams
and the underlying cloud and platform estate. From a business perspective, it acts as the
**automation and policy engine** for how software is built, deployed, and operated in production.

- **Inputs (from the business perspective)**:
  - Developer actions in **GitHub**: commits, pull requests, release tags.
  - Commands in the **Platform CLI**: registering services, defining environments, promoting releases.
  - Platform engineering decisions: new golden paths, cluster topologies, base services, and policies.
- **Outputs**:
  - Provisioned, policy-compliant **runtime environments** for services (namespaced environments on
    runtime clusters).
  - **Running services** and workloads that have been built, tested, and deployed via standardized
    pipelines.
  - **Operational visibility**: status of pipelines, deployments, and environments exposed through
    CLI, APIs, and observability tools.

The platform does **not** own business features or product roadmaps; it owns the **path to
production** and the **operational guardrails** that every product team must follow.

### Key Stakeholders and Value Exchange

The primary stakeholders were introduced in Section 1 (Introduction & Goals). Here we frame them in
terms of their relationship to Catalyst Forge as a system:

- **Application Developers**
  - Provide: application source code, tests, service descriptors, and environment manifests in Git.
  - Consume: self-service environments, standardized CI/CD pipelines, deployment status, and
    operational insights without needing deep infrastructure expertise.
- **Platform Engineers / SRE**
  - Provide: the platform control plane, golden paths, GitOps compositions, cluster and network
    topologies, and operational runbooks.
  - Consume: telemetry about platform and tenant workloads, feedback from product teams, and
    business requirements that drive new abstractions.
- **Product Managers**
  - Provide: prioritization and acceptance criteria that influence which environments and workflows
    are needed (e.g., preview environments, canary deployments).
  - Consume: reliable, repeatable release workflows and visibility into deployment status and
    history, supporting faster feedback loops.
- **QA / Test Engineers**
  - Provide: quality gates, test suites, and environment requirements (e.g., special data sets or
    integration dependencies).
  - Consume: ephemeral and persistent environments on demand, plus standardized ways to trigger and
    verify deployments.
- **Architects**
  - Provide: guidance on service topologies and integration patterns that align with platform
    capabilities and constraints.
  - Consume: architecture and runtime diagrams, platform contracts, and documentation that describe
    what is supported and how services should be designed to fit.

### Business Scope and Boundaries

From a business viewpoint, the **scope of Catalyst Forge** includes:

- **Standardized paths to production**: opinionated golden paths that encode security, compliance,
  and operational best practices for services and environments.
- **Self-service provisioning and lifecycle management** of environments, pipelines, and platform
  services for product teams.
- **Multi-tenant isolation and governance**, ensuring teams can move quickly without compromising
  each other’s safety, compliance, or performance.
- **Auditability and compliance-by-default**, with Git, pipelines, and GitOps reconciliations
  forming the primary audit trail.

The **platform explicitly does not cover**:

- Business feature design, product analytics strategies, or customer-facing UX.
- Non-AWS cloud providers and non-GitHub SCM/CI systems (they are treated as out of scope for this
  architecture).
- Manual, ad-hoc infrastructure efforts outside GitOps and platform workflows (except for tightly
  controlled incident response procedures that are reconciled back into Git).

These boundaries ensure that the platform remains focused on **enabling and safeguarding software
delivery**, while product teams remain responsible for **delivering business value** on top of the
platform.

## Technical Context

### High-Level System Context

At a high level (see `L1_System_Overview`), Catalyst Forge comprises a central **Platform Cluster**
and one or more **Runtime Clusters**:

- The **Platform Cluster** (in AWS) hosts:
  - The **Platform API** and **Orchestrator**.
  - **GitOps operators** (e.g., Argo CD) and the **Crossplane** control plane.
  - The **identity provider**, platform datastore (e.g., Postgres), and supporting services.
  - A baseline platform chassis (service mesh control plane, ingress, observability agents, etc.).
- **Runtime Clusters** (EKS) host:
  - Tenant workloads and their environments (namespaces and Environment CRDs).
  - A standard **cluster chassis** of platform services (Istio, External DNS, External Secrets,
    Karpenter, telemetry agents), as depicted in `L2_Platform_Services`.
- **GitHub** acts as the **system of record** for:
  - Application source repositories.
  - GitOps repositories for environment manifests.
  - Platform and Crossplane composition/XR repositories.
- **Hybrid build infrastructure** provides remote CI workers (e.g., Hetzner), connected to the
  Platform Cluster via **NATS** and secured with **mTLS** (see `L2_CI_CD` and `L3_Orchestrator`).

The **primary control loop** is: Git changes → CI pipelines → Platform API/Orchestrator →
GitOps/Crossplane → AWS and Kubernetes, with feedback reported back into GitHub and observability
systems.

### In-Scope Technical Subsystems

The following subsystems are considered **inside** the Catalyst Forge architecture and are detailed
in later sections:

- **Platform Control Plane**
  - Platform API, Orchestrator, identity services, platform datastore.
  - Internal APIs used by the CLI and system components.
- **GitOps and Application Deployment Control**
  - GitOps operators (e.g., Argo CD) watching GitOps repositories and applying manifests.
  - Crossplane XRDs and Compositions that define application deployment patterns—generating
    Kubernetes-native resources (Deployments, Services, storage, networking) from high-level
    declarations. The same Crossplane model extends to cloud infrastructure (clusters, VPCs,
    databases) when applications require AWS resources.
  - Environment CRDs and release manifests that drive runtime cluster state.
- **Cluster Chassis and Platform Services**
  - Istio service mesh, External DNS, External Secrets Operator, Karpenter, and observability
    agents as depicted in `L2_Platform_Services`.
  - Standardized configuration and deployment of these services onto runtime clusters.
- **CI/CD Orchestration and Hybrid Build Workers**
  - Pipeline definitions and orchestration logic (e.g., via Argo Workflows or equivalent).
  - Task queues (NATS), build executors on remote worker pools, artifact and cache services
    (e.g., ECR, external caches), as shown in `L2_CI_CD` and `L3_Orchestrator`.
- **Network and Deployment Topology**
  - Platform and runtime VPCs, Transit Gateways, egress VPC, and peering as shown in
    `L3_Network_View`.
  - Cluster provisioning flows and relationships between Platform and Runtime Clusters as shown in
    `L2_Deployment` and `L3_Deployment`.

These subsystems form the **core scope** of the architecture description in Sections 4–7.

### Out-of-Scope or Peripheral Systems

Some technologies and systems interact with Catalyst Forge but are treated as **out of scope** or
opaque from an architectural perspective:

- **Application-level frameworks and libraries** chosen by product teams (web frameworks, ORMs,
  testing libraries, etc.).
- **Third-party SaaS products** used by teams (issue trackers, feature flag services, analytics
  platforms), unless explicitly integrated as platform-level services.
- **Non-AWS cloud providers** or on-prem clusters not managed through the platform’s Crossplane and
  GitOps flows.
- **Alternative SCM/CI systems** (GitLab, Bitbucket, Jenkins pipelines) that are not wired into the
  platform’s contracts.

These systems may consume or produce traffic that traverses the platform’s networking and security
boundaries, but they are not **owned** or standardized by Catalyst Forge.

## External Interfaces

### Human-Facing Interfaces

- **Platform CLI**
  - The primary supported interface for developers, QA, product managers, and architects.
  - Used to register services, manage environments, inspect pipeline and deployment status, and
    query platform state.
  - Authenticates via the platform’s identity stack (e.g., Keycloak + GitHub OIDC), mapping users to
    roles and tenants.
- **GitHub UI and Workflows**
  - The canonical interface for viewing and modifying source code and configuration (repositories,
    pull requests, releases).
  - Acts as the primary place where users observe pipeline results (e.g., checks on pull requests)
    and GitOps changes.

These interfaces are **stable platform contracts** from the perspective of human users.

### System-to-System Interfaces (Trusted but External)

- **GitHub APIs and OIDC**
  - GitHub Actions (or equivalent) call the Platform API using GitHub OIDC for authentication.
  - Webhooks or polling may be used to reflect status back into GitHub (e.g., checks and commit
    statuses).
- **AWS APIs**
  - Accessed indirectly via Crossplane and GitOps operators, not by application teams directly.
  - Used to provision and manage EKS clusters, VPCs, subnets, Transit Gateways, RDS/Postgres, ECR,
    S3, AWS Secrets Manager, and AWS Private CA.
- **Remote Build Infrastructure**
  - Build workers (e.g., in Hetzner) connect back to the Platform Cluster via NATS over mTLS.
  - Workers fetch tasks, execute builds/tests, and push artifacts and logs to configured stores.
- **Observability Provider**
  - Centralized log, metric, and trace ingestion endpoints (e.g., Grafana Cloud).
  - Cluster agents and platform components push telemetry data according to standardized pipelines,
    as detailed in later sections.

These integrations are critical to platform operation but remain **logically outside** the platform’s
ownership boundary.

### Public Edge and Security-Related Interfaces

At the boundary with the public internet (see `L3_Network_View`), the following interfaces are
relevant:

- **Public Internet**
  - Ingress gateways and load balancers expose selected platform APIs and tenant application
    endpoints.
  - Outbound traffic to external services is routed through a centralized **egress VPC** and governed
    by network and service mesh policies.
- **Public CAs (e.g., Let’s Encrypt)**
  - Used via ACME from ingress controllers/gateways to obtain TLS certificates for public endpoints.
  - Certificates are integrated into the platform’s ingress stack rather than managed ad hoc.
- **DNS / External DNS**
  - DNS zones and records for public hostnames are managed in cloud DNS services.
  - External DNS controllers running in clusters reconcile Kubernetes ingress and service resources
    into DNS records.

### Interface Scope Statement

In summary:

- **Stable platform contracts** include the Platform CLI, Platform API, GitOps repositories,
  Crossplane XRs/compositions, and the expectations encoded in the standard cluster chassis.
- **External dependencies** include GitHub, AWS services, remote build infrastructure, observability
  providers, DNS, and public CAs.
- **Intentionally non-standardized areas** include application-to-SaaS integrations, product-specific
  data flows, and any tooling that operates entirely within a tenant’s codebase without touching
  platform contracts.

These clarifications provide a stable basis for the more detailed solution strategy, building block,
runtime, deployment, and operational views in the following sections.
