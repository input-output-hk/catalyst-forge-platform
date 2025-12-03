# 4. Solution Strategy

## Table of Contents

- [Key Architectural Decisions](#key-architectural-decisions)
  - [GitOps as the Foundation](#gitops-as-the-foundation)
  - [Hub-and-Spoke Control Plane](#hub-and-spoke-control-plane)
  - [Ephemeral Hybrid Build Infrastructure](#ephemeral-hybrid-build-infrastructure)
  - [Kubernetes-Native Multi-Tenancy with Capsule](#kubernetes-native-multi-tenancy-with-capsule)
  - [Crossplane as the Application Deployment Abstraction](#crossplane-as-the-application-deployment-abstraction)
  - [Immutable Releases via OCI Images](#immutable-releases-via-oci-images)
- [Technology Selection Summary](#technology-selection-summary)
- [Alignment with Quality Goals](#alignment-with-quality-goals)

---

This section documents the fundamental architectural decisions that shape Catalyst Forge. Each decision
represents a deliberate trade-off made to satisfy the quality goals and constraints defined in
Section 2 (Architecture Constraints & Quality Goals) while addressing the business context described
in Section 3 (Context & Scope). Together, these decisions form the strategic foundation upon which
the building blocks, runtime flows, and deployment topology in Sections 5–7 are constructed.

## Key Architectural Decisions

### GitOps as the Foundation

**Decision**: All infrastructure and application state is defined declaratively in Git repositories
and continuously reconciled into clusters by GitOps operators.

Catalyst Forge treats Git as the single source of truth for the entire platform. Three categories
of repositories capture different aspects of state:

- **Source Repositories**: Application code, tests, and project configuration (including pipeline
  definitions and deployment specifications).
- **GitOps Repositories**: Environment release manifests that declare which releases are deployed
  to which environments. GitOps operators watch these repositories and apply changes to runtime
  clusters.
- **Platform / XRD Repositories**: Crossplane compositions, XRDs, and platform service definitions
  that encode the "Golden Paths" maintained by the SRE team.

This separation ensures that application teams own their source and release flows, while the SRE
team centrally governs the infrastructure abstractions that all deployments consume.

**Rationale**:

- **Auditability**: Every change to infrastructure or deployment state is captured as a Git commit,
  providing a complete audit trail without additional tooling.
- **Disaster Recovery**: The entire platform state can be reconstructed from Git repositories,
  reducing RPO to the last successful commit and simplifying RTO to a bootstrap procedure.
- **Developer Experience**: Engineers interact with familiar Git workflows (branches, pull requests,
  code review) rather than learning proprietary deployment interfaces.
- **Drift Prevention**: Continuous reconciliation detects and corrects configuration drift
  automatically, eliminating the "ClickOps" anti-pattern described in Section 1.

**Trade-offs**:

- Requires discipline around Git hygiene and branch protection; misconfigured repositories can
  block deployments.
- Reconciliation latency (typically minutes) means GitOps is not suitable for real-time control
  loops; the platform accepts eventual consistency for deployment state.

The GitOps deployment flow is depicted in `L2_Deployment` and detailed in Section 6 (Runtime View).

---

### Hub-and-Spoke Control Plane

**Decision**: A single Platform Cluster hosts the control plane components (Platform API,
Orchestrator, GitOps operators, Crossplane, identity services) and provisions isolated Runtime
Clusters for tenant workloads.

Rather than distributing control plane responsibilities across clusters, Catalyst Forge centralizes
orchestration, policy enforcement, and infrastructure management in one highly available Platform
Cluster. Runtime Clusters are provisioned and configured exclusively through Crossplane and GitOps
flows originating from the Platform Cluster.

**Rationale**:

- **Operational Simplicity**: A single control plane reduces the operational surface area for the
  SRE team. Upgrades, monitoring, and incident response concentrate on one cluster rather than many.
- **Consistent Policy Enforcement**: Security policies, cost controls, and compliance requirements
  are applied uniformly because all provisioning flows through the same control plane.
- **Scalability**: Adding new Runtime Clusters does not require deploying additional control plane
  infrastructure; the Platform Cluster scales horizontally to manage more clusters.
- **Blast Radius Isolation**: A failure in one Runtime Cluster does not affect others or the control
  plane. Conversely, control plane issues are isolated from running workloads (existing deployments
  continue to operate even if the Platform Cluster is temporarily unavailable).

**Trade-offs**:

- The Platform Cluster is a critical dependency; its availability directly affects the ability to
  deploy new changes or provision new resources. High availability across multiple availability
  zones and documented recovery procedures mitigate this risk (see Section 8, Operational View).
- Network latency between the Platform Cluster and Runtime Clusters in different regions may affect
  reconciliation speed; the architecture accepts this latency in favor of centralized control.

The hub-and-spoke topology is illustrated in `L3_Deployment` and `L3_Network_View`.

---

### Ephemeral Hybrid Build Infrastructure

**Decision**: CI pipelines are orchestrated from the Platform Cluster, but compute-intensive build
and test tasks are executed on remote worker pools (bare-metal machines in Hetzner) connected via
a task queue (NATS) over mTLS.

Build workloads have fundamentally different resource profiles than control plane services: they
are CPU and memory intensive, bursty, and benefit from fast local storage. Rather than scaling the
Platform Cluster to accommodate these spikes, Catalyst Forge offloads builds to purpose-built
infrastructure optimized for cost and performance.

**Rationale**:

- **Cost Efficiency**: Bare-metal runners in Hetzner provide significantly better price-performance
  for build workloads compared to cloud VMs. The platform pays for build capacity only when builds
  are running.
- **Control Plane Stability**: Isolating build workloads prevents resource contention from affecting
  the Platform API, GitOps operators, or Crossplane reconciliation loops.
- **Scalability**: Worker pools can scale independently of the control plane. Adding more workers
  increases build throughput without architectural changes.
- **Security**: Workers connect inbound to the Platform Cluster via mTLS using certificates issued
  by AWS PCA. No inbound network paths to workers are required, reducing attack surface.

**Trade-offs**:

- Introduces operational complexity: the SRE team must manage infrastructure outside AWS (Hetzner
  machines, NATS cluster, certificate lifecycle).
- Network latency and reliability between AWS and Hetzner affect build queue responsiveness; the
  architecture tolerates transient connectivity issues through task retries and durable queues.

The hybrid build flow is depicted in `L2_CI_CD` and detailed in `L3_Orchestrator`.

---

### Kubernetes-Native Multi-Tenancy with Capsule

**Decision**: Runtime Clusters host multiple tenants, with isolation enforced by Capsule (a
Kubernetes multi-tenancy operator) through namespace boundaries, network policies, and resource
quotas.

Rather than provisioning dedicated clusters per tenant (which would increase cost and operational
burden), Catalyst Forge shares Runtime Clusters across teams while enforcing strict isolation at
the namespace level. Capsule translates high-level tenant policies into Kubernetes-native constructs.

**Rationale**:

- **Resource Efficiency**: Shared clusters achieve higher utilization than dedicated clusters,
  reducing infrastructure costs.
- **Faster Provisioning**: Creating a new tenant environment is a namespace operation (seconds)
  rather than a cluster provisioning operation (minutes to hours).
- **Centralized Policy**: The SRE team defines tenant policies once; Capsule enforces them
  consistently across all environments without per-namespace configuration.
- **Kubernetes-Native**: Capsule integrates with standard Kubernetes RBAC and network policies,
  avoiding proprietary isolation mechanisms.

**Trade-offs**:

- Tenants share cluster-level resources (control plane, node pools, service mesh); a misbehaving
  tenant can theoretically affect others despite namespace isolation. Capsule's resource quotas
  and network policies mitigate but do not eliminate this risk.
- Some workloads with strict compliance requirements may still need dedicated clusters; the
  architecture supports this as an exception, not the default.

Tenant isolation and environment management are covered in Section 6 (Runtime View, Scenario 3:
Tenant Onboarding) and Section 9 (Cross-cutting Concepts).

---

### Crossplane as the Application Deployment Abstraction

**Decision**: Application deployments are expressed as Crossplane Composite Resources (XRs), which
the SRE team defines through XRDs and Compositions. Developers declare *what* their application
needs; Crossplane generates the underlying Kubernetes resources (Deployments, Services,
PersistentVolumeClaims, ConfigMaps, and related objects) according to platform-approved patterns.

Crossplane extends Kubernetes with custom resource definitions (XRDs) that represent deployment
patterns—the "Golden Paths" introduced in Section 1. When a developer creates an XR instance
(for example, an `App` or `Secret` XR), Crossplane's Composition functions render the
complete set of Kubernetes-native resources and CRDs required to run that application: workload controllers,
service discovery, storage, networking policies, and any supporting configuration. This approach
abstracts the complexity of assembling multiple Kubernetes primitives into a single, opinionated
declaration.

The same Crossplane model extends to cloud infrastructure when applications require resources
beyond the cluster boundary. XRDs for databases, object storage, or message queues generate the
necessary AWS resources (RDS instances, S3 buckets, etc.) alongside the in-cluster resources that
connect to them. However, the primary value of Crossplane in Catalyst Forge is as the **application
deployment abstraction layer**, not merely as a cloud resource provisioner.

**Rationale**:

- **Simplified Developer Experience**: Developers express intent ("I need a web service with
  persistent storage") rather than assembling Deployments, PVCs, Services, and NetworkPolicies
  manually. The platform handles the implementation details.
- **Enforced Standards**: Compositions encode security policies, resource limits, labeling
  conventions, and operational requirements. Every application deployed through the platform
  inherits these standards automatically.
- **Consistent Patterns**: All applications follow the same deployment patterns, making them
  easier to operate, monitor, and debug. New team members can understand any service because they
  all use the same abstractions.
- **Extensibility to Cloud Resources**: When applications need managed cloud services, the same
  XRD model applies. Developers use familiar patterns; Crossplane provisions the underlying AWS
  resources and wires them to in-cluster workloads.
- **GitOps Integration**: XR instances are standard Kubernetes resources, fitting naturally into
  the GitOps workflow. Application deployments follow the same pull request and reconciliation
  flow as any other configuration change.

**Trade-offs**:

- Adds abstraction complexity; debugging issues may require understanding both the XR layer and
  the generated Kubernetes resources.
- Crossplane's reconciliation model introduces latency between declaring a resource and its
  availability; the architecture accepts this for the benefits of declarative management.
- Developers must learn the platform's XRD contracts rather than writing raw Kubernetes manifests;
  this is intentional, as it ensures all deployments conform to platform standards.

Crossplane's role in the deployment flow is shown in `L2_Deployment` and `L3_Deployment`.

---

### Immutable Releases via OCI Images

**Decision**: Releases are packaged as immutable OCI images containing rendered Kubernetes manifests
and artifact references. Deployments reference releases by commit SHA, ensuring reproducibility.

When a release is created, the platform renders all Kubernetes resource definitions (including
Crossplane XRs) and packages them into an OCI image stored in the container registry. The GitOps
repository contains lightweight ReleasePointer resources that reference the commit SHA; the GitOps
operator extracts the corresponding OCI image and applies its contents.

**Rationale**:

- **Immutability**: Once created, a release cannot be modified. Deploying the same commit SHA to
  any environment always produces identical resources.
- **Auditability**: The complete deployment package is preserved; auditors can inspect exactly what
  was deployed at any point in time.
- **Efficient Storage**: OCI registries provide content-addressable storage with layer deduplication,
  reducing storage costs for similar releases.
- **Decoupled Versioning**: Artifact versions (container images, binaries) and release versions
  (Kubernetes manifests) evolve independently, enabling resource-only changes without rebuilding
  artifacts.

**Trade-offs**:

- Requires a custom Argo CD plugin to extract resources from OCI images rather than directly from
  Git; this adds operational complexity.
- Release OCI images must be available in the registry for deployments to succeed; registry
  availability becomes a deployment dependency.

The OCI-based release flow is detailed in Section 6 (Runtime View, Scenario 1: The Build Pipeline).

---

## Technology Selection Summary

The following table summarizes the primary technologies selected to implement each strategic
decision:

| Decision | Primary Technologies | Rationale |
| :--- | :--- | :--- |
| GitOps Foundation | Argo CD, GitHub | Mature GitOps operator with strong Kubernetes integration; GitHub as existing SCM standard |
| Hub-and-Spoke Control Plane | Amazon EKS, Crossplane | Managed Kubernetes reduces operational burden; Crossplane provides declarative cluster provisioning |
| Hybrid Build Infrastructure | NATS JetStream, Hetzner bare-metal, AWS PCA | High-performance messaging, cost-effective compute, managed PKI for mTLS |
| Multi-Tenancy | Capsule | Kubernetes-native multi-tenancy without cluster proliferation |
| Application Deployment Abstraction | Crossplane XRDs/Compositions | Opinionated deployment patterns generating K8s resources; extensible to cloud infrastructure |
| Immutable Releases | OCI Registry (ECR), Custom Argo CD Plugin | Standard container registry infrastructure; reproducible deployments |
| Identity and Authentication | Keycloak, GitHub OIDC, AWS PCA (SPIFFE) | Federated identity for users; SPIFFE-compatible workload identity |
| Service Mesh | Istio | mTLS, traffic management, and observability for service-to-service communication |
| Observability | Grafana Cloud | Managed observability reduces operational burden; unified logs, metrics, and traces |

---

## Alignment with Quality Goals

Each strategic decision directly supports the quality goals defined in Section 2:

| Quality Goal | Supporting Decisions |
| :--- | :--- |
| **Availability** | Hub-and-spoke isolates control plane from workload failures; GitOps enables rapid recovery from Git |
| **Scalability** | Crossplane provisions clusters on demand; hybrid build infrastructure scales independently |
| **Performance / Latency** | Ephemeral workers with build caching minimize pipeline start times; GitOps reconciliation optimized for throughput |
| **Security / Compliance** | mTLS everywhere (Istio, AWS PCA); Capsule enforces tenant isolation; Git audit trail |
| **Operability** | Centralized control plane simplifies operations; declarative state enables self-healing |
| **Cost Efficiency** | Bare-metal build workers; shared multi-tenant clusters; Karpenter-managed autoscaling |

---

The decisions documented in this section provide the strategic context for understanding the
detailed building blocks (Section 5), runtime scenarios (Section 6), deployment topology (Section 7),
operational procedures (Section 8), and cross-cutting concerns (Section 9) that follow.
