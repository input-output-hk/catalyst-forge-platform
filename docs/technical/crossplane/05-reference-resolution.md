# Reference Resolution

## Table of Contents

- [Introduction](#introduction)
- [Reference Types](#reference-types)
  - [Output References](#output-references)
  - [Connection References](#connection-references)
  - [Secret References](#secret-references)
  - [Config References](#config-references)
- [Namespace Scoping](#namespace-scoping)
  - [Environment Boundary Model](#environment-boundary-model)
  - [Security Model](#security-model)
- [Reference Syntax](#reference-syntax)
  - [Syntax Structure](#syntax-structure)
  - [Parsing Rules](#parsing-rules)
- [Resolution Mechanism](#resolution-mechanism)
  - [Resolution Timing](#resolution-timing)
  - [Resolution Algorithm](#resolution-algorithm)
  - [Dependency Ordering](#dependency-ordering)
- [Type Safety and Intent](#type-safety-and-intent)
  - [Type Guarantees](#type-guarantees)
  - [Intent Clarity](#intent-clarity)
  - [Public vs Private Data](#public-vs-private-data)
- [Implementation in Composition Functions](#implementation-in-composition-functions)
  - [Reference Detection](#reference-detection)
  - [Value Injection](#value-injection)
  - [Reference Resolution Flow](#reference-resolution-flow)
- [Error Handling](#error-handling)
  - [Missing References](#missing-references)
  - [Missing Keys](#missing-keys)
  - [Type Mismatches](#type-mismatches)
- [Circular Dependencies](#circular-dependencies)
  - [Detection](#detection)
  - [Prevention](#prevention)
- [Examples](#examples)
  - [Database Connection Pattern](#database-connection-pattern)
  - [Service Discovery Pattern](#service-discovery-pattern)
  - [Multi-Tier Application](#multi-tier-application)
- [Best Practices](#best-practices)
- [What's Next](#whats-next)

---

## Introduction

Reference resolution enables XRs to declaratively depend on values from other XRs within the same environment. This creates a dependency graph where applications can reference database endpoints, service URLs, connection credentials, and configuration values without hardcoding environment-specific details.

**Problem**: Applications need runtime configuration (database endpoints, service URLs, credentials) that is unknown at build time and varies across environments.

**Solution**: XRs publish values via `status` fields and connection details. Other XRs reference these published values using a structured syntax that composition functions resolve during reconciliation.

**Reference Flow**:

```
Build Time (CI Pipeline)
→ XRs packaged with reference syntax (e.g., "outputs/database/endpoint")

Deployment Time (Crossplane Reconciliation)
→ Composition function detects reference syntax
→ Queries referenced XR in same namespace
→ Resolves value from XR status or connection secret
→ Injects resolved value into managed resource
```

This document specifies the four reference types, namespace scoping rules, resolution mechanism, error handling, and best practices. See `02-environment-configuration.md` for environment-specific configuration and `04-xrd-design-and-evolution.md` for XRD output patterns.

> **Implementation Note**: The reference syntax (`outputs/...`, `connections/...`, `secrets/...`, `configs/...`) and all resolution behavior described in this document are implemented by Catalyst Forge composition functions on top of Crossplane. Crossplane core is unaware of this syntax; it simply reconciles XRs, runs our functions, and persists their status and connection details.

## Prerequisites

This document assumes familiarity with:

- **Crossplane fundamentals** (`01-overview.md`) - XRDs, Compositions, and status fields
- **XRD catalog** (`04-xrd-design-and-evolution.md`) - What outputs each XRD publishes
- **EnvironmentConfig system** (`02-environment-configuration.md`) - Complements references for configuration values

References enable **cross-resource dependencies** (App → Database), while EnvironmentConfig provides **environment-specific configuration** (production vs development settings). Both work together in the platform.

---

## Reference Types

The platform supports four reference types, each with distinct semantics for security, type safety, and intent clarity.

### Output References

**Syntax**: `outputs/<xr-name>/<key>`

**Purpose**: Reference public values published in an XR's `status` fields.

**Resolution**: Returns the literal value from `status.<key>` of the referenced XR.

**Security**: Values are public (safe to log, expose in status). No secrets.

**Use Cases**:
- Service URLs for internal communication
- API endpoints
- Port numbers
- Public configuration values
- Database names (non-sensitive)

**Example**:

```yaml
# Database XR publishes outputs in status
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
  namespace: team-alpha-prod
status:
  endpoint: "orders-db.abc123.us-west-2.rds.amazonaws.com"
  port: 5432
  databaseName: "ordersdb"
  phase: "Available"

---
# App XR references database outputs
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
  namespace: team-alpha-prod
spec:
  image: "myapp/api:v1.2.3"
  env:
  - name: DB_HOST
    value: "outputs/orders-db/endpoint"  # Resolved to literal value
  - name: DB_PORT
    value: "outputs/orders-db/port"      # Resolved to "5432"
```

**Resolution Behavior**:
- Composition function reads `Database` XR named `orders-db` from namespace `team-alpha-prod`
- Extracts `status.endpoint` and `status.port` values
- Injects literal values into the App's Deployment environment variables
- If Database XR is not ready, App reconciliation is requeued until values are available

### Connection References

**Syntax**: `connections/<xr-name>/<key>`

**Purpose**: Reference sensitive connection details from an XR's connection secret.

**Resolution**: Returns a `secretKeyRef` pointing to the Crossplane-created connection secret (`<xr-name>-connection`).

**Security**: Values are private (credentials, connection strings). Never inlined as literals.

**Use Cases**:
- Database usernames and passwords
- API keys
- OAuth client secrets
- Connection strings with embedded credentials

**Example**:

```yaml
# Database XR publishes connection details
# Crossplane creates Secret: orders-db-connection
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
  namespace: team-alpha-prod
# Connection details published by composition function:
# - username: "admin"
# - password: "<generated>"
# - endpoint: "orders-db.abc123.us-west-2.rds.amazonaws.com"

---
# App XR references connection details
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
  namespace: team-alpha-prod
spec:
  image: "myapp/api:v1.2.3"
  env:
  - name: DB_USERNAME
    value: "connections/orders-db/username"  # Reference syntax
  - name: DB_PASSWORD
    value: "connections/orders-db/password"
```

**Resolution Behavior**:
- Composition function recognizes the `connections/...` reference syntax
- Looks up the connection secret for `orders-db` XR (`orders-db-connection`)
- Translates the reference into a `secretKeyRef` in the generated Deployment:
  ```yaml
  env:
  - name: DB_USERNAME
    valueFrom:
      secretKeyRef:
        name: orders-db-connection
        key: username
  ```
- Credential values are never inlined - they remain as secret references
- Kubernetes resolves the secret reference at pod runtime (not composition time)
- Secret values never appear in XR status or managed resource specs

### Secret References

**Syntax**: `secrets/<xr-name>/<secret-name>/[key]`

**Purpose**: Reference secrets managed by the Secret XRD (synchronized from external secret stores).

**Resolution**: Returns a `secretKeyRef` pointing to the Kubernetes Secret created by the Secret XR.

**Security**: Values are private. Never inlined.

**Use Cases**:
- Application API keys synchronized from AWS Secrets Manager
- OAuth tokens
- Third-party service credentials
- Encryption keys

**Example**:

```yaml
# Secret XR synchronizes external secrets
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Secret
metadata:
  name: api-credentials
  namespace: team-alpha-prod
spec:
  secretStore: aws-secrets-manager
  secrets:
  - name: stripe-api-key
    remoteRef:
      key: team-alpha/prod/stripe-api-key
# Creates Kubernetes Secret: api-credentials-stripe-api-key

---
# App XR references the secret
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: payment-service
  namespace: team-alpha-prod
spec:
  image: "myapp/payment:v1.0.0"
  env:
  - name: STRIPE_API_KEY
    value: "secrets/api-credentials/stripe-api-key/value"  # Reference syntax
```

**Resolution Behavior**:
- Composition function queries Secret XR named `api-credentials` in namespace `team-alpha-prod`
- Determines the Kubernetes Secret name created for `stripe-api-key` (e.g., `api-credentials-stripe-api-key`)
- Translates the reference into a `secretKeyRef` in the generated Deployment:
  ```yaml
  env:
  - name: STRIPE_API_KEY
    valueFrom:
      secretKeyRef:
        name: api-credentials-stripe-api-key
        key: value
  ```
- If the key is omitted (`secrets/api-credentials/stripe-api-key`), defaults to key `value`

### Config References

**Syntax**: `configs/<xr-name>/<config-name>/[key]`

**Purpose**: Reference ConfigMaps managed by the Config XRD.

**Resolution**: Returns a `configMapKeyRef` pointing to the Kubernetes ConfigMap created by the Config XR.

**Security**: Values are public (non-sensitive configuration).

**Use Cases**:
- Feature flags
- Application configuration files
- Non-sensitive environment-specific settings
- Shared configuration across multiple applications

**Example**:

```yaml
# Config XR creates ConfigMaps
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Config
metadata:
  name: app-config
  namespace: team-alpha-prod
spec:
  configs:
  - name: feature-flags
    data:
      ENABLE_NEW_CHECKOUT: "true"
      ENABLE_BETA_FEATURES: "false"
# Creates Kubernetes ConfigMap: app-config-feature-flags

---
# App XR references the ConfigMap
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: web-service
  namespace: team-alpha-prod
spec:
  image: "myapp/web:v2.0.0"
  env:
  - name: ENABLE_NEW_CHECKOUT
    value: "configs/app-config/feature-flags/ENABLE_NEW_CHECKOUT"  # Reference syntax
```

**Resolution Behavior**:
- Composition function queries Config XR named `app-config` in namespace `team-alpha-prod`
- Determines the ConfigMap name created for `feature-flags` (e.g., `app-config-feature-flags`)
- Translates the reference into a `configMapKeyRef` in the generated Deployment:
  ```yaml
  env:
  - name: ENABLE_NEW_CHECKOUT
    valueFrom:
      configMapKeyRef:
        name: app-config-feature-flags
        key: ENABLE_NEW_CHECKOUT
  ```
- If the key is omitted (`configs/app-config/feature-flags`), the entire ConfigMap is mounted as a volume (implementation-specific)

---

## Namespace Scoping

### Environment Boundary Model

All references are scoped to the **same namespace as the referencing XR**. Namespace is the environment boundary in Catalyst Forge, and this rule is enforced by our composition functions.

**Key Architectural Decision**:

Cross-namespace references are **not supported by platform policy**. All applications and resources for a given environment exist in a single namespace, and our composition functions refuse to resolve any reference that targets a different namespace, even though Crossplane and Kubernetes could technically allow this if RBAC permitted it.

**Rationale**:
- Namespace = environment boundary (all resources for `team-alpha-prod` live in the `team-alpha-prod` namespace)
- Simplifies security model (no cross-namespace RBAC concerns)
- Reduces complexity (no namespace inference or fallback logic)
- Aligns with Kubernetes' namespace isolation guarantees

**Example**:

```yaml
# Valid: Same-namespace reference
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
  namespace: team-alpha-prod  # References must be in team-alpha-prod
spec:
  env:
  - name: DB_HOST
    value: "outputs/orders-db/endpoint"  # Resolves from team-alpha-prod namespace

---
# Invalid: Cross-namespace reference (NOT SUPPORTED)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
  namespace: team-alpha-dev
spec:
  env:
  - name: SHARED_DB_HOST
    value: "team-alpha-prod::outputs/shared-db/endpoint"  # ❌ NOT SUPPORTED
```

### Security Model

**Namespace Isolation**:
- References are *intentionally* resolved only within the XR's namespace; our composition functions validate that all references point to resources in the same namespace and error otherwise.
- Kubernetes RBAC still applies to function pods. Platform operators should grant function ServiceAccounts only the minimum permissions needed (typically read access to XRs and Secrets in environment namespaces).
- Namespace isolation, combined with these RBAC restrictions and function-level validation, provides the effective security boundary.

**Public vs Private Data Separation**:
- `outputs/` references return literal values (public data model)
- `connections/`, `secrets/`, `configs/` return Kubernetes references (private data model)
- Kubernetes enforces secret/ConfigMap access via pod service accounts at runtime

**Implications**:
- Applications cannot reference resources from other environments
- Shared infrastructure (e.g., platform-wide databases) must be deployed per-environment
- Environment isolation is guaranteed by Kubernetes namespace boundaries

---

## Reference Syntax

### Syntax Structure

All references follow a structured path format:

```
<type>/<xr-name>/<resource-path>
```

**Components**:
- `<type>`: Reference type (`outputs`, `connections`, `secrets`, `configs`)
- `<xr-name>`: Name of the XR being referenced (must exist in same namespace)
- `<resource-path>`: Type-specific path to the value

**Type-Specific Paths**:

| Type | Path Structure | Example |
|------|----------------|---------|
| `outputs/` | `<xr-name>/<key>` | `outputs/database/endpoint` |
| `connections/` | `<xr-name>/<key>` | `connections/database/password` |
| `secrets/` | `<xr-name>/<secret-name>/[key]` | `secrets/api-creds/stripe-key` |
| `configs/` | `<xr-name>/<config-name>/[key]` | `configs/app-config/settings/db-pool-size` |

### Parsing Rules

Composition functions detect and parse references using the following algorithm:

**1. Detection**:
- Check if value string starts with a known prefix: `outputs/`, `connections/`, `secrets/`, `configs/`
- Non-string values are never treated as references
- Empty strings are not references

**2. Prefix Matching**:
- Match the longest prefix (handles cases like `outputs/my-app` vs `output/my-app`)
- Unknown prefixes are treated as literal values (forward compatibility)

**3. Path Extraction**:
- Split the reference on `/` delimiter
- Validate component count based on type:
  - `outputs/` and `connections/`: exactly 3 components (`type`, `xr-name`, `key`)
  - `secrets/` and `configs/`: 3 or 4 components (optional `key`)

**4. Validation**:
- XR name must be a valid Kubernetes name (lowercase alphanumeric, `-`, max 253 chars)
- Key names must be valid Kubernetes key names (alphanumeric, `.`, `-`, `_`)
- Secret/Config names follow same rules as XR names

**Example Parsing**:

```
Input: "outputs/orders-db/endpoint"
→ Type: "outputs"
→ XR Name: "orders-db"
→ Key: "endpoint"

Input: "secrets/api-credentials/stripe-key/token"
→ Type: "secrets"
→ XR Name: "api-credentials"
→ Secret Name: "stripe-key"
→ Key: "token"

Input: "https://example.com/api"
→ Not a reference (no matching prefix)
→ Treated as literal value
```

---

## Resolution Mechanism

### Resolution Timing

References are resolved during **Crossplane reconciliation**, not at build time.

**Reconciliation Triggers**:
- XR created/updated
- Referenced XR status changes
- Periodic reconciliation (typically every 1-10 minutes)

**Resolution Order**:

```
1. XR Observation
   └─> Crossplane reads XR from cluster

2. EnvironmentConfig Loading
   └─> Composition function loads environment configuration

3. Reference Detection
   └─> Scan XR spec fields for reference syntax

4. Reference Resolution
   └─> Query referenced XRs and extract values

5. Value Merging
   └─> Apply precedence chain (Composition → Cluster → Environment → XR → Overrides)

6. Resource Generation
   └─> Create/update managed resources with resolved values

7. Status Update
   └─> Write XR status conditions
```

### Dependency Ordering

**Implicit Dependencies**:
- XRs that reference other XRs have implicit dependencies
- Referenced XR must exist and be ready before dependent XR can reconcile

**Reconciliation Queueing**:

When a reference cannot be resolved:
1. Composition function returns an error
2. Crossplane marks the XR with a condition: `Ready: False, Reason: DependencyNotReady`
3. Reconciliation is requeued (typically after 30-60 seconds)
4. When the referenced XR becomes ready, Crossplane re-reconciles the dependent XR

**Example Flow**:

```
Time 0s: App XR created (references Database XR)
Time 0s: Database XR does not exist yet
Time 0s: App reconciliation fails with "DependencyNotReady"

Time 30s: Database XR created
Time 30s: Database composition provisions RDS instance (5-10 minutes)

Time 600s: Database XR status updated with endpoint
Time 600s: Crossplane re-reconciles App XR
Time 600s: App composition resolves database endpoint successfully
Time 600s: App Deployment created with resolved values
```

**Watch-Based Re-reconciliation**:

Crossplane re-reconciles composite resources when they or their composed resources change. Combined with our reference resolution logic, this effectively means:
- When the Database XR status is updated, the App XR is re-reconciled and its references are re-resolved.
- When the connection Secret is updated, the App XR is re-reconciled and its references are re-resolved.
- When a referenced ConfigMap is updated, the App XR is re-reconciled (though pods may not restart automatically without additional rollout logic).

---

## Type Safety and Intent

### Type Guarantees

Each reference type provides known return type guarantees:

| Reference Type | Returns | Kubernetes Type |
|----------------|---------|-----------------|
| `outputs/` | Literal value (string, number, object) | N/A (inlined) |
| `connections/` | `secretKeyRef` | Secret reference |
| `secrets/` | `secretKeyRef` | Secret reference |
| `configs/` | `configMapKeyRef` | ConfigMap reference |

**Composition Function Type Checking**:

```go
switch ref.Type {
case "outputs":
    // Safe to inline literal value
    deployment.Spec.Template.Spec.Containers[0].Env = append(env, corev1.EnvVar{
        Name:  "DB_HOST",
        Value: resolvedValue,  // Literal string
    })

case "connections":
    // Must use secretKeyRef
    deployment.Spec.Template.Spec.Containers[0].Env = append(env, corev1.EnvVar{
        Name: "DB_PASSWORD",
        ValueFrom: &corev1.EnvVarSource{
            SecretKeyRef: resolvedSecretRef,  // Kubernetes Secret reference
        },
    })
}
```

### Intent Clarity

Reference syntax clearly communicates developer intent:

**`outputs/database/endpoint`**:
- "I want the public endpoint value from the database XR"
- Expectation: Literal value will be injected
- Safe to log and expose in status

**`connections/database/password`**:
- "I want a reference to the database password secret"
- Expectation: Kubernetes will resolve at runtime
- Never logged or exposed

**`secrets/api-creds/stripe-key`**:
- "I want a reference to a specific external secret"
- Expectation: Managed by Secret XRD, synchronized from external store

**`configs/app-config/feature-flags`**:
- "I want a reference to non-sensitive configuration"
- Expectation: ConfigMap managed by Config XRD

### Public vs Private Data

**Public Data Model** (`outputs/`):
- Values written to XR status fields
- Safe to expose in kubectl output, logs, monitoring
- Examples: URLs, ports, database names, version numbers

**Private Data Model** (`connections/`, `secrets/`, `configs/`):
- Values stored in Kubernetes Secrets/ConfigMaps
- Resolved by Kubernetes at pod runtime (not composition time)
- Examples: Passwords, API keys, connection strings, credentials

**Security Implications**:
- Public data can cross trust boundaries (e.g., exposed via APIs)
- Private data never leaves the Kubernetes Secret store
- Composition functions never log or inline private values

---

## Implementation in Composition Functions

### Reference Detection

Composition functions scan XR spec fields to detect reference syntax:

**Field Scanning Strategy**:
1. Recursively walk XR spec object tree
2. For each string field, check for reference prefix
3. If reference detected, parse and resolve

**Example Implementation**:

```go
func scanForReferences(obj map[string]interface{}) []Reference {
    refs := []Reference{}

    for key, value := range obj {
        switch v := value.(type) {
        case string:
            if ref, ok := parseReference(v); ok {
                refs = append(refs, ref)
            }
        case map[string]interface{}:
            refs = append(refs, scanForReferences(v)...)
        case []interface{}:
            for _, item := range v {
                if m, ok := item.(map[string]interface{}); ok {
                    refs = append(refs, scanForReferences(m)...)
                }
            }
        }
    }

    return refs
}
```

### Value Injection

After resolution, composition functions inject values into managed resources:

**Literal Value Injection** (for `outputs/`):

```go
// Before resolution
env:
- name: DB_HOST
  value: "outputs/database/endpoint"

// After resolution
env:
- name: DB_HOST
  value: "orders-db.abc123.us-west-2.rds.amazonaws.com"
```

**Secret Reference Injection** (for `connections/`, `secrets/`):

```go
// Before resolution
env:
- name: DB_PASSWORD
  value: "connections/database/password"

// After resolution (composition function transforms to valueFrom)
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: database-connection
      key: password
```

**ConfigMap Reference Injection** (for `configs/`):

```go
// Before resolution
env:
- name: FEATURE_FLAGS
  value: "configs/app-config/feature-flags/ENABLE_CHECKOUT"

// After resolution
env:
- name: FEATURE_FLAGS
  valueFrom:
    configMapKeyRef:
      name: app-config-feature-flags
      key: ENABLE_CHECKOUT
```

### Reference Resolution Flow

**Complete Flow in Composition Function**:

```
1. Function Input
   └─> XR with reference syntax in spec

2. Reference Scanning
   └─> Detect all references in XR spec

3. Reference Resolution
   └─> Query Kubernetes API for referenced resources
   └─> Extract values or generate references

4. Value Transformation
   └─> Replace reference syntax with resolved values
   └─> Generate secretKeyRef/configMapKeyRef as needed

5. Resource Generation
   └─> Create Deployment/Service/etc. with resolved values

6. Function Output
   └─> Return desired managed resources to Crossplane
```

---

## Error Handling

### Missing References

**Scenario**: Referenced XR does not exist.

**Behavior**:
- Composition function returns error
- Our composition function (via its response/status updates) sets the XR condition to `Ready: False` with reason `XRNotFound`
- Reconciliation requeued (30-60 second backoff)

**Error Message Example**:

```
Failed to resolve reference 'outputs/orders-db/endpoint':
  XR 'orders-db' not found in namespace 'team-alpha-prod'

Hint: Ensure the Database XR 'orders-db' is created before this App XR
```

**XR Status**:

```yaml
status:
  conditions:
  - type: Ready
    status: "False"
    reason: XRNotFound  # Platform-defined reason string set by our composition function
    message: "Reference outputs/orders-db/endpoint cannot be resolved: XR orders-db not found in namespace team-alpha-prod"
    lastTransitionTime: "2025-12-08T10:30:00Z"
```

### Missing Keys

**Scenario**: Referenced XR exists but the requested key is not in status.

**Behavior**:
- Composition function returns error
- Our composition function (via its response/status updates) sets the XR condition to `Ready: False` with reason `KeyNotFound`
- Reconciliation requeued

**Error Message Example**:

```
Failed to resolve reference 'outputs/orders-db/endpoint':
  Key 'endpoint' not found in XR 'orders-db' status

Available keys: [databaseName, phase, port]

Hint: XR may not be ready yet or key name may be incorrect
```

**XR Status**:

```yaml
status:
  conditions:
  - type: Ready
    status: "False"
    reason: KeyNotFound  # Platform-defined reason string set by our composition function
    message: "Reference outputs/orders-db/endpoint cannot be resolved: key 'endpoint' not found in status (available: databaseName, phase, port)"
    lastTransitionTime: "2025-12-08T10:30:00Z"
```

### Invalid Reference Syntax

**Scenario**: Malformed reference syntax or unsupported reference type.

**Example**: Using an unsupported reference type or incorrect syntax format.

**Behavior**:
- Composition function validates reference syntax
- Returns error if reference is malformed or uses unsupported type

**Error Message Example**:

```
Invalid reference syntax for field 'env[2].value':
  Reference: 'connection/database/password'  # Missing 's' in 'connections'
  Expected format: '<type>/<xr-name>/<key>' where type is one of: outputs, connections, secrets, configs

Hint: Did you mean 'connections/database/password'?
```

**Common Mistakes**:

```yaml
# Incorrect: Typo in reference type
env:
- name: DB_PASSWORD
  value: "connection/database/password"  # ❌ Should be 'connections'

# Incorrect: Using Kubernetes syntax directly
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: database-connection  # ❌ Use reference syntax instead
      key: password

# Correct: Use reference syntax
env:
- name: DB_PASSWORD
  value: "connections/database/password"  # ✅ Composition function handles translation
```

---

## Circular Dependencies

### Detection

Circular dependencies occur when XR A references XR B, and XR B references XR A (directly or transitively).

**Example**:

```yaml
# App XR references Database
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
spec:
  env:
  - name: DB_HOST
    value: "outputs/orders-db/endpoint"

---
# Database XR references App (circular dependency)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
spec:
  tags:
    client-url: "outputs/api-service/serviceUrl"  # ❌ Circular
```

**Platform Behavior**:
- Crossplane does NOT automatically detect circular dependencies
- Both XRs enter infinite reconciliation loops
- Both XRs stuck in `Ready: False` state with `DependencyNotReady` reason

**Detection Strategy**:

Manual detection required:
1. Review XR status conditions
2. Identify XRs stuck in `DependencyNotReady` state
3. Trace reference chains to find cycles

### Prevention

**Architectural Patterns**:

1. **Unidirectional Dependencies**: Applications depend on infrastructure, not vice versa
   - ✅ App → Database (correct)
   - ❌ Database → App (incorrect)

2. **Shared Configuration**: Use EnvironmentConfig for values needed by multiple XRs
   - Instead of: App A → App B → Database
   - Use: App A → EnvironmentConfig, App B → EnvironmentConfig

3. **Intermediate Resources**: Break cycles with Config/Secret XRs
   - Instead of: App A ↔ App B
   - Use: App A → Config XR ← App B

**Best Practices**:
- Design dependency graphs before creating XRs
- Document dependencies in XR annotations
- Use reference linting tools (if available) to detect potential cycles

---

## Examples

### Database Connection Pattern

**Scenario**: Web application needs to connect to a PostgreSQL database.

**Implementation**:

```yaml
# 1. Database XR (provisions RDS instance)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: web-db
  namespace: team-alpha-prod
spec:
  engine: postgres
  version: "15"
  size: small
  storage:
    size: "20Gi"
# Publishes:
# - status.endpoint
# - status.port
# - status.databaseName
# - connection details: username, password

---
# 2. App XR (web application)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: web-app
  namespace: team-alpha-prod
spec:
  image: "mycompany/web:v2.1.0"
  replicas: 3
  env:
  # Public values (outputs)
  - name: DB_HOST
    value: "outputs/web-db/endpoint"
  - name: DB_PORT
    value: "outputs/web-db/port"
  - name: DB_NAME
    value: "outputs/web-db/databaseName"

  # Private values (connections)
  - name: DB_USERNAME
    value: "connections/web-db/username"
  - name: DB_PASSWORD
    value: "connections/web-db/password"
```

**Resolution**:
1. Database XR reconciled, RDS instance provisioned
2. Database status updated with endpoint, port, databaseName
3. Database connection secret created by Crossplane
4. App XR reconciled, references resolved:
   - `DB_HOST` = `"web-db.abc123.us-west-2.rds.amazonaws.com"`
   - `DB_PORT` = `"5432"`
   - `DB_NAME` = `"webdb"`
5. App Deployment created with resolved values

### Service Discovery Pattern

**Scenario**: API gateway needs to route to multiple backend services.

**Implementation**:

```yaml
# Backend services
---
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: users-api
  namespace: team-alpha-prod
spec:
  image: "mycompany/users-api:v1.0.0"
  port: 8080
# Publishes: status.serviceUrl

---
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: orders-api
  namespace: team-alpha-prod
spec:
  image: "mycompany/orders-api:v1.0.0"
  port: 8080
# Publishes: status.serviceUrl

---
# API Gateway references backend services
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-gateway
  namespace: team-alpha-prod
spec:
  image: "mycompany/gateway:v2.0.0"
  env:
  - name: USERS_SERVICE_URL
    value: "outputs/users-api/serviceUrl"
  - name: ORDERS_SERVICE_URL
    value: "outputs/orders-api/serviceUrl"
```

**Resolution**:
1. Backend services (users-api, orders-api) reconciled
2. Kubernetes Services created for each backend
3. Backend XR status updated with `serviceUrl`: `http://<service-name>.<namespace>.svc.cluster.local:<port>`
4. API Gateway reconciled, references resolved:
   - `USERS_SERVICE_URL` = `"http://users-api.team-alpha-prod.svc.cluster.local:8080"`
   - `ORDERS_SERVICE_URL` = `"http://orders-api.team-alpha-prod.svc.cluster.local:8080"`

### Multi-Tier Application

**Scenario**: Three-tier application (web, API, database) with secrets and configuration.

**Implementation**:

```yaml
# 1. Database
---
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: app-db
  namespace: team-alpha-prod
spec:
  engine: postgres
  version: "15"
  size: medium

---
# 2. Secret XRD (external secrets)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Secret
metadata:
  name: app-secrets
  namespace: team-alpha-prod
spec:
  secretStore: aws-secrets-manager
  secrets:
  - name: jwt-secret
    remoteRef:
      key: team-alpha/prod/jwt-secret
  - name: stripe-key
    remoteRef:
      key: team-alpha/prod/stripe-api-key

---
# 3. Config XRD (feature flags)
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Config
metadata:
  name: app-config
  namespace: team-alpha-prod
spec:
  configs:
  - name: feature-flags
    data:
      ENABLE_NEW_CHECKOUT: "true"
      ENABLE_PAYMENT_V2: "false"

---
# 4. API Service
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: api-service
  namespace: team-alpha-prod
spec:
  image: "mycompany/api:v3.0.0"
  env:
  # Database connection (outputs + connections)
  - name: DB_HOST
    value: "outputs/app-db/endpoint"
  - name: DB_PASSWORD
    value: "connections/app-db/password"

  # External secrets (secrets)
  - name: JWT_SECRET
    value: "secrets/app-secrets/jwt-secret/value"
  - name: STRIPE_API_KEY
    value: "secrets/app-secrets/stripe-key/value"

  # Feature flags (configs)
  - name: ENABLE_PAYMENT_V2
    value: "configs/app-config/feature-flags/ENABLE_PAYMENT_V2"

---
# 5. Web Frontend
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: App
metadata:
  name: web-frontend
  namespace: team-alpha-prod
spec:
  image: "mycompany/web:v3.0.0"
  env:
  # API service discovery
  - name: API_URL
    value: "outputs/api-service/serviceUrl"

  # Feature flags
  - name: ENABLE_NEW_CHECKOUT
    value: "configs/app-config/feature-flags/ENABLE_NEW_CHECKOUT"
```

**Dependency Graph**:

```
web-frontend
  └─> api-service (outputs)
  └─> app-config (configs)

api-service
  └─> app-db (outputs + connections)
  └─> app-secrets (secrets)
  └─> app-config (configs)
```

**Reconciliation Order**:
1. Database, Secret, Config XRs reconciled (no dependencies)
2. API Service reconciled after dependencies ready
3. Web Frontend reconciled after API Service ready

---

## What's Next

This document covered reference resolution for wiring dependencies between XRs. To continue:

**Related Configuration Topics**:

- `02-environment-configuration.md` - How EnvironmentConfig provides environment-specific values (complements references)
- `04-xrd-design-and-evolution.md` - What outputs and connection details each XRD publishes

**Implementation Details**:

- `06-composition-functions.md` - How composition functions implement reference resolution
- `07-deployment-integration.md` - How references are resolved during reconciliation

**Practical Usage**:

- `schemas/` directory - Field specifications showing which fields accept reference syntax

**Broader Context**:

- `01-overview.md` - High-level architecture and dependency patterns

---

**Document Status**: Draft (v1.0)
**Last Updated**: 2025-12-08
**Next Review**: After implementation team review
