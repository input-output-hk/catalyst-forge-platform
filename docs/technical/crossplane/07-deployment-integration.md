# Deployment Integration

## Table of Contents

- [Introduction](#introduction)
- [Custom Management Plugin (CMP)](#custom-management-plugin-cmp)
  - [CMP Role in Deployment Flow](#cmp-role-in-deployment-flow)
  - [Release OCI Image Structure](#release-oci-image-structure)
  - [XR Extraction Process](#xr-extraction-process)
  - [Version Selector Injection Mechanism](#version-selector-injection-mechanism)
- [Value Injection During Reconciliation](#value-injection-during-reconciliation)
  - [Step 1: XR Observation](#step-1-xr-observation)
  - [Step 2: EnvironmentConfig Resolution](#step-2-environmentconfig-resolution)
  - [Step 3: Value Resolution and Precedence Application](#step-3-value-resolution-and-precedence-application)
  - [Step 4: Resource Patching](#step-4-resource-patching)
  - [Step 5: Status Update](#step-5-status-update)
- [GitOps Reconciliation Triggers](#gitops-reconciliation-triggers)
  - [ReleasePointer Update Detection](#releasepointer-update-detection)
  - [EnvironmentConfig Change Propagation](#environmentconfig-change-propagation)
  - [Managed Resource Drift Detection](#managed-resource-drift-detection)
  - [Periodic Reconciliation](#periodic-reconciliation)
- [Platform Operator Interaction](#platform-operator-interaction)
  - [Cluster Initialization Flow](#cluster-initialization-flow)
  - [Environment Creation Flow](#environment-creation-flow)
  - [EnvironmentConfig Deployment](#environmentconfig-deployment)
- [Update Propagation Flow](#update-propagation-flow)
  - [Application Update Propagation](#application-update-propagation)
  - [EnvironmentConfig Update Propagation](#environmentconfig-update-propagation)
  - [Composition Update Propagation](#composition-update-propagation)
- [Observability and Debugging](#observability-and-debugging)
  - [XR Status Inspection](#xr-status-inspection)
  - [Composition Function Logs](#composition-function-logs)
  - [Event Tracking](#event-tracking)
  - [Tracing Reconciliation Flow](#tracing-reconciliation-flow)
- [Common Troubleshooting Scenarios](#common-troubleshooting-scenarios)
  - [XR Stuck in Pending State](#xr-stuck-in-pending-state)
  - [Wrong Composition Version Selected](#wrong-composition-version-selected)
  - [Environment Values Not Applied](#environment-values-not-applied)
  - [Managed Resources Not Created](#managed-resources-not-created)
  - [Status Not Updating](#status-not-updating)
- [What's Next](#whats-next)

---

## Introduction

Deployment integration describes how Crossplane fits into the broader deployment pipeline in Catalyst Forge. This document specifies the mechanisms that connect Release OCI images, GitOps reconciliation, environment configuration, and Crossplane resource generation. Detailed precedence rules for EnvironmentConfig and composition selection are centralized in `02-environment-configuration.md` and `03-composition-versioning.md`; this document references those behaviors rather than restating them.

**Deployment Flow Overview**:

```
Release OCI Image (Immutable)
  ↓ Referenced by ReleasePointer in GitOps Repository
Argo CD (GitOps Operator)
  ↓ Invokes CMP to extract manifests
Custom Management Plugin (CMP)
  ↓ Pulls Release OCI, extracts XRs, injects version selectors
Argo CD
  ↓ Applies XRs to Runtime Cluster
Crossplane
  ↓ Reconciles XRs via Composition Functions
Managed Resources (Deployments, Services, RDS, etc.)
  ↓ Kubernetes controllers actuate
Running Application
```

This document focuses on the platform-specific integration points: CMP operation, value injection timing, reconciliation triggers, Platform Operator coordination, update propagation, and debugging patterns.

For broader deployment context, see `architecture/06-runtime-view.md` (Scenario 4: Application Deployment). For Crossplane fundamentals, see `01-overview.md`. For environment configuration, see `02-environment-configuration.md`. For composition versioning, see `03-composition-versioning.md`.

---

## Custom Management Plugin (CMP)

### CMP Role in Deployment Flow

The Custom Management Plugin is an Argo CD plugin that extracts Kubernetes manifests from Release OCI images and injects Crossplane composition version selectors based on environment configuration.

**Primary Responsibilities**:

1. **Extract manifests from Release OCI images** - Parse ReleasePointers, pull OCI images from ECR, extract YAML resources
2. **Inject version selectors into XRs** - Read environment's `version.yaml`, apply composition channel or version labels
3. **Return manifests to Argo CD** - Provide processed YAML to Argo CD for application

**CMP does NOT**:
- Execute composition logic (Crossplane responsibility)
- Validate XR schemas (Crossplane responsibility)
- Modify EnvironmentConfigs (Platform Operator responsibility)
- Apply manifests to clusters (Argo CD responsibility)

### Release OCI Image Structure

Release OCI images are standard OCI-format container images containing rendered Kubernetes manifests for a specific commit SHA.

**Image Naming Convention**:

```
<registry>/<repo>/<project>:<commit-sha>
```

Where `<repo>` is the GitHub repository identifier in `<org>/<repo>` format.

**Example**:

```
123456789012.dkr.ecr.us-west-2.amazonaws.com/org/repo/api-service:abc123def456
```

**Image Layer Structure**:

```
Release OCI Image
├── manifest.json          # OCI manifest
└── blobs/
    └── sha256:xyz.../
        └── manifests/     # Extracted here by CMP
            ├── app.yaml
            ├── database.yaml
            └── network.yaml
```

**Manifest Content** (generic XRs without version selectors):

```yaml
# app.yaml (inside Release OCI)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
  namespace: team-alpha-dev
spec:
  image: "123456789012.dkr.ecr.us-west-2.amazonaws.com/org/repo/api-service:abc123@sha256:def456..."
  replicas: 3
  resources:
    requests:
      cpu: "200m"
```

XRs in Release OCI images contain developer intent (spec values) but no environment-specific configuration or composition selectors. These are injected at deployment time.

### XR Extraction Process

CMP executes when Argo CD detects a ReleasePointer change in the GitOps Repository.

**ReleasePointer Structure** (`/k8s/<cluster>/<environment>/<repo>/<project>/release.yaml`):

```yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: ReleasePointer
metadata:
  name: api-service
spec:
  release: abc123def456  # Commit SHA
```

**Extraction Steps**:

1. **Argo CD invokes CMP** - Passes ReleasePointer file path to CMP
2. **CMP parses ReleasePointer** - Extracts commit SHA from `spec.release`
3. **CMP constructs OCI reference** - Builds image URI using registry, repo, project, and SHA
4. **CMP authenticates to ECR** - Uses IRSA credentials to pull image
5. **CMP pulls Release OCI image** - Downloads image layers from ECR
6. **CMP extracts manifests** - Reads YAML files from `manifests/` directory in image
7. **CMP parses YAML** - Unmarshals each manifest into Kubernetes objects
8. **CMP identifies XRs** - Filters resources by API group `forge.projectcatalyst.io`
9. **CMP injects selectors** - Adds composition version selectors (next section)
10. **CMP returns manifests** - Serializes processed YAML back to Argo CD

### Version Selector Injection Mechanism

CMP reads the environment's version configuration and injects composition selectors into XRs based on channel or version overrides.

**Version Configuration Location**: `/k8s/<cluster>/<environment>/version.yaml`

**Version Configuration Structure**:

```yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-prod
spec:
  channel: stable              # Default channel for all XRs
  overrides:
    Database: v1.0.0           # Pin Database XRs to v1.0.0
    Network: v1.2.1            # Pin Network XRs to v1.2.1
```

**Injection Logic**:

```
For each XR extracted from Release OCI:
  1. Determine XR kind (e.g., App, Database, Network)
  2. Check version.yaml for override matching XR kind
  3. If override exists:
     - Inject spec.crossplane.compositionRevisionSelector.matchLabels.release = <version>
  4. If no override exists:
     - Inject spec.crossplane.compositionRevisionSelector.matchLabels.channel = <env-channel>
  5. Set spec.crossplane.compositionUpdatePolicy = Automatic
```

**Example Transformation**:

```yaml
# XR from Release OCI (before CMP)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
spec:
  engine: postgres
  version: "15"

# ↓ CMP processes with version.yaml: {channel: stable, overrides: {Database: v1.0.0}}

# XR applied to cluster (after CMP)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
spec:
  engine: postgres
  version: "15"
  crossplane:
    compositionRevisionSelector:
      matchLabels:
        release: v1.0.0          # Injected by CMP (override)
    compositionUpdatePolicy: Automatic
```

**Channel Selection Example** (no override):

```yaml
# version.yaml: {channel: dev, overrides: {}}

# XR after CMP injection
spec:
  crossplane:
    compositionRevisionSelector:
      matchLabels:
        channel: dev             # Injected by CMP (default channel)
    compositionUpdatePolicy: Automatic
```

---

## Value Injection During Reconciliation

Crossplane reconciliation transforms XRs into managed resources through a multi-step process involving observation, configuration resolution, value merging, resource generation, and status updates.

### Step 1: XR Observation

Crossplane reads the XR from the Kubernetes API server and loads its current state into memory.

**Observed State Includes**:

- `metadata`: Name, namespace, labels, annotations, creation timestamp
- `spec`: Developer-specified values from Release OCI (replicas, resources, etc.)
- `status`: Previous reconciliation results (conditions, outputs, connection details)
- `ownerReferences`: Parent resource references (if XR is owned)

**XR Status Conditions** (from previous reconciliation):

```yaml
status:
  conditions:
    - type: Synced
      status: "True"
      reason: ReconcileSuccess
      lastTransitionTime: "2025-12-08T10:00:00Z"
    - type: Ready
      status: "True"
      reason: Available
      lastTransitionTime: "2025-12-08T10:00:00Z"
```

Crossplane uses observed state to determine if reconciliation is needed (spec changed, status stale, periodic interval elapsed).

### Step 2: EnvironmentConfig Resolution

The first function in the composition pipeline (`function-environment-configs`) loads environment-specific configuration.

**Function Pipeline Configuration**:

```yaml
pipeline:
  - step: environment-configs
    functionRef:
      name: function-environment-configs
    input:
      apiVersion: environmentconfigs.fn.crossplane.io/v1beta1
      kind: Input
      spec:
        environmentConfigs:
          - type: Reference
            ref:
              name: cluster
          - type: Selector
            selector:
              mode: Single
              matchLabels:
                - type: Value
                  key: forge.projectcatalyst.io/type
                  value: environment
                - type: FromCompositeFieldPath
                  key: forge.projectcatalyst.io/environment
                  valueFromFieldPath: metadata.namespace
```

**Resolution Steps**:

1. **Load cluster-wide EnvironmentConfig** - Query Kubernetes API for EnvironmentConfig named `cluster`
2. **Extract environment name from XR** - Read `metadata.namespace` to determine environment
3. **Load per-environment EnvironmentConfig** - Query for EnvironmentConfig with labels `type: environment, environment: <namespace>`
4. **Merge EnvironmentConfigs** - Combine cluster-wide and per-environment data
5. **Inject into pipeline context** - Store merged data at `apiextensions.crossplane.io/environment`

**Error Handling**:

- **Missing cluster-wide config**: Reconciliation fails with fatal error
- **Missing per-environment config**: Continue with cluster-wide defaults only
- **Multiple matches for selector**: Reconciliation fails with fatal error

See `02-environment-configuration.md` for EnvironmentConfig structure and selection rules.

### Step 3: Value Resolution and Precedence Application

Custom composition functions (e.g., `function-app-v1`, `function-database-v1`) apply the four-layer precedence chain to compute final configuration values.

**Four-Layer Precedence Chain** (lowest to highest priority):

1. **Composition Defaults** - Hardcoded safe fallback values in function code
2. **Cluster-Wide Defaults** - From cluster-wide EnvironmentConfig `spec.defaults.<XRDKind>`
3. **Environment Defaults** - From per-environment EnvironmentConfig `spec.defaults.<XRDKind>`
4. **XR Spec Values** - From XR `spec` (developer intent)

**Operator Overrides** (final precedence):

After applying the four-layer chain, per-XR overrides from `spec.overrides.<xr-name>` in the per-environment EnvironmentConfig take final precedence.

**Precedence Application Algorithm** (implemented in composition functions):

```go
func applyPrecedence(xr *Resource, env *EnvironmentData, input *FunctionInput) *FinalConfig {
    config := &FinalConfig{}

    // Layer 1: Composition defaults
    config = deepMerge(config, input.Spec.Defaults)

    // Layer 2: Cluster-wide defaults
    if clusterDefaults := env.Cluster.Defaults[xr.Kind]; clusterDefaults != nil {
        config = deepMerge(config, clusterDefaults)
    }

    // Layer 3: Environment defaults
    if envDefaults := env.Environment.Defaults[xr.Kind]; envDefaults != nil {
        config = deepMerge(config, envDefaults)
    }

    // Layer 4: XR spec values
    config = deepMerge(config, xr.Spec)

    // Final: Operator overrides (per-XR)
    xrName := xr.Metadata.Name
    if override := env.Environment.Overrides[xrName]; override != nil {
        config = deepMerge(config, override)
    }

    return config
}
```

**Reference Resolution** (during value resolution):

Functions resolve cross-resource references like `outputs/database/endpoint` to actual values from other XRs. See `05-reference-resolution.md` for reference resolution timing and syntax.

See `02-environment-configuration.md` for precedence chain details and merge strategies.

### Step 4: Resource Patching

Composition functions generate managed resources using the final merged configuration.

**Resource Generation**:

Functions create Kubernetes-native resources (Deployments, Services, ConfigMaps) and Managed Resources (RDS instances, S3 buckets) by:

1. **Creating resource templates** - Base resource structures with kind, apiVersion, metadata
2. **Injecting computed values** - Apply final configuration to resource specs
3. **Setting owner references** - Link resources to parent XR for garbage collection
4. **Adding labels and annotations** - Platform-standard labels for observability, cost tracking

**Example Resource Generation** (App XR):

```go
// Generate Deployment
deployment := &appsv1.Deployment{
    ObjectMeta: metav1.ObjectMeta{
        Name:      config.Name,
        Namespace: xr.Namespace,
        Labels: map[string]string{
            "app.kubernetes.io/name":       config.Name,
            "app.kubernetes.io/managed-by": "crossplane",
        },
        OwnerReferences: []metav1.OwnerReference{{
            APIVersion: xr.APIVersion,
            Kind:       xr.Kind,
            Name:       xr.Name,
            UID:        xr.UID,
        }},
    },
    Spec: appsv1.DeploymentSpec{
        Replicas: config.Replicas,
        Template: corev1.PodTemplateSpec{
            Spec: corev1.PodSpec{
                Containers: []corev1.Container{{
                    Name:      config.Name,
                    Image:     config.Image,
                    Resources: config.Resources,
                }},
            },
        },
    },
}

// Add to desired state
response.SetDesiredComposedResource(rsp, "deployment", deployment)
```

**Server-Side Apply**:

Crossplane uses Kubernetes server-side apply to create/update managed resources. This ensures:
- **Field ownership tracking** - Crossplane owns fields it manages
- **Conflict detection** - Other controllers cannot modify Crossplane-owned fields
- **Partial updates** - Only changed fields trigger resource updates

### Step 5: Status Update

After generating managed resources, Crossplane updates the XR's status to reflect reconciliation results.

**Status Fields Updated**:

- **Conditions** - `Synced`, `Ready` conditions with reason and message
- **Connection Details** - Secret references for sensitive outputs (database endpoints, credentials)
- **Outputs** - Public values for reference by other XRs (see `05-reference-resolution.md`)

**Example Status Update**:

```yaml
status:
  conditions:
    - type: Synced
      status: "True"
      reason: ReconcileSuccess
      message: "Successfully reconciled"
      lastTransitionTime: "2025-12-08T10:05:00Z"
    - type: Ready
      status: "True"
      reason: Available
      message: "All managed resources ready"
      lastTransitionTime: "2025-12-08T10:05:00Z"
  connectionDetails:
    secretRef:
      name: orders-db-connection
      namespace: team-alpha-dev
  outputs:
    endpoint: "orders-db.cluster.local"
    port: "5432"
    databaseName: "orders"
```

**Connection Details Secret** (created by Crossplane):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: orders-db-connection
  namespace: team-alpha-dev
  ownerReferences:
    - apiVersion: forge.projectcatalyst.io/v1alpha1
      kind: Database
      name: orders-db
type: Opaque
data:
  endpoint: b3JkZXJzLWRiLmNsdXN0ZXIubG9jYWw=    # base64: orders-db.cluster.local
  port: NTQzMg==                                # base64: 5432
  username: cG9zdGdyZXM=                        # base64: postgres
  password: <base64-encoded-password>
```

Other XRs reference these outputs/connection details for dependency wiring (see `05-reference-resolution.md`).

---

## GitOps Reconciliation Triggers

Crossplane reconciliation is triggered by multiple sources: ReleasePointer updates, EnvironmentConfig changes, managed resource drift, and periodic intervals.

### ReleasePointer Update Detection

**Trigger**: Developer or automation updates ReleasePointer in GitOps Repository

**Flow**:

```
GitOps Repository Commit (ReleasePointer change)
  ↓ Argo CD polls repository (default: 3 minutes)
Argo CD detects change
  ↓ Invokes CMP to extract manifests
CMP pulls Release OCI, injects selectors
  ↓ Returns processed XRs to Argo CD
Argo CD applies XRs to cluster
  ↓ Kubernetes API server updates XR resources
Crossplane detects XR spec change
  ↓ Queues XR for reconciliation
Composition Functions execute
  ↓ Generate/update managed resources
Kubernetes controllers actuate changes
```

**Timing**:

- Argo CD poll interval: 3 minutes (configurable)
- CMP extraction: ~5-10 seconds
- Argo CD sync: ~10-30 seconds
- Crossplane reconciliation: ~10-60 seconds
- **Total latency**: 4-6 minutes from commit to running application

### EnvironmentConfig Change Propagation

**Trigger**: Platform Engineer commits EnvironmentConfig change to GitOps Repository

**Flow**:

```
GitOps Repository Commit (EnvironmentConfig change)
  ↓ Argo CD polls and detects change
Argo CD applies EnvironmentConfig to cluster
  ↓ Kubernetes API server updates EnvironmentConfig
Crossplane watches EnvironmentConfigs
  ↓ Detects change, identifies affected XRs
Crossplane requeues all XRs in affected environment
  ↓ Each XR reconciles with new EnvironmentConfig values
Composition Functions load updated EnvironmentConfig
  ↓ Apply new precedence chain
Crossplane updates managed resources
  ↓ Kubernetes controllers roll out changes
```

**Watch Mechanism**:

Crossplane maintains watches on EnvironmentConfig resources. When an EnvironmentConfig changes, Crossplane identifies all XRs in the same namespace and queues them for reconciliation.

**Propagation Timing**:

- Argo CD poll + sync: ~3-5 minutes
- Crossplane watch detection: <1 second
- XR reconciliation queue: immediate
- Per-XR reconciliation: ~10-60 seconds each
- Kubernetes rollout: varies (Deployment rolling update ~1-5 minutes)

**Example Scenario**:

```yaml
# Platform Engineer updates cluster-wide EnvironmentConfig
# Change: App.resources.limits.memory: "512Mi" → "1Gi"

# All App XRs in cluster reconcile within ~5 minutes
# Deployments rolling update with new memory limit
```

### Managed Resource Drift Detection

**Trigger**: Manual change to managed resource (e.g., `kubectl edit deployment`)

**Flow**:

```
Manual kubectl edit (drift introduced)
  ↓ Kubernetes API server updates resource
Crossplane watches managed resources
  ↓ Detects resource spec differs from desired state
Crossplane queues owning XR for reconciliation
  ↓ XR reconciles, regenerates desired state
Crossplane applies desired state via server-side apply
  ↓ Reverts manual change
Resource returns to XR-defined state
```

**Drift Correction Timing**:

- Crossplane watch detection: <1 second
- XR reconciliation: ~10-60 seconds
- Server-side apply: <1 second
- **Total correction time**: ~15-65 seconds

**Example**:

```bash
# Manual change
kubectl edit deployment api-service -n team-alpha-dev
# Change replicas: 3 → 5

# Crossplane detects drift within seconds
# Reverts replicas back to 3 (XR-defined value)
```

This ensures XRs remain the authoritative source of truth for all managed resources.

### Periodic Reconciliation

**Trigger**: Crossplane's periodic reconciliation timer expires

**Default Interval**: 60 seconds (configurable via `--poll` flag on Crossplane controller)

**Purpose**:

- **Eventual consistency** - Ensures XRs eventually reconcile even if watch events are missed
- **External state sync** - Refreshes state from external systems (AWS APIs for Managed Resources)
- **Liveness check** - Verifies Crossplane controller is functioning

**Configuration**:

```yaml
# Crossplane Deployment (adjust reconciliation interval)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crossplane
spec:
  template:
    spec:
      containers:
        - name: crossplane
          args:
            - --poll=1m              # Default: 1 minute
            - --max-reconcile-rate=100  # Max concurrent reconciliations
```

Periodic reconciliation provides a safety net but should not be relied upon for immediate updates. Watch-based reconciliation handles most changes within seconds.

---

## Platform Operator Interaction

The Platform Operator manages cluster and environment lifecycle and coordinates with Crossplane during initialization.

### Cluster Initialization Flow

**Trigger**: Platform Engineer creates new Runtime Cluster via Platform API or Terraform

**Platform Operator Responsibilities**:

1. **Provision cluster infrastructure** - EKS cluster, VPC, subnets, security groups via Crossplane XRs on Platform Cluster
2. **Deploy Cluster Chassis** - Install Crossplane, Istio, Karpenter, External DNS, External Secrets Operator
3. **Deploy cluster-wide EnvironmentConfig** - Create `cluster` EnvironmentConfig with region, provider metadata
4. **Deploy Configuration Packages** - Install XRD and Composition definitions for all platform XRDs
5. **Deploy Function Packages** - Install Function objects for all composition versions

**Cluster-Wide EnvironmentConfig Deployment**:

```yaml
# Deployed to Runtime Cluster during initialization
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: cluster
  labels:
    forge.projectcatalyst.io/type: cluster
spec:
  cluster:
    name: runtime-us-west-2
    region: us-west-2
    provider: aws
  defaults:
    App:
      image:
        pullPolicy: IfNotPresent
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
```

**Configuration Package Deployment**:

Platform Operator deploys XRD and Composition definitions via GitOps Repository at `/k8s/<cluster>/platform/xrds/`.

See `architecture/06-runtime-view.md` (Scenario 3: Cluster and Environment Creation) for complete cluster initialization flow.

### Environment Creation Flow

**Trigger**: Platform Engineer creates new environment (namespace) on Runtime Cluster

**Platform Operator Responsibilities**:

1. **Create namespace** - Provision Kubernetes namespace for environment
2. **Apply RBAC policies** - Configure service accounts, roles, role bindings
3. **Deploy per-environment EnvironmentConfig** - Create environment-specific configuration
4. **Configure version.yaml** - Initialize composition channel selection

**Per-Environment EnvironmentConfig Deployment**:

```yaml
# Deployed to Runtime Cluster at /k8s/<cluster>/<environment>/env.yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: team-alpha-dev
  labels:
    forge.projectcatalyst.io/type: environment
    forge.projectcatalyst.io/environment: team-alpha-dev
spec:
  environment:
    name: team-alpha-dev
    tier: development
    tenant: team-alpha
    domain: team-alpha-dev.us-west-2.projectcatalyst.io
  defaults:
    App:
      replicas: 1
      resources:
        limits:
          cpu: "500m"
          memory: "512Mi"
```

**Version Configuration Initialization**:

```yaml
# Deployed to GitOps Repository at /k8s/<cluster>/<environment>/version.yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-dev
spec:
  channel: dev              # Development environments use dev channel
  overrides: {}             # No version overrides initially
```

### EnvironmentConfig Deployment

EnvironmentConfigs are deployed via GitOps Repository and reconciled by Argo CD, ensuring declarative environment configuration.

**GitOps Repository Structure**:

```
k8s/<cluster>/
├── cluster-env.yaml                    # Cluster-wide EnvironmentConfig
└── <environment>/
    ├── env.yaml                        # Per-environment EnvironmentConfig
    ├── version.yaml                    # Composition version configuration
    └── <repo>/<project>/release.yaml   # Application ReleasePointers
```

**Update Workflow**:

```
Platform Engineer edits env.yaml
  ↓ Commits to GitOps Repository
Argo CD detects change
  ↓ Applies updated EnvironmentConfig to cluster
Crossplane detects EnvironmentConfig change
  ↓ Requeues all XRs in environment
XRs reconcile with new configuration
  ↓ Managed resources updated
```

---

## Update Propagation Flow

Updates propagate through the system differently depending on the source of change (application, environment, composition).

### Application Update Propagation

**Trigger**: New commit to application source repository, new Release OCI image created

**Flow**:

```
Developer commits code
  ↓ CI/CD pipeline builds new Release OCI
Release OCI published to ECR
  ↓ ReleasePointer updated in GitOps Repository
Argo CD detects ReleasePointer change
  ↓ CMP extracts new XRs from Release OCI
Argo CD applies XRs (spec.image changed)
  ↓ Crossplane detects XR spec change
Crossplane reconciles XR
  ↓ Composition Functions generate new Deployment
Crossplane updates Deployment resource
  ↓ Kubernetes rolling update
New pods created with new image
  ↓ Old pods terminated after new pods ready
Application updated
```

**Timing**: ~5-10 minutes from release creation to running application

**Rollback**: Update ReleasePointer to previous commit SHA, repeat flow

### EnvironmentConfig Update Propagation

**Trigger**: Platform Engineer updates EnvironmentConfig in GitOps Repository

**Flow**:

```
Platform Engineer edits env.yaml or cluster-env.yaml
  ↓ Commits to GitOps Repository
Argo CD detects EnvironmentConfig change
  ↓ Applies updated EnvironmentConfig to cluster
Crossplane detects EnvironmentConfig resource change
  ↓ Queries all XRs in affected namespace(s)
Crossplane requeues each affected XR
  ↓ Each XR reconciles with updated EnvironmentConfig
Composition Functions apply new precedence chain
  ↓ Generate updated managed resources
Crossplane applies changes to managed resources
  ↓ Kubernetes controllers roll out changes
Applications running with new configuration
```

**Scope**:

- **Cluster-wide EnvironmentConfig change**: Affects all XRs in all environments on the cluster
- **Per-environment EnvironmentConfig change**: Affects only XRs in the specific environment (namespace)

**Timing**: ~5-10 minutes from commit to all applications updated

**Example**:

```yaml
# Change cluster-wide default memory limit
spec:
  defaults:
    App:
      resources:
        limits:
          memory: "512Mi" → "1Gi"

# All App XRs reconcile, Deployments rolling update with new limits
```

### Composition Update Propagation

**Trigger**: Platform team publishes new Composition version to dev or stable channel

**Flow**:

```
Platform team publishes new Composition
  ↓ Configuration Package + Function Package pushed to ECR
Platform Operator deploys new Function object
  ↓ kubectl apply -f function-<version>.yaml
Platform Operator deploys new Composition
  ↓ kubectl apply -f composition-<version>.yaml
Crossplane creates new CompositionRevision
  ↓ Labels with channel: <channel>, release: <version>
Crossplane detects XRs with matching selector
  ↓ Identifies XRs using affected channel
Crossplane requeues matching XRs
  ↓ Each XR reconciles with new CompositionRevision
New Composition Functions execute
  ↓ Generate resources with new logic
Crossplane applies updated resources
  ↓ Kubernetes controllers roll out changes
Applications running with new composition
```

**Channel-Based Automatic Updates**:

XRs with `compositionRevisionSelector.matchLabels.channel: stable` automatically migrate to new stable releases. No ReleasePointer update required.

**Version-Pinned XRs**:

XRs with `compositionRevisionSelector.matchLabels.release: v1.0.0` remain on v1.0.0 until the override is removed from `version.yaml`.

**Timing**: ~5-10 minutes from Composition deployment to all channel-tracking XRs updated

See `03-composition-versioning.md` for composition versioning and channel progression details.

---

## Observability and Debugging

### XR Status Inspection

**Primary Debug Tool**: `kubectl describe` on XR resources

**Status Conditions**:

```bash
kubectl describe app api-service -n team-alpha-dev
```

**Output**:

```yaml
Status:
  Conditions:
    Type:                  Synced
    Status:                True
    Reason:                ReconcileSuccess
    Message:               Successfully reconciled
    Last Transition Time:  2025-12-08T10:05:00Z

    Type:                  Ready
    Status:                False
    Reason:                Unavailable
    Message:               Managed resource 'deployment' not ready: 0/3 pods available
    Last Transition Time:  2025-12-08T10:05:00Z

  Connection Details:
    Secret Ref:
      Name:       api-service-connection
      Namespace:  team-alpha-dev
```

**Key Status Fields**:

- **Synced**: Crossplane successfully reconciled (generated desired resources)
- **Ready**: All managed resources are ready (pods running, AWS resources available)
- **Message**: Human-readable explanation of current state

### Composition Function Logs

**Function Execution Logs**: Check Crossplane controller logs for function invocations

**Crossplane Controller Logs**:

```bash
kubectl logs -n crossplane-system deployment/crossplane -f
```

**Filter for Specific XR**:

```bash
kubectl logs -n crossplane-system deployment/crossplane -f | grep "api-service"
```

**Function-Specific Logs** (if function runs as separate deployment):

```bash
# Example: function-app-v1 logs
kubectl logs -n crossplane-system deployment/function-app-v1-2-0 -f
```

**Log Output Example**:

```
{"level":"info","ts":"2025-12-08T10:05:00Z","msg":"Reconciling XR","xr":"team-alpha-dev/api-service","composition":"app-v1"}
{"level":"info","ts":"2025-12-08T10:05:01Z","msg":"Loading EnvironmentConfigs","cluster":"cluster","environment":"team-alpha-dev"}
{"level":"info","ts":"2025-12-08T10:05:02Z","msg":"Applying precedence chain","replicas":3,"resources":{"requests":{"cpu":"200m","memory":"128Mi"}}}
{"level":"info","ts":"2025-12-08T10:05:03Z","msg":"Generated 5 managed resources","xr":"team-alpha-dev/api-service"}
```

### Event Tracking

**Kubernetes Events**: XR reconciliation events recorded by Crossplane

**View Events**:

```bash
kubectl get events -n team-alpha-dev --field-selector involvedObject.name=api-service
```

**Event Types**:

- **ReconcileSuccess**: XR reconciled successfully
- **ReconcileError**: Reconciliation failed (check message for details)
- **CompositionNotFound**: No Composition matches XR's selector
- **EnvironmentConfigNotFound**: Required EnvironmentConfig missing

**Example Event**:

```
LAST SEEN   TYPE      REASON              OBJECT               MESSAGE
2m          Normal    ReconcileSuccess    app/api-service      Successfully reconciled
3m          Warning   ReconcileError      app/api-service      Failed to load EnvironmentConfig: cluster not found
```

### Tracing Reconciliation Flow

**Step-by-Step Debug Process**:

1. **Check XR status**: `kubectl describe <xr-type> <name> -n <namespace>`
2. **Inspect managed resources**: `kubectl get <resource-type> -n <namespace> -l crossplane.io/claim-name=<xr-name>`
3. **Review Crossplane logs**: `kubectl logs -n crossplane-system deployment/crossplane -f`
4. **Check EnvironmentConfig**: `kubectl get environmentconfig -o yaml`
5. **Verify Composition**: `kubectl get composition <composition-name> -o yaml`
6. **Check CompositionRevision**: `kubectl get compositionrevision -l channel=<channel>`

**Example Debug Session**:

```bash
# 1. Check XR status
kubectl describe app api-service -n team-alpha-dev
# Output: Synced=True, Ready=False, Message="Deployment not ready"

# 2. Inspect Deployment
kubectl get deployment api-service -n team-alpha-dev
# Output: 0/3 pods ready

# 3. Check pod logs
kubectl logs deployment/api-service -n team-alpha-dev
# Output: CrashLoopBackOff, missing environment variable

# 4. Check EnvironmentConfig
kubectl get environmentconfig team-alpha-dev -o yaml
# Output: Missing required configuration key

# 5. Fix EnvironmentConfig, commit to GitOps repo
# 6. Wait for Argo CD sync and Crossplane reconciliation
```

---

## Common Troubleshooting Scenarios

### XR Stuck in Pending State

**Symptom**: XR status shows `Synced: Unknown` or no status conditions

**Possible Causes**:

1. **No matching Composition** - XR selector doesn't match any CompositionRevision
2. **Composition not installed** - Configuration Package not deployed to cluster
3. **Function not installed** - Function Package missing or unhealthy

**Debug Steps**:

```bash
# Check if Composition exists matching selector
kubectl get compositionrevision -l channel=stable

# Check if Function is installed
kubectl get function

# Check Crossplane logs for errors
kubectl logs -n crossplane-system deployment/crossplane | grep ERROR
```

**Resolution**:

- Verify `version.yaml` specifies correct channel or version
- Deploy missing Configuration Package or Function Package
- Check CompositionRevision labels match XR selector

### Wrong Composition Version Selected

**Symptom**: XR using unexpected Composition version (check `status.compositionRevisionRef`)

**Possible Causes**:

1. **CMP not injecting selector** - Bug in CMP version injection logic
2. **version.yaml misconfigured** - Typo in channel or override
3. **CompositionRevision labels wrong** - Composition published with incorrect labels

**Debug Steps**:

```bash
# Check XR's composition selector
kubectl get app api-service -n team-alpha-dev -o yaml | grep -A5 compositionRevisionSelector

# Check available CompositionRevisions
kubectl get compositionrevision -l crossplane.io/xrd=apps.forge.projectcatalyst.io

# Check version.yaml in GitOps repo
cat k8s/runtime-us-west-2/team-alpha-dev/version.yaml
```

**Resolution**:

- Correct `version.yaml` configuration
- Re-deploy Composition with correct labels
- Manually patch XR selector as temporary fix

### Environment Values Not Applied

**Symptom**: XR reconciles but managed resources don't reflect EnvironmentConfig values

**Possible Causes**:

1. **EnvironmentConfig not found** - Selector doesn't match any EnvironmentConfig
2. **Wrong precedence** - XR spec values override environment defaults (expected behavior if no operator override)
3. **Merge strategy issue** - Array replacement instead of deep merge

**Debug Steps**:

```bash
# Check EnvironmentConfig exists
kubectl get environmentconfig -n team-alpha-dev

# Check EnvironmentConfig labels
kubectl get environmentconfig team-alpha-dev -o yaml | grep -A3 labels

# Check function logs for EnvironmentConfig loading
kubectl logs -n crossplane-system deployment/crossplane | grep EnvironmentConfig
```

**Resolution**:

- Fix EnvironmentConfig labels to match selector
- Use operator overrides in `spec.overrides.<xr-name>` for final precedence
- Verify merge strategy in composition function code

### Managed Resources Not Created

**Symptom**: XR shows `Synced: True` but no managed resources exist

**Possible Causes**:

1. **Function returning empty desired state** - Bug in composition function logic
2. **Validation failure** - Generated resources fail Kubernetes API validation
3. **RBAC issue** - Crossplane service account lacks permissions

**Debug Steps**:

```bash
# Check for managed resources
kubectl get all -n team-alpha-dev -l crossplane.io/claim-name=api-service

# Check Crossplane logs for validation errors
kubectl logs -n crossplane-system deployment/crossplane | grep "validation failed"

# Check Crossplane service account permissions
kubectl auth can-i create deployments --as=system:serviceaccount:crossplane-system:crossplane -n team-alpha-dev
```

**Resolution**:

- Fix composition function to generate valid resources
- Correct resource schema to pass Kubernetes validation
- Grant Crossplane service account required RBAC permissions

### Status Not Updating

**Symptom**: XR status conditions stale, not reflecting current state

**Possible Causes**:

1. **Reconciliation not triggered** - Crossplane watch missed update event
2. **Function not updating status** - Composition function not calling status update API
3. **API server lag** - Kubernetes API server slow to propagate status updates

**Debug Steps**:

```bash
# Force reconciliation by updating XR annotation
kubectl annotate app api-service -n team-alpha-dev reconcile=$(date +%s)

# Check Crossplane reconciliation rate
kubectl logs -n crossplane-system deployment/crossplane | grep "Reconciling"

# Check managed resource status
kubectl get deployment api-service -n team-alpha-dev -o yaml | grep -A10 status
```

**Resolution**:

- Force reconciliation with annotation update
- Increase Crossplane poll rate if periodic reconciliation too slow
- Check composition function status update logic

---

## What's Next

This document covered the technical integration between Crossplane and the deployment pipeline. To explore related topics:

**Deployment and Configuration**:

- `02-environment-configuration.md` - EnvironmentConfig two-tier model, precedence chain, merge strategies
- `03-composition-versioning.md` - Composition versioning, channel progression, version pinning

**Crossplane Internals**:

- `01-overview.md` - Crossplane role, architecture overview, comparison to alternatives
- `06-composition-functions.md` - Function development, versioning, EnvironmentConfig integration
- `05-reference-resolution.md` - Cross-resource reference resolution for dependency wiring

**Architecture Context**:

- `architecture/06-runtime-view.md` - Scenario 4: Application Deployment (end-to-end flow)
- `architecture/06-runtime-view.md` - Scenario 3: Cluster and Environment Creation (Platform Operator flow)
- `architecture/05-building-block-view.md` - Component responsibilities and interactions

---

**Document Status**: Draft (v1.0)

**Last Updated**: 2025-12-08
