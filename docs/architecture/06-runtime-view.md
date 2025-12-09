# 6. Runtime View (The Dynamic Behavior)

## Table of Contents

- [Scenario 1: The Build Pipeline](#scenario-1-the-build-pipeline)
  - [Trigger](#trigger)
  - [Flow](#flow)
  - [Step-by-Step](#step-by-step)
  - [Key Interactions](#key-interactions)
  - [Failure Handling](#failure-handling)
- [Scenario 2: Cluster Provisioning](#scenario-2-cluster-provisioning)
  - [Trigger](#trigger-1)
  - [Flow](#flow-1)
  - [Step-by-Step](#step-by-step-1)
  - [Key Interactions](#key-interactions-1)
  - [Failure Handling](#failure-handling-1)
- [Scenario 3: Tenant Onboarding (Environment Creation)](#scenario-3-tenant-onboarding-environment-creation)
  - [Trigger](#trigger-2)
  - [Flow](#flow-2)
  - [Step-by-Step](#step-by-step-2)
  - [Key Interactions](#key-interactions-2)
  - [Tenant Isolation Guarantees](#tenant-isolation-guarantees)
- [Scenario 4: Application Deployment](#scenario-4-application-deployment)
  - [Trigger](#trigger-3)
  - [Flow](#flow-3)
  - [Step-by-Step](#step-by-step-3)
  - [Key Interactions](#key-interactions-3)
  - [Rollback](#rollback)
- [Related Diagrams](#related-diagrams)

---

This section describes the dynamic behavior of Catalyst Forge through concrete runtime scenarios.
While Section 5 (Building Block View) describes *what* the components are, this section explains
*what happens when* specific operations are performed. Each scenario traces the flow of control
and data through the system, highlighting key interactions and decision points.

Use this section together with the `L3_Orchestrator` and `L3_Deployment` diagrams when reasoning
about component interactions and operational flows.

---

## Scenario 1: The Build Pipeline

This scenario describes what happens when a developer pushes code to GitHub and triggers a CI/CD
pipeline. See `L2_CI_CD` and `L3_Orchestrator` for the visual representation.

### Trigger

A developer pushes a commit to a source repository in GitHub. GitHub Actions detects the push
and initiates a workflow that calls the Platform API.

### Flow

```
Developer → GitHub → GitHub Actions → Platform API → Orchestrator → Worker Pool
    → External Build Servers → Artifact Store → GitOps Repository
```

### Step-by-Step

**1. GitHub Actions Initiates Pipeline**

- GitHub Actions workflow runs on push/merge event.
- Workflow authenticates to the Platform API using **GitHub OIDC**.
- GitHub OIDC token is exchanged for a platform token via the **Identity Service (Keycloak)**.
- Workflow calls Platform API to create a new pipeline run, passing the repository URL and
  commit SHA.

**2. Platform API Creates Pipeline Run**

- Platform API validates the request and authenticates the caller.
- Creates a pipeline run record in the **Persistent Datastore (Postgres)**.
- Submits a workflow to the **Orchestrator (Argo Workflows)**.
- Returns the pipeline run ID to the caller.

**3. Orchestrator Executes Pipeline Phases**

The Orchestrator executes the pipeline as a series of phases. Each phase may spawn tasks that
are distributed to the Worker Pool.

**Phase 1: Discovery**

- Orchestrator creates a Dispatcher pod.
- Dispatcher submits a discovery job to **NATS JetStream**.
- A **Worker Pool** pod picks up the job and executes the **Discovery Service**.
- Discovery Service clones the repository and traverses it to find projects (`.forge` directories).
- For each project, Discovery parses the configuration (CUE files) to determine:
  - Build targets and dependencies
  - Artifact definitions
  - Release trigger conditions
- Discovery returns the list of discovered projects and constructs the execution DAG.
- Dispatcher receives the result and reports back to Orchestrator.

**Phase 2: Execution**

- For each project in the execution DAG, Orchestrator creates execution tasks.
- Dispatcher submits execution jobs to NATS, specifying the build targets.
- Worker Pool pods pick up jobs and determine if actual builds are required.
- For build tasks (compiling code, building containers):
  - Worker submits build request to **External Build Servers (Hetzner)**.
  - External Build Server executes the build tool (Earthly, Bazel) with warm caches.
  - Build logs are streamed back to the Worker, which forwards them to the **Logging Service**.
  - Build outputs (artifacts, exit status) are returned to the Worker.
- Worker reports task completion to NATS (request-reply pattern).
- Dispatcher collects results and reports phase completion.

**Phase 3: Publishing**

- For each artifact defined in the project configuration:
  - Worker creates an **Artifact OCI tracking image** containing provenance metadata (SBOMs,
    signatures, build attestations). This tracking image is always generated regardless of
    artifact type.
  - Worker publishes the artifact to its appropriate store:
    - Container images → ECR (same registry as tracking images)
    - NPM packages → NPM registry
    - Rust crates → crates.io
    - Python packages → PyPI
    - Other artifact types → their respective registries
  - Worker pushes the tracking image to ECR.
- Platform API is notified of published artifacts; records are persisted to Postgres.

**Phase 4: Release (Conditional)**

- Discovery evaluated release trigger conditions (e.g., tag push, merge to main).
- If conditions are met:
  - Worker renders Kubernetes manifests (including Crossplane XRs) for the release.
  - Worker packages manifests into a **Release OCI image**.
  - Worker pushes Release OCI to ECR.
  - Platform API records the release.

**Phase 5: Deployment (Conditional)**

- If the project is configured for automatic deployment:
  - Worker updates the **GitOps Repository** with a new ReleasePointer.
  - The ReleasePointer references the commit SHA of the release.
  - This triggers GitOps reconciliation (see Scenario 4: Application Deployment).

**4. Pipeline Completion**

- Orchestrator marks the workflow as complete.
- Platform API updates the pipeline run status in Postgres.
- Platform API reports status back to GitHub (commit status, check run).
- Pipeline logs are available via the Logging Service and Platform CLI.

### Key Interactions

| From | To | Mechanism | Security |
| :--- | :--- | :--- | :--- |
| GitHub Actions | Platform API | HTTPS | GitHub OIDC → Platform token |
| Platform API | Orchestrator | Kubernetes API | Service account |
| Dispatcher | NATS | TCP | Cluster-internal |
| Worker Pool | External Build Servers | HTTPS | mTLS (AWS PCA certificates) |
| Worker Pool | ECR | HTTPS | IAM (IRSA) |
| Worker Pool | GitOps Repository | HTTPS | GitHub App / Deploy Key |

### Failure Handling

- **Task timeout**: Dispatcher retries the task up to a configured limit.
- **Build failure**: Pipeline fails; status reported to GitHub; logs preserved.
- **NATS unavailable**: Dispatcher retries with backoff; pipeline eventually times out.
- **External Build Server unavailable**: Worker retries or fails the task.

---

## Scenario 2: Cluster Provisioning

This scenario describes what happens when a Platform Engineer provisions a new Runtime Cluster.
See `L3_Deployment` for the visual representation.

### Trigger

A Platform Engineer decides to add a new Runtime Cluster, either for a new region, a new
tenant isolation boundary, or capacity expansion.

### Flow

```
Platform Engineer → GitOps Repository → GitOps Operator → Platform Operator
    → Crossplane → AWS APIs → Runtime Cluster
```

### Step-by-Step

**1. Platform Engineer Defines Cluster**

- Platform Engineer creates a Cluster definition file in the **GitOps Repository**.
- The file is placed at `/k8s/<cluster-name>/cluster.yaml`.
- The definition specifies:
  - Cluster name and region
  - Node group configurations
  - Network settings (VPC CIDR, subnet layout)
  - Any cluster-specific overrides

```yaml
# Example: /k8s/runtime-us-west-2/cluster.yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Cluster
metadata:
  name: runtime-us-west-2
spec:
  region: us-west-2
  nodeGroups:
    - name: default
      instanceTypes: ["m6i.xlarge", "m6i.2xlarge"]
      minSize: 3
      maxSize: 50
```

- Platform Engineer commits and pushes the change.
- Pull request is reviewed and merged.

**2. GitOps Operator Syncs Cluster CRD**

- **GitOps Operator (Argo CD)** detects the change in the GitOps Repository.
- Argo CD applies the Cluster CRD to the **Platform Cluster**.
- The Cluster resource is created in the platform namespace.

**3. Platform Operator Processes Cluster CRD**

- **Platform Operator** watches for new Cluster CRDs.
- Upon detecting the new Cluster:
  - Validates the cluster specification.
  - Creates a **Cluster XR** (Crossplane Composite Resource) referencing the cluster definition.

**4. Crossplane Provisions Infrastructure**

- **Crossplane** (on the Platform Cluster) detects the new Cluster XR.
- Crossplane executes the Cluster Composition, which provisions:
  - **VPC** with public and private subnets across availability zones
  - **EKS Cluster** with the specified configuration
  - **IAM Roles** for cluster operations, node groups, and IRSA
  - **Security Groups** for cluster and node communication
  - **Transit Gateway Attachment** connecting to the central Transit Gateway
- Crossplane continuously reconciles until all resources reach a ready state.
- This process typically takes 15-30 minutes for a full cluster.

**5. Platform Operator Initializes Cluster**

- Once Crossplane reports the cluster as ready:
  - Platform Operator obtains cluster credentials.
  - Platform Operator deploys **platform XRs/XRDs** to the new cluster.
  - Platform Operator configures Argo CD to manage the new cluster.

**6. GitOps Deploys Cluster Chassis**

- Argo CD detects the new cluster in its configuration.
- Argo CD deploys the **Cluster Chassis** services:
  - Istio (service mesh)
  - External DNS
  - External Secrets Operator
  - Karpenter (capacity manager)
  - Capsule (policy engine)
  - Observability agents (Grafana Alloy)
- Each service is deployed according to platform-standard configurations.

**7. Cluster Ready**

- Platform Operator updates the Cluster CRD status to "Ready".
- The cluster is now available to receive tenant environments.
- Platform Engineer can verify via Platform CLI or Argo CD dashboard.

### Key Interactions

| From | To | Mechanism | Security |
| :--- | :--- | :--- | :--- |
| Platform Engineer | GitOps Repository | Git (HTTPS/SSH) | GitHub authentication |
| GitOps Operator | Platform Cluster | Kubernetes API | Service account |
| Platform Operator | Crossplane | Kubernetes API (XR creation) | Service account |
| Crossplane | AWS APIs | HTTPS | IRSA (IAM Roles for Service Accounts) |
| Platform Operator | Runtime Cluster | Kubernetes API | Cluster credentials |

### Failure Handling

- **AWS API errors**: Crossplane retries with backoff; status reflected in XR conditions.
- **Resource limits**: Cluster provisioning fails; Platform Operator reports error status.
- **Chassis deployment failure**: Argo CD reports sync failure; manual intervention required.

---

## Scenario 3: Tenant Onboarding (Environment Creation)

This scenario describes what happens when a new tenant environment is created on an existing
Runtime Cluster. See `L3_Deployment` for the visual representation.

### Trigger

A Platform Engineer or automated process needs to create a new environment for a tenant
(e.g., a new team's development environment, a staging environment for a project).

### Flow

```
Platform Engineer → GitOps Repository → GitOps Operator → Platform Operator
    → Runtime Cluster (Namespace + Capsule + EnvironmentConfig)
```

### Step-by-Step

**1. Environment Definition Created**

- Platform Engineer creates an Environment definition in the **GitOps Repository**.
- The file is placed at `/k8s/<cluster>/<environment>/env.yaml`.
- The target cluster is implicit from the directory structure.
- The definition specifies:
  - Environment name
  - Tenant/team ownership
  - Resource quotas and limits
  - Environment-specific configuration values

```yaml
# Example: /k8s/runtime-us-west-2/team-alpha-dev/env.yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Environment
metadata:
  name: team-alpha-dev
spec:
  tenant: team-alpha
  tier: development
  resourceQuota:
    cpu: "100"
    memory: "200Gi"
  config:
    logLevel: debug
    featureFlags:
      experimentalApi: true
```

- Change is committed, reviewed, and merged.

**2. GitOps Operator Syncs Environment CRD**

- **GitOps Operator (Argo CD)** detects the change.
- Argo CD applies the Environment CRD to the **Platform Cluster**.

**3. Platform Operator Creates Environment**

- **Platform Operator** watches for new Environment CRDs.
- Upon detecting the new Environment:

  **a. Creates Namespace on Target Cluster**
  - Connects to the target Runtime Cluster (e.g., `runtime-us-west-2`).
  - Creates a Kubernetes namespace matching the environment name.
  - Applies standard labels and annotations for observability and cost attribution.

  **b. Applies Capsule Tenant Policies**
  - Creates or updates a **Capsule Tenant** resource for the owning team.
  - Binds the new namespace to the Tenant.
  - Capsule automatically applies:
    - **ResourceQuota**: Enforces CPU, memory, and object count limits.
    - **LimitRange**: Sets default resource requests/limits for pods.
    - **NetworkPolicy**: Isolates tenant traffic from other tenants.
    - **RBAC**: Grants tenant members access to their namespaces only.

  **c. Creates Crossplane EnvironmentConfig**
  - Creates an **EnvironmentConfig** resource in the namespace.
  - EnvironmentConfig contains environment-specific values (from `spec.config`).
  - Crossplane Compositions reference EnvironmentConfig to inject values during rendering.

**4. Environment Ready**

- Platform Operator updates the Environment CRD status to "Ready".
- The environment namespace is now available for application deployments.
- Tenant members can deploy applications by updating the GitOps Repository with ReleasePointers.

### Key Interactions

| From | To | Mechanism | Security |
| :--- | :--- | :--- | :--- |
| Platform Engineer | GitOps Repository | Git (HTTPS/SSH) | GitHub authentication |
| GitOps Operator | Platform Cluster | Kubernetes API | Service account |
| Platform Operator | Runtime Cluster | Kubernetes API | Cluster credentials |
| Capsule | Runtime Cluster | Kubernetes API | Controller service account |

### Tenant Isolation Guarantees

Once the environment is created, Capsule enforces:

- **Resource isolation**: Tenants cannot exceed their quotas; noisy neighbors are prevented.
- **Network isolation**: Pods can only communicate within the namespace (unless explicitly allowed).
- **Visibility isolation**: Tenants cannot list or access resources in other namespaces.
- **RBAC isolation**: Tenant members have no permissions outside their assigned namespaces.

---

## Scenario 4: Application Deployment

This scenario describes what happens when an application release is deployed to an environment.
See `L2_Deployment` and `L3_Deployment` for the visual representation.

### Trigger

A release has been created (see Scenario 1, Phase 4) and a ReleasePointer has been committed
to the GitOps Repository, either automatically or manually.

### Flow

```
GitOps Repository → GitOps Operator → Custom Management Plugin → ECR
    → Crossplane → Kubernetes Resources → Running Application
```

### Step-by-Step

**1. ReleasePointer Updated**

- A ReleasePointer file is created or updated in the GitOps Repository.
- The file is placed at `/k8s/<cluster>/<environment>/<repo>/<project>/release.yaml`.
- The ReleasePointer references an immutable commit SHA.

```yaml
# Example: /k8s/runtime-us-west-2/team-alpha-dev/my-org/my-service/release.yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: ReleasePointer
metadata:
  name: my-service
spec:
  release: abc123def456  # Commit SHA
```

**2. GitOps Operator Detects Change**

- **GitOps Operator (Argo CD)** polls the GitOps Repository and detects the change.
- Argo CD identifies the directory containing the ReleasePointer.
- Argo CD invokes the **Custom Management Plugin (CMP)** to generate manifests.

**3. CMP Extracts Release**

- CMP parses the ReleasePointer to extract the commit SHA.
- CMP constructs the Release OCI image reference:
  `<registry>/<repo>/<project>:<commit-sha>`
  (where `<repo>` is the GitHub repository identifier in `<org>/<repo>` format)
- CMP pulls the **Release OCI image** from ECR.
- CMP extracts the Kubernetes manifests from the OCI image.
- CMP returns the extracted manifests to Argo CD.

**4. Argo CD Applies Manifests**

- Argo CD compares the rendered manifests against the current cluster state.
- Argo CD applies the manifests to the target Runtime Cluster and namespace.
- Manifests typically include:
  - **Application XRs** (Crossplane Composite Resources)
  - Any raw Kubernetes resources included in the release

**5. Crossplane Generates Resources**

- **Crossplane** (on the Runtime Cluster) detects the new Application XRs.
- Crossplane executes the Application Compositions via custom Composition functions:
  - Reads **EnvironmentConfig** for the target environment (created by Platform Operator
    during environment setup).
  - Applies environment-specific overrides from EnvironmentConfig to the XR inputs.
  - Renders Kubernetes-native resources: Deployments, Services, ConfigMaps, PVCs, etc.
  - If the XR requests cloud resources (e.g., RDS database), provisions them via AWS APIs.
- Crossplane applies the generated resources to the namespace.
- Crossplane continuously reconciles to maintain desired state.

**6. Application Running**

- Kubernetes schedules pods on available nodes (Karpenter provisions nodes if needed).
- Istio Ambient mode provides mTLS and observability without sidecars.
- External DNS creates DNS records for any exposed services.
- External Secrets Operator populates secrets from AWS Secrets Manager.
- Application is running and accessible.

**7. Deployment Complete**

- Argo CD reports sync status as "Healthy" and "Synced".
- Platform API is notified of the deployment (if integrated).
- Deployment is visible in Argo CD dashboard and Platform CLI.

### Key Interactions

| From | To | Mechanism | Security |
| :--- | :--- | :--- | :--- |
| GitOps Operator | GitOps Repository | Git (HTTPS) | Deploy key / GitHub App |
| GitOps Operator | CMP | Local (sidecar) | Process isolation |
| CMP | ECR | HTTPS | IRSA |
| GitOps Operator | Runtime Cluster | Kubernetes API | Cluster credentials |
| Crossplane | Kubernetes API | Controller | Service account |
| Crossplane | AWS APIs | HTTPS | IRSA |

### Rollback

To roll back a deployment:

1. Update the ReleasePointer to reference a previous commit SHA.
2. Commit and push the change.
3. GitOps Operator reconciles, applying the previous release's manifests.
4. Crossplane updates resources to match the rolled-back state.

Because releases are immutable OCI images, rollback is guaranteed to restore the exact previous
state.

---

## Related Diagrams

The following diagrams in `architecture/diagrams/` provide visual representations of the
runtime scenarios described in this section:

| Diagram | Description |
| :--- | :--- |
| `L3_Orchestrator.png` | CI/CD pipeline flow: GitHub → Platform API → Orchestrator → Workers → Artifacts |
| `L3_Deployment.png` | Cluster and environment provisioning: GitOps → Platform Operator → Crossplane |
| `L2_CI_CD.png` | CI/CD component interactions at a high level |
| `L2_Deployment.png` | Deployment system: GitOps Operator, Crossplane, Runtime Clusters |

---

The runtime scenarios described in this section demonstrate how the static components from
Section 5 (Building Block View) interact to deliver platform capabilities. The physical
infrastructure supporting these flows is described in Section 7 (Deployment View).
