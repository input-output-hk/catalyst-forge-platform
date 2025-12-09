# Environment Configuration

## Table of Contents

- [Introduction](#introduction)
- [The Two-Tier Model](#the-two-tier-model)
  - [Cluster-Wide EnvironmentConfig](#cluster-wide-environmentconfig)
  - [Per-Environment EnvironmentConfig](#per-environment-environmentconfig)
- [EnvironmentConfig Storage and Scope](#environmentconfig-storage-and-scope)
- [Selection Mechanism](#selection-mechanism)
  - [How Crossplane Selects EnvironmentConfigs](#how-crossplane-selects-environmentconfigs)
  - [Selection in Practice](#selection-in-practice)
- [Four-Layer Precedence Chain](#four-layer-precedence-chain)
  - [Layer 1: Composition Defaults](#layer-1-composition-defaults)
  - [Layer 2: Cluster-Wide Defaults](#layer-2-cluster-wide-defaults)
  - [Layer 3: Environment Defaults](#layer-3-environment-defaults)
  - [Layer 4: XR Spec Values](#layer-4-xr-spec-values)
  - [Merge Algorithm](#merge-algorithm)
- [Merge Strategies](#merge-strategies)
  - [Scalar Values](#scalar-values)
  - [Maps and Objects](#maps-and-objects)
  - [Arrays](#arrays)
- [GitOps Repository Structure](#gitops-repository-structure)
  - [Environment Configuration Files](#environment-configuration-files)
  - [Repository Organization](#repository-organization)
- [Operator Override Workflow](#operator-override-workflow)
  - [Common Override Scenarios](#common-override-scenarios)
- [Examples](#examples)
  - [Multi-Environment Scenario](#multi-environment-scenario)
  - [Complete Precedence Example](#complete-precedence-example)
  - [Deep Merge Example](#deep-merge-example)
- [Performance and Scale](#performance-and-scale)
  - [Lookup Complexity](#lookup-complexity)
  - [Scale Limits](#scale-limits)
  - [Optimization Strategies](#optimization-strategies)
- [What's Next](#whats-next)

---

## Introduction

EnvironmentConfig resources enable **environment-agnostic releases**: the same Release OCI image deploys to development, staging, and production with different runtime configurations.

**Problem**: Environment-specific values (replica counts, resource limits, log levels) cannot be embedded in immutable Release OCI images. Each environment needs different configurations.

**Solution**: EnvironmentConfig resources store environment-specific values. Crossplane Composition Functions load and merge these values during XR reconciliation at deployment time.

**Value Injection Flow**:

```
Build Time (CI Pipeline)
→ Generic XRs packaged into Release OCI image

Deployment Time (Crossplane)
→ Argo CD extracts XRs from Release OCI
→ Crossplane reconciles XR
→ Composition Function loads EnvironmentConfigs
→ Values merged using four-layer precedence chain
→ Managed resources created with final configuration
```

This document specifies the two-tier model, selection mechanism, precedence chain, merge strategies, and usage patterns. See `01-overview.md` for Crossplane context and `05-reference-resolution.md` for cross-resource references.

---

## The Two-Tier Model

Catalyst Forge uses two EnvironmentConfig types: **Cluster-Wide** (shared across all environments in a cluster) and **Per-Environment** (specific to one environment). Multiple environments can exist in a single Runtime Cluster (namespace = environment boundary).

### Cluster-Wide EnvironmentConfig

Contains cluster-level metadata and baseline defaults shared across all environments in a Runtime Cluster.

> **Note**: Crossplane treats `EnvironmentConfig.spec` as opaque structured data. The `cluster` and `defaults` fields below are a **Catalyst Forge platform contract** implemented by our own composition functions, not built-in Crossplane schema.

**CRD Structure**:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: cluster
  labels:
    forge.projectcatalyst.io/type: cluster
spec:
  # Cluster-level metadata
  cluster:
    name: runtime-us-west-2
    region: us-west-2
    provider: aws

  # Cluster-wide defaults per XRD kind
  defaults:
    App:
      image:
        pullPolicy: IfNotPresent
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
    StatefulApp:
      persistence:
        storageClass: gp3-encrypted
```

**Label**: `forge.projectcatalyst.io/type: cluster`

**Storage**: Managed by Platform Operator during cluster initialization at `/k8s/<cluster>/cluster-env.yaml`

### Per-Environment EnvironmentConfig

Contains configuration values specific to a single environment, including environment-specific defaults and per-XR instance overrides.

> **Note**: As with the cluster-wide config, the `environment`, `defaults`, and `overrides` fields are part of our **platform-specific contract** and are interpreted by our composition functions. Crossplane itself does not assign any special meaning to these field names.

**CRD Structure**:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: team-alpha-dev
  labels:
    forge.projectcatalyst.io/type: environment
    forge.projectcatalyst.io/environment: team-alpha-dev
spec:
  # Environment metadata
  environment:
    name: team-alpha-dev
    tier: development
    tenant: team-alpha
    domain: team-alpha-dev.us-west-2.projectcatalyst.io

  # Environment-level defaults per XRD kind
  defaults:
    App:
      replicas: 1              # Lower replicas for dev
      resources:
        limits:
          cpu: "500m"
          memory: "512Mi"
    Network:
      tlsEnabled: false        # Disable TLS in dev environments

  # Per-XR instance overrides
  overrides:
    api-deployment:            # Specific XR instance name
      replicas: 3              # Override default for this specific XR
      resources:
        requests:
          cpu: "200m"
```

**Labels**:
- `forge.projectcatalyst.io/type: environment`
- `forge.projectcatalyst.io/environment: <environment-name>`

**Storage**: GitOps repository at `/k8s/<cluster>/<environment>/env.yaml`, synced by Argo CD

---

## EnvironmentConfig Storage and Scope

Both config types are **cluster-scoped resources**. They exist at the cluster level, not confined to namespaces.

**Label-Based Selection**:

| Type | Labels |
|------|--------|
| Cluster-Wide | `forge.projectcatalyst.io/type: cluster` |
| Per-Environment | `forge.projectcatalyst.io/type: environment` |
| `forge.projectcatalyst.io/environment: <environment-name>` |

Composition Functions select EnvironmentConfigs using label selectors during XR reconciliation. This decouples resource naming from selection logic.

---

## Selection Mechanism

### How the Platform Selects EnvironmentConfigs

Selection is implemented by configuring the `function-environment-configs` composition function; Crossplane does **not** have any built-in understanding of “cluster vs environment” types or our label conventions. The platform wires this behavior via function input:

1. **Determine Environment Context (Platform Convention)**: Treat the XR namespace as the environment name (`metadata.namespace = <environment-name>`).

2. **Load Cluster-Wide EnvironmentConfig**: Use `function-environment-configs` with a `Reference` to the cluster-wide `EnvironmentConfig` (for example, `metadata.name: cluster`, label `forge.projectcatalyst.io/type: cluster`). The platform treats absence of this config as a configuration error.

3. **Load Per-Environment EnvironmentConfig**: Use `function-environment-configs` with a `Selector` that matches labels such as `forge.projectcatalyst.io/type: environment` and `forge.projectcatalyst.io/environment: <environment-name>`. If no match is found, the platform treats this as “no environment-specific overrides” and falls back to cluster-wide and composition defaults.

The `function-environment-configs` pipeline step performs these selections according to its `input.spec.environmentConfigs` configuration and makes loaded configs available to subsequent functions via the composition context.

**Example Selection**:

Given an XR in namespace `team-alpha-dev`:

```yaml
# XR instance
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-deployment
  namespace: team-alpha-dev  # ← Environment context
spec:
  image: "myapp:v1.2.3"
```

Composition Function selects:

1. **Cluster-Wide**: EnvironmentConfig with label `type: cluster`
2. **Per-Environment**: EnvironmentConfig with labels `type: environment, environment: team-alpha-dev`

### Selection in Practice

**Pipeline Structure**:

Every Composition includes the `function-environment-configs` step as the first function in its pipeline:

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
      input:
        apiVersion: environmentconfigs.fn.crossplane.io/v1beta1
        kind: Input
        spec:
          # Optional composition-wide defaults (Layer 1 in our precedence model)
          defaultData: {}
          # EnvironmentConfig sources used by the platform:
          # 1. Cluster-wide config (by direct reference)
          environmentConfigs:
            - type: Reference
              ref:
                name: cluster
            # 2. Per-environment config (by label selector derived from the XR)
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
      # Loads cluster-wide and per-environment EnvironmentConfigs
      # and injects merged data into the composition context at
      # "apiextensions.crossplane.io/environment"

    - step: render-resources
      functionRef:
        name: function-app-v1
      # Custom function uses EnvironmentConfigs and XR spec to compute
      # the final configuration according to our precedence rules
```

**Error Handling**:

- **Missing Cluster-Wide Config**: The platform treats this as a configuration error (reconciliation should fail).
- **Missing Per-Environment Config**: The platform continues, treating this as “no environment-specific overrides” and falling back to cluster-wide and composition defaults.
- **Multiple Matches for a Selector**: Treated as a misconfiguration; the function or downstream logic should surface an error.

The exact behavior on “no match” or “multiple matches” is controlled by the `function-environment-configs` resolution policy and/or custom logic in downstream functions, not by any Crossplane magic around our label conventions.

---

## Four-Layer Precedence Chain

Configuration values merge through four layers (lowest to highest priority):

1. **Composition Defaults** - Base fallback values
2. **Cluster-Wide Defaults** - Cluster policy
3. **Environment Defaults** - Environment policy (includes per-XR overrides from `spec.overrides`)
4. **XR Spec Values** - Developer intent

This precedence model is **implemented by our composition functions** (for example, `function-app-v1`) using data from `EnvironmentConfig` and the XR spec; it is not a built-in Crossplane feature.

Operator overrides in `spec.overrides.<xr-name>` apply at Layer 3 and take final precedence, enabling surgical control for specific XR instances.

### Layer 1: Composition Defaults

**Source**: Hardcoded in Composition Function code

Safe fallback values ensuring deployments never fail due to missing configuration.

**Example**:

```go
func applyDefaults(xr *App) {
    if xr.Spec.Replicas == nil {
        xr.Spec.Replicas = 1
    }
    if xr.Spec.Resources == nil {
        xr.Spec.Resources = &Resources{
            Requests: ResourceList{CPU: "50m", Memory: "64Mi"},
        }
    }
}
```

### Layer 2: Cluster-Wide Defaults

**Source**: Cluster-Wide EnvironmentConfig (`spec.defaults.<XRDKind>.<field>`)

Cluster-level defaults shared across all environments (provider-specific, region-specific values).

**Example**:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: cluster
  labels:
    forge.projectcatalyst.io/type: cluster
spec:
  defaults:
    App:
      image:
        pullPolicy: IfNotPresent
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
    StatefulApp:
      persistence:
        storageClass: gp3-encrypted
```

### Layer 3: Environment Defaults

**Source**: Per-Environment EnvironmentConfig (`spec.defaults.<XRDKind>.<field>` and `spec.overrides.<xr-name>.<field>`)

Environment-specific defaults (tier-specific, tenant-specific) and surgical per-XR overrides.

**Example**:

```yaml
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
    domain: team-alpha-dev.us-west-2.projectcatalyst.io
  defaults:
    App:
      replicas: 1
      resources:
        limits:
          cpu: "500m"
          memory: "512Mi"
    Network:
      tlsEnabled: false
  overrides:
    api-deployment:
      replicas: 3
```

### Layer 4: XR Spec Values

**Source**: XR instance's `spec.<field>` values

Developer intent declared in application configuration, immutable once built into Release OCI.

**Example**:

```yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-deployment
  namespace: team-alpha-dev
spec:
  image: "myapp/api:v1.2.3"
  replicas: 5
  resources:
    requests:
      cpu: "200m"
```

### Merge Algorithm

Bottom-up merging: start with composition defaults, progressively apply cluster-wide, environment, and XR spec values.

```
Step 1: Composition Defaults
  replicas: 1, resources: {requests: {cpu: "50m", memory: "64Mi"}}

Step 2: Merge Cluster-Wide Defaults
  replicas: 1, resources: {requests: {cpu: "100m", memory: "128Mi"}}

Step 3: Merge Environment Defaults
  replicas: 1
  resources: {requests: {cpu: "100m", memory: "128Mi"}, limits: {cpu: "500m", memory: "512Mi"}}

Step 4: Merge XR Spec Values
  replicas: 5, resources: {requests: {cpu: "200m", memory: "128Mi"}, limits: {cpu: "500m", memory: "512Mi"}}

Step 5: Apply Operator Overrides (if spec.overrides.api-deployment.replicas: 3)
  replicas: 3
```

**Final Result**: `replicas: 3` (operator override), `resources.requests.cpu: "200m"` (XR spec), `resources.requests.memory: "128Mi"` (cluster default), `resources.limits` (environment defaults).

---

## Merge Strategies

### Scalar Values

Within our composition functions we apply the following merge strategies when combining configuration layers:

- **Scalars**: override completely replaces base value.

```yaml
# Base: replicas: 1
# Override: replicas: 3
# Result: 3
```

### Maps and Objects

**Maps and objects**: deep merge – keys from both sources combined recursively. Override value wins for matching keys; all keys preserved unless overridden.

**Example**:

```yaml
# Base
resources:
  requests: {cpu: "100m", memory: "128Mi"}
  limits: {cpu: "500m"}

# Override
resources:
  requests: {memory: "256Mi"}
  limits: {memory: "1Gi"}

# Result (deep merged)
resources:
  requests: {cpu: "100m", memory: "256Mi"}
  limits: {cpu: "500m", memory: "1Gi"}
```

### Arrays

**Arrays**: replacement strategy – override completely replaces base array (no element merging).

```yaml
# Base: env: [{name: LOG_LEVEL, value: info}, {name: PORT, value: "8080"}]
# Override: env: [{name: LOG_LEVEL, value: debug}]
# Result: env: [{name: LOG_LEVEL, value: debug}]  # PORT is gone
```

**Workaround**: Use maps with string keys for mergeable array-like data: `envMap: {LOG_LEVEL: info, PORT: "8080"}`

---

## GitOps Repository Structure

### Environment Configuration Files

**Cluster-Wide**: `/k8s/<cluster>/cluster-env.yaml`

**Per-Environment**: `/k8s/<cluster>/<environment>/env.yaml`

**Example**:

### Repository Organization

```
k8s/<cluster>/
├── cluster-env.yaml
└── <environment>/
    ├── env.yaml
    ├── version.yaml
    └── <repo>/<project>/release.yaml
```

**Reconciliation**: Platform Engineer commits `env.yaml` → Argo CD syncs EnvironmentConfig → Crossplane re-reconciles affected XRs → Managed resources updated.

---

## Operator Override Workflow

### Common Override Scenarios

**Emergency Scaling**: `spec.overrides.api-deployment.replicas: 20`

**Resource Adjustment**: `spec.overrides.data-processor.resources.limits.memory: "4Gi"`

**Feature Flag Toggle**: `spec.overrides.web-service.featureFlags.newCheckoutFlow: false`

**Environment-Wide Change**: `spec.defaults.Network.tlsEnabled: false`

**Cleanup**: Remove override from `env.yaml` and commit to revert to original values.

---

## Examples

### Multi-Environment Scenario

Same release deployed to dev, staging, and production with different configurations.

**Release OCI (generic XR)**:

```yaml
spec: {image: "acme/api:v1.2.3", replicas: 3, resources: {requests: {cpu: "200m"}}}
```

**Cluster-Wide**: `App.resources.requests: {cpu: "100m", memory: "128Mi"}`

**Per-Environment**:
- **Dev**: `App.replicas: 1, App.resources.limits: {cpu: "500m", memory: "512Mi"}`
- **Staging**: `App.replicas: 2, App.resources.limits: {cpu: "1000m", memory: "1Gi"}`
- **Prod**: `App.resources.limits: {cpu: "2000m", memory: "2Gi"}, overrides.api-deployment.replicas: 10`

**Final per Environment**:

| Field | Dev | Staging | Prod |
|-------|-----|---------|------|
| `replicas` | 1 | 2 | 10 (override) |
| `resources.requests.cpu` | "200m" (XR) | "200m" (XR) | "200m" (XR) |
| `resources.requests.memory` | "128Mi" (cluster) | "128Mi" (cluster) | "128Mi" (cluster) |
| `resources.limits.cpu` | "500m" (env) | "1000m" (env) | "2000m" (env) |
| `resources.limits.memory` | "512Mi" (env) | "1Gi" (env) | "2Gi" (env) |

### Complete Precedence Example

Resolving `resources` for `api-deployment` in production:

```
Layer 1 (Composition): {requests: {cpu: "50m", memory: "64Mi"}}
Layer 2 (Cluster):     {requests: {cpu: "100m", memory: "128Mi"}}
Layer 3 (Environment): {limits: {cpu: "2000m", memory: "2Gi"}}
Layer 4 (XR Spec):     {requests: {cpu: "200m"}}

Final: {requests: {cpu: "200m", memory: "128Mi"}, limits: {cpu: "2000m", memory: "2Gi"}}
```

**Provenance**: `requests.cpu` (XR), `requests.memory` (cluster), `limits` (environment).

### Deep Merge Example

```yaml
# Base
serviceAccount: {create: true, annotations: {eks.amazonaws.com/role-arn: "arn:..."}, name: "default-sa"}

# Override
serviceAccount: {annotations: {custom.io/team: "team-alpha"}, name: "api-sa"}

# Result (deep merged)
serviceAccount: {
  create: true,  # preserved from base
  annotations: {eks.amazonaws.com/role-arn: "arn:...", custom.io/team: "team-alpha"},  # merged
  name: "api-sa"  # replaced
}
```

---

## Performance and Scale

### Lookup Complexity

**Selection**: Implemented using Kubernetes label selectors (typically two lookups: cluster-wide and per-environment). In practice this adds a small, roughly constant overhead per XR reconciliation for typical cluster sizes.

**Value Resolution**: A fixed four-layer merge with bounded nesting depth (typically ≤ 5) inside our composition functions.

**Caching**: EnvironmentConfigs are effectively loaded once per XR reconciliation and cached in the pipeline context for downstream functions.

**Reconciliation Overhead (Platform Estimate)**: 50-100ms (10-20ms selection + 20-40ms merging + 20-40ms reference resolution), depending on function implementation and cluster size.

### Scale Limits

| Metric | Limit |
|--------|-------|
| Max EnvironmentConfig size | 1 MB (K8s limit) |
| Practical EnvironmentConfig size | 10-100 KB |
| Max environments per cluster | 100-500 |
| Max XRs per environment | 500-10,000 |
| Max overrides per EnvironmentConfig | 100-500 |
| Reconciliation time per XR | <1s |

**Real-World**: 50 environments, 100 XRs/environment, 10 overrides/environment = ~500 KB total config storage, <1s reconciliation.

### Optimization Strategies

1. **Prefer environment defaults over per-XR overrides** (reduces EnvironmentConfig size)
2. **Use cluster-wide defaults for common values** (applies to all environments)
3. **Limit nesting depth to 3-5 levels** (faster merging)
4. **Consolidate related values** (reduces merge operations)

---

## What's Next

This document covered the EnvironmentConfig system and precedence chain. To continue learning:

**Related Configuration Topics**:

- `03-composition-versioning.md` - How to control which composition version environments use
- `07-deployment-integration.md` - How EnvironmentConfig integrates with the deployment pipeline

**Using EnvironmentConfig in Practice**:

- `04-xrd-design-and-evolution.md` - How each XRD uses EnvironmentConfig for field resolution
- `06-composition-functions.md` - How composition functions load and apply EnvironmentConfig

**Cross-Resource Configuration**:

- `05-reference-resolution.md` - How to reference values from other XRs (complements EnvironmentConfig)

**Broader Context**:

- `01-overview.md` - High-level Crossplane overview and architecture
- `architecture/06-runtime-view.md` - Scenario 3: Environment creation flow

---

**Document Status**: Draft (v1.0)
**Last Updated**: 2025-12-08
**Next Review**: After implementation team review
