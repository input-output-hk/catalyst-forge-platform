# Composition Functions

## Table of Contents

- [Introduction](#introduction)
- [Function Pipeline Structure](#function-pipeline-structure)
  - [Pipeline Execution Model](#pipeline-execution-model)
  - [Function Input and Output Contract](#function-input-and-output-contract)
  - [Context Propagation Between Functions](#context-propagation-between-functions)
- [Versioned Function Objects](#versioned-function-objects)
  - [Function Object Naming Convention](#function-object-naming-convention)
  - [Function Package References](#function-package-references)
  - [Side-by-Side Execution](#side-by-side-execution)
- [Function Package Structure](#function-package-structure)
  - [Package Artifact Layout](#package-artifact-layout)
  - [Package Metadata](#package-metadata)
  - [ECR Publishing Model](#ecr-publishing-model)
- [EnvironmentConfig Integration](#environmentconfig-integration)
  - [Pipeline Integration Mechanism](#pipeline-integration-mechanism)
  - [Selection Strategy](#selection-strategy)
  - [Function Access to EnvironmentConfig Data](#function-access-to-environmentconfig-data)
- [Function Compatibility Matrix](#function-compatibility-matrix)
  - [Version Alignment Requirements](#version-alignment-requirements)
  - [Breaking vs Non-Breaking Changes](#breaking-vs-non-breaking-changes)
  - [Migration Between Function Versions](#migration-between-function-versions)
- [Input/Output Contract Stability](#inputoutput-contract-stability)
  - [Contract Versioning](#contract-versioning)
  - [Backward Compatibility Rules](#backward-compatibility-rules)
  - [Schema Evolution](#schema-evolution)

---

## Introduction

Composition Functions extend Crossplane's resource templating capabilities beyond declarative patches. They enable imperative logic for resource generation, validation, and transformation during XR reconciliation.

**Traditional Composition (Declarative)**:
- Static resource templates with field patches
- Limited to field copying and transformation
- No conditional logic or iteration

**Function-Based Composition (Imperative)**:
- Dynamic resource generation based on runtime conditions
- Complex business logic (loops, conditionals, external queries)
- Environment-aware resource configuration
- Custom validation and defaulting

Catalyst Forge uses composition functions for:

1. **EnvironmentConfig resolution** - Loading and merging environment-specific configuration (see `02-environment-configuration.md`)
2. **Resource generation** - Creating AWS resources via Upbound AWS Provider Family (per Q2)
3. **Reference resolution** - Wiring dependencies between XRs (see `05-reference-resolution.md`)
4. **Validation** - Enforcing platform-specific constraints

EnvironmentConfig precedence, merge rules, and selector patterns are defined canonically in `02-environment-configuration.md` and referenced here rather than re-explained in full.

This document specifies the function pipeline structure, versioned function objects, package structure, EnvironmentConfig integration, compatibility requirements, and contract stability rules. For broader Crossplane context, see `01-overview.md`. For versioning strategy, see `03-composition-versioning.md`.

## Prerequisites

This document assumes familiarity with:

- **Crossplane fundamentals** (`01-overview.md`) - Compositions, reconciliation, and the role of functions
- **EnvironmentConfig system** (`02-environment-configuration.md`) - How functions load and merge configuration
- **Composition versioning** (`03-composition-versioning.md`) - Function versioning aligns with composition versioning
- **XRD catalog** (`04-xrd-design-and-evolution.md`) - What resources functions need to generate for each XRD

This document is intended for **platform engineers** implementing composition functions. Application developers and platform operators generally don't need this level of detail.

---

## Function Pipeline Structure

### Pipeline Execution Model

Compositions execute functions as a sequential pipeline. Crossplane invokes each function in order, passing the output of one as the input to the next.

**Pipeline Configuration**:

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: database-v1
  labels:
    channel: stable
    release: v1.2.0
spec:
  compositeTypeRef:
    apiVersion: forge.projectcatalyst.io/v1alpha1
    kind: Database
  mode: Pipeline
  pipeline:
    # Step 1: Load EnvironmentConfigs (built-in function)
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

    # Step 2: Generate database resources (custom function)
    - step: render-database
      functionRef:
        name: database-v1-2-0  # Versioned function object
      input:
        apiVersion: database.fn.forge.projectcatalyst.io/v1beta1
        kind: Input
        spec:
          # Function-specific configuration
          engineDefaults:
            postgres:
              family: "postgres15"
            mysql:
              family: "mysql8.0"
```

**Execution Flow**:

```
XR Reconciliation Triggered
  ↓
Step 1: function-environment-configs
  - Loads cluster-wide EnvironmentConfig (by reference)
  - Loads per-environment EnvironmentConfig (by selector)
  - Merges configs into pipeline context at "apiextensions.crossplane.io/environment"
  - Passes context to next function
  ↓
Step 2: database-v1-2-0 (custom function)
  - Receives XR spec + EnvironmentConfig context from Step 1
  - Applies four-layer precedence chain (see 02-environment-configuration.md)
  - Generates Managed Resources (RDS Instance, Security Group, etc.)
  - Returns desired state to Crossplane
  ↓
Crossplane Applies Desired State
  - Creates/updates Managed Resources
  - Publishes connection details
  - Updates XR status
```

### Function Input and Output Contract

Functions communicate via `RunFunctionRequest` and `RunFunctionResponse` protobuf messages (defined in Crossplane Function SDK).

**RunFunctionRequest Structure**:

```go
type RunFunctionRequest struct {
    // Observed state of the XR and managed resources
    Observed *State

    // Desired state accumulated from previous pipeline steps
    Desired *State

    // Function-specific input from Composition
    Input *structpb.Struct

    // Pipeline context (includes EnvironmentConfig data)
    Context map[string][]byte
}

type State struct {
    // The composite resource (XR) being reconciled
    Composite *Resource

    // Managed resources created by composition
    Resources map[string]*Resource
}
```

**RunFunctionResponse Structure**:

```go
type RunFunctionResponse struct {
    // Updated desired state (merged with input desired state)
    Desired *State

    // Pipeline context updates (passed to next function)
    Context map[string][]byte

    // Result status (Normal, Warning, Fatal)
    Results []*Result

    // Conditions to set on XR
    Conditions []*Condition
}
```

Within a major version (e.g., `database-v1-x-x`), functions maintain input/output schema compatibility. Breaking changes require a new major version (e.g., `database-v2-0-0`).

### Context Propagation Between Functions

Pipeline context enables data sharing between functions without modifying the XR spec.

**Well-Known Context Keys**:

| Key | Producer | Consumer | Purpose |
|-----|----------|----------|---------|
| `apiextensions.crossplane.io/environment` | `function-environment-configs` | Custom functions | Merged EnvironmentConfig data |
| `forge.projectcatalyst.io/references` | Reference resolution function | Resource generation functions | Cross-XR reference values |

**Example: Function Accessing EnvironmentConfig Context**:

```go
func (f *Function) RunFunction(ctx context.Context, req *fnv1.RunFunctionRequest) (*fnv1.RunFunctionResponse, error) {
    rsp := response.To(req, response.DefaultTTL)

    // Extract EnvironmentConfig from context
    envData, exists := req.Context["apiextensions.crossplane.io/environment"]
    if !exists {
        response.Fatal(rsp, errors.New("EnvironmentConfig not loaded"))
        return rsp, nil
    }

    var env EnvironmentData
    if err := json.Unmarshal(envData, &env); err != nil {
        response.Fatal(rsp, errors.Wrap(err, "failed to parse environment"))
        return rsp, nil
    }

    // Apply precedence chain (Layer 1-4)
    finalConfig := f.applyPrecedence(req.Observed.Composite, env)

    // Generate resources with final configuration
    // ...

    return rsp, nil
}
```

**Precedence Chain Implementation** (aligns with `02-environment-configuration.md`):

```go
func (f *Function) applyPrecedence(xr *resource.Composite, env *EnvironmentData, input *v1beta1.Input) *FinalConfig {
    config := &FinalConfig{}

    // Layer 1: Composition defaults (from input)
    applyDefaults(config, input.Spec.EngineDefaults)

    // Layer 2: Cluster-wide defaults (from EnvironmentConfig)
    if env.Cluster.Defaults.Database != nil {
        deepMerge(config, env.Cluster.Defaults.Database)
    }

    // Layer 3: Environment defaults + per-XR overrides (from EnvironmentConfig)
    if env.Environment.Defaults.Database != nil {
        deepMerge(config, env.Environment.Defaults.Database)
    }
    xrName := xr.Resource.GetName()
    if override, exists := env.Environment.Overrides[xrName]; exists {
        deepMerge(config, override)
    }

    // Layer 4: XR spec values (highest priority, except for operator overrides)
    deepMerge(config, xr.Resource.Object["spec"])

    // Re-apply operator overrides (Layer 3) to take final precedence
    if override, exists := env.Environment.Overrides[xrName]; exists {
        deepMerge(config, override)
    }

    return config
}
```

---

## Versioned Function Objects

### Function Object Naming Convention

Function objects use encoded semantic versions in their names to enable side-by-side execution of multiple versions.

**Naming Pattern**:

```
<composition-family>-<encoded-version>
```

**Encoding Rules**:
- Replace `.` with `-` in version numbers
- Preserve pre-release identifiers unchanged
- Major version determines composition family

**Examples**:

| Semantic Version | Function Object Name | Channel |
|------------------|---------------------|---------|
| `v1.0.0-dev` | `database-v1-0-0-dev` | dev |
| `v1.0.0` | `database-v1-0-0` | stable |
| `v1.2.0-dev` | `database-v1-2-0-dev` | dev |
| `v1.2.0` | `database-v1-2-0` | stable |
| `v2.0.0-dev` | `database-v2-0-0-dev` | dev |
| `v2.0.0` | `database-v2-0-0` | stable |

This naming convention aligns with Composition versioning (see `03-composition-versioning.md`).

### Function Package References

Function objects reference container images in ECR (per Q5: Platform Repository publishes to ECR via CI).

**Function Object Structure**:

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: database-v1-2-0
  annotations:
    version: v1.2.0
    composition-family: database
spec:
  package: <account-id>.dkr.ecr.us-west-2.amazonaws.com/crossplane-functions/database-v1:v1.2.0
```

**Image URI Format**: `<account-id>.dkr.ecr.<region>.amazonaws.com/crossplane-functions/<family>-<major>:<version>`

**Version Alignment**: Function package image tag matches Configuration Package version (see `03-composition-versioning.md` for version alignment requirements).

### Side-by-Side Execution

Multiple function versions run concurrently in the same cluster, enabling gradual rollout and rollback.

**Example Deployment State**:

```bash
$ kubectl get functions
NAME                 INSTALLED   HEALTHY
database-v1-1-0      True        True
database-v1-2-0      True        True
database-v2-0-0      True        True
network-v1-3-0       True        True
```

**Composition References**:

```yaml
# DatabaseV1 Composition (v1.1.0)
spec:
  pipeline:
    - step: render-database
      functionRef:
        name: database-v1-1-0  # References v1.1.0 function

---
# DatabaseV1 Composition (v1.2.0)
spec:
  pipeline:
    - step: render-database
      functionRef:
        name: database-v1-2-0  # References v1.2.0 function

---
# DatabaseV2 Composition (v2.0.0)
spec:
  pipeline:
    - step: render-database
      functionRef:
        name: database-v2-0-0  # References v2.0.0 function
```

**Side-by-Side Execution Characteristics**:
- XRs using different composition versions invoke different function versions
- Gradual rollout: new function version deployed, tested with single XR, promoted
- Rollback: pin composition to older version via `version.yaml` override
- Independent lifecycles: v1 and v2 functions evolve separately

---

## Function Package Structure

### Package Artifact Layout

Function packages contain runtime images and metadata. The platform uses Go-based functions following Crossplane Function SDK structure.

**Standard Project Structure**:

```
function-database-v1/
├── fn.go                    # Main function logic
├── fn_test.go               # Unit tests
├── input/
│   └── v1beta1/
│       ├── input.go         # Function input schema
│       └── generate.go      # Code generation
├── package/
│   └── crossplane.yaml      # Package metadata
├── Dockerfile               # Container image definition
└── go.mod
```

**Function Implementation Pattern**:

```go
package main

import (
    "context"

    "github.com/crossplane/crossplane-runtime/pkg/errors"
    "github.com/crossplane/crossplane-runtime/pkg/logging"
    fnv1 "github.com/crossplane/function-sdk-go/proto/v1"
    "github.com/crossplane/function-sdk-go/request"
    "github.com/crossplane/function-sdk-go/response"
)

type Function struct {
    fnv1.UnimplementedFunctionRunnerServiceServer
    log logging.Logger
}

func (f *Function) RunFunction(ctx context.Context, req *fnv1.RunFunctionRequest) (*fnv1.RunFunctionResponse, error) {
    rsp := response.To(req, response.DefaultTTL)

    // 1. Parse function input
    input := &v1beta1.Input{}
    if err := request.GetInput(req, input); err != nil {
        response.Fatal(rsp, errors.Wrap(err, "cannot get function input"))
        return rsp, nil
    }

    // 2. Extract EnvironmentConfig from context
    env, err := f.loadEnvironment(req.Context)
    if err != nil {
        response.Fatal(rsp, errors.Wrap(err, "cannot load environment"))
        return rsp, nil
    }

    // 3. Apply precedence chain to compute final configuration
    config := f.applyPrecedence(req.Observed.Composite, env, input)

    // 4. Generate desired resources
    resources, err := f.generateResources(config)
    if err != nil {
        response.Fatal(rsp, errors.Wrap(err, "cannot generate resources"))
        return rsp, nil
    }

    // 5. Add resources to desired state
    for name, resource := range resources {
        if err := response.SetDesiredComposedResource(rsp, name, resource); err != nil {
            response.Fatal(rsp, errors.Wrapf(err, "cannot set resource %s", name))
            return rsp, nil
        }
    }

    // 6. Set XR status fields
    if err := response.SetDesiredCompositeResourceStatus(rsp, map[string]interface{}{
        "endpoint": config.Endpoint,
        "ready":    config.Ready,
    }); err != nil {
        response.Fatal(rsp, errors.Wrap(err, "cannot set status"))
        return rsp, nil
    }

    response.Normal(rsp, "Successfully rendered database resources")
    return rsp, nil
}
```

### Package Metadata

Function packages declare metadata and dependencies in `package/crossplane.yaml`.

**Package Metadata Structure**:

```yaml
apiVersion: meta.pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-database-v1
  annotations:
    version: v1.2.0
    company: Catalyst Forge
    maintainer: platform-team@projectcatalyst.io
spec:
  crossplane:
    version: ">=v1.14.0"
  dependsOn:
    - provider: xpkg.upbound.io/upbound/provider-aws-rds
      version: ">=v1.0.0"
```

**Dependency Resolution**: Crossplane validates that required providers are installed before activating the function package. The `dependsOn` section declares minimum provider versions required for the function's generated resources.

### ECR Publishing Model

The platform publishes function packages to ECR via CI/CD pipeline in the Platform Repository.

**CI/CD Integration Contract**:

The CI pipeline performs the following operations:

1. **Authenticate to ECR**: Uses AWS credentials to authenticate to the ECR registry
2. **Build function container image**: Compiles Go function and packages into container
3. **Tag image for ECR**: Applies version tag matching Configuration Package version
4. **Push to ECR**: Publishes image to `crossplane-functions/<family>-<major>:<version>` repository
5. **Generate Function object manifest**: Creates Kubernetes manifest with correct package reference

**ECR Repository Structure**:

```
<account-id>.dkr.ecr.us-west-2.amazonaws.com/
└── crossplane-functions/
    ├── database-v1:v1.0.0
    ├── database-v1:v1.1.0
    ├── database-v1:v1.2.0
    ├── database-v2:v2.0.0
    └── network-v1:v1.3.0
```

**Function Object Deployment Sequence**: Platform Operator deploys Function objects to Runtime Clusters before deploying corresponding Configuration Packages. This ensures function availability before composition activation.

---

## EnvironmentConfig Integration

### Pipeline Integration Mechanism

Every Composition includes `function-environment-configs` as the first pipeline step to load environment-specific configuration into pipeline context.

**Standard Pipeline Structure**:

```yaml
spec:
  mode: Pipeline
  pipeline:
    - step: environment-configs
      functionRef:
        name: function-environment-configs
      input:
        apiVersion: environmentconfigs.fn.crossplane.io/v1beta1
        kind: Input
        spec:
          # Cluster-wide config (by direct reference)
          environmentConfigs:
            - type: Reference
              ref:
                name: cluster
            # Per-environment config (by label selector)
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

### Selection Strategy

EnvironmentConfig selection aligns with the two-tier model defined in `02-environment-configuration.md`:

**Tier 1: Cluster-Wide** (always selected by reference)
- Name: `cluster`
- Label: `forge.projectcatalyst.io/type: cluster`
- Contains cluster-level metadata and baseline defaults

**Tier 2: Per-Environment** (selected by label matching namespace)
- Labels: `forge.projectcatalyst.io/type: environment`, `forge.projectcatalyst.io/environment: <namespace>`
- Contains environment-specific defaults and per-XR overrides

**Selection Logic** (implemented by `function-environment-configs`):

1. Load cluster-wide config by reference (`name: cluster`)
2. Extract environment name from XR namespace (`metadata.namespace`)
3. Select per-environment config with matching label (`forge.projectcatalyst.io/environment: <namespace>`)
4. Merge both configs into pipeline context at `apiextensions.crossplane.io/environment`

**Error Handling**:
- Missing cluster-wide config: Fatal error (reconciliation fails)
- Missing per-environment config: Non-fatal (uses cluster-wide defaults only)
- Multiple matches for selector: Fatal error (misconfiguration)

### Function Access to EnvironmentConfig Data

Custom functions access EnvironmentConfig data from pipeline context at the well-known key `apiextensions.crossplane.io/environment`.

**Context Structure**:

```json
{
  "apiextensions.crossplane.io/environment": {
    "kind": "Environment",
    "apiVersion": "internal.crossplane.io/v1alpha1",
    "cluster": {
      "name": "runtime-us-west-2",
      "region": "us-west-2",
      "provider": "aws"
    },
    "environment": {
      "name": "team-alpha-dev",
      "tier": "development",
      "domain": "team-alpha-dev.us-west-2.projectcatalyst.io"
    },
    "defaults": {
      "Database": {
        "engine": "postgres",
        "version": "15",
        "instanceClass": "db.t3.micro"
      }
    },
    "overrides": {
      "critical-db": {
        "instanceClass": "db.r6g.large"
      }
    }
  }
}
```

**Access Pattern in Go**:

```go
type EnvironmentData struct {
    Cluster     ClusterMetadata              `json:"cluster"`
    Environment EnvironmentMetadata          `json:"environment"`
    Defaults    map[string]map[string]any    `json:"defaults"`
    Overrides   map[string]map[string]any    `json:"overrides"`
}

func loadEnvironment(context map[string][]byte) (*EnvironmentData, error) {
    envBytes, exists := context["apiextensions.crossplane.io/environment"]
    if !exists {
        return nil, errors.New("environment context not found")
    }

    var env EnvironmentData
    if err := json.Unmarshal(envBytes, &env); err != nil {
        return nil, errors.Wrap(err, "failed to unmarshal environment")
    }

    return &env, nil
}
```

---

## Function Compatibility Matrix

### Version Alignment Requirements

All artifacts for a composition version must align (see `03-composition-versioning.md`):

| Artifact | Version | Location |
|----------|---------|----------|
| Configuration Package | `v1.2.0` | ECR: `crossplane-configs/database-v1:v1.2.0` |
| Function Package | `v1.2.0` | ECR: `crossplane-functions/database-v1:v1.2.0` |
| Function Object | `v1.2.0` (encoded as `database-v1-2-0`) | Cluster resource |
| Composition | `v1.2.0` (labels: `channel: stable, release: v1.2.0`) | Cluster resource |

**Version Skew Prevention**: CI/CD pipeline enforces atomic releases (all four artifacts published together).

### Breaking vs Non-Breaking Changes

**Non-Breaking Function Changes** (minor/patch version):

1. **Adding optional input fields**:
   ```yaml
   # v1.1.0 input
   spec:
     engineDefaults: {...}

   # v1.2.0 input (non-breaking)
   spec:
     engineDefaults: {...}
     backupDefaults: {...}  # New optional field
   ```

2. **Adding new resources to output**: Existing resources unchanged, new resource added

3. **Bug fixes**: Correcting behavior to match documented intent

4. **Performance improvements**: No observable behavioral changes

**Breaking Function Changes** (major version):

1. **Removing or renaming input fields**: Breaks compositions using old field names

2. **Changing input field types**:
   ```yaml
   # v1.x.x
   spec:
     instanceClass: "db.t3.micro"  # string

   # v2.x.x (breaking)
   spec:
     instanceClass:                # object
       family: t3
       size: micro
   ```

3. **Changing resource generation logic incompatibly**: Alters managed resource structure (breaks existing XRs)

4. **Removing generated resources**: Causes resource deletion on upgrade

Breaking changes require new major version and new Composition name (e.g., `database-v1` → `database-v2`).

### Migration Between Function Versions

**Minor/Patch Version Migration** (automatic via channel progression):

```
v1.1.0 (stable) → v1.2.0 (dev) → v1.2.0 (stable)
```

XRs on stable channel automatically migrate from v1.1.0 to v1.2.0 when v1.2.0 is promoted to stable.

**Major Version Migration** (explicit opt-in):

```
DatabaseV1 (v1.x.x) → DatabaseV2 (v2.x.x)
```

**Migration Process**:

1. **Deploy v2 Function**: Install `database-v2-0-0` Function object
2. **Deploy v2 Composition**: Deploy `database-v2` Composition
3. **Test with Single XR**: Create test XR with `kind: DatabaseV2`
4. **Migrate Applications**: Change XR `kind` from `Database` to `DatabaseV2` in Release OCI images
5. **Grace Period**: Maintain v1 for 6 months minimum
6. **Deprecate v1**: Add deprecation labels to v1 Composition
7. **Remove v1**: Delete v1 Function and Composition after grace period

---

## Input/Output Contract Stability

### Contract Versioning

Function input schemas are versioned independently using Kubernetes-style API versioning.

**Input Schema Versioning**:

```go
// input/v1beta1/input.go
package v1beta1

// Input defines the configuration for the database function
// +kubebuilder:object:root=true
type Input struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec InputSpec `json:"spec"`
}

type InputSpec struct {
    // EngineDefaults specifies default configuration per database engine
    EngineDefaults map[string]EngineConfig `json:"engineDefaults,omitempty"`

    // BackupDefaults specifies default backup configuration (added in v1.1.0)
    // +optional
    BackupDefaults *BackupConfig `json:"backupDefaults,omitempty"`
}
```

**API Version Progression**:
- `v1alpha1`: Experimental, no stability guarantees
- `v1beta1`: API approaching stability, breaking changes possible with notice
- `v1`: Stable API, only non-breaking changes allowed within v1

### Backward Compatibility Rules

**Within Major Version** (e.g., all `database-v1-x-x` functions):

1. **Input schema changes**:
   - ✅ Add optional fields with defaults
   - ✅ Deprecate fields (continue accepting them)
   - ❌ Remove required fields
   - ❌ Change field types incompatibly

2. **Output changes**:
   - ✅ Add new resources
   - ✅ Add optional fields to resources
   - ❌ Remove resources
   - ❌ Change resource naming patterns

3. **Behavior changes**:
   - ✅ Bug fixes matching documented behavior
   - ✅ Performance improvements
   - ❌ Semantic changes to existing fields

**Across Major Versions** (e.g., `database-v1-x-x` → `database-v2-x-x`):

No compatibility required. Breaking changes allowed. Migration guide required.

### Schema Evolution

**Adding Optional Field** (non-breaking):

```go
// v1.0.0
type InputSpec struct {
    EngineDefaults map[string]EngineConfig `json:"engineDefaults,omitempty"`
}

// v1.1.0 (non-breaking addition)
type InputSpec struct {
    EngineDefaults map[string]EngineConfig `json:"engineDefaults,omitempty"`

    // BackupDefaults specifies default backup configuration
    // Added in v1.1.0
    // +optional
    BackupDefaults *BackupConfig `json:"backupDefaults,omitempty"`
}
```

Compositions using v1.0.0 schema continue working with v1.1.0 function (optional field defaults to nil).

**Deprecating Field** (non-breaking):

```go
// v1.2.0
type InputSpec struct {
    // EngineDefaults specifies default configuration per database engine
    // Deprecated: Use EngineConfiguration instead. Will be removed in v2.0.0.
    // +optional
    EngineDefaults map[string]EngineConfig `json:"engineDefaults,omitempty"`

    // EngineConfiguration is the replacement for EngineDefaults
    // Added in v1.2.0
    // +optional
    EngineConfiguration *EngineConfig `json:"engineConfiguration,omitempty"`
}
```

Function logic handles both fields during the deprecation period:

```go
func (f *Function) parseInput(req *fnv1.RunFunctionRequest) (*InputSpec, error) {
    input := &v1beta1.Input{}
    if err := request.GetInput(req, input); err != nil {
        return nil, err
    }

    spec := input.Spec

    // Handle deprecated field
    if spec.EngineDefaults != nil {
        f.log.Warning("EngineDefaults is deprecated, use EngineConfiguration instead")
        if spec.EngineConfiguration == nil {
            // Migrate old format to new
            spec.EngineConfiguration = convertLegacyDefaults(spec.EngineDefaults)
        }
    }

    return &spec, nil
}
```

**Removing Field** (breaking, requires major version):

```go
// v2.0.0 (breaking change)
type InputSpec struct {
    // EngineDefaults removed (was deprecated in v1.2.0)

    // EngineConfiguration is required in v2
    EngineConfiguration EngineConfig `json:"engineConfiguration"`
}
```

Compositions must migrate to new schema before upgrading to v2.

---

## What's Next

This document covered composition function implementation and versioning. To continue:

**Related Implementation Topics**:

- `02-environment-configuration.md` - How functions load and apply EnvironmentConfig
- `05-reference-resolution.md` - How functions implement reference resolution
- `03-composition-versioning.md` - Complete versioning strategy and compatibility rules

**Applying Function Knowledge**:

- `04-xrd-design-and-evolution.md` - What each XRD's composition function needs to generate
- `07-deployment-integration.md` - How functions execute during reconciliation

**Development Resources**:

- Crossplane Function SDK documentation
- Platform Repository CI/CD pipeline for function publishing

**Broader Context**:

- `01-overview.md` - How composition functions fit in the Crossplane model

---

**Document Status**: Draft (v1.0)

**Last Updated**: 2025-12-08
