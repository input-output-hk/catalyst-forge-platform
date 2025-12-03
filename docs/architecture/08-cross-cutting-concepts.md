# 8. Cross-cutting Concepts

## Table of Contents

- [Identity & Authentication](#identity--authentication)
  - [Human Identity](#human-identity)
  - [System Identity (CI/CD and Automation)](#system-identity-cicd-and-automation)
  - [Workload Identity (Service-to-Service)](#workload-identity-service-to-service)
  - [Build Worker Identity](#build-worker-identity)
  - [Identity Summary](#identity-summary)
- [Security & Compliance](#security--compliance)
  - [Network Security](#network-security)
  - [Multi-Tenant Isolation](#multi-tenant-isolation)
  - [Supply Chain Security](#supply-chain-security)
  - [Audit and Compliance](#audit-and-compliance)
- [Secret Management](#secret-management)
  - [Secret Storage Architecture](#secret-storage-architecture)
  - [Secret Synchronization](#secret-synchronization)
  - [Secret Access Controls](#secret-access-controls)
  - [Secret Rotation](#secret-rotation)
  - [Secrets in CI/CD Pipelines](#secrets-in-cicd-pipelines)
- [Cost Management](#cost-management)
  - [Cost Attribution](#cost-attribution)
  - [Cost Optimization Strategies](#cost-optimization-strategies)
  - [Cost Visibility](#cost-visibility)
  - [Cost Governance](#cost-governance)
- [Related Sections](#related-sections)

---

This section describes the cross-cutting concerns that span multiple components and subsystems of
Catalyst Forge. These concepts are not confined to a single building block or runtime scenario;
instead, they provide foundational capabilities that the entire platform depends on. Understanding
these concepts is essential for reasoning about the platform's security posture, operational model,
and cost structure.

Use this section together with the earlier architectural views when evaluating how specific
components implement these cross-cutting requirements.

---

## Identity & Authentication

Catalyst Forge implements a layered identity model that distinguishes between human users, automated
systems, and workload-to-workload communication. Each layer uses purpose-built authentication
mechanisms appropriate to its trust boundaries and operational requirements.

### Human Identity

Human users authenticate to the platform through the **Identity Service (Keycloak)**, which
federates with **Google** as the upstream identity provider.

**Authentication Flow**:

1. User initiates login via the **Platform CLI** or a platform web interface.
2. Platform redirects to Keycloak, which initiates a Google OIDC flow.
3. User authenticates with Google (including any required MFA).
4. Google issues an OIDC token to Keycloak.
5. Keycloak validates the token, maps the user to platform roles (based on Google Workspace
   groups and organizational unit), and issues a platform-internal token.
6. The platform token is used for subsequent API calls.

**Token Characteristics**:

- Short-lived access tokens (minutes to hours) with refresh capability.
- Tokens encode user identity, tenant membership, and role assignments.
- Tokens are validated by the Platform API on every request.

**Role Mapping**:

| Google Workspace Context | Platform Role | Capabilities |
| :--- | :--- | :--- |
| Platform admin group | Platform Admin | Full platform access; manage clusters and policies |
| Team admin group | Tenant Admin | Manage environments and deployments for owned tenants |
| Team member group | Developer | Deploy to assigned environments; view pipelines and logs |
| External collaborator | Read-only | View pipelines and deployment status for shared projects |

Role mappings are configured in Keycloak and synchronized with Google Workspace group membership.
Changes to group membership are reflected in platform permissions within the token refresh window.

### System Identity (CI/CD and Automation)

Automated systems authenticate using **GitHub OIDC tokens** issued during GitHub Actions workflow
execution. This eliminates the need for long-lived secrets in CI/CD pipelines.

**Authentication Flow**:

1. GitHub Actions workflow requests an OIDC token from GitHub's token endpoint.
2. Workflow calls the Platform API, presenting the GitHub OIDC token.
3. Platform API validates the token against GitHub's OIDC provider.
4. Identity Service exchanges the GitHub token for a platform-internal service token.
5. The service token authorizes the workflow to perform pipeline operations.

**Token Claims Used for Authorization**:

- `repository`: Identifies the source repository triggering the pipeline.
- `ref`: Branch or tag that triggered the workflow.
- `workflow`: Name of the workflow file.
- `actor`: GitHub user who triggered the workflow.

These claims are used to scope permissions: a pipeline triggered from repository A cannot deploy
to environments owned by repository B unless explicitly configured.

### Workload Identity (Service-to-Service)

Workloads running on Runtime Clusters authenticate to each other and to cloud services using
**SPIFFE-compatible identities**. These identities are encoded as X.509 certificates with a
SPIFFE ID in the Subject Alternative Name (SAN) field.

**Identity Format**:

```
spiffe://<trust-domain>/<workload-identifier>
```

Example:
```
spiffe://catalyst-forge.example.com/ns/team-alpha-prod/sa/api-server
```

**Certificate Issuance**:

- **Istio** (service mesh) manages workload certificate lifecycle.
- Istio's certificate authority is integrated with **AWS Private CA (PCA)**.
- AWS PCA issues short-lived certificates (hours) that are automatically rotated.
- Certificates are injected into workload pods by the Istio data plane.

**mTLS Enforcement**:

- All service-to-service traffic within Runtime Clusters is encrypted with mTLS.
- Istio's `PeerAuthentication` policies enforce mTLS; plaintext connections are rejected.
- Authorization policies can reference SPIFFE IDs to implement fine-grained access control.

### Build Worker Identity

External Build Servers (Hetzner) authenticate to the Platform Cluster using X.509 certificates
issued by the platform's **Sub CA** (AWS PCA).

**Certificate Lifecycle**:

1. When a build worker is provisioned, it generates a private key and certificate signing
   request (CSR).
2. The CSR is submitted to the Platform API (via a bootstrap token or manual approval).
3. Platform API submits the CSR to AWS PCA, which issues a signed certificate.
4. The worker uses the certificate to establish mTLS connections to the Platform Cluster.
5. Certificates are short-lived (days) and rotated automatically before expiration.

**Trust Model**:

- Build workers can only communicate with the Platform Cluster; they cannot reach Runtime
  Clusters or production workloads directly.
- The Platform Cluster validates worker certificates against the Sub CA trust chain.
- Revoked certificates are rejected via CRL or OCSP checks.

### Identity Summary

| Identity Type | Authentication Method | Token/Certificate Lifetime | Trust Anchor |
| :--- | :--- | :--- | :--- |
| Human users | Google OIDC → Keycloak | Minutes to hours | Keycloak (federated to Google) |
| CI/CD pipelines | GitHub OIDC | Minutes | GitHub OIDC provider |
| Workloads | SPIFFE X.509 (Istio) | Hours | AWS PCA |
| Build workers | X.509 client certificates | Days | AWS PCA (Sub CA) |

---

## Security & Compliance

Security in Catalyst Forge is implemented through defense-in-depth: multiple overlapping controls
ensure that a failure in one layer does not compromise the entire system. This section describes
the key security domains and their implementation.

### Network Security

Network security follows a **zero-trust model** where no network location is inherently trusted.
All traffic is authenticated and encrypted, regardless of whether it traverses public or private
networks.

**Network Segmentation**:

- **Transit Gateway** isolates VPCs while enabling controlled connectivity.
- **Egress VPC** centralizes outbound traffic, enabling consistent filtering and logging.
- **VPC Security Groups** restrict traffic to required ports and protocols.
- **Kubernetes Network Policies** (enforced by Capsule and Istio) isolate tenant namespaces.

**Encryption in Transit**:

| Traffic Path | Encryption | Certificate Authority |
| :--- | :--- | :--- |
| Public internet → Ingress Gateway | TLS 1.2+ | Let's Encrypt (ACME) |
| Service-to-service (in-cluster) | mTLS | AWS PCA (via Istio) |
| Platform Cluster → Build Workers | mTLS | AWS PCA (Sub CA) |
| Platform Cluster → AWS APIs | TLS 1.2+ | AWS public CA |
| GitOps Operator → GitHub | TLS 1.2+ | Public CA |

**Egress Controls**:

- All outbound traffic routes through the Egress VPC.
- NAT Gateways provide a fixed set of egress IPs for allowlisting with external services.
- Future enhancement: Egress filtering via proxy or firewall for URL-level controls.

### Multi-Tenant Isolation

Runtime Clusters host multiple tenants on shared infrastructure. **Capsule** enforces isolation
boundaries to prevent cross-tenant access and resource contention.

**Isolation Boundaries**:

| Boundary | Enforcement Mechanism | Description |
| :--- | :--- | :--- |
| Namespace | Kubernetes + Capsule | Each environment is a dedicated namespace |
| Network | NetworkPolicy | Pods cannot communicate across tenant namespaces by default |
| Resources | ResourceQuota + LimitRange | Tenants cannot exceed allocated CPU, memory, or object counts |
| Visibility | Capsule RBAC | Tenants cannot list or access resources in other namespaces |
| Node pools | Karpenter NodePools | Optional: dedicated node pools for sensitive workloads |

**Capsule Tenant Model**:

- A **Tenant** resource represents an application team or bounded domain.
- Tenants own one or more **namespaces** (environments) on Runtime Clusters.
- Capsule automatically applies policies to tenant namespaces:
  - Default network policies denying cross-namespace traffic.
  - Resource quotas preventing resource exhaustion.
  - RBAC bindings granting tenant members access to their namespaces only.

**Exceptions and Escalations**:

- Cross-tenant communication (e.g., shared services) requires explicit NetworkPolicy rules
  approved by the SRE team.
- Workloads with strict compliance requirements may be deployed to dedicated Runtime Clusters
  rather than shared clusters.

### Supply Chain Security

Catalyst Forge implements supply chain security controls to ensure that only trusted, verified
artifacts are deployed to production.

**Artifact Provenance**:

- Every artifact built by the CI/CD Engine is accompanied by an **Artifact OCI tracking image**.
- Tracking images contain:
  - **SBOM (Software Bill of Materials)**: Dependencies and their versions.
  - **Build attestations**: Cryptographic proof of build environment and inputs.
  - **Signatures**: Artifacts are signed using keys managed by the platform.

**Image Signing and Verification**:

- Container images are signed during the Publishing phase using **Sigstore/Cosign** (or
  equivalent).
- Signatures are stored alongside images in ECR.
- Admission controllers on Runtime Clusters can verify signatures before allowing pod creation.
- Unsigned or tampered images are rejected.

**Base Image Management**:

- The SRE team maintains a set of approved base images for common workload types.
- Base images are scanned for vulnerabilities and updated on a regular cadence.
- Application teams are encouraged (or required, for production) to use approved base images.

**Dependency Scanning**:

- CI pipelines include vulnerability scanning of dependencies (container layers, language
  packages).
- Critical vulnerabilities can block artifact publishing (configurable per project).
- Scan results are recorded in the Artifact OCI tracking image for audit purposes.

### Audit and Compliance

The platform provides comprehensive audit trails to support compliance requirements and incident
investigation.

**Audit Data Sources**:

| Source | Data Captured | Retention |
| :--- | :--- | :--- |
| Git repositories | All configuration changes (commits, PRs) | Indefinite (Git history) |
| Platform API | API calls, authentication events, entity changes | Configurable (Postgres) |
| Pipeline logs | Build outputs, test results, deployment actions | Configurable (Logging Service) |
| GitOps reconciliation | Sync events, drift detection, remediation | Observability provider |
| Kubernetes audit logs | API server operations on clusters | Observability provider |
| AWS CloudTrail | AWS API calls from Crossplane and platform components | Per AWS account policy |

**Traceability**:

From a single deployment, operators can trace:

1. The **commit SHA** that triggered the pipeline.
2. The **pipeline run** that built and published the artifacts.
3. The **release** that packaged the Kubernetes manifests.
4. The **GitOps sync** that applied the release to the cluster.
5. The **Crossplane reconciliation** that generated the runtime resources.

This end-to-end traceability is achieved through consistent labeling and annotation of resources
with commit SHAs, pipeline run IDs, and release identifiers.

**Compliance Frameworks**:

The platform's security controls are designed to support common compliance frameworks. Specific
mappings depend on organizational requirements, but the architecture provides:

- **SOC 2**: Audit logging, access controls, change management via Git.
- **PCI DSS**: Network segmentation, encryption in transit, access logging.
- **HIPAA**: Encryption, audit trails, access controls (when combined with appropriate data
  handling policies).

---

## Secret Management

Secrets in Catalyst Forge follow a strict lifecycle: they are created in a secure secret store,
synchronized to Kubernetes clusters on demand, and never stored in Git or application code.

### Secret Storage Architecture

**AWS Secrets Manager** is the primary secret store for all platform and application secrets.
Secrets are organized hierarchically:

```
/<environment>/<service>/<secret-name>
```

Example:
```
/team-alpha-prod/api-server/database-credentials
/team-alpha-prod/api-server/api-keys
/platform/crossplane/aws-credentials
```

**Secret Categories**:

| Category | Owner | Examples |
| :--- | :--- | :--- |
| Platform secrets | SRE team | Crossplane AWS credentials, GitOps deploy keys, Keycloak admin |
| Tenant secrets | Application teams | Database passwords, API keys, TLS certificates |
| Generated secrets | Platform automation | Environment-specific tokens, service account credentials |

### Secret Synchronization

**External Secrets Operator (ESO)** synchronizes secrets from AWS Secrets Manager into Kubernetes
Secrets. Applications consume standard Kubernetes Secrets; they never access AWS Secrets Manager
directly.

**Synchronization Flow**:

1. Application team creates an **ExternalSecret** resource in their namespace (via GitOps).
2. ExternalSecret specifies which secret(s) to fetch from AWS Secrets Manager.
3. ESO authenticates to AWS using IRSA (IAM Roles for Service Accounts).
4. ESO fetches the secret value and creates a corresponding Kubernetes Secret.
5. ESO periodically refreshes the Kubernetes Secret to pick up rotations.

**ExternalSecret Example**:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: team-alpha-prod
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: database-credentials
    creationPolicy: Owner
  data:
    - secretKey: username
      remoteRef:
        key: /team-alpha-prod/api-server/database-credentials
        property: username
    - secretKey: password
      remoteRef:
        key: /team-alpha-prod/api-server/database-credentials
        property: password
```

### Secret Access Controls

**AWS IAM Policies** restrict which secrets each service account can access:

- ESO's service account can only access secrets matching the tenant's path prefix.
- Cross-tenant secret access is not permitted.
- Platform secrets are accessible only to platform service accounts.

**Kubernetes RBAC** restricts which pods can mount which secrets:

- Capsule ensures tenants can only create ExternalSecrets referencing their own secrets.
- Pods can only mount Secrets in their own namespace.

### Secret Rotation

Secrets should be rotated regularly to limit the impact of potential exposure.

**Rotation Strategy**:

| Secret Type | Rotation Frequency | Mechanism |
| :--- | :--- | :--- |
| Database credentials | 30–90 days | AWS Secrets Manager automatic rotation |
| API keys | Per policy | Manual rotation with ESO refresh |
| TLS certificates (internal) | Hours | Automatic (Istio + AWS PCA) |
| TLS certificates (public) | 90 days | Automatic (cert-manager + Let's Encrypt) |
| Service account tokens | Hours | Kubernetes automatic rotation |

**Rotation Flow**:

1. Secret is rotated in AWS Secrets Manager (manually or via Lambda rotation function).
2. ESO detects the change on its next refresh interval.
3. ESO updates the Kubernetes Secret with the new value.
4. Applications pick up the new secret (via volume mount refresh or pod restart, depending on
   configuration).

### Secrets in CI/CD Pipelines

Build pipelines may require secrets for authentication to registries, APIs, or other services.

**Pipeline Secret Handling**:

- Pipeline secrets are stored in AWS Secrets Manager under a dedicated path.
- Workers fetch secrets on demand using temporary credentials.
- Secrets are never written to pipeline logs (log scrubbing is enabled).
- Secrets are not persisted on build workers beyond the lifetime of the task.

**Prohibited Practices**:

- Secrets must never be committed to Git repositories.
- Secrets must not be passed as environment variables in GitOps manifests.
- Secrets must not be embedded in container images.

---

## Cost Management

Catalyst Forge implements cost management as a platform capability, enabling visibility,
attribution, and optimization of cloud spend across all tenants and environments.

### Cost Attribution

All cloud resources created by the platform are tagged for cost attribution. Tags enable
FinOps reporting and chargeback/showback models.

**Standard Tags**:

| Tag Key | Description | Example Value |
| :--- | :--- | :--- |
| `platform` | Identifies resources managed by Catalyst Forge | `catalyst-forge` |
| `tenant` | Owning team or business unit | `team-alpha` |
| `environment` | Deployment environment | `team-alpha-prod` |
| `service` | Application or service name | `api-server` |
| `cluster` | Runtime Cluster name | `runtime-us-west-2` |
| `cost-center` | Business cost center (if applicable) | `engineering-12345` |

**Tag Enforcement**:

- Crossplane Compositions automatically apply tags to all provisioned AWS resources.
- Karpenter applies tags to dynamically provisioned EC2 instances.
- Resources without required tags are flagged in cost reports.

### Cost Optimization Strategies

The platform implements several strategies to minimize cloud costs while maintaining performance
and availability.

**Hybrid Build Infrastructure**:

- Compute-intensive CI workloads run on **Hetzner bare-metal servers**, which offer
  significantly better price-performance than cloud VMs for build workloads.
- The Platform Cluster (AWS) remains right-sized for control plane operations.
- Build workers scale based on queue depth; idle workers can be terminated.

**Autoscaling and Right-Sizing**:

| Resource | Scaling Strategy | Scale-to-Zero |
| :--- | :--- | :--- |
| Runtime Cluster nodes | Karpenter (demand-based) | Yes (non-production) |
| Application pods | HPA (Horizontal Pod Autoscaler) | Configurable per workload |
| Build workers | Queue depth | Yes (when idle) |
| Non-production environments | Scheduled scaling | Optional |

**Karpenter Configuration**:

- Karpenter provisions nodes based on pod scheduling requirements.
- Instance type selection is optimized for cost (Spot instances, graviton, etc.) while meeting
  workload constraints.
- Underutilized nodes are consolidated and terminated.
- Environment-specific NodePools allow different cost/performance trade-offs (e.g., Spot for
  dev, On-Demand for prod).

**Ephemeral Environments**:

- Preview and development environments can be configured with aggressive scale-down policies.
- Scheduled scaling reduces capacity during off-hours.
- TTL-based cleanup removes abandoned environments.

### Cost Visibility

Platform operators and tenant teams have visibility into their cloud spend through integrated
reporting.

**Cost Reporting**:

- AWS Cost Explorer provides aggregate cost views by tag.
- Custom dashboards in the observability provider (Grafana) display cost trends.
- Alerts notify teams when spend exceeds thresholds.

**Tenant Showback**:

- Each tenant can view costs attributed to their environments and services.
- Reports are available via the Platform CLI or dashboards.
- Cost data is refreshed daily (AWS billing data delay).

**Platform Overhead**:

- Shared platform costs (Platform Cluster, Egress VPC, Transit Gateway) are tracked separately.
- These costs can be allocated proportionally to tenants or absorbed as platform overhead,
  depending on organizational policy.

### Cost Governance

**Quotas and Limits**:

- Capsule ResourceQuotas prevent tenants from over-provisioning within their namespaces.
- AWS Service Quotas limit the maximum resources that can be provisioned per account/region.
- Budget alerts notify SRE when projected spend exceeds thresholds.

**Reserved Capacity**:

- For predictable workloads, Reserved Instances or Savings Plans reduce costs.
- The SRE team manages reserved capacity purchases based on utilization data.
- Spot instances are used for interruptible workloads (builds, batch jobs).

**Cost Review Process**:

- Monthly cost reviews identify optimization opportunities.
- Anomaly detection flags unexpected cost increases.
- Unused resources (orphaned EBS volumes, idle load balancers) are identified and cleaned up.

---

## Related Sections

The cross-cutting concepts described in this section are implemented throughout the platform:

| Concept | Primary Sections |
| :--- | :--- |
| Identity & Authentication | Section 5 (Platform Control Plane), Section 6 (Scenario 1: Build Pipeline) |
| Network Security | Section 7 (Network Topology), Section 2 (Technical Constraints) |
| Multi-Tenant Isolation | Section 5 (Cluster Chassis), Section 6 (Scenario 3: Tenant Onboarding) |
| Supply Chain Security | Section 5 (CI/CD Engine), Section 6 (Scenario 1: Build Pipeline) |
| Secret Management | Section 5 (Cluster Chassis), Section 7 (Deployment View) |
| Cost Management | Section 4 (Solution Strategy), Section 7 (External Build Infrastructure) |

---

The cross-cutting concepts described in this section provide the foundational capabilities that
enable Catalyst Forge to operate securely, efficiently, and in compliance with organizational
requirements. These concepts should be considered whenever extending the platform or onboarding
new workloads.
