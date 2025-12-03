# 5. Building Block View (The Static Structure)

## Table of Contents

- [Level 1: The Developer Platform (Whitebox)](#level-1-the-developer-platform-whitebox)
  - [External Actors](#external-actors)
  - [External Systems](#external-systems)
  - [Platform Capabilities](#platform-capabilities)
  - [Internal Subsystems (Level 1 Decomposition)](#internal-subsystems-level-1-decomposition)
- [Level 2: Component Decomposition](#level-2-component-decomposition)
  - [Platform Control Plane](#platform-control-plane)
  - [CI/CD Engine](#cicd-engine)
  - [Deployment System](#deployment-system)
  - [Cluster Chassis (Runtime Services)](#cluster-chassis-runtime-services)
- [Component Ownership Summary](#component-ownership-summary)

---

This section describes the static decomposition of Catalyst Forge into its constituent building
blocks. While Section 6 (Runtime View) explains *how* these components interact during specific
scenarios, this section focuses on *what* the components are, their responsibilities, and their
structural relationships. Use this section together with the L1 and L2 diagrams when reasoning
about component boundaries and ownership.

The Building Block View follows a hierarchical decomposition:

- **Level 1** presents the platform as a single "whitebox," showing its external interfaces and
  the major internal subsystems visible from the outside.
- **Level 2** decomposes each major subsystem into its constituent components, describing their
  individual responsibilities and interactions.

---

## Level 1: The Developer Platform (Whitebox)

At the highest level of abstraction (see `L1_System_Overview`), Catalyst Forge presents itself as
a unified **Developer Platform** that accepts inputs from stakeholders and produces running,
policy-compliant services in production environments.

### External Actors

| Actor | Interaction |
| :--- | :--- |
| **Product Manager** | Views and approves releases via Platform CLI |
| **SRE / Platform Engineer** | Manages platform configuration via GitHub and Platform CLI |
| **Application Developer** | Pushes code to GitHub (triggers CI/CD); views pipelines and manages services via CLI |
| **QA Engineer** | Tests and promotes releases via Platform CLI |
| **Architect** | Designs services to run on the platform; consumes architecture documentation |

### External Systems

| System | Role |
| :--- | :--- |
| **GitHub** | Source control (Source Repos), GitOps state (GitOps Repos), platform definitions (Platform Repos) |
| **AWS** | Cloud infrastructure provider (EKS, ECR, RDS, S3, Secrets Manager, PCA, networking) |
| **Hetzner** | Remote build infrastructure (bare-metal workers) |
| **Grafana Cloud** | Observability provider (logs, metrics, traces) |
| **Public CAs** | TLS certificates for public endpoints (Let's Encrypt via ACME) |

### Platform Capabilities

From the perspective of external actors, the Developer Platform provides:

- **CI/CD**: Automated pipelines triggered by Git events, executing builds and tests on remote
  workers, producing artifacts and releases.
- **Environments**: Self-service provisioning of namespaced environments on shared runtime clusters,
  governed by tenant policies.
- **Release Management**: Immutable releases packaged as OCI images, deployed via GitOps to target
  environments.
- **General Infrastructure**: Databases, storage, networking, and other resources provisioned
  through Crossplane XRDs.

Authentication for all platform interactions is controlled by the **Identity Service** (Keycloak),
which federates with GitHub OIDC for user authentication and issues tokens for service-to-service
communication.

### Internal Subsystems (Level 1 Decomposition)

The Developer Platform decomposes into four major subsystems, each detailed at Level 2:

| Subsystem | Responsibility | Primary Diagrams |
| :--- | :--- | :--- |
| **Platform Control Plane** | Core platform services: API, identity, orchestration, persistent state | `L3_Deployment`, `L3_Orchestrator` |
| **CI/CD Engine** | Pipeline orchestration, project discovery, build execution, artifact management | `L2_CI_CD`, `L3_Orchestrator` |
| **Deployment System** | GitOps reconciliation, Crossplane control plane, environment management | `L2_Deployment`, `L3_Deployment` |
| **Cluster Chassis** | Standard platform services deployed to every runtime cluster | `L2_Platform_Services` |

---

## Level 2: Component Decomposition

### Platform Control Plane

The Platform Control Plane comprises the core services that run on the **Platform Cluster** and
provide the foundation for all other subsystems. These components are owned and operated by the
SRE team.

#### Platform API

**Responsibility**: The single entry point for all platform operations.

- Receives pipeline triggers from GitHub Actions (authenticated via GitHub OIDC).
- Exposes REST APIs consumed by the Platform CLI and internal components.
- Manages domain entities: pipeline runs, releases, deployments, artifacts, environments.
- Persists state to the platform datastore (Postgres).
- Submits workflows to the Orchestrator.
- Reports pipeline status back to GitHub (commit statuses, check runs).

**Interfaces**:
- Inbound: HTTPS from GitHub Actions, Platform CLI, internal services
- Outbound: Postgres, Orchestrator (Argo Workflows), GitHub API

#### Orchestrator (Argo Workflows)

**Responsibility**: Pipeline execution engine.

- Executes CI/CD pipelines as Kubernetes workflows.
- Coordinates pipeline phases: discovery, execution, publishing, release, deployment.
- Creates ephemeral Dispatcher pods that bridge to the task queue.
- Tracks workflow state during execution (volatile; not the system of record).

**Interfaces**:
- Inbound: Workflow submissions from Platform API
- Outbound: Creates Dispatcher pods, reports completion to Platform API

#### Identity Service (Keycloak)

**Responsibility**: Authentication and identity federation.

- Exchanges GitHub OIDC tokens for platform-internal tokens.
- Authenticates Platform CLI users.
- Issues service account tokens for system components.
- Federates with external identity providers as needed.

**Interfaces**:
- Inbound: Token requests from Platform API, CLI, GitHub Actions
- Outbound: GitHub OIDC provider

#### Persistent Datastore (Postgres)

**Responsibility**: Durable platform state.

- Stores all domain entities (pipeline runs, releases, deployments, artifacts, projects,
  environments).
- Provides the queryable history and audit trail for platform operations.
- Serves as the system of record (workflows and queues are ephemeral).

**Interfaces**:
- Inbound: Connections from Platform API

#### Sub CA (AWS PCA)

**Responsibility**: Certificate authority for internal mTLS.

- Issues certificates for build workers and platform components.
- Enables mTLS between the Platform Cluster and remote build infrastructure.
- Provides SPIFFE-compatible workload identity certificates consumed by the service mesh.

**Interfaces**:
- Inbound: Certificate signing requests from Platform API
- Outbound: Signed certificates to requesters

---

### CI/CD Engine

The CI/CD Engine orchestrates the build, test, and release pipeline. It spans the Platform Cluster
(orchestration) and remote build infrastructure (execution). See `L2_CI_CD` and `L3_Orchestrator`
for the visual representation.

#### Discovery Service

**Responsibility**: Project discovery and pipeline construction.

- Traverses source repositories to find projects (identified by `.forge` directories).
- Parses project configuration (CUE files) to determine build targets, artifacts, and release
  triggers.
- Constructs the execution DAG (phases and tasks) for each pipeline run.
- Evaluates release trigger conditions to determine if a release should be created.

**Execution Context**: Runs as a task within the Orchestrator pipeline, executed by workers.

#### Scheduler

**Responsibility**: Task distribution to build workers.

- Submits execution jobs to the task queue (NATS JetStream).
- Polls for task completion and collects results.
- Coordinates parallel task execution within pipeline phases.

**Execution Context**: Runs within Orchestrator pipeline steps (Dispatcher pods).

#### Task Queue (NATS JetStream)

**Responsibility**: Work distribution between the Platform Cluster and build workers.

- Provides durable streams for different job types (discovery, CI, artifacts, releases).
- Implements request-reply pattern: Dispatchers publish jobs with reply subjects; workers respond
  directly.
- Ephemeral by design: lost messages result in timeouts and retries, not data loss.

**Deployment**: 3-node NATS cluster on the Platform Cluster.

#### Worker Pool

**Responsibility**: Job coordination and orchestration.

- Pods running on the Platform Cluster that consume jobs from NATS JetStream.
- Handle all job types: discovery, execution, artifacts, releases, deployments.
- For build jobs (compiling source code, building containers), act as a proxy to External Build
  Servers rather than executing builds directly.
- Handle bespoke coordination logic: tracking logs, updating pipeline status, returning results
  to callers.

**Deployment**: Kubernetes pods on the Platform Cluster.

**Interfaces**:
- Inbound: Jobs from NATS JetStream
- Outbound: Build requests to External Build Servers, results to NATS, status updates to
  Platform API, logs to Logging Service

#### External Build Servers

**Responsibility**: Execute actual build and test workloads.

- Bare-metal machines (Hetzner) optimized for CI workloads.
- Receive build requests from the Worker Pool.
- Execute build tools (Earthly, Bazel) with warm caches and fast local storage.
- Return build outputs (artifacts, logs, exit status) to the Worker Pool.

**Security**: Connected to the Platform Cluster via mTLS using certificates issued by AWS PCA.

**Interfaces**:
- Inbound: Build requests from Worker Pool
- Outbound: Build results to Worker Pool, artifacts to Artifact Store

#### Artifact Store (ECR)

**Responsibility**: Store build outputs.

- Container images (application artifacts).
- Artifact OCI tracking images (provenance metadata, SBOMs).
- Release OCI images (rendered Kubernetes manifests).

**Interfaces**:
- Inbound: Pushes from Worker Pool and release pipeline
- Outbound: Pulls from GitOps operators and runtime clusters

#### Logging Service

**Responsibility**: Aggregate build logs.

- Receives streaming logs from build workers.
- Stores logs for pipeline run history.
- Exports to centralized observability provider.

---

### Deployment System

The Deployment System manages how releases flow from the CI/CD Engine into running workloads on
Runtime Clusters. It comprises GitOps operators, the Crossplane control plane, and the Platform
Operator. See `L2_Deployment` and `L3_Deployment` for the visual representation.

#### GitOps Operator (Argo CD)

**Responsibility**: Reconcile desired state from Git into clusters.

- Watches the GitOps Repository for changes to release manifests and cluster configurations.
- Detects ReleasePointer changes and triggers reconciliation.
- Invokes the Custom Management Plugin to extract Release OCI images.
- Applies Kubernetes resources (including Crossplane XRs) to target clusters.
- Reports sync status and health.

**Deployment**: Runs on the Platform Cluster; manages both Platform and Runtime Clusters.

**Interfaces**:
- Inbound: Polls GitOps Repository
- Outbound: Kubernetes API (Platform and Runtime Clusters), Artifact Store (Release OCI pulls)

#### Custom Management Plugin (CMP)

**Responsibility**: Extract deployable resources from Release OCI images.

- Registered as an Argo CD config management plugin.
- Discovers directories containing ReleasePointer files (`release.yaml`).
- Parses ReleasePointer to extract commit SHA.
- Pulls corresponding Release OCI image from registry.
- Extracts and returns Kubernetes manifests for Argo CD to apply.
- Optionally includes per-project EnvironmentConfig overrides (`env.yaml`).

**Deployment**: Sidecar container in Argo CD repo-server.

#### Control Plane (Crossplane)

**Responsibility**: Generate Kubernetes resources from high-level XR declarations.

- Watches for Crossplane XR instances (application deployments, infrastructure requests).
- Executes Composition functions to render XRs into Kubernetes-native resources.
- Resolves EnvironmentConfig values for environment-specific configuration.
- Reconciles cloud resources (AWS) when XRs require infrastructure beyond the cluster.
- Continuously reconciles to correct drift.

**Deployment**: Crossplane runs on both the Platform Cluster (for cluster provisioning) and
Runtime Clusters (for application deployments).

**Interfaces**:
- Inbound: XR instances from GitOps reconciliation
- Outbound: Kubernetes API (generated resources), AWS APIs (cloud resources)

#### Platform Operator

**Responsibility**: Manage cluster and environment lifecycle.

- Watches Cluster CRDs and Environment CRDs in the Platform Cluster.
- When a new Cluster CRD appears: creates Cluster XR to provision the runtime cluster via
  Crossplane.
- When a new Environment CRD appears: creates the environment namespace on the target cluster,
  applies Capsule tenant policies, creates Crossplane EnvironmentConfig.
- Deploys platform XRs/XRDs to newly created clusters during initialization.

**Deployment**: Runs on the Platform Cluster.

**Interfaces**:
- Inbound: Watches Cluster and Environment CRDs
- Outbound: Creates Cluster XRs, manages namespaces and Capsule policies on Runtime Clusters

#### GitOps Repository

**Responsibility**: Source of truth for deployment state.

- Contains cluster definitions (`/k8s/<cluster>/cluster.yaml`).
- Contains environment definitions, nested under their cluster (`/k8s/<cluster>/<environment>/env.yaml`).
- Contains release pointers, nested under their environment (`/k8s/<cluster>/<environment>/<repo>/<project>/release.yaml`).
- Changes trigger GitOps reconciliation.

**Structure**:
```
gitops-repo/
└── k8s/
    └── <cluster>/
        ├── cluster.yaml
        └── <environment>/
            ├── env.yaml
            └── <repo>/<project>/
                └── release.yaml
```

#### Platform Repository

**Responsibility**: Source of truth for platform abstractions.

- Contains Crossplane XRDs and Compositions (the "Golden Paths").
- Contains platform service definitions.
- Published as a versioned release consumed by clusters.

---

### Cluster Chassis (Runtime Services)

The Cluster Chassis is the standard set of platform services deployed to every Runtime Cluster.
These services provide the foundational capabilities that all tenant workloads depend on. See
`L2_Platform_Services` for the visual representation.

#### Ingress Gateway (Istio)

**Responsibility**: External traffic ingestion.

- Terminates TLS for public endpoints (certificates from Let's Encrypt via ACME).
- Routes HTTP(S) requests to backend services.
- Integrates with the service mesh for traffic policies.

**Implementation**: Istio Ingress Gateway backed by AWS Load Balancer.

#### Service Mesh (Istio)

**Responsibility**: Service-to-service communication and security.

- Provides automatic mTLS between all workloads.
- Enforces traffic routing policies and authorization rules.
- Collects telemetry (metrics, traces) for observability.
- Signs mTLS certificates using the platform's certificate authority (AWS PCA).

**Scope**: All inter-service traffic within the cluster.

#### External DNS

**Responsibility**: DNS record lifecycle management.

- Watches Kubernetes Ingress and Service resources.
- Creates/updates DNS records in Route 53 to point to load balancers.
- Ensures public hostnames resolve to the correct endpoints.

#### External Secrets Operator

**Responsibility**: Secret synchronization.

- Watches ExternalSecret resources in application namespaces.
- Fetches secret values from AWS Secrets Manager.
- Creates corresponding Kubernetes Secrets for application consumption.
- Periodically refreshes secrets to pick up rotations.

**Security**: Applications never access AWS Secrets Manager directly; they consume Kubernetes
Secrets populated by the operator.

#### Capacity Manager (Karpenter)

**Responsibility**: Node autoscaling.

- Monitors pending pods that cannot be scheduled due to resource constraints.
- Provisions new EC2 instances to satisfy scheduling demands.
- Supports environment-specific node groups with different instance types.
- Scales down underutilized nodes to reduce costs.

#### Policy Engine (Capsule)

**Responsibility**: Multi-tenant isolation.

- Enforces tenant boundaries at the namespace level.
- Applies resource quotas to prevent noisy-neighbor issues.
- Configures network policies to isolate tenant traffic.
- Restricts cross-tenant visibility.

**Configuration**: Tenant policies are defined by the SRE team and applied via the Platform
Operator when environments are created.

#### Observability Agents (Grafana Alloy)

**Responsibility**: Telemetry collection and export.

- Collect logs from all pods (via DaemonSet or sidecar).
- Scrape metrics from workloads and platform components.
- Collect distributed traces from the service mesh.
- Export all telemetry to Grafana Cloud.

---

## Component Ownership Summary

| Component | Owner | Deployment Location |
| :--- | :--- | :--- |
| Platform API | SRE | Platform Cluster |
| Orchestrator (Argo Workflows) | SRE | Platform Cluster |
| Identity Service (Keycloak) | SRE | Platform Cluster |
| Persistent Datastore (Postgres) | SRE | Platform Cluster (or managed RDS) |
| Task Queue (NATS) | SRE | Platform Cluster |
| Worker Pool | SRE | Platform Cluster |
| External Build Servers | SRE | Hetzner (remote) |
| GitOps Operator (Argo CD) | SRE | Platform Cluster |
| Control Plane (Crossplane) | SRE | Platform Cluster + Runtime Clusters |
| Platform Operator | SRE | Platform Cluster |
| Cluster Chassis Services | SRE | Runtime Clusters |
| Application Workloads | Application Teams | Runtime Clusters (tenant namespaces) |

---

The static structure described in this section provides the foundation for understanding the
dynamic runtime scenarios in Section 6 (Runtime View), the physical deployment topology in
Section 7 (Deployment View), and the operational procedures in Section 8 (Operational View).
