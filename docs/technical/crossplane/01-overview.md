# Crossplane Overview

## Table of Contents

- [Introduction](#introduction)
- [Crossplane's Role in Catalyst Forge](#crossplanes-role-in-catalyst-forge)
  - [Application Deployment Abstraction Layer](#application-deployment-abstraction-layer)
  - [Golden Paths Philosophy](#golden-paths-philosophy)
  - [Scope and Boundaries](#scope-and-boundaries)
- [Architecture Overview](#architecture-overview)
  - [The Crossplane Model](#the-crossplane-model)
  - [XRDs: Defining the Abstractions](#xrds-defining-the-abstractions)
  - [Compositions: Implementing the Patterns](#compositions-implementing-the-patterns)
  - [Composition Functions: Custom Logic](#composition-functions-custom-logic)
  - [Managed Resources: The Final Output](#managed-resources-the-final-output)
- [Integration with Platform Components](#integration-with-platform-components)
  - [GitOps Operator (Argo CD)](#gitops-operator-argo-cd)
  - [Platform Operator](#platform-operator)
  - [Custom Management Plugin (CMP)](#custom-management-plugin-cmp)
  - [Environment Configuration System](#environment-configuration-system)
- [Deployment Flow](#deployment-flow)
  - [Release Creation](#release-creation)
  - [GitOps Reconciliation](#gitops-reconciliation)
  - [Crossplane Reconciliation](#crossplane-reconciliation)
  - [Resource Lifecycle](#resource-lifecycle)
- [Why Crossplane?](#why-crossplane)
  - [Compared to Helm](#compared-to-helm)
  - [Compared to Raw Kubernetes Manifests](#compared-to-raw-kubernetes-manifests)
  - [Compared to Terraform](#compared-to-terraform)
  - [Key Benefits in Catalyst Forge](#key-benefits-in-catalyst-forge)
- [Key Concepts](#key-concepts)
- [What's Next](#whats-next)
- [Open Questions](#open-questions)

---

## Introduction

**Crossplane** is a Kubernetes-native infrastructure orchestration engine that extends the Kubernetes API with custom resource definitions (CRDs) to manage both in-cluster resources and external cloud infrastructure. In Catalyst Forge, Crossplane serves as the **application deployment abstraction layer**, providing opinionated patterns (Golden Paths) that simplify how developers deploy applications while enforcing platform standards for security, observability, and operational best practices.

Unlike traditional Infrastructure as Code tools that operate outside the Kubernetes control plane, Crossplane runs inside Kubernetes and uses the same declarative reconciliation model that powers Kubernetes itself. This means all infrastructure—from application Deployments to AWS RDS databases—is managed through Kubernetes resources, enabling a unified GitOps workflow and consistent operational model across the entire platform.

**Crossplane's Primary Role**: While Crossplane *can* provision cloud resources (and does so when applications require managed services like databases), its primary value in Catalyst Forge is as the **application deployment abstraction layer**. It transforms high-level developer intent ("I need a web service with persistent storage") into the complete set of Kubernetes-native resources required to run that application safely in production.

This document provides a high-level overview of how Crossplane functions within Catalyst Forge.

### Recommended Reading Paths

Choose a reading path based on your role and goals:

**Quick Overview** (30 minutes):
- Read this document (01) only

**Application Developer** (2-3 hours):
- `01-overview.md` - Understand Crossplane's role
- `04-xrd-design-and-evolution.md` - Learn available XRDs (App, Database, Network, etc.)
- `05-reference-resolution.md` - How to wire dependencies between resources
- `02-environment-configuration.md` - How environment-specific values work (basics)

**Platform Operator** (4-6 hours):
- `01-overview.md` - Understand Crossplane's role
- `02-environment-configuration.md` - How to configure environments
- `07-deployment-integration.md` - Deployment flow and troubleshooting
- `03-composition-versioning.md` - How to manage composition versions
- `06-composition-functions.md` - How composition functions work

**Platform Engineer / Implementer** (Full day):
- Read all documents 01-07 in sequence

For detailed implementation specifications, see the other documents in this series:

- `02-environment-configuration.md` - Environment-specific configuration system
- `03-composition-versioning.md` - Composition lifecycle and versioning
- `04-xrd-design-and-evolution.md` - XRD catalog and schema evolution
- `05-reference-resolution.md` - Cross-resource reference system
- `06-composition-functions.md` - Custom composition function development
- `07-deployment-integration.md` - Integration with the deployment pipeline

For the broader architectural context, see:

- `architecture/04-solution-strategy.md` - Strategic decision to use Crossplane
- `architecture/05-building-block-view.md` - Crossplane as a component
- `architecture/06-runtime-view.md` - Scenario 4: Application Deployment
- `architecture/07-deployment-view.md` - Where Crossplane is deployed

---

## Crossplane's Role in Catalyst Forge

### Application Deployment Abstraction Layer

Crossplane acts as the **abstraction layer between developer intent and Kubernetes complexity**. Rather than requiring developers to manually assemble Deployments, Services, ConfigMaps, PersistentVolumeClaims, NetworkPolicies, and other Kubernetes primitives, Crossplane provides high-level abstractions that generate all necessary resources automatically.

**Developer Experience Without Crossplane**:

A developer deploying a stateful web service would need to create and maintain:
- A Deployment (with container specs, resource limits, probes, security contexts)
- A Service (for internal discovery)
- A PersistentVolumeClaim (for storage)
- ConfigMaps (for application configuration)
- Secrets (for credentials)
- NetworkPolicies (for tenant isolation)
- Appropriate labels for observability, cost attribution, and service mesh integration

This requires deep Kubernetes expertise and creates opportunities for configuration drift when different teams implement these patterns differently.

**Developer Experience With Crossplane**:

The same developer creates a single Crossplane Composite Resource (XR) that declares *what* they need:

```yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: my-web-service
spec:
  image: "myapp/web-service:v1.2.3"
  replicas: 3
  persistence:
    enabled: true
    size: "10Gi"
```

Crossplane's Composition functions read this declaration, merge it with environment-specific configuration (see `02-environment-configuration.md`), and generate all the necessary Kubernetes resources according to platform-approved patterns. The developer focuses on application requirements; the platform handles implementation details.

### Golden Paths Philosophy

**Golden Paths** are opinionated infrastructure and application templates that encode the SRE team's expertise into reusable patterns. Rather than allowing each team to reinvent deployment configurations, Golden Paths provide pre-approved, production-ready patterns that satisfy security, compliance, and operational requirements by default.

Crossplane implements Golden Paths through **Compositions**—the templates that define how high-level XRs are transformed into concrete Kubernetes resources. When an SRE team improves a Composition (for example, adding a new security policy or optimizing resource requests), all applications using that Composition benefit automatically on their next deployment.

**Examples of Golden Paths in Catalyst Forge**:

- **Stateless Web Service**: Deployment with HorizontalPodAutoscaler, Service with Istio integration, appropriate labels for observability
- **Stateful Service**: StatefulSet with persistent storage, headless Service, backup policies, resource quotas
- **Batch Job**: Job or CronJob with retry policies, resource limits, log aggregation
- **Database**: RDS instance provisioned via the Upbound AWS provider family, connection secrets synchronized to cluster, backup schedule configured

Each Golden Path encapsulates years of operational experience, ensuring that every deployment starts from a known-good baseline rather than requiring teams to rediscover best practices.

### Scope and Boundaries

**What Crossplane Manages in Catalyst Forge**:

1. **Application Resources**: Deployments, StatefulSets, Jobs, CronJobs, Services, and related Kubernetes workload primitives
2. **Storage Resources**: PersistentVolumeClaims, volume snapshots, backup policies
3. **Configuration Resources**: ConfigMaps, Secrets (coordination with External Secrets Operator)
4. **Networking Resources**: Services, Ingress, network policies (coordination with Istio)
5. **Cloud Resources (when required)**: AWS RDS, S3 buckets, ElastiCache, and other managed services when applications need infrastructure beyond the cluster boundary

**What Crossplane Does NOT Manage**:

1. **CI/CD Pipelines**: Build and test execution is managed by Argo Workflows and the Worker Pool
2. **Source Code**: Application code lives in Git repositories and is built into container images
3. **Observability Infrastructure**: Grafana Cloud and observability agents are external platform dependencies (though their configuration may be managed via Crossplane)

**Important Note on Platform Services**: While the Platform Cluster provisions Runtime Clusters through Crossplane, each Runtime Cluster also has its own Crossplane instance that manages **platform resources** (Istio, Karpenter, External DNS, and other Cluster Chassis services) as Crossplane XRs. These platform XRs are defined in the GitOps repository and applied by Argo CD, then reconciled by Crossplane to generate the underlying Kubernetes resources that implement the platform services. This ensures platform services follow the same declarative, versioned, and environment-aware patterns as application resources. Provider-backed resources use the Upbound AWS provider family where cloud dependencies are required.

Crossplane's scope covers both **platform resources** (deployed once per cluster to provide foundational capabilities) and **application resources** (deployed per application to run workloads).

---

## Architecture Overview

### The Crossplane Model

Crossplane extends Kubernetes with a layered abstraction model:

```
XRD (Composite Resource Definition)
  ↓ defines schema for
Composite Resource (XR)
  ↓ instance of
Composition
  ↓ uses
Composition Functions
  ↓ generate
Managed Resources (Kubernetes objects)
```

**Key Principle**: Each layer transforms high-level abstractions into lower-level resources through declarative configuration and custom logic. The entire process is driven by Kubernetes reconciliation loops—no external orchestrators or state machines required.

### XRDs: Defining the Abstractions

**XRDs (Composite Resource Definitions)** are Kubernetes CRDs that define the schema for the platform's Golden Paths. They specify what fields developers can configure when deploying an application.

An XRD defines:
- **API group and version**: e.g., `forge.projectcatalyst.io/v1alpha1`
- **Kind**: e.g., `App`, `Database`, `Secret`
- **Schema**: The fields developers can specify (image, replicas, resources, etc.)
- **Composition selection**: How to select which Composition implements this XRD

**Example XRD Catalog in Catalyst Forge** (see `04-xrd-design-and-evolution.md` for complete catalog):

| XRD Kind | Purpose | Generates |
|----------|---------|-----------|
| `App` | Stateless web services | Deployment, Service, HPA, ConfigMap |
| `StatefulApp` | Stateful services with persistent storage | StatefulSet, Service, PVC, backup policies |
| `Job` | One-time batch workloads | Job with retry and timeout policies |
| `CronJob` | Scheduled batch workloads | CronJob with schedule and concurrency control |
| `Network` | Service exposure and routing | Ingress, Gateway, TLS certificates |
| `Secret` | Application secrets | ExternalSecret, Kubernetes Secret |
| `Database` | Managed database instances | AWS RDS (production) or Bitnami charts (dev) |

XRDs are published as part of the **Platform Repository** and versioned alongside Compositions. They represent the contract between the platform and application teams.

### Compositions: Implementing the Patterns

**Compositions** are the templates that define *how* to transform an XR instance into concrete resources. They encode the platform's operational knowledge into declarative configurations.

A Composition specifies:
- **Resource templates**: The base Kubernetes resources to create (Deployment, Service, etc.)
- **Patches**: How to inject values from the XR spec into those resources
- **Function pipeline**: Custom Composition Functions to execute for advanced logic
- **Resource dependencies**: Ordering and relationships between generated resources

**Example: Simplified App Composition**:

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: app-v1
  labels:
    crossplane.io/xrd: apps.forge.projectcatalyst.io
    channel: stable
spec:
  compositeTypeRef:
    apiVersion: forge.projectcatalyst.io/v1alpha1
    kind: App
  mode: Pipeline
  pipeline:
    - step: environment-configs
      functionRef:
        name: function-environment-configs
      # Loads EnvironmentConfig resources and makes them available to subsequent steps
    - step: render-resources
      functionRef:
        name: function-app-v1
      # Generates all Kubernetes resources (Deployment, Service, ConfigMap, etc.)
      # based on XR spec, EnvironmentConfig values, and platform defaults
```

In **Pipeline mode**, the composition functions (`function-app-v1`) generate and return the desired Kubernetes resources programmatically. There is no `resources` field - the function itself creates the Deployment, Service, ConfigMap, and other resources based on the XR spec and environment configuration.

This is fundamentally different from the older **Resources + Patches** approach where you'd define base resources in the Composition and apply patches. With functions, all resource generation logic lives in code, providing more flexibility for complex transformations, conditional logic, and dynamic resource generation.

Compositions are versioned and evolve over time as platform requirements change (see `03-composition-versioning.md`). Multiple versions can coexist, allowing gradual migration between major versions.

### Composition Functions

**Composition Functions** are custom programs that execute during the Composition rendering process. They enable complex transformation logic that goes beyond simple field patching.

Catalyst Forge uses Composition Functions for:
- **Environment Configuration Resolution**: Loading and merging EnvironmentConfig values (see `02-environment-configuration.md`)
- **Reference Resolution**: Resolving cross-resource references like `outputs/database/endpoint` (see `05-reference-resolution.md`)
- **Conditional Logic**: Generating different resources based on environment tier (dev vs production)
- **Value Transformation**: Computing derived values (e.g., generating resource names, calculating resource limits)

Functions run in a pipeline: each function receives the XR, current state of generated resources, and environment context, then returns modified resources. This model is composable—multiple functions can collaborate to implement complex patterns.

See `06-composition-functions.md` for complete specifications on writing and versioning composition functions.

### Composed Resources: The Final Output

**Composed Resources** are the actual Kubernetes objects created by Crossplane after running Compositions and Functions. These are typically standard Kubernetes resources (Deployments, Services, ConfigMaps, etc.) that the Kubernetes control plane schedules and manages.

**Important Terminology Distinction**:

In Crossplane terminology, there are two types of generated resources:

1. **Composed Resources**: Native Kubernetes resources (Deployments, Services, ConfigMaps, PVCs, etc.)
   - Created and managed entirely within the Kubernetes cluster
   - From the cluster's perspective, identical to resources created with `kubectl apply`
   - The most common output from composition functions

2. **Managed Resources (MRs)**: Provider-managed external resources (RDS instances, S3 buckets, etc.)
   - Represent external services in a Crossplane Provider (AWS Provider, Azure Provider, etc.)
   - Created and managed outside the cluster by the Provider
   - Map to actual infrastructure in the cloud provider
   - May also be generated by composition functions when applications need cloud resources

Composition functions typically generate **composed resources** (native Kubernetes objects), and sometimes also generate **managed resources** when applications require external infrastructure like databases or object storage.

All generated resources (both composed and managed) have an `ownerReference` pointing to the parent XR, ensuring automatic cleanup through Kubernetes garbage collection when the XR is deleted (see Resource Lifecycle section below).

---

## Integration with Platform Components

Crossplane does not operate in isolation—it integrates deeply with Catalyst Forge's GitOps and cluster management systems. See `architecture/05-building-block-view.md` (Deployment System section) for complete component responsibilities and `architecture/06-runtime-view.md` for runtime scenarios.

### GitOps Operator (Argo CD)

**Argo CD** watches the GitOps Repository and applies Kubernetes resources (including Crossplane XRs) to clusters (see `architecture/05-building-block-view.md:268-279`).

**Crossplane-Specific Aspects**:

- **XRs as First-Class Resources**: Argo CD treats Crossplane XRs like any other Kubernetes resource during sync operations. It doesn't need to understand the Crossplane abstraction model—it simply applies XR manifests to the cluster.
- **XR Lifecycle Visibility**: Argo CD's health assessment can track XR status conditions, providing visibility into whether Crossplane has successfully reconciled an XR into its managed resources.
- **Separation of Concerns**: Argo CD handles declarative deployment (Git → Cluster), while Crossplane handles resource generation (XR → Managed Resources).

For the complete deployment flow, see `architecture/06-runtime-view.md:386-493` (Scenario 4: Application Deployment).

### Platform Operator

The **Platform Operator** manages cluster and environment lifecycle (see `architecture/05-building-block-view.md:311-327`).

**Crossplane-Specific Aspects**:

The Platform Operator's key interaction with Crossplane is **EnvironmentConfig creation**. When a new environment is provisioned:

1. Platform Operator creates the namespace on the target Runtime Cluster
2. Platform Operator creates a **cluster-scoped EnvironmentConfig** for that environment (selected via labels such as `forge.projectcatalyst.io/environment=<namespace>`) that carries environment defaults and per-XR overrides
3. Crossplane Composition Functions later read these EnvironmentConfigs during XR reconciliation to inject environment-aware values

This ensures that the same XR (from a Release OCI image) can deploy to development, staging, and production with different configurations without modifying the release itself.

See `02-environment-configuration.md` for complete EnvironmentConfig specifications and `architecture/06-runtime-view.md:281-383` for the environment creation flow.

### Custom Management Plugin (CMP)

The **Custom Management Plugin** extracts Kubernetes manifests from Release OCI images (see `architecture/05-building-block-view.md:281-293`).

**Crossplane-Specific Aspects**:

The CMP's critical role for Crossplane is **Composition version selector injection**. After extracting XRs from a Release OCI image, CMP modifies them before Argo CD applies them:

- **Channel-Based Selection**: CMP reads the environment's `version.yaml` and injects labels like `channel: dev` or `channel: stable` onto XRs. Crossplane uses these labels to select the appropriate Composition version.
- **Environment-Independent Releases**: Because version selection happens at deployment time (not build time), the same Release OCI image can use different Composition versions in different environments.
- **Progressive Rollout**: Environments can independently upgrade to newer Composition versions by changing their channel (dev → stable) without rebuilding or re-releasing applications.

**Example**:
```yaml
# Release OCI contains generic XR (no version selector)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: my-service
spec:
  image: "myapp:v1.2.3"

# CMP injects label based on environment's version.yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: my-service
  labels:
    crossplane.io/composition-channel: stable  # Added by CMP
spec:
  image: "myapp:v1.2.3"
```

For complete CMP implementation details and version selection rules, see `07-deployment-integration.md` and `03-composition-versioning.md`.

### Environment Configuration System

The **EnvironmentConfig** system provides environment-specific values to Crossplane Compositions during reconciliation. This is how the same release (containing generic XRs) can deploy to development, staging, and production with different configurations.

**Two-Tier Model**:

1. **Cluster-Wide EnvironmentConfig**: Contains environment metadata (region, domain, log level) and cluster-wide defaults for each XRD kind. Always named `cluster`.
2. **Per-Environment EnvironmentConfig**: One per namespace (environment boundary) with environment defaults and per-XR overrides, selected via labels such as `forge.projectcatalyst.io/environment=<namespace>`.

**Precedence Chain** (lowest to highest priority):

1. **Composition Defaults** (function code)
2. **Cluster-Wide Defaults** (cluster EnvironmentConfig)
3. **Environment Defaults and Overrides** (per-environment EnvironmentConfig, including `spec.overrides.<xr-name>`)
4. **XR Spec Values** (developer intent)

This precedence model ensures that:
- Developers can specify reasonable defaults
- Operators can enforce environment-specific policies and overrides
- The platform can provide safe baseline configurations

**Integration with Crossplane**:

Every Composition includes a `function-environment-configs` step that loads the relevant EnvironmentConfigs and makes their values available to subsequent Composition Functions. Custom functions use these values to make environment-aware decisions when generating resources. The canonical examples and merge rules are centralized in `02-environment-configuration.md`; other documents reference that section instead of repeating the full detail.

---

## Deployment Flow

This section traces how Crossplane fits into the application deployment flow. See `architecture/06-runtime-view.md:386-493` (Scenario 4: Application Deployment) for the complete end-to-end flow.

### Release Creation

Releases are created by the CI/CD pipeline (see `architecture/06-runtime-view.md:43-163`, Scenario 1: The Build Pipeline, Phase 4: Release).

**Crossplane-Specific Aspects**:

The Worker Service renders Kubernetes manifests that include **Crossplane XRs** with:

- **Placeholder Values**: XRs in the Release OCI image don't contain environment-specific values. Instead, they reference EnvironmentConfig fields that will be resolved at deployment time.
- **Cross-Resource References**: XRs may include references to other resources (e.g., `outputs/database/endpoint`) that will be resolved during Crossplane reconciliation (see `05-reference-resolution.md`).
- **No Composition Selectors**: XRs in Release OCI images don't specify which Composition version to use. The CMP injects these selectors during deployment based on the target environment's configuration.

**Key Difference from Raw Manifests**: Unlike raw Kubernetes manifests that are applied directly, XRs are high-level abstractions that Crossplane will transform during reconciliation. The Release OCI image contains the developer's *intent*, not the final Kubernetes resources.

### GitOps Reconciliation

After a release is created, it's deployed by updating a ReleasePointer in the GitOps Repository (see `architecture/06-runtime-view.md:404-440`).

**Crossplane-Specific Aspects**:

1. **CMP Extracts XRs**: The CMP pulls the Release OCI image and extracts Crossplane XRs (along with any raw Kubernetes resources)
2. **Version Selector Injection**: CMP reads the environment's `version.yaml` and injects Composition channel/version labels onto XRs (see CMP section above)
3. **Argo CD Applies XRs**: Argo CD applies the XR manifests to the Runtime Cluster's namespace
4. **Crossplane Takes Over**: Once XRs exist in the cluster, Crossplane begins reconciliation (see next section)

**Environment Agnosticism Through EnvironmentConfig**:

The same Release OCI image (containing generic XRs) can deploy to multiple environments:

```
# Same release SHA in three environments
/k8s/runtime-us-west-2/team-alpha-dev/my-org/my-service/release.yaml      → development config
/k8s/runtime-us-west-2/team-alpha-staging/my-org/my-service/release.yaml  → staging config
/k8s/runtime-us-west-2/team-alpha-prod/my-org/my-service/release.yaml     → production config
```

Each environment has its own EnvironmentConfig that provides environment-specific values during Crossplane reconciliation. No release re-creation required.

### Crossplane Reconciliation

Once Argo CD applies XRs to the cluster, Crossplane's reconciliation process transforms them into concrete Kubernetes resources. The general flow is documented in `architecture/06-runtime-view.md:442-461`.

**Crossplane-Specific Reconciliation Steps**:

1. **Composition Selection**: Crossplane reads the labels injected by CMP (e.g., `crossplane.io/composition-channel: stable`) and selects the matching Composition version
2. **EnvironmentConfig Loading**: The first function in the Composition pipeline (`function-environment-configs`) loads both cluster-wide and per-project EnvironmentConfigs for the target namespace
3. **Value Merging**: Subsequent Composition Functions merge values using the four-layer precedence chain:
   - Layer 1: Composition defaults (baseline safe values)
   - Layer 2: Cluster-wide EnvironmentConfig defaults (environment-level policies)
   - Layer 3: XR spec values (developer intent from the release)
   - Layer 4: Per-project EnvironmentConfig overrides (operator overrides for specific apps)
4. **Reference Resolution**: Functions resolve cross-resource references like `outputs/database/endpoint` to actual values from other XRs (see `05-reference-resolution.md`)
5. **Resource Generation**: Functions generate the complete set of Kubernetes resources (Deployments, Services, ConfigMaps, PVCs, etc.) and/or Managed Resources (RDS instances, S3 buckets)
6. **Resource Application**: Crossplane creates/updates all generated resources in the cluster with `ownerReferences` pointing to the parent XR
7. **Status Propagation**: Crossplane aggregates status from all managed resources and updates the XR's status conditions

**Continuous Reconciliation and Drift Correction**:

Crossplane reconciles every XR periodically (typically every 1-10 minutes, configurable). This enables:
- **Drift Correction**: Manual changes to managed resources (e.g., `kubectl edit deployment`) are automatically reverted to match the XR's desired state
- **EnvironmentConfig Updates**: Changes to environment configuration propagate to all XRs in that environment on their next reconciliation cycle
- **Dependency Updates**: If a referenced XR changes (e.g., database endpoint changes), dependent XRs are re-reconciled with the new values

For reconciliation timing configuration, see `07-deployment-integration.md`.

### Resource Lifecycle

**Crossplane-Specific Lifecycle Behaviors**:

- **Atomic Creation**: When an XR is created, Crossplane generates *all* managed resources before marking the XR as ready. Partial deployments don't occur—either all resources are created successfully, or the XR reports a failed condition.
- **Rolling Updates**: When an XR is updated (e.g., new container image), Crossplane re-runs the Composition pipeline and updates managed resources. Standard Kubernetes update strategies apply (Deployment rolling updates, StatefulSet ordered updates).
- **Cascading Deletion**: Deleting an XR automatically deletes all its managed resources via `ownerReference` garbage collection. No manual cleanup required.
- **Drift Correction**: Manual changes to managed resources (e.g., `kubectl edit`) are automatically reverted on the next reconciliation cycle. The XR is the immutable source of truth.

This ownership model ensures XRs remain the authoritative declaration of application state, preventing configuration drift.

---

## Why Crossplane?

Catalyst Forge selected Crossplane as the application deployment abstraction layer after evaluating multiple alternatives. For the strategic rationale, see `architecture/04-solution-strategy.md:169-218`. This section provides technical comparisons to help understand how Crossplane differs from other tools.

### Compared to Helm

**Helm** is a package manager for Kubernetes that templates YAML manifests and manages release lifecycle.

**Why Not Helm**:

1. **No Continuous Reconciliation**: Helm is an imperative tool—it applies changes at a point in time but doesn't continuously reconcile. Drift detection requires external tooling.
2. **Limited Environment Abstraction**: Helm values files provide environment-specific configuration, but the abstraction is limited to templating. Complex logic requires writing Go templates, which are difficult to test and debug.
3. **No Standard Library**: Every Helm chart defines its own interface. There's no standardized way to deploy a web service across different charts—each has different value schemas.
4. **Composition Limitations**: Helm cannot easily compose multiple charts or share values between them. Dependencies are managed via subcharts, which creates tight coupling.

**Where Helm Fits in Catalyst Forge**:

Helm is still used for **Platform Services** (Istio, Karpenter, etc.) that are deployed as part of the Cluster Chassis. These services are relatively static and don't require per-application customization. For application deployments, Crossplane provides better abstractions.

### Compared to Raw Kubernetes Manifests

**Raw Manifests** are plain YAML files applied directly to Kubernetes with `kubectl` or Argo CD.

**Why Not Raw Manifests**:

1. **No Abstraction**: Every team must manually assemble Deployments, Services, ConfigMaps, etc. This leads to inconsistency and knowledge duplication.
2. **No Environment Agnosticism**: Environment-specific values must be managed via external tools (Kustomize, templating). No standard pattern exists.
3. **No Policy Enforcement**: Nothing ensures that deployments follow platform standards (resource limits, labels, security contexts).
4. **High Cognitive Load**: Developers must understand Kubernetes deeply to deploy even simple applications.

**Where Raw Manifests Fit in Catalyst Forge**:

Crossplane Compositions generate raw Kubernetes manifests as their output. Developers can include raw manifests in their releases for edge cases not covered by XRDs, but this is discouraged in favor of extending the XRD catalog.

### Compared to Terraform

**Terraform** is an Infrastructure as Code tool that provisions and manages infrastructure via provider APIs.

**Why Not Terraform for Application Deployment**:

1. **External State Management**: Terraform requires external state storage and locking. Kubernetes uses etcd as the natural state store.
2. **Not Kubernetes-Native**: Terraform operates outside the Kubernetes control plane, requiring separate tooling for deployments.
3. **Imperative Plan-Apply**: Terraform's plan-apply workflow is imperative. Kubernetes reconciliation is declarative and continuous.
4. **No GitOps Integration**: Terraform doesn't integrate naturally with GitOps operators like Argo CD.

**Where Terraform Fits in Catalyst Forge**:

Terraform is used for **bootstrap infrastructure**: provisioning the Platform Cluster, Platform VPC, Egress VPC, Transit Gateway, and foundational IAM roles. After bootstrap, Crossplane handles all ongoing infrastructure provisioning (Runtime Clusters, databases, storage).

This separation ensures that day-to-day operations don't require Terraform runs, reducing operational complexity and enabling self-service provisioning.

### Key Benefits in Catalyst Forge

**1. Declarative and Continuous**:

Crossplane uses Kubernetes reconciliation loops, ensuring the system continuously converges toward the desired state. Drift is automatically corrected.

**2. Unified Abstraction Layer**:

The same XRD model works for in-cluster resources (Deployments, Services) and cloud resources (RDS, S3). Developers use a consistent interface regardless of infrastructure type.

**3. Enforced Standards**:

Compositions encode platform policies (security contexts, resource limits, labels) and apply them uniformly. Every deployment inherits best practices automatically.

**4. Environment Agnosticism**:

EnvironmentConfig decouples releases from environments. The same release works in dev, staging, and production without modification.

**5. GitOps Native**:

Crossplane XRs are standard Kubernetes resources, fitting naturally into GitOps workflows. Argo CD manages XRs like any other resource.

**6. Extensibility**:

Composition Functions allow custom logic without forking Crossplane. The SRE team can implement complex patterns while maintaining compatibility with the upstream project.

**7. Kubernetes-Native**:

Crossplane runs inside Kubernetes and uses Kubernetes RBAC, audit logging, and observability. No external orchestration required.

**8. Golden Paths Evolution**:

Compositions can evolve independently of application releases. Improving a Composition improves all applications using it—no per-application changes required.

---

## Key Concepts

This glossary defines key Crossplane and Catalyst Forge concepts. For complete specifications, see the linked technical documents.

**XRD (Composite Resource Definition)**:
A Kubernetes CRD that defines the schema for a platform abstraction. XRDs specify what fields developers can configure when deploying applications. Example: `App`, `Database`, `Secret`. See `04-xrd-design-and-evolution.md`.

**XR (Composite Resource)**:
An instance of an XRD. When a developer creates an XR, Crossplane reconciles it into managed resources according to the selected Composition. Example: An `App` XR with image `myapp:v1.2.3`.

**Composition**:
A template that defines how to transform an XR into managed resources. Compositions specify resource templates, patches, and Composition Functions. Multiple Compositions can implement the same XRD for different environments. See `03-composition-versioning.md`.

**Composition Function**:
A custom program that executes during Composition rendering. Functions enable complex transformation logic like environment configuration resolution and reference resolution. See `06-composition-functions.md`.

**Managed Resource**:
A Kubernetes resource created and managed by Crossplane. Managed resources are owned by their parent XR and are automatically deleted when the XR is deleted. Examples: Deployment, Service, PVC.

**EnvironmentConfig**:
A Kubernetes resource containing environment-specific configuration values. Crossplane Composition Functions load EnvironmentConfigs during reconciliation to inject environment-aware values. Two types: cluster-wide (named `cluster`) and per-environment (selected by `forge.projectcatalyst.io/environment=<namespace>`). See `02-environment-configuration.md`.

**Golden Path**:
An opinionated infrastructure or application template that encodes platform best practices. Golden Paths are implemented as Crossplane Compositions and ensure all deployments follow approved patterns.

**Release OCI Image**:
An OCI-format container image containing rendered Kubernetes manifests (including XRs) for a specific commit SHA. Immutable and versioned by commit. Extracted by the Custom Management Plugin during GitOps reconciliation.

**ReleasePointer**:
A lightweight Kubernetes resource in the GitOps Repository that references a commit SHA. Argo CD uses ReleasePointers to determine which Release OCI image to deploy.

**Custom Management Plugin (CMP)**:
An Argo CD plugin that extracts Kubernetes manifests from Release OCI images and injects Composition version selectors based on environment configuration. See `07-deployment-integration.md`.

**Channel**:
A version selection mechanism for Compositions. Channels (dev, stable) allow environments to automatically receive Composition updates without explicit version pinning. See `03-composition-versioning.md`.

**Four-Layer Precedence Chain**:
The merge strategy for resolving configuration values from multiple sources: (1) Composition defaults, (2) cluster-wide EnvironmentConfig, (3) per-environment defaults and overrides, (4) XR spec values. See `02-environment-configuration.md`.

**Reference Resolution**:
The mechanism for referencing values from other XRs. Four types: `outputs/` (public values), `connections/` (connection secrets), `secrets/` (secret resources), `configs/` (config resources). See `05-reference-resolution.md`.

---

## What's Next

This document provided a high-level overview of Crossplane in Catalyst Forge. To dive deeper into specific areas:

**Core Mechanisms**:

- `02-environment-configuration.md` - How environment-specific configuration works (EnvironmentConfig system, precedence chain)
- `03-composition-versioning.md` - How compositions evolve over time (channels, version pinning, migration)

**Platform Abstractions**:

- `04-xrd-design-and-evolution.md` - Complete catalog of XRDs available to developers (App, Database, Network, etc.)
- `05-reference-resolution.md` - How to wire dependencies between resources

**Implementation Details**:

- `06-composition-functions.md` - How composition functions work (for platform engineers)
- `07-deployment-integration.md` - How everything integrates with the deployment pipeline

**Architecture Context**:

- `architecture/04-solution-strategy.md` - Why Crossplane was chosen
- `architecture/05-building-block-view.md` - Crossplane's role in the broader platform
- `architecture/06-runtime-view.md` - Scenario 4: Application Deployment flow

---

**Document Status**: Draft (v1.0)
**Last Updated**: 2025-12-08
**Next Review**: After implementation team review
