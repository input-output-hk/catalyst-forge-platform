# 2. Architecture Constraints & Quality Goals

## Table of Contents

- [Technical Constraints](#technical-constraints)
- [Organizational Constraints](#organizational-constraints)
- [Quality Goals (NFRs)](#quality-goals-nfrs)

---

## Technical Constraints

The following technical constraints define the non‑negotiable technology choices and patterns for Catalyst Forge. They formalize the technology decisions introduced in Section 1 (Introduction & Goals) and depicted in the L1–L3 diagrams. This section focuses on non‑negotiable choices and high‑level quality goals; detailed component structure, runtime flows, and deployment topology are covered in Sections 5–7.

- **Cloud Provider: AWS**
  - All production workloads run on AWS.
  - Kubernetes clusters are provisioned as **Amazon EKS** clusters.
  - Networking uses AWS VPCs, subnets, Transit Gateways, and a centralized **egress VPC** as shown in the deployment and network diagrams (see Section 7 – Deployment View, diagrams *L3_Network_View* and *L3_Deployment*).
  - Core AWS services include: **ECR** (artifact store), **RDS/Postgres** (persistent store), **S3** (object storage), **AWS Secrets Manager**, and **AWS Private CA (PCA)** for internal mTLS and workload identity.
  - The initial Platform Cluster, base VPCs, and foundational AWS resources are provisioned via Terraform; after bootstrap, ongoing infrastructure and application changes for production are managed through Crossplane and GitOps rather than ad‑hoc Terraform runs.

- **Kubernetes-Native Control Plane**
  - Kubernetes is the primary control surface for platform and application workloads.
  - **Crossplane** serves as the application deployment abstraction layer. Developers express application requirements through Crossplane Composite Resources (XRs); Crossplane generates the underlying Kubernetes resources (Deployments, Services, PersistentVolumeClaims, etc.) according to platform-defined Compositions. The same model extends to cloud infrastructure when applications require AWS resources (databases, storage, etc.).
  - **Argo CD** (or an equivalent GitOps operator) continuously reconciles desired state from Git repositories into platform and runtime clusters.

- **GitHub as System of Record for Source and GitOps**
  - **GitHub** is the single source of truth for:
    - Application **Source Repositories** (code and tests).
    - **GitOps Repositories** holding environment release manifests consumed by GitOps operators.
    - **Platform / XRD Repositories** containing platform compositions and Crossplane XRs.
  - These repository roles correspond to the **Source Repo**, **GitOps Repo**, and **XRD / Platform Repo** in the deployment diagrams.
  - GitHub Actions (or equivalent CI) initiates pipeline runs by calling the **Platform API** using **GitHub OIDC** for authentication.

- **Central Platform Cluster and Runtime Clusters**
  - A single **Platform Cluster** hosts the platform control plane (Platform API, Orchestrator, GitOps operator, Crossplane, identity services, and shared platform services).
  - One or more **Runtime Clusters (EKS)** host tenant workloads. Runtime clusters are provisioned and configured exclusively through Crossplane and GitOps flows (operators continuously reconciling desired state from Git repositories into clusters); manual creation is not supported for production.
  - Runtime clusters are multi‑tenant: environments are represented as namespaced resources (Environment CRDs) and governed by Capsule, as detailed in the Deployment and Runtime views.

- **Hybrid Build Infrastructure**
  - CI pipelines are orchestrated from the Platform Cluster (e.g., via **Argo Workflows** or an equivalent orchestrator).
  - Individual build and test tasks are executed on remote worker pools (e.g., **bare‑metal runners in Hetzner**), connected via a task queue (**NATS**) and secured with mTLS using certificates issued by the Platform API and AWS PCA.
  - Build caching and artifacts are stored in dedicated services (e.g., external cache, ECR), not on the Platform Cluster nodes. The exact placement of cache services (for example, Earthly’s builder‑local cache versus a remote Bazel cache) may vary by technology, but the architecture assumes some form of build caching is always available.
  - This hybrid build pattern is depicted in the CI/CD runtime diagram (see Section 6 – Runtime View, diagram *L3_Orchestrator*).

- **Service Mesh, Networking, and Platform Services**
  - Internal service-to-service communication within clusters is mediated by a service mesh (e.g., **Istio**), which provides:
    - mTLS between workloads.
    - Traffic routing policies and observability hooks.
  - **External DNS**, **Ingress Gateways**, and the centralized **egress VPC** govern ingress and egress traffic to the public internet, as depicted in the network diagrams.
  - **External Secrets Operator** synchronizes secrets from AWS Secrets Manager into Kubernetes Secrets; direct application access to cloud secret stores is discouraged.
  - Standard platform services deployed to runtime clusters include Istio, External DNS, External Secrets Operator, Karpenter, and observability agents; together they form the baseline “cluster chassis” shown in the platform services diagrams.
  - TLS certificates for public endpoints are obtained via ACME from a public CA (e.g., Let’s Encrypt); platform ingress and gateway components integrate with this flow rather than managing ad‑hoc certificates.
  - Platform and workload telemetry (logs, metrics, traces) is exported to a centralized observability provider (e.g., Grafana Cloud) and treated as a required dependency for production environments.

- **Identity, AuthN, and AuthZ**
  - Human authentication to the platform and CLI uses a dedicated identity provider (e.g., **Keycloak**) integrated with GitHub OIDC.
  - Workload identity relies on SPIFFE‑compatible identities (X.509 certificates encoding a SPIFFE ID) issued via AWS PCA and consumed by the service mesh.
  - Authorization follows Kubernetes RBAC and Capsule tenant policies; ad‑hoc IAM policies are not permitted for direct platform access.

## Organizational Constraints

- **Ownership Model**
  - A single **SRE / Platform Engineering team** owns and operates the entire Catalyst Forge platform, including:
    - The Platform Cluster and its services (Platform API, Orchestrator, GitOps operator, Crossplane, identity services).
    - Shared networking primitives such as the Platform VPC, Transit Gateways, egress VPC, and IP address management.
    - Standard platform services deployed to runtime clusters (Istio, External DNS, External Secrets, Karpenter, observability agents).
  - **Application teams** own their deployed services and application‑specific configurations (e.g., Application XRs, environment releases), but must consume the platform through approved GitOps, CLI, and API flows.

- **Git-Centric Change Management**
  - All infrastructure and application configuration changes for production environments must be represented as Git commits and reviewed via pull requests.
  - Direct “ClickOps” changes in cloud consoles or ad‑hoc kubectl changes are not allowed for production, except during controlled incident response with subsequent reconciliation back into Git.
  - The Git history, pipeline logs, and GitOps reconciliation events together form the primary audit trail.

- **Standardized Interfaces for Users**
  - The **Platform CLI** is the supported entry point for developers, QA engineers, product managers, and architects to interact with the platform (e.g., registering services, querying environments, inspecting pipeline and deployment status).
  - GitHub remains the canonical interface for source code and release workflows; alternative SCM or CI systems are out of scope.

- **Tenant Model and Multi-Tenancy**
  - Tenants correspond to application teams or bounded business domains.
  - Namespace and environment boundaries are enforced via **Capsule** (Kubernetes multi‑tenancy operator) and Kubernetes RBAC. Tenants cannot modify or bypass these policies.
  - Runtime clusters may host multiple tenants, but isolation rules (network policies, resource quotas, and visibility constraints) must be centrally configured by the SRE team.

- **Lifecycle and Versioning**
  - Platform components (Crossplane packages, GitOps compositions, worker images, CLI versions) are centrally versioned and rolled out by the SRE team.
  - Application teams cannot introduce divergent platform stacks in production clusters; experimental components must run in well‑defined non‑production environments.

## Quality Goals (NFRs)

The following non‑functional requirements guide trade‑offs in the design and operation of Catalyst Forge. They are intentionally high‑level here; later sections provide additional detail for each area.

- **Availability**
  - The **Platform Cluster** must be highly available across multiple availability zones. A single node, availability zone, or worker failure must not prevent:
    - Submitting new pipeline runs.
    - Reconciling GitOps state into runtime clusters.
    - Reading platform state via the CLI and APIs.
  - A full Platform Cluster outage is considered rare but impactful. Recovery objectives:
    - **RPO**: All desired state must be recoverable from Git repositories and backups of the platform’s persistent datastore (Postgres).
    - **RTO**: The platform should be restorable within an agreed time window (defined in operational runbooks) using documented bootstrap procedures.
  - Individual **Runtime Cluster** failures should impact only the tenants and environments that depend on that cluster, not the global control plane.

- **Scalability**
  - The platform must support scaling to:
    - Multiple runtime clusters across regions.
    - Dozens of tenants and environments per cluster.
    - Hundreds of concurrent pipeline runs.
  - Critical components (GitOps operators, Crossplane reconcilers, orchestrator, and worker pools) must be horizontally scalable without architectural redesign.
  - Scaling policies for worker pools and Karpenter‑managed node groups should be configurable per environment to balance cost and throughput.

- **Performance and Latency**
  - **Pipeline Start Latency**: From a successful Git push or merge to a pipeline starting execution, median latency should remain within a target bound (defined per environment), leveraging pre‑warmed workers and efficient queueing.
  - **Deployment Latency**: From a release being marked as ready in Git to the change being applied in a runtime cluster, GitOps reconciliation cycles should keep median latency within a small number of minutes.
  - **Interactive CLI Latency**: Common CLI operations (e.g., listing services, viewing pipeline status) should complete quickly enough for interactive use; timeouts and degraded modes must be documented.

- **Security and Compliance**
  - All control‑plane and build traffic between the Platform Cluster and remote workers must be encrypted with mTLS, using certificates issued by a dedicated CA (AWS PCA).
  - Secrets must reside in approved secret managers (e.g., AWS Secrets Manager); in‑cluster Kubernetes Secrets are synchronized copies, not primary stores.
  - Defense‑in‑depth is mandatory, with layered controls across:
    - Network segmentation via transit and egress VPCs.
    - Service mesh policies for internal traffic.
    - RBAC and tenant isolation for multi‑tenancy.
  - The platform must provide sufficient logging and audit information to demonstrate compliance with applicable regulatory requirements.

- **Operability and Observability**
  - Platform and workload logs, metrics, and traces must be centralized into an observability provider, as depicted in the platform services diagrams (see Section 5 – Building Block View and Section 7 – Deployment View, diagram *L2_Platform_Services*).
  - From a single Git commit or deployment identifier, operators should be able to trace:
    - The corresponding pipeline run.
    - The resulting release and GitOps deployment.
    - The Crossplane resources and runtime cluster changes that were applied.
  - Runbooks must exist for common operational scenarios (cluster upgrades, platform rollouts, disaster recovery, and tenant onboarding).

- **Cost Efficiency**
  - Expensive build and test workloads should preferentially run on cost‑effective infrastructure (e.g., bare‑metal runners), while production clusters remain right‑sized for live traffic.
  - Autoscaling policies (via Karpenter and HPA) should be used wherever possible to scale to zero or near‑zero for idle workloads and non‑production environments.
  - All cloud resources created by the platform must be tagged for cost attribution to tenants and environments, enabling FinOps reporting and optimization.

