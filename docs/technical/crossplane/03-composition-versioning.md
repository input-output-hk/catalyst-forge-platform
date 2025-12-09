# Composition Versioning

## Table of Contents

- [Introduction](#introduction)
- [Semantic Versioning Strategy](#semantic-versioning-strategy)
  - [Version Number Format](#version-number-format)
  - [Version Alignment Across Artifacts](#version-alignment-across-artifacts)
  - [Pre-Release Identifiers](#pre-release-identifiers)
- [Channel-Based Progression](#channel-based-progression)
  - [The Two-Channel Model](#the-two-channel-model)
  - [Channel Selection Mechanism](#channel-selection-mechanism)
  - [Channel Progression Flow](#channel-progression-flow)
- [Version Pinning and Overrides](#version-pinning-and-overrides)
  - [Version Configuration Structure](#version-configuration-structure)
  - [CMP Version Selector Injection](#cmp-version-selector-injection)
  - [Override Use Cases](#override-use-cases)
- [CompositionRevision Labeling Strategy](#compositionrevision-labeling-strategy)
  - [Label Application Rules](#label-application-rules)
  - [Revision Immutability](#revision-immutability)
  - [Selector Patterns](#selector-patterns)
- [Breaking vs Non-Breaking Changes](#breaking-vs-non-breaking-changes)
  - [Breaking Change Definition](#breaking-change-definition)
  - [Non-Breaking Change Definition](#non-breaking-change-definition)
  - [Examples from Platform XRDs](#examples-from-platform-xrds)
- [Multi-Version Support](#multi-version-support)
  - [Side-by-Side Execution](#side-by-side-execution)
  - [Function Object Versioning](#function-object-versioning)
  - [Independent Lifecycle Management](#independent-lifecycle-management)
- [Version Alignment](#version-alignment)
  - [Configuration Package Versioning](#configuration-package-versioning)
  - [Function Package Versioning](#function-package-versioning)
  - [Function Object Naming](#function-object-naming)

---

## Introduction

Compositions evolve over time: bug fixes improve reliability, new features expand capabilities, and changing requirements necessitate behavioral updates. This evolution creates a versioning challenge: how to deliver improvements to applications automatically while ensuring critical services maintain deterministic behavior during controlled upgrade windows.

Traditional versioning models force an all-or-nothing choice:
- **Automatic updates for all**: Risky—a composition bug affects every application simultaneously
- **Manual updates for all**: Operationally expensive—each application requires explicit version changes

Catalyst Forge's versioning strategy provides both automatic progression and surgical control through **channel-based selection with selective version pinning**:

- **Default behavior**: Applications automatically receive non-breaking improvements via channel progression (dev → stable)
- **Surgical control**: Critical applications can pin to specific versions, opting out of automatic updates
- **Breaking changes**: Require explicit migration by changing XR `kind` (e.g., `Database` → `DatabaseV2`)

This document specifies the complete versioning system: semantic versioning rules, channel mechanics, version pinning, CompositionRevision labeling, breaking vs non-breaking change definitions, deprecation policies, and migration paths. For broader context on Crossplane's role, see `01-overview.md`. For environment-specific configuration, see `02-environment-configuration.md`.

---

## When to Use Channels vs Version Pinning

Most environments should use **channel-based selection** to receive automatic updates. Reserve **version pinning** for specific operational scenarios.

### Decision Matrix

| Scenario | Recommended Approach | Rationale |
|----------|---------------------|-----------|
| **Normal production operations** | Channel (`stable`) | Receive automatic bug fixes, security patches, and tested improvements |
| **Development/testing environments** | Channel (`dev`) | Early access to new features; faster feedback cycle |
| **Staging/pre-production** | Channel (`stable`) | Mirror production behavior; validate stable releases before production sees them |
| **Critical service during incident** | Version pinning (temporary) | Freeze state during investigation; prevent unexpected changes |
| **Gradual rollout validation** | Version pinning (temporary) | Test new version with subset of instances before broad rollout |
| **Emergency rollback needed** | Version pinning | Revert to last-known-good version immediately |
| **Regression identified in channel** | Version pinning (temporary) | Pin affected environments while fix is prepared |
| **Long-term version freeze (rare)** | Version pinning + migration plan | Only for legacy systems; requires explicit deprecation timeline |

### Recommended Default: Channels

**Use channels by default** unless you have a specific operational reason to pin. Benefits:

- **Automatic improvements**: Bug fixes and performance enhancements deploy automatically
- **Security patches**: Critical updates flow through without manual intervention
- **Reduced operational burden**: No need to track and manually upgrade versions
- **Gradual rollout**: Platform team controls promotion from `dev` → `stable`

### When to Pin Versions

Version pinning is appropriate for **temporary** operational needs:

1. **Incident response**: Freeze environment state during active investigation
2. **Validation windows**: Test new stable release with canary instances before broad adoption
3. **Rollback scenarios**: Revert to previous version while fix is developed

**Important**: Version pins should have:
- **Defined duration**: "Pin for 48 hours during incident" or "Pin until Q1 2026 migration"
- **Removal plan**: Document when and how to return to channel-based selection
- **Approval process**: Platform team should approve long-term pins

### Configuration Examples

**Standard production environment** (channel-based):

```yaml
# version.yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-prod
spec:
  channel: stable         # Automatic updates from stable channel
  overrides: {}           # No version pins
```

**Emergency version pin** (temporary):

```yaml
# version.yaml (during incident)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-prod
spec:
  channel: stable
  overrides:
    Database: v1.2.0      # Pin Database to v1.2.0 during investigation
    # TODO: Remove pin after incident resolution (Ticket: PLAT-1234)
```

**Gradual rollout** (canary testing):

```yaml
# version.yaml (team-alpha-prod - canary environment)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-prod
spec:
  channel: stable
  overrides:
    App: v2.0.0           # Test v2.0.0 with canary traffic
    # TODO: Promote to all prod environments after 48hr validation
```

---

## Semantic Versioning Strategy

### Version Number Format

**Format**: `major.minor.patch[-prerelease]`

Catalyst Forge uses semantic versioning with platform-specific interpretation:

| Component | Meaning | Example | Impact |
|-----------|---------|---------|--------|
| **Major** | Breaking changes requiring new Composition name | `v1` → `v2` | Explicit opt-in required (change XR `kind`) |
| **Minor** | New features, non-breaking enhancements | `v1.0.0` → `v1.1.0` | Automatic via channel progression |
| **Patch** | Bug fixes with no observable behavioral changes | `v1.0.0` → `v1.0.1` | Automatic via channel progression |
| **Pre-release** | Channel identifier (`dev` for pre-release, omitted for stable) | `v1.0.0-dev` | Controls channel assignment |

**Semantic Interpretation**:

- **Major version change**: Indicates breaking changes that alter XRD schema, remove fields, change field semantics, or modify resource generation incompatibly. Major version changes require a new Composition name (e.g., `database-v1` → `database-v2`).
- **Minor version change**: Adds optional fields to XRD schemas, expands enum values, adds new resources to compositions, or introduces new features without breaking existing configurations.
- **Patch version change**: Fixes bugs that correct behavior to match documented intent, improves performance with no observable behavioral changes, or updates dependencies without altering functionality.

### Version Alignment Across Artifacts

All artifacts for a given Composition version share the same semantic version to simplify compatibility reasoning:

**Three Aligned Artifacts**:

1. **Configuration Package**: Contains XRD and Composition definitions
2. **Function Package**: Container image containing function code
3. **Function Object**: Kubernetes resource referencing the function package

**Example Alignment for Database v1.2.0-dev**:

```yaml
# 1. Configuration Package (published to ECR)
# Tag: database-v1:v1.2.0-dev

# 2. Function Package (published to ECR)
# Image URI: <account-id>.dkr.ecr.us-west-2.amazonaws.com/crossplane-functions/database-v1:v1.2.0-dev

# 3. Function Object (deployed to cluster)
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: database-v1-1-2-0-dev  # Encoded version for uniqueness
spec:
  package: <account-id>.dkr.ecr.us-west-2.amazonaws.com/crossplane-functions/database-v1:v1.2.0-dev
```

This alignment ensures Compositions always reference compatible Functions, eliminating version skew.

### Pre-Release Identifiers

Pre-release identifiers control channel assignment:

- **Dev channel**: Versions tagged with `-dev` suffix (e.g., `v1.2.0-dev`)
- **Stable channel**: Versions without pre-release identifier (e.g., `v1.2.0`)

**Semantic Ordering**: Pre-release versions sort before their stable counterparts in semantic version ordering: `v1.2.0-dev < v1.2.0`.

**Promotion Flow**:

```
v1.2.0-dev (dev channel)
  → Testing and validation
  → Release as v1.2.0 (stable channel)
```

Both versions may coexist temporarily during rollout, enabling gradual migration from dev to stable.

---

## Channel-Based Progression

### The Two-Channel Model

Channels represent rollout stages for composition versions:

| Channel | Purpose | Audience | Risk Profile |
|---------|---------|----------|--------------|
| **dev** | Pre-release versions for validation | Early adopters, testing environments | Higher risk, early access to features |
| **stable** | Production-ready versions | Production workloads | Lower risk, validated in dev channel |

**Key Design Points**:

- **Environment independence**: Channels are not tied to environment tiers. Production environments can use dev channel for specific applications to test new versions.
- **Gradual rollout**: New versions release to dev channel first, allowing validation before promoting to stable.
- **Channel isolation**: Dev channel changes don't affect stable channel applications automatically.

### Channel Selection Mechanism

Applications select composition versions through channel-based labels rather than explicit version numbers. The Custom Management Plugin (CMP) injects channel selectors during deployment based on environment configuration.

**Environment Version Configuration** (`/k8s/<cluster>/<environment>/version.yaml`):

```yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-prod
spec:
  channel: stable              # Default channel for this environment
  overrides: {}                # Version pinning (optional)
```

**XR Processing by CMP**:

1. CMP extracts XR from Release OCI image (XR has no channel selector initially)
2. CMP reads environment's `version.yaml` to determine default channel
3. CMP injects `compositionRevisionSelector` with channel label
4. Argo CD applies XR to cluster
5. Crossplane selects CompositionRevision matching the channel label

**Example XR Transformation**:

```yaml
# XR in Release OCI (no selector)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
spec:
  engine: postgres
  version: "15"

# ↓ CMP injects selector based on environment's version.yaml

# XR applied to cluster (with selector)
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
        channel: stable          # Injected by CMP
    compositionUpdatePolicy: Automatic
```

With `compositionUpdatePolicy: Automatic` and a `compositionRevisionSelector` that matches `channel: stable`, Crossplane keeps the XR bound to the latest `CompositionRevision` whose labels satisfy that selector.

### Channel Progression Flow

**Version Release and Promotion**:

The platform release process for a new composition version typically includes:

- Developing and testing changes in the Platform Repository, then building and publishing aligned configuration and function artifacts for the new version (for example, `database-v1:v1.2.0-dev`).
- Deploying the new version to the `dev` channel by labeling the corresponding CompositionRevision (for example, `channel: dev, release: v1.2.0-dev`) so dev-channel XRs automatically update and validate the change.
- Promoting the validated version to the `stable` channel by publishing the stable tag (for example, `v1.2.0`) and labeling the corresponding CompositionRevision (for example, `channel: stable, release: v1.2.0`) so stable-channel XRs reconcile to the new revision.

**Automatic Tracking**:

XRs configured with `compositionUpdatePolicy: Automatic` automatically track the latest revision matching their channel selector. When a new stable version is published, all stable-channel XRs reconcile to the new revision without manual intervention.

---

## Version Pinning and Overrides

### Version Configuration Structure

Version overrides provide surgical control for critical applications or incident response. Operators can pin specific compositions to exact versions, bypassing channel-based selection.

**Version.yaml with Overrides**:

```yaml
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: VersionConfig
metadata:
  name: team-alpha-prod
spec:
  channel: stable              # Default channel for all XRs
  overrides:
    DatabaseV1: v1.0.0         # Pin Database XRs to v1.0.0 (override channel)
    NetworkV1: v1.2.1          # Pin Network XRs to v1.2.1 (override channel)
    # Other XRs use default 'stable' channel
```

### CMP Version Selector Injection

CMP processes overrides during XR extraction:

**Override Processing Logic**:

```
For each XR extracted from Release OCI:
  1. Determine composition family (e.g., DatabaseV1, NetworkV1)
  2. Check environment's version.yaml for override
  3. If override exists:
     - Inject matchLabels: {release: <pinned-version>}
  4. If no override exists:
     - Inject matchLabels: {channel: <env-default-channel>}
  5. Set compositionUpdatePolicy: Automatic
```

**Example Override Application**:

```yaml
# Environment version.yaml has: DatabaseV1: v1.0.0

# XR in Release OCI
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db

# ↓ CMP applies override

# XR applied to cluster
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
spec:
  crossplane:
    compositionRevisionSelector:
      matchLabels:
        release: v1.0.0          # Pinned to exact version (not channel)
    compositionUpdatePolicy: Automatic
```

The XR now binds to the specific CompositionRevision labeled `release: v1.0.0`, ignoring newer stable channel releases.

### Override Use Cases

**Emergency Rollback**:

```yaml
# Incident: v1.3.0 introduced regression in production
# Response: Pin to known-good v1.2.1

spec:
  channel: stable
  overrides:
    DatabaseV1: v1.2.1        # Rollback all Database XRs to v1.2.1
```

All Database XRs in the environment immediately reconcile to v1.2.1 on next sync.

**Gradual Rollout**:

```yaml
# Gradually roll out v1.3.0 in production
# Most apps stay on stable channel (v1.2.1)
# Critical app pins to new version for validation

spec:
  channel: stable              # Default: v1.2.1
  overrides:
    DatabaseV1: v1.3.0         # Early test of v1.3.0 for specific database XRs
```

Create one XR instance to test v1.3.0, while others remain on stable v1.2.1.

**Override Removal**:

Overrides are temporary by design. When the override entry is removed from `version.yaml`, the XR returns to tracking the environment's default channel on next reconciliation.

---

## CompositionRevision Labeling Strategy

### Label Application Rules

Every Composition change creates an immutable CompositionRevision. The Platform Repository CI/CD pipeline automatically applies labels based on version metadata during publication.

**Required Labels**:

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: database-v1
  labels:
    # Channel and release labels are platform conventions used by selectors;
    # Crossplane treats them as opaque key/value metadata.
    channel: dev               # OR 'stable' (based on version)
    release: v1.2.0-dev        # Exact semantic version
```

**Label Derivation**:

| Version String | Channel Label | Release Label |
|----------------|---------------|---------------|
| `v1.2.0-dev` | `channel: dev` | `release: v1.2.0-dev` |
| `v1.2.0` | `channel: stable` | `release: v1.2.0` |
| `v2.0.0-dev` | `channel: dev` | `release: v2.0.0-dev` |
| `v2.0.0` | `channel: stable` | `release: v2.0.0` |


### Revision Immutability

CompositionRevisions are immutable once created. Crossplane creates a new CompositionRevision whenever:

- A Composition is created
- A Composition is updated (spec, labels, or annotations change)

**Immutability Guarantees**:

- Revisions never change after creation
- XRs bound to a specific revision always receive identical resource generation
- Version pinning provides deterministic behavior (same revision = same resources)

**Revision Lifecycle**:

```
Composition Update
  → Crossplane creates new CompositionRevision
  → New revision labeled with channel and release
  → XRs with channel selector automatically migrate to new revision
  → XRs with release selector remain on pinned revision
  → Old revision remains available for pinned XRs
```

### Selector Patterns

**Channel-Based Selection** (default):

```yaml
spec:
  crossplane:
    compositionRevisionSelector:
      matchLabels:
        channel: stable
    compositionUpdatePolicy: Automatic
```

Selects the latest CompositionRevision labeled `channel: stable`. Automatically updates when new stable versions are published.

**Version Pinning** (override):

```yaml
spec:
  crossplane:
    compositionRevisionSelector:
      matchLabels:
        release: v1.2.1
    compositionUpdatePolicy: Automatic
```

Selects the specific CompositionRevision labeled `release: v1.2.1`. Ignores newer releases until override is removed.

**Multiple Label Selection** (advanced):

```yaml
spec:
  crossplane:
    compositionRevisionSelector:
      matchLabels:
        channel: stable
        feature: ipv6-support     # Custom label for feature flags
    compositionUpdatePolicy: Automatic
```

Selects revisions matching all labels. Useful for feature flagging or canary deployments.

---

## Breaking vs Non-Breaking Changes

### Breaking Change Definition

Breaking changes alter existing behavior in ways that could cause applications to fail or behave unexpectedly. They require a new major version and thus a new Composition name.

**Breaking Changes Require Major Version Bump**:

1. **XRD Schema Changes**:
   - Removing required fields
   - Renaming fields
   - Changing field types incompatibly (e.g., string → object)
   - Removing enum values
   - Making optional fields required

2. **Behavioral Changes**:
   - Altering the meaning of existing field values
   - Changing resource naming patterns (breaks references)
   - Modifying resource generation logic incompatibly
   - Removing generated resources

3. **Composition Changes**:
   - Removing resources from composition output
   - Changing resource ownership (ownerReferences)
   - Altering connection secret structure (breaks dependent applications)

**Major Version Strategy**:

Breaking changes produce a new Composition with a new name:
- `DatabaseV1` → `DatabaseV2`
- `NetworkV1` → `NetworkV2`

This prevents accidental upgrades—applications must explicitly change their XR `kind` to opt in.

### Non-Breaking Change Definition

Non-breaking changes add capabilities or fix bugs without altering existing behavior. They can be released as minor or patch versions within the same major version.

**Non-Breaking Changes (Minor/Patch Version)**:

1. **XRD Schema Additions**:
   - Adding optional fields
   - Expanding enum values (adding new allowed values)
   - Relaxing validation (accepting previously rejected valid inputs)

2. **Bug Fixes**:
   - Correcting behavior to match documented intent
   - Fixing resource generation errors
   - Resolving edge case failures

3. **Performance Improvements**:
   - Optimizing reconciliation logic with no observable changes
   - Reducing resource consumption

4. **Composition Enhancements**:
   - Adding new optional resources
   - Enhancing validation (only rejecting invalid configurations)
   - Improving error messages

### Examples from Platform XRDs

**App XRD - Breaking Change Scenario**:

```yaml
# v1.x.x schema
spec:
  replicas: 3                  # Integer field

# ↓ Breaking change in v2.0.0

# v2.x.x schema
spec:
  replicas:                    # Changed to object
    min: 1
    max: 10
    desired: 3
```

**Impact**: Existing XRs with `replicas: 3` fail validation. Requires migration to `replicas: {desired: 3}`.

**Resolution**: Release as `AppV2` (new Composition name). Applications migrate by changing `kind: App` to `kind: AppV2`.

---

**Network XRD - Non-Breaking Change Scenario**:

```yaml
# v1.0.0 schema
spec:
  ingress:
    enabled: true

# ↓ Non-breaking addition in v1.1.0

# v1.1.0 schema
spec:
  ingress:
    enabled: true
    timeoutSeconds: 30         # New optional field with default
```

**Impact**: Existing XRs continue working without modification. New XRs can specify `timeoutSeconds` if needed.

**Resolution**: Release as minor version v1.1.0 in dev channel, promote to stable after validation.

---

**Database XRD - Non-Breaking Enum Expansion**:

```yaml
# v1.1.0 schema
spec:
  performanceTier:
    enum: ["standard", "high"]

# ↓ Non-breaking expansion in v1.2.0

# v1.2.0 schema
spec:
  performanceTier:
    enum: ["standard", "high", "ultra"]  # Added "ultra"
```

**Impact**: Existing databases with "standard" or "high" continue working. New databases can use "ultra".

**Resolution**: Release as minor version v1.2.0.

---

**Database XRD - Breaking Field Removal**:

```yaml
# v1.x.x schema
spec:
  backupFormat: "legacy"       # Deprecated field

# ↓ Breaking removal in v2.0.0

# v2.x.x schema
spec:
  # backupFormat field removed
  backupPolicy:                # Replaced with new field
    retention: "30d"
```

**Impact**: Existing XRs referencing `backupFormat` fail validation.

**Resolution**: Release as `DatabaseV2`. Provide migration guide. Maintain `DatabaseV1` for 6-month grace period.

---

## Multi-Version Support

### Side-by-Side Execution

The platform supports multiple major versions of the same XRD family running simultaneously in the same cluster.

**Coexistence Model**:

- `DatabaseV1` and `DatabaseV2` Compositions both installed and active
- Function objects with versioned names prevent naming conflicts
- XRs explicitly choose major version via `kind` field
- Each major version progresses through channels independently

**Example Simultaneous Deployment**:

```yaml
# Legacy application using DatabaseV1
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: legacy-orders-db
spec:
  engine: postgres
  version: "14"
  compositionRevisionSelector:
    matchLabels:
      channel: stable          # Tracks DatabaseV1 stable channel

---

# Modern application using DatabaseV2
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: DatabaseV2
metadata:
  name: new-analytics-db
spec:
  engine: postgres
  version: "15"
  performanceProfile: ultra    # New field in v2
  compositionRevisionSelector:
    matchLabels:
      channel: stable          # Tracks DatabaseV2 stable channel
```

Both XRs reconcile concurrently without interference.

### Function Object Versioning

Function objects use encoded version names for side-by-side execution of multiple function versions.

**Naming Convention**:

```
<composition-family>-<major>-<minor>-<patch>[-<prerelease>]
```

**Examples**:

| Version | Function Object Name |
|---------|---------------------|
| `v1.1.0-dev` | `database-v1-1-0-dev` |
| `v1.1.0` | `database-v1-1-0` |
| `v1.2.0` | `database-v1-2-0` |
| `v2.0.0` | `database-v2-0-0` |

**Function Object Definition**:

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: database-v1-2-0
spec:
  package: <account-id>.dkr.ecr.us-west-2.amazonaws.com/crossplane-functions/database-v1:v1.2.0
```

**Side-by-Side Execution**:

```yaml
# Multiple function versions active simultaneously
$ kubectl get functions
NAME                 INSTALLED   HEALTHY
database-v1-1-0      True        True
database-v1-2-0      True        True
database-v2-0-0      True        True
```

Compositions reference function versions explicitly:

```yaml
# DatabaseV1 Composition (v1.2.0)
spec:
  pipeline:
    - step: render-resources
      functionRef:
        name: database-v1-2-0

# DatabaseV2 Composition (v2.0.0)
spec:
  pipeline:
    - step: render-resources
      functionRef:
        name: database-v2-0-0
```

### Independent Lifecycle Management

Each major version has an independent lifecycle:

**Independent Channel Progression**:

```
DatabaseV1:
  dev channel: v1.5.0-dev
  stable channel: v1.4.0

DatabaseV2:
  dev channel: v2.1.0-dev
  stable channel: v2.0.0
```

Version progression in `DatabaseV2` doesn't affect `DatabaseV1` users.

**Independent Deprecation**:

```
DatabaseV1: Deprecated 2025-06-01, removal 2025-12-01
DatabaseV2: Active, no deprecation
DatabaseV3: Development, not yet released
```

Teams using `DatabaseV1` have a clear migration timeline without affecting `DatabaseV2` stability.

---

## Version Alignment

### Configuration Package Versioning

Configuration Packages contain XRD and Composition definitions. They are versioned semantically and published to ECR.

**Package Structure**:

```
database-v1/
├── xrd.yaml                   # Database XRD definition
├── composition.yaml           # database-v1 Composition
└── crossplane.yaml            # Package metadata
```

**Package Metadata**:

```yaml
# crossplane.yaml
apiVersion: meta.pkg.crossplane.io/v1
kind: Configuration
metadata:
  name: database-v1
  annotations:
    version: v1.2.0            # Semantic version
spec:
  crossplane:
    version: ">=v1.14.0"       # Minimum Crossplane version
  dependsOn:
    - provider: xpkg.upbound.io/upbound/provider-aws-rds
      version: ">=v1.0.0"      # Provider dependency
```

### Function Package Versioning

Function Packages are container images containing composition function code. They share the same semantic version as Configuration Packages.

**Function Package Structure** (published to ECR):

```
crossplane-functions/database-v1:v1.2.0
├── /function                  # Function binary
└── /package.yaml              # Function metadata
```

**Package Metadata**:

```yaml
# package.yaml
apiVersion: meta.pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-database-v1
  annotations:
    # Platform-specific semantic version annotation; Crossplane itself
    # uses the image tag/package version for package identity.
    version: v1.2.0            # Matches Configuration Package version
```

### Function Object Naming

Function objects use encoded semantic versions in their names for side-by-side execution.

**Naming Pattern**:

```
<composition-family>-<encoded-version>
```

**Encoding Rules**:

- Replace `.` with `-` in version numbers
- Preserve pre-release identifier

**Examples**:

| Semantic Version | Function Object Name |
|------------------|---------------------|
| `v1.2.0` | `database-v1-2-0` |
| `v1.2.0-dev` | `database-v1-2-0-dev` |
| `v2.0.0` | `database-v2-0-0` |

**Function Object Definition**:

```yaml
apiVersion: pkg.crossplane.io/v1beta1
kind: Function
metadata:
  name: database-v1-2-0
spec:
  package: <account-id>.dkr.ecr.us-west-2.amazonaws.com/crossplane-functions/database-v1:v1.2.0
  # Package URI uses semantic version
```

---

## What's Next

This document covered composition versioning strategy, channels, and version alignment. To continue:

**Applying Versioning in Practice**:

- `07-deployment-integration.md` - How CMP injects version selectors and how channel selection works during deployment
- `02-environment-configuration.md` - How version.yaml relates to EnvironmentConfig

**Composition Implementation**:

- `06-composition-functions.md` - How to version composition functions and maintain compatibility
- `04-xrd-design-and-evolution.md` - XRD evolution and breaking vs non-breaking changes

**Understanding Compositions**:

- `01-overview.md` - High-level explanation of Compositions and their role in Crossplane

**Architecture Context**:

- `architecture/06-runtime-view.md` - How composition updates propagate through the system

---

**Document Status**: Draft (v1.0)

**Last Updated**: 2025-12-08
