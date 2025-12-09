# XRD Design and Evolution

## Table of Contents

- [Introduction](#introduction)
- [XRD Catalog](#xrd-catalog)
  - [App XRD](#app-xrd)
  - [StatefulApp XRD](#statefulapp-xrd)
  - [Job XRD](#job-xrd)
  - [CronJob XRD](#cronjob-xrd)
  - [Network XRD](#network-xrd)
  - [Secret XRD](#secret-xrd)
  - [Config XRD](#config-xrd)
  - [Storage XRD](#storage-xrd)
  - [Database XRD](#database-xrd)
- [Integration with EnvironmentConfig](#integration-with-environmentconfig)
  - [Field Resolution Order](#field-resolution-order)
  - [Override Capabilities](#override-capabilities)
- [Reference Resolution Integration](#reference-resolution-integration)
  - [Output Publishing Patterns](#output-publishing-patterns)
  - [Connection Details Patterns](#connection-details-patterns)
  - [Cross-XR Dependencies](#cross-xr-dependencies)
- [Provider Integration](#provider-integration)
  - [Upbound AWS Provider Family](#upbound-aws-provider-family)
  - [Managed Resource Generation](#managed-resource-generation)
  - [Provider-Specific Considerations](#provider-specific-considerations)
- [XRD Evolution and Versioning](#xrd-evolution-and-versioning)

---

## Introduction

This document defines the **XRD catalog** exposed by the Catalyst Forge platform and describes the technical contracts, behaviors, and integration patterns for each Composite Resource Definition (XRD). XRDs serve as the platform's Golden Paths—approved abstractions for deploying applications and infrastructure that balance simplicity for common use cases with flexibility for advanced scenarios.

**Purpose**:
- Catalog the nine core XRDs provided by the platform, documenting what they generate, how they interact, and their technical behaviors
- Describe how XRDs integrate with **EnvironmentConfig** for environment-specific configuration resolution
- Explain **reference resolution** patterns for cross-resource dependencies and connection details
- Define **provider integration** patterns for mapping high-level XRD specs to AWS resources
- Summarize the platform's **evolution and versioning policy** (detailed rules in `03-composition-versioning.md`)

**Key Platform Contracts**:

1. **Environment Agnosticism**: XRD schemas contain no environment-specific values; all environment configuration is resolved through EnvironmentConfig (see `02-environment-configuration.md`)
2. **Composition Isolation**: Schema changes in one XRD do not affect others; each XRD evolves independently
3. **Backward Compatibility**: Non-breaking changes (new optional fields, relaxed validation) can be added to existing XRDs; breaking changes (field removal, incompatible type changes) require new XRD kinds with a migration path
4. **Reference Resolution**: XRDs publish outputs via `status` fields and connection details via Secrets, enabling other XRs to consume these values declaratively

For the broader Crossplane architecture context, see `01-overview.md`. For detailed versioning and composition evolution rules, see `03-composition-versioning.md`. Complete CRD schemas have been moved to `docs/technical/crossplane/schemas/` so this document can focus on design rationale and behaviors.

---

## XRD Catalog

The platform provides nine core XRDs covering application workloads, networking, configuration, storage, and managed services. Each XRD is versioned independently and evolves according to the rules in `03-composition-versioning.md`.

### App XRD

**Purpose**: Stateless web services and microservices with horizontal scaling, rolling updates, and load balancing.

**Generates**:
- Kubernetes Deployment (for pod management and rolling updates)
- Kubernetes Service (for internal load balancing)
- HorizontalPodAutoscaler (when `autoscaling.enabled: true`)

**Design Rationale**:
- **Stateless-only**: App XRD is designed for workloads without persistent storage requirements. For stateful applications, use StatefulApp XRD
- **Horizontal scaling default**: Replica count and autoscaling configuration are first-class fields because horizontal scaling is the primary scaling strategy for stateless apps
- **Simple but extensible**: Required fields limited to `image` only; all other configuration (replicas, resources, probes) has sensible defaults from EnvironmentConfig
- **Progressive disclosure**: Basic deployments require minimal YAML; advanced features (custom probes, autoscaling, resource limits) are opt-in
- **No persistent volumes**: App XRD does not support PersistentVolumeClaims; this separation clarifies when StatefulApp should be used instead

**API**:

Full schema: `schemas/app.md`

**Key Behavioral Details**:

- **Replica management**: When `autoscaling.enabled: true`, the HPA controls pod count and the `replicas` field is ignored. When autoscaling is disabled, `replicas` determines the static pod count
- **Environment variables**: Support both literal values (`value: "production"`) and references to Secrets/ConfigMaps (`valueFrom.secretKeyRef`). The composition function does not resolve reference syntax in `env` values; standard Kubernetes `valueFrom` is used
- **Probes**: Default to HTTP probes on `/health` (liveness) and `/ready` (readiness). Initial delays and periods can be customized to match application startup characteristics
- **Resource resolution**: CPU/memory requests and limits are resolved through EnvironmentConfig layers (see Integration with EnvironmentConfig section)

**Outputs**:
- `status.serviceUrl`: Internal Kubernetes Service URL (format: `http://<service-name>.<namespace>.svc.cluster.local:<port>`)
- `status.replicas`: Current number of running pods
- `status.availableReplicas`: Number of pods ready to serve traffic

**Connection Details**: None (App XRD does not manage credentials)

### StatefulApp XRD

**Purpose**: Stateful services requiring persistent identity, ordered deployment/scaling, and stable storage (e.g., databases, message queues, distributed systems).

**Generates**:
- Kubernetes StatefulSet (for ordered pod management)
- Headless Service (for stable network identity via DNS)
- PersistentVolumeClaims (one per replica, created from `volumeClaimTemplates`)

**Design Rationale**:
- **Separate from App XRD**: StatefulApp uses StatefulSet instead of Deployment to guarantee ordered scaling, stable pod names (`app-0`, `app-1`), and persistent volumes per replica
- **Stable network identity**: Each pod gets a predictable DNS name (`<pod-name>.<service-name>.<namespace>.svc.cluster.local`) for peer discovery in distributed systems
- **Persistent storage per replica**: The `persistence` configuration creates a PVC for each replica, which persists across pod restarts and reschedules
- **No autoscaling**: StatefulApp does not support HPA because ordered scaling and stable identity are incompatible with dynamic horizontal scaling
- **Ordered updates**: `updateStrategy: RollingUpdate` scales down pods in reverse order (highest ordinal first) and scales up in order (lowest ordinal first)

**API**:

Full schema: `schemas/statefulapp.md`

**Key Behavioral Details**:

- **Stable pod identities**: Pods named `<xr-name>-0`, `<xr-name>-1`, etc., with DNS records `<xr-name>-0.<service-name>.<namespace>.svc.cluster.local`
- **Persistent storage**: When `persistence.enabled: true`, each replica gets a dedicated PVC named `<mountPath>-<xr-name>-<ordinal>`. Storage class defaults to EnvironmentConfig-specified class but can be overridden per-XR
- **Scaling behavior**: Scaling from N to N+M creates new pods in order (N, N+1, ..., N+M-1) with corresponding PVCs. Scaling down removes highest-ordinal pods first, but PVCs are retained for data safety
- **Update strategy**: `RollingUpdate` updates one pod at a time, waiting for each to become ready before proceeding. `OnDelete` requires manual pod deletion to trigger updates

**Outputs**:
- `status.headlessServiceUrl`: DNS name for headless service (format: `<service-name>.<namespace>.svc.cluster.local`)
- `status.replicas`: Total number of pods
- `status.readyReplicas`: Number of pods in ready state
- `status.currentRevision`: StatefulSet revision identifier

**Connection Details**: None

### Job XRD

**Purpose**: One-time batch workloads with retry logic, timeout control, and completion tracking (e.g., database migrations, report generation).

**Generates**:
- Kubernetes Job (creates pods that run to completion)

**Design Rationale**:
- **One-time execution**: Job XRD is for workloads that run once and terminate (vs CronJob for recurring workloads)
- **Automatic retry**: `backoffLimit` provides automatic retry with exponential backoff for transient failures
- **Timeout protection**: `activeDeadlineSeconds` prevents runaway jobs from consuming cluster resources indefinitely
- **Parallel execution support**: `parallelism` and `completions` enable both parallel processing (N pods running concurrently) and batch processing (M total successful completions required)
- **Completion tracking**: `status.succeeded` and `status.failed` track job execution history

**API**:

Full schema: `schemas/job.md`

**Key Behavioral Details**:

- **Retry behavior**: With `backoffLimit: 3`, the Job retries up to 3 times on failure with exponential backoff (10s, 20s, 40s). After exhausting retries, the Job is marked as Failed
- **Timeout enforcement**: If `activeDeadlineSeconds` is set and the Job exceeds this duration, all pods are terminated and the Job is marked as Failed
- **Completion semantics**: Job succeeds when `completions` pods successfully complete. With `parallelism: N`, up to N pods run concurrently until `completions` is reached
- **Restart policy**: `OnFailure` restarts the container in the same pod on failure (preserving pod-level resources like emptyDir volumes). `Never` creates a new pod for each retry

**Outputs**:
- `status.succeeded`: Number of successfully completed pods
- `status.failed`: Number of failed pod attempts
- `status.active`: Number of currently running pods
- `status.completionTime`: Timestamp when Job reached required completions

**Connection Details**: None

### CronJob XRD

**Purpose**: Scheduled recurring workloads with cron syntax, concurrency control, and history management (e.g., nightly backups, periodic data sync).

**Generates**:
- Kubernetes CronJob (creates Job instances on schedule)

**Design Rationale**:
- **Separate from Job XRD**: CronJob adds scheduling and history management on top of Job semantics. The `jobTemplate` field contains a subset of Job XRD configuration
- **Concurrency control**: `concurrencyPolicy: Forbid` prevents overlapping executions (default), protecting against long-running jobs that exceed their schedule interval
- **History management**: `successfulJobsHistoryLimit` and `failedJobsHistoryLimit` automatically clean up completed Jobs to prevent resource accumulation
- **Schedule flexibility**: Supports standard cron syntax plus special strings (`@daily`, `@hourly`, etc.) and timezone specification
- **Suspend capability**: `suspend: true` pauses scheduling without deleting the CronJob, useful for maintenance windows

**API**:

Full schema: `schemas/cronjob.md`

**Key Behavioral Details**:

- **Concurrency policies**: `Forbid` skips new execution if previous Job still running; `Allow` permits overlapping Jobs; `Replace` terminates running Job and starts new one
- **Missed schedules**: If `startingDeadlineSeconds` is set and a schedule is missed (e.g., cluster downtime), the Job will only start if the deadline hasn't passed
- **History retention**: Platform automatically deletes old Jobs based on configured limits. For example, `successfulJobsHistoryLimit: 3` retains only the 3 most recent successful Jobs
- **Timezone handling**: Schedule is interpreted in the specified `timezone` (default: UTC). This is critical for schedules like "2am daily" which have different meanings across timezones
- **Suspend behavior**: Setting `suspend: true` prevents new Jobs from being created but does not affect already-running Jobs

**Outputs**:
- `status.lastScheduleTime`: Timestamp when CronJob last created a Job
- `status.lastSuccessfulTime`: Timestamp when a Job last completed successfully
- `status.active`: Number of currently running Jobs created by this CronJob

**Connection Details**: None

### Network XRD

**Purpose**: Service exposure, DNS management, ingress routing, and TLS termination.

**Generates**:
- Kubernetes Service (ClusterIP or LoadBalancer based on `serviceType`)
- HTTPRoute (Gateway API, when `ingress.enabled: true`)
- DNSEndpoint (for Route53 integration via external-dns, when hostname specified)

**Design Rationale**:
- **Decoupled from workloads**: Network XRD is separate from App/StatefulApp to allow independent lifecycle management (network config can change without redeploying workloads)
- **Gateway API integration**: Uses HTTPRoute instead of legacy Ingress for better routing semantics and multi-protocol support
- **TLS by default**: When ingress is enabled, TLS is enabled by default (`ingress.tls.enabled: true`) with automatic cert-manager certificate provisioning
- **Internal vs external**: `serviceType: ClusterIP` for cluster-internal services; `ingress.enabled: true` for external exposure via Gateway
- **Path-based routing**: Supports multiple path rules per hostname for advanced routing scenarios

**API**:

Full schema: `schemas/network.md`

**Key Behavioral Details**:

- **Selector matching**: The `selector` field must match the labels of target pods (typically set by App or StatefulApp XRs). The composition function does not automatically configure selectors
- **Service port mapping**: `port` is the Service port (frontend, typically 80/443), `targetPort` is the container port (backend, typically 8080). Service routes traffic from `port` to `targetPort` on selected pods
- **Ingress and Service interaction**: When `ingress.enabled: true`, the HTTPRoute routes traffic from the Gateway to the Service, which then load-balances to pods. The Service is created regardless of ingress configuration
- **TLS certificate management**: If `ingress.tls.enabled: true` and no `secretName` is specified, cert-manager automatically provisions a certificate via Let's Encrypt (or configured issuer) and creates a Secret
- **DNS propagation**: When a hostname is specified, external-dns creates a Route53 record pointing to the Gateway's load balancer. DNS propagation typically takes 30-60 seconds

**Outputs**:
- `status.serviceUrl`: Internal Service URL (format: `http://<service-name>.<namespace>.svc.cluster.local:<port>`)
- `status.externalUrl`: External URL when ingress enabled (format: `https://<hostname>`)
- `status.loadBalancerIP`: External IP if `serviceType: LoadBalancer`

**Connection Details**: None

### Secret XRD

**Purpose**: External secret synchronization from secret managers (AWS Secrets Manager, HashiCorp Vault, etc.) into Kubernetes Secrets.

**Generates**:
- ExternalSecret resources (one per entry in `secrets` array, managed by External Secrets Operator)
- Kubernetes Secrets (created by External Secrets Operator based on ExternalSecret specs)

**Design Rationale**:
- **Centralized secret management**: Secrets stored in external providers (AWS Secrets Manager, Vault) are synchronized into Kubernetes, avoiding storing secrets in Git or environment variables
- **Multi-secret support**: One Secret XR can manage multiple Kubernetes Secrets (via `secrets` array), useful for grouping related credentials
- **Automatic refresh**: The `refreshInterval` ensures secrets stay synchronized with the external provider, enabling secret rotation without pod restarts
- **SecretStore abstraction**: `secretStore` reference decouples Secret XRs from specific provider configuration, which is managed via EnvironmentConfig
- **JSON secret extraction**: Supports extracting specific properties from JSON-structured secrets via `property` field

**API**:

Full schema: `schemas/secret.md`

**Key Behavioral Details**:

- **SecretStore resolution**: If `secretStore` is not specified, the composition function resolves it from EnvironmentConfig (typically `cluster-secrets-manager` for AWS Secrets Manager)
- **Refresh behavior**: External Secrets Operator polls the external provider at `refreshInterval` (default: 1 hour). When a secret changes, the Kubernetes Secret is updated, but pods using the secret are not automatically restarted
- **Secret naming**: Kubernetes Secrets are created with names specified in `secrets[].name`. If multiple Secret XRs create Secrets with the same name, the last one wins (no conflict detection)
- **Property extraction**: For JSON secrets in the external provider, `property` specifies the JSON path to extract. For example, a secret `{"db": {"password": "xyz"}}` with `property: "db.password"` extracts `"xyz"`
- **Multi-key secrets**: The `data` array allows mapping multiple Kubernetes Secret keys from the same external secret (or different external secrets)

**Outputs**:
- `status.syncedSecrets`: Array of Kubernetes Secret names successfully synchronized
- `status.lastSyncTime`: Timestamp of last successful synchronization

**Connection Details**: The created Kubernetes Secrets can be referenced by other XRs via `secretKeyRef` or reference resolution syntax

### Config XRD

**Purpose**: Application configuration management with support for literal values and file-based configs.

**Generates**:
- Kubernetes ConfigMaps (one per entry in `configs` array)

**Design Rationale**:
- **Thin wrapper**: Config XRD is intentionally simple, providing standardized naming and lifecycle management for ConfigMaps without complex transformations
- **Multi-ConfigMap support**: One Config XR can create multiple ConfigMaps, useful for separating different configuration concerns (app config, feature flags, etc.)
- **Binary data support**: `binaryData` field allows storing non-text files (certificates, compiled configs) as base64-encoded values
- **No secret data**: Config XRD explicitly does not support sensitive values; use Secret XRD for credentials
- **Immutability option**: Platform may add `immutable: true` field in future to enable Kubernetes' immutable ConfigMap feature for performance

**API**:

Full schema: `schemas/config.md`

**Key Behavioral Details**:

- **ConfigMap naming**: ConfigMaps are created with names specified in `configs[].name`. The composition function does not add prefixes or suffixes
- **Data format**: The `data` field contains string key-value pairs. Multi-line values (e.g., YAML, JSON files) are supported as strings
- **Binary data encoding**: `binaryData` values must be base64-encoded. The Kubernetes API stores them as-is (no additional encoding)
- **Update behavior**: Changing `data` or `binaryData` values updates the ConfigMap in-place. Pods using the ConfigMap via volume mounts will see updates within kubelet sync period (default: 60s), but pods using `envFrom` require restart
- **No validation**: The platform does not validate the content of `data` or `binaryData` fields; applications are responsible for validating configuration

**Outputs**:
- `status.createdConfigMaps`: Array of ConfigMap names successfully created

**Connection Details**: None (applications reference ConfigMaps directly via `configMapKeyRef` or volume mounts)

### Storage XRD

**Purpose**: Persistent volume provisioning with backup scheduling and snapshot management.

**Generates**:
- PersistentVolumeClaim (dynamically provisioned via CSI driver)
- VolumeSnapshot resources (when `backup.enabled: true`, scheduled via CronJob)
- CronJob (for automated snapshot creation based on `backup.schedule`)

**Design Rationale**:
- **Separate from StatefulApp**: Storage XRD provides standalone persistent volume management for cases where volumes need to be created before workloads or shared across multiple pods
- **Backup as first-class feature**: Snapshot scheduling and retention policies are built-in, avoiding manual backup script management
- **Storage class abstraction**: `storageClass` defaults to environment-configured class, enabling different storage tiers per environment (e.g., `gp3-encrypted` in prod, `gp2` in dev)
- **Access mode flexibility**: Supports ReadWriteOnce (single node), ReadOnlyMany (multi-node read), and ReadWriteMany (multi-node write) for different use cases
- **Retention automation**: Backup retention policies (`keepDaily`, `keepWeekly`, `keepMonthly`) automatically prune old snapshots to control storage costs

**API**:

Full schema: `schemas/storage.md`

**Key Behavioral Details**:

- **Dynamic provisioning**: When the PVC is created, the CSI driver (e.g., EBS CSI driver on AWS) dynamically provisions a volume based on the `storageClass`. The actual volume is not created until the PVC is bound
- **Storage class resolution**: If `storageClass` is not specified, the composition function resolves it from EnvironmentConfig (typically tier-specific: `gp3-encrypted` for production, `gp2` for dev)
- **Access mode constraints**: `ReadWriteOnce` (RWO) is most common and allows one node to mount the volume for read/write. `ReadWriteMany` (RWX) is only supported by certain storage classes (e.g., EFS on AWS, not EBS)
- **Backup scheduling**: When `backup.enabled: true`, a CronJob creates VolumeSnapshots according to `backup.schedule`. The composition function manages snapshot naming and retention
- **Retention policy**: Snapshots are tagged with creation timestamps. The backup CronJob prunes snapshots older than retention limits (e.g., `keepDaily: 7` retains 7 daily snapshots)
- **Volume mode**: `Filesystem` (default) mounts the volume as a filesystem. `Block` provides raw block device access (advanced use cases only)

**Outputs**:
- `status.pvcName`: Name of the created PersistentVolumeClaim
- `status.capacity`: Actual provisioned storage capacity (may differ from requested `size` due to storage class constraints)
- `status.phase`: PVC phase (Pending, Bound, Lost)
- `status.lastBackupTime`: Timestamp of most recent snapshot creation

**Connection Details**: None

### Database XRD

**Purpose**: Managed database provisioning (AWS RDS in production, containerized databases in development).

**Generates**:
- **Production environments**: AWS RDS resources via Upbound AWS Provider
  - `rds.aws.upbound.io/v1beta1/Instance`
  - `rds.aws.upbound.io/v1beta1/SubnetGroup`
  - `rds.aws.upbound.io/v1beta1/ParameterGroup` (when custom parameters specified)
  - IAM roles and security groups (via composition function)
- **Development environments**: Kubernetes-native database
  - StatefulSet (using CloudNativePG operator for PostgreSQL, or similar for MySQL/MariaDB)
  - PersistentVolumeClaims for database storage
  - Kubernetes Services for database access

**Design Rationale**:
- **Environment-specific implementations**: Production uses managed AWS RDS for reliability and operational support; development uses containerized databases for cost efficiency and fast provisioning
- **Size tier abstraction**: The `size` field maps to environment-specific instance types (e.g., `small` → `db.t4g.small` in prod, `db.t4g.micro` in dev), hiding AWS-specific details
- **Deletion protection default**: `deletionProtection: true` by default prevents accidental database deletion in production (composition function enforces this for prod environments)
- **Backup enabled by default**: `backup.enabled: true` ensures production databases have automated backups with configurable retention
- **Storage type flexibility**: `storage.type` supports `gp3` (general purpose, default), `io1`/`io2` (provisioned IOPS for high-performance workloads)

**API**:

Full schema: `schemas/database.md`

**Key Behavioral Details**:

- **Environment-based routing**: The composition function inspects EnvironmentConfig to determine if the target environment is production-tier (uses RDS) or dev-tier (uses containerized database)
- **Instance class mapping**: Size tiers are mapped by the composition function based on environment and engine. For example:
  - Production postgres `small` → `db.t4g.small`
  - Production postgres `large` → `db.r6g.xlarge`
  - Dev postgres (any size) → `db.t4g.micro`
- **High availability**: `highAvailability: true` creates a Multi-AZ RDS instance (production only). In development, this field is ignored
- **Backup windows**: If `backup.preferredWindow` is not specified, the composition function selects a default window based on environment timezone (typically during low-traffic hours)
- **Parameter groups**: Custom `parameters` are applied via RDS Parameter Groups. Changing parameters may require database restart depending on the parameter type (static vs dynamic)
- **Deletion protection**: In production environments, the composition function enforces `deletionProtection: true` even if set to `false` in the XR spec. Dev environments respect the spec value

**Outputs**:
- `status.endpoint`: Database connection endpoint (RDS endpoint or Kubernetes Service DNS name)
- `status.port`: Database port (5432 for postgres, 3306 for mysql/mariadb)
- `status.databaseName`: Initial database name created during provisioning
- `status.phase`: Database phase (Provisioning, Available, Modifying, Deleting, Failed)

**Connection Details**:
- `username`: Database master username (generated by composition function if not specified)
- `password`: Database master password (generated and stored in AWS Secrets Manager for RDS, or Kubernetes Secret for dev)
- `endpoint`: Same as `status.endpoint`
- `port`: Same as `status.port`

Applications reference these connection details via the `<xr-name>-connection` Secret created by Crossplane.

**Provider Integration** (Upbound AWS Provider Family):

```yaml
# Example managed resource generated by Database composition function
apiVersion: rds.aws.upbound.io/v1beta1
kind: Instance
metadata:
  name: orders-db-instance
spec:
  forProvider:
    engine: postgres
    engineVersion: "15"
    instanceClass: db.t4g.small
    allocatedStorage: 20
    storageType: gp3
    dbName: ordersdb
    username: admin
    passwordSecretRef:
      name: orders-db-credentials
      namespace: team-alpha-prod
      key: password
    backupRetentionPeriod: 7
    multiAz: false
    deletionProtection: true
  providerConfigRef:
    name: aws-provider-config
```

---

## Integration with EnvironmentConfig

XRD schemas integrate with the EnvironmentConfig system to resolve environment-specific configuration without embedding environment details in XR specs. See `02-environment-configuration.md` for complete implementation details.

### Field Resolution Order

The platform merges configuration values through four layers, with higher layers taking precedence:

1. **Composition Defaults** (Layer 1): Hardcoded fallback values in composition function code
2. **Cluster-Wide Defaults** (Layer 2): `EnvironmentConfig` with `type: cluster` label (applies to all environments in the cluster)
3. **Environment Defaults** (Layer 3): `EnvironmentConfig` with `type: environment` label (specific to one environment/namespace)
4. **XR Spec Values** (Layer 4): Values explicitly specified in the XR instance

**Operator Overrides**: Platform operators can use `EnvironmentConfig.spec.overrides.<xr-name>.<field>` to override Layer 4 (XR spec values), enabling emergency operational changes without modifying application releases.

**Resolution Example**:

```yaml
# Layer 1: Composition defaults (in function code)
replicas: 1
resources.requests.cpu: "50m"
resources.requests.memory: "64Mi"

# Layer 2: Cluster-wide EnvironmentConfig
defaults:
  App:
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"

# Layer 3: Environment EnvironmentConfig (team-alpha-prod)
defaults:
  App:
    replicas: 2
    resources:
      limits:
        cpu: "500m"
        memory: "512Mi"

# Layer 4: XR spec
kind: App
metadata:
  name: api-deployment
spec:
  replicas: 5
  resources:
    requests:
      cpu: "200m"

# Final resolved configuration:
replicas: 5                           # Layer 4 (XR spec)
resources:
  requests:
    cpu: "200m"                       # Layer 4 (XR spec)
    memory: "128Mi"                   # Layer 2 (cluster-wide)
  limits:
    cpu: "500m"                       # Layer 3 (environment)
    memory: "512Mi"                   # Layer 3 (environment)
```

**Platform Behavior**:
- Composition functions execute the merge logic during reconciliation
- Nested fields (e.g., `resources.requests.cpu`) are merged at the leaf level, not the object level
- XR status reflects the final resolved values after merging all layers

### Override Capabilities

Platform operators can override XR spec values using `EnvironmentConfig.spec.overrides` to handle emergency situations without redeploying applications:

```yaml
apiVersion: apiextensions.crossplane.io/v1beta1
kind: EnvironmentConfig
metadata:
  name: team-alpha-prod
  labels:
    forge.projectcatalyst.io/type: environment
    forge.projectcatalyst.io/environment: team-alpha-prod
spec:
  overrides:
    api-deployment:           # Specific XR instance name
      replicas: 10            # Override XR spec value (e.g., emergency scaling)
      resources:
        limits:
          memory: "2Gi"       # Override memory limit
```

**Override Behavior**:
- Overrides apply at Layer 3, taking precedence over Layer 4 (XR spec values)
- Changes to overrides trigger reconciliation without modifying the XR spec
- Overrides are intended for temporary operational adjustments; permanent changes should be made to XR specs or environment defaults
- Removing an override field reverts to the XR spec value (Layer 4)

---

## Reference Resolution Integration

XRDs publish outputs and connection details that other XRs can reference, enabling declarative cross-resource dependencies. This section describes the platform's reference resolution patterns. For complete implementation details, see `05-reference-resolution.md` (if available) or the composition function documentation.

### Output Publishing Patterns

**How XRDs Publish Outputs**:

Composition functions write values to `status` fields during reconciliation. These values become available for other XRs to reference:

```yaml
# Example: Database XR publishes endpoint and port in status
apiVersion: forge.projectcatalyst.io/v1alpha1
kind: Database
metadata:
  name: orders-db
status:
  endpoint: "orders-db.abc123.us-west-2.rds.amazonaws.com"
  port: 5432
  databaseName: "ordersdb"
  phase: "Available"
```

**How Other XRs Reference Outputs**:

Applications reference status values using the `outputs/<xr-name>/<field>` syntax in appropriate fields (exact syntax depends on composition function implementation):

```yaml
# Example: App XR references Database outputs
kind: App
metadata:
  name: api-deployment
spec:
  env:
  - name: DB_HOST
    value: "outputs/orders-db/endpoint"  # Resolved to "orders-db.abc123..."
  - name: DB_PORT
    value: "outputs/orders-db/port"      # Resolved to "5432"
```

**Platform Behavior**:
- Composition functions resolve `outputs/...` references during reconciliation by querying the referenced XR's status
- If the referenced XR does not exist or is not ready, reconciliation is requeued (typically 30-60 second delay)
- Status values are eventually consistent; changes to the referenced XR's status trigger reconciliation of dependent XRs

### Connection Details Patterns

**How XRDs Publish Connection Details**:

XRDs that manage sensitive values (e.g., Database credentials) publish them as connection details. Crossplane automatically creates a Secret named `<xr-name>-connection`:

```yaml
# Composition function publishes connection details
# (This is composition function code, not user-visible YAML)
connectionDetails:
- key: username
  value: "admin"
- key: password
  valueFrom:
    secretKeyRef:
      name: orders-db-master-password
      key: password
- key: endpoint
  value: "orders-db.abc123.us-west-2.rds.amazonaws.com"

# Crossplane creates Secret: orders-db-connection
# with keys: username, password, endpoint
```

**How Applications Reference Connection Details**:

Applications reference connection details via standard Kubernetes `secretKeyRef`:

```yaml
kind: App
metadata:
  name: api-deployment
spec:
  env:
  - name: DB_USERNAME
    valueFrom:
      secretKeyRef:
        name: orders-db-connection  # Crossplane-created Secret
        key: username
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: orders-db-connection
        key: password
```

**Platform Behavior**:
- Connection Secrets are created in the same namespace as the XR
- Updates to connection details trigger Secret updates, but do not automatically restart pods
- Deleting an XR deletes its connection Secret (via owner references)

### Cross-XR Dependencies

**Declaring Dependencies**:

XRs implicitly declare dependencies by referencing outputs or connection details of other XRs:

```yaml
# App depends on Database and Secret
kind: App
metadata:
  name: api-deployment
spec:
  env:
  - name: DATABASE_URL
    value: "outputs/orders-db/endpoint"  # Depends on orders-db XR
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: api-credentials  # Depends on Secret XR
        key: apiKey
```

**Reconciliation Ordering**:

Composition functions handle missing dependencies by requeueing:

```go
// Pseudocode: Composition function dependency handling
dbEndpoint, err := resolveOutput(ctx, namespace, "orders-db", "endpoint")
if err != nil {
    // Database not ready yet - requeue reconciliation
    return reconcile.Result{RequeueAfter: 30 * time.Second}, nil
}
// Proceed with reconciliation using dbEndpoint
```

**Platform Behavior**:
- Crossplane automatically requeues XR reconciliation when dependencies become available (via watch mechanisms)
- Dependent XRs remain in a "pending dependencies" state until all references can be resolved
- Deleting a referenced XR causes dependent XRs to enter an error state (broken reference)

**Circular Dependency Prevention**:

The platform does not automatically detect circular dependencies. If circular references are created (e.g., A depends on B, B depends on A), both XRs will fail to reconcile, and status conditions will indicate unresolved references. Application teams are responsible for avoiding circular dependencies in their resource graphs.

---

## Provider Integration

Database and Storage XRDs integrate with cloud providers to provision managed services. The platform currently uses the **Upbound AWS Provider Family** for AWS-managed resources (RDS, S3, etc.), with composition functions handling the mapping between high-level XRD specs and provider-specific managed resources.

### Upbound AWS Provider Family

The platform uses granular provider packages from the Upbound AWS Provider Family:

| XRD | Provider Package | Managed Resource Types |
|-----|-----------------|------------------------|
| Database | `provider-aws-rds` | `rds.aws.upbound.io/v1beta1/Instance`, `SubnetGroup`, `ParameterGroup` |
| Storage (future) | `provider-aws-s3` | `s3.aws.upbound.io/v1beta1/Bucket`, `BucketPolicy` |

**Example: Database XR Generates RDS Instance**:

When a Database XR is created in a production environment, the composition function generates managed resources like this:

```yaml
# Generated by Database composition function
apiVersion: rds.aws.upbound.io/v1beta1
kind: Instance
metadata:
  name: orders-db-instance
  namespace: team-alpha-prod
  ownerReferences:
  - apiVersion: forge.projectcatalyst.io/v1alpha1
    kind: Database
    name: orders-db
    uid: <xr-uid>
spec:
  forProvider:
    engine: postgres
    engineVersion: "15"
    instanceClass: db.t4g.small     # Mapped from size: "small" via composition function
    allocatedStorage: 20
    storageType: gp3
    dbName: ordersdb
    username: admin
    passwordSecretRef:              # Reference to pre-created Secret
      name: orders-db-credentials
      namespace: team-alpha-prod
      key: password
    backupRetentionPeriod: 7
    preferredBackupWindow: "03:00-04:00"
    multiAz: false
    deletionProtection: true
    vpcSecurityGroupIds:
    - sg-abc123                     # Resolved from EnvironmentConfig
    dbSubnetGroupNameRef:
      name: orders-db-subnet-group  # Resolved from EnvironmentConfig
  providerConfigRef:
    name: aws-provider-config
```

### Managed Resource Generation

Composition functions perform the following mappings when generating managed resources:

1. **Size Tier Mapping**: Abstract size tiers (`small`, `medium`, `large`) are mapped to environment-specific instance types:
   - Production `small` → `db.t4g.small`
   - Production `large` → `db.r6g.xlarge`
   - Development (any size) → `db.t4g.micro`

2. **Environment-Specific Values**: VPC IDs, subnet groups, security groups, and other AWS-specific identifiers are resolved from EnvironmentConfig

3. **Resource Naming**: AWS resource names are generated with prefixes/suffixes to ensure global uniqueness within the AWS account

4. **Credential References**: Database passwords and other sensitive values reference Secrets that are either pre-created or generated during composition

5. **Owner References**: Managed resources have `ownerReferences` pointing to the XR, ensuring cascading deletion when the XR is deleted

### Provider-Specific Considerations

**AWS RDS Behavior**:
- Instance names must be unique within the AWS account (not just the cluster)
- `deletionProtection: true` is enforced for production environments regardless of XR spec value
- Multi-AZ deployments (`highAvailability: true`) provision standby instances in a different availability zone, increasing costs but providing automatic failover
- Parameter changes may require instance restart depending on parameter type (static vs dynamic)

**IRSA (IAM Roles for Service Accounts)**:

The platform uses IRSA for provider authentication:

```yaml
apiVersion: aws.upbound.io/v1beta1
kind: ProviderConfig
metadata:
  name: aws-provider-config
spec:
  credentials:
    source: IRSA  # Crossplane Pod assumes IAM role via service account
```

Platform operators configure ProviderConfig during cluster initialization. Composition functions reference `providerConfigRef: aws-provider-config` when creating managed resources, enabling the Upbound provider to assume the appropriate IAM role for resource provisioning.

---

## XRD Evolution and Versioning

This section summarizes the platform's policy for evolving XRD schemas over time. For detailed versioning rules, composition management, and channel promotion processes, see `03-composition-versioning.md`.

**Platform Versioning Policy**:

The platform treats XRD schema changes as either **non-breaking** (allowed within the same XRD kind via minor/patch version bumps) or **breaking** (require a new XRD kind and migration path).

### Non-Breaking Changes

These changes can be made to existing XRDs without creating a new kind:

- **Adding optional fields**: New fields with defaults can be added to existing XRDs. Existing XRs without the new field continue to work unchanged
- **Relaxing validation**: Expanding enum values, loosening constraints (e.g., increasing maximum values), or removing validation that was too strict
- **Deprecating fields**: Marking fields as deprecated while maintaining backward compatibility. Deprecated fields remain functional until the next major version
- **Adding status fields**: New fields in the `status` subresource do not affect XR specs
- **Documentation updates**: Improving descriptions, adding examples, clarifying behavior

**Example**:
```yaml
# App XRD v1alpha1 → v1alpha2 (non-breaking)
# Added optional field: autoscaling.targetMemoryUtilization
properties:
  autoscaling:
    properties:
      targetCPUUtilization:
        type: integer
      targetMemoryUtilization:  # New optional field
        type: integer
        default: 80
```

### Breaking Changes

These changes require creating a new XRD kind (e.g., `Database` → `DatabaseV2`):

- **Removing fields**: Any field removal, even optional fields, is breaking
- **Renaming fields**: Equivalent to removing old field and adding new field
- **Incompatible type changes**: Changing field type in a way that rejects previously valid values (e.g., `string` → `object`)
- **Making fields required**: Moving a field from optional to required breaks existing XRs that omit the field
- **Stricter validation**: Adding validation that rejects previously valid values (e.g., changing `minimum: 0` to `minimum: 1`)
- **Changing connection secret structure**: Modifying the keys published in connection details Secrets

**Example**:
```yaml
# Database → DatabaseV2 (breaking change: removed 'replicas' field)

# DatabaseV1
kind: Database
spec:
  engine: postgres
  replicas: 3  # Removed in V2

# DatabaseV2
kind: DatabaseV2
spec:
  engine: postgres
  highAvailability: true  # Replaces 'replicas'
```

### Migration Process

When a breaking change is required:

1. **New XRD kind created**: E.g., `DatabaseV2` with new schema
2. **Migration guide published**: Documents breaking changes, field mappings, and migration steps
3. **Grace period begins**: Both old and new kinds supported simultaneously (minimum 6 months)
4. **Deprecation announced**: Old kind marked deprecated with removal date in XRD annotations
5. **End of life**: Old compositions removed from platform; remaining XRs must migrate or be deleted

**Platform Guarantees**:
- Deprecated XRD kinds remain functional for at least 6 months after deprecation announcement
- Migration guides include example transformations and (where feasible) automated migration scripts
- Platform operators provide support during migration windows

For complete details on composition versioning, channel management, and the full taxonomy of breaking vs non-breaking changes, see `03-composition-versioning.md`.

---

**Document Status**: Draft (v1.0)

**Last Updated**: 2025-12-08
