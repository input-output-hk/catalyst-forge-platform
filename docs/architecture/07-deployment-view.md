# 7. Deployment View (Infrastructure)

## Table of Contents

- [Network Topology](#network-topology)
  - [Transit Gateway (Hub)](#transit-gateway-hub)
  - [Egress VPC Pattern](#egress-vpc-pattern)
  - [Platform VPC](#platform-vpc)
  - [Runtime VPCs](#runtime-vpcs)
  - [Multi-Region Deployment](#multi-region-deployment)
  - [IP Address Management (IPAM)](#ip-address-management-ipam)
- [Cluster Topology](#cluster-topology)
  - [Platform Cluster](#platform-cluster)
  - [Runtime Clusters](#runtime-clusters)
  - [Environment Namespaces](#environment-namespaces)
- [External Build Infrastructure](#external-build-infrastructure)
- [Infrastructure as Code](#infrastructure-as-code)
- [Related Diagrams](#related-diagrams)

---

This section describes the physical deployment topology of Catalyst Forge: where components run,
how they are networked, and how the infrastructure is organized across AWS regions and accounts.
While Section 5 (Building Block View) describes *what* the components are, and Section 6 (Runtime
View) describes *how* they interact, this section focuses on *where* they are deployed and *how*
they are connected.

Use this section together with the `L3_Network_View` and `L3_Deployment` diagrams when reasoning
about infrastructure provisioning, network flows, and operational boundaries.

---

## Network Topology

The network architecture follows a **hub-and-spoke model** centered on AWS Transit Gateway, with
a dedicated **egress VPC** for centralized outbound traffic control. This design provides
consistent security policies, simplified routing, and clear cost attribution across all platform
and workload traffic.

### Transit Gateway (Hub)

**AWS Transit Gateway** serves as the central routing hub connecting all VPCs in the platform:

- **Platform VPC**: Hosts the Platform Cluster (control plane).
- **Runtime VPCs**: Host Runtime Clusters (workloads), one or more per region.
- **Egress VPC**: Provides centralized internet egress for all VPCs.

All inter-VPC traffic flows through Transit Gateway, enabling:

- **Centralized routing policies**: Traffic rules are defined once at the Transit Gateway level.
- **Simplified peering**: VPCs do not require direct peering; Transit Gateway handles connectivity.
- **Cross-region expansion**: Transit Gateway Peering Attachments connect regions without
  additional VPC peering complexity.

### Egress VPC Pattern

All outbound internet traffic from platform and workload VPCs is routed through a dedicated
**Egress VPC**. This pattern centralizes internet access control and simplifies security monitoring.

**Egress VPC Structure**:

- **Public Subnets** (one per availability zone): Host NAT Gateways with Elastic IPs.
- **Internet Gateway**: Provides the path to the public internet.
- **Transit Gateway Attachment**: Connects the Egress VPC to the Transit Gateway hub.

**Traffic Flow** (outbound):

1. Workload or platform pod initiates outbound connection.
2. Traffic routes to the VPC's Transit Gateway Attachment.
3. Transit Gateway routes traffic to the Egress VPC.
4. NAT Gateway translates the private IP to a public Elastic IP.
5. Traffic exits via the Internet Gateway.

**Benefits**:

- **Centralized egress IPs**: All outbound traffic originates from a known set of Elastic IPs,
  simplifying firewall allowlisting with external services.
- **Centralized logging**: Egress traffic can be logged and monitored in one location.
- **Cost visibility**: Egress costs are isolated to a single VPC for clear attribution.
- **Security controls**: Egress filtering and inspection can be applied uniformly.

**Trade-offs**:

- Adds network hops and potential latency for outbound traffic.
- Egress VPC becomes a chokepoint; NAT Gateway capacity must be sized appropriately.

### Platform VPC

The **Platform VPC** hosts the Platform Cluster and all control plane components:

- **Private Subnets** (across multiple availability zones): EKS node groups for Platform Cluster
  workloads.
- **Transit Gateway Attachment**: Connects to the central Transit Gateway for inter-VPC routing.
- **VPC Endpoints**: AWS PrivateLink endpoints for AWS service access (ECR, S3, Secrets Manager,
  etc.) without traversing the public internet.

**Hosted Components**:

- Platform API, Orchestrator (Argo Workflows), Worker Pool
- GitOps Operator (Argo CD), Crossplane, Platform Operator
- Identity Service (Keycloak), Persistent Datastore (Postgres)
- Task Queue (NATS)

**Network Characteristics**:

- No direct internet ingress (control plane APIs are not publicly exposed, or are exposed via
  a separate controlled ingress path).
- Outbound traffic routes through Egress VPC.
- Connectivity to Runtime VPCs via Transit Gateway.
- Connectivity to External Build Servers (Hetzner) via mTLS over public internet.

### Runtime VPCs

**Runtime VPCs** host the Runtime Clusters where tenant workloads execute. The architecture
supports multiple Runtime VPCs, potentially across different AWS regions.

**Runtime VPC Structure** (per region):

- **Public Subnets** (one per availability zone):
  - AWS Load Balancers for ingress traffic.
  - Internet Gateway for inbound traffic to load balancers.
- **Private Subnets** (one per availability zone):
  - EKS node groups running tenant workloads.
  - Platform services (Istio, Karpenter, External DNS, etc.).
- **Transit Gateway Attachment**: Connects to the central Transit Gateway.
- **AWS Gateway Endpoints**: S3 and DynamoDB access without NAT.

**Traffic Flows**:

- **Ingress**: Public internet → Load Balancer → Istio Ingress Gateway → Application pods
- **Egress**: Application pods → Transit Gateway → Egress VPC → NAT Gateway → Internet
- **Inter-cluster**: Runtime VPC → Transit Gateway → Platform VPC (for control plane operations)

### Multi-Region Deployment

For multi-region deployments, the architecture uses **Transit Gateway Peering**:

- Each region has its own Transit Gateway.
- Transit Gateways are peered across regions.
- Routing tables propagate routes between peered Transit Gateways.

This enables:

- Runtime Clusters in multiple regions managed by a single Platform Cluster.
- Cross-region traffic for disaster recovery or data replication scenarios.
- Consistent network architecture across regions.

### IP Address Management (IPAM)

**AWS VPC IPAM** (IP Address Manager) provides centralized IP address planning:

- Allocates non-overlapping CIDR blocks to each VPC.
- Ensures Runtime VPCs can be added without IP conflicts.
- Tracks IP utilization across the platform.

**CIDR Allocation Strategy**:

- Reserve large blocks for future growth.
- Allocate smaller blocks to individual VPCs from the reserved pool.
- Document allocations to prevent overlap during manual operations.

---

## Cluster Topology

Catalyst Forge uses a **two-tier cluster model**: a single Platform Cluster (control plane) and
one or more Runtime Clusters (data plane). This separation isolates control plane operations
from tenant workloads and provides clear operational boundaries.

### Platform Cluster

The **Platform Cluster** is the central control plane for the entire Catalyst Forge platform.
It is provisioned via Terraform during initial bootstrap and subsequently managed through GitOps.

**Deployment Characteristics**:

| Attribute | Value |
| :--- | :--- |
| **Kubernetes Distribution** | Amazon EKS |
| **Location** | Platform VPC (single region) |
| **Availability** | Multi-AZ deployment (minimum 3 AZs) |
| **Node Groups** | Managed node groups sized for control plane workloads |
| **Bootstrap Method** | Terraform (initial), GitOps (ongoing) |

**Hosted Components** (see Section 5 for details):

- **Platform Control Plane**: Platform API, Orchestrator, Identity Service, Persistent Datastore
- **CI/CD Engine**: Worker Pool, Task Queue (NATS), Logging Service
- **Deployment System**: GitOps Operator (Argo CD), Crossplane, Platform Operator
- **Platform Chassis**: Service mesh control plane, observability agents

**Operational Considerations**:

- High availability is critical; control plane outage blocks new deployments platform-wide.
- Node groups should be sized with headroom for control plane scaling.
- Persistent Datastore (Postgres) may be deployed as managed RDS for operational simplicity.
- Regular backups of Postgres and etcd are required for disaster recovery.

### Runtime Clusters

**Runtime Clusters** host tenant workloads and the platform services that support them. They are
provisioned and managed entirely through Crossplane and GitOps flows—no manual cluster creation
is permitted for production.

**Deployment Characteristics**:

| Attribute | Value |
| :--- | :--- |
| **Kubernetes Distribution** | Amazon EKS |
| **Location** | Runtime VPCs (one or more regions) |
| **Availability** | Multi-AZ deployment (minimum 3 AZs per cluster) |
| **Node Groups** | Karpenter-managed, scales based on workload demands |
| **Provisioning Method** | Crossplane Cluster XR triggered by Cluster CRD |

**Hosted Components**:

- **Cluster Chassis**: Istio, External DNS, External Secrets Operator, Karpenter, Capsule,
  Observability Agents (see Section 5, Cluster Chassis)
- **Crossplane**: Runtime instance for application XR reconciliation
- **Platform XRs/XRDs**: Deployed by Platform Operator during cluster initialization
- **Tenant Workloads**: Application pods in namespaced environments

**Multi-Tenancy Model**:

- Each tenant's environments are represented as **namespaces** on shared Runtime Clusters.
- **Capsule** enforces tenant isolation: resource quotas, network policies, visibility rules.
- **EnvironmentConfig** resources provide environment-specific values to Crossplane Compositions.
- Tenants cannot access or modify resources outside their assigned namespaces.

**Cluster Lifecycle**:

1. Platform Engineer creates Cluster CRD in GitOps Repository.
2. GitOps Operator syncs Cluster CRD to Platform Cluster.
3. Platform Operator detects new Cluster CRD, creates Cluster XR.
4. Crossplane reconciles Cluster XR into AWS APIs (EKS, networking, IAM).
5. Platform Operator deploys platform XRs/XRDs to the new cluster.
6. Cluster Chassis services are deployed via GitOps.
7. Cluster is ready to receive tenant environments.

### Environment Namespaces

Within each Runtime Cluster, tenant environments are organized as **Kubernetes namespaces**:

**Environment Structure**:

```
Runtime Cluster
├── Namespace: env-a
│   ├── EnvironmentConfig (Crossplane)
│   ├── Application XRs
│   └── Application Resources (Deployments, Services, etc.)
├── Namespace: env-b
│   ├── EnvironmentConfig (Crossplane)
│   ├── Application XRs
│   └── Application Resources
└── Platform Namespaces
    ├── istio-system
    ├── karpenter
    ├── external-secrets
    └── ...
```

**Environment Lifecycle**:

1. Platform Engineer (or automation) creates Environment CRD in GitOps Repository.
2. GitOps Operator syncs Environment CRD to Platform Cluster.
3. Platform Operator detects new Environment CRD:
   - Creates the namespace on the target Runtime Cluster.
   - Applies Capsule tenant policies.
   - Creates EnvironmentConfig with environment-specific values.
4. Environment is ready to receive application deployments.

---

## External Build Infrastructure

The **External Build Servers** reside outside AWS, in Hetzner data centers. This hybrid
infrastructure is connected to the Platform Cluster via secure channels.

**Deployment Characteristics**:

| Attribute | Value |
| :--- | :--- |
| **Provider** | Hetzner |
| **Machine Type** | Bare-metal servers optimized for CI workloads |
| **Location** | Hetzner data centers (external to AWS) |
| **Connectivity** | Public internet with mTLS |

**Network Connectivity**:

- Build servers initiate outbound connections to the Platform Cluster.
- No inbound connections from Platform Cluster to build servers are required.
- All traffic is encrypted with mTLS using certificates issued by AWS PCA.
- Build servers connect to NATS (via Worker Pool) for job coordination.

**Security Model**:

- Build servers authenticate using X.509 certificates issued by the platform's Sub CA.
- Certificates are short-lived and rotated regularly.
- Build servers have no direct access to Runtime Clusters or production data.
- Artifacts are pushed to ECR; the Platform Cluster pulls them as needed.

---

## Infrastructure as Code

All infrastructure is defined and managed through code:

| Layer | Tool | Modules/Definitions | Instantiation (Source of Truth) |
| :--- | :--- | :--- | :--- |
| **Bootstrap** (Platform Cluster, base VPCs, foundational AWS resources) | Terraform | Platform Repository (Terraform modules) | GitOps Repository (module instantiation) |
| **Cluster Provisioning** (Runtime Clusters, additional VPCs) | Crossplane | Platform Repository (XRDs/Compositions) | GitOps Repository (XR instances) |
| **Cluster Configuration** (platform services, policies) | GitOps (Argo CD) | Platform Repository (Helm charts, manifests) | GitOps Repository (environment configs) |
| **Application Deployment** (workloads, application infrastructure) | GitOps (Argo CD) + Crossplane | Platform Repository (XRDs) + Source Repositories | GitOps Repository (release manifests) |

**Repository Responsibilities**:

- **Platform Repository**: Contains reusable definitions—Terraform modules for bootstrap,
  Crossplane XRDs and Compositions, Helm charts, and platform service manifests. These are
  versioned and published as platform releases.
- **GitOps Repository**: Contains the instantiation of those definitions—Terraform module
  configurations (source of truth for bootstrap state), Crossplane XR instances, environment
  configurations, and release pointers. This repository is the authoritative record of what
  is deployed.

**Bootstrap vs. Ongoing Management**:

- **Terraform** is used only for initial bootstrap: creating the Platform Cluster, Platform VPC,
  Egress VPC, Transit Gateway, and foundational IAM roles. The Terraform modules live in the
  Platform Repository; their instantiation (with environment-specific values) lives in the
  GitOps Repository.
- **Crossplane and GitOps** manage all ongoing infrastructure: Runtime Clusters, Runtime VPCs,
  databases, storage, and application resources.
- This separation ensures that day-to-day operations do not require Terraform runs, reducing
  operational complexity and enabling self-service provisioning.

---

## Related Diagrams

The following diagrams in `architecture/diagrams/` provide visual representations of the
deployment topology described in this section:

| Diagram | Description |
| :--- | :--- |
| `L3_Network_View.png` | Network topology: VPCs, Transit Gateway, Egress VPC, multi-region layout |
| `L3_Deployment.png` | Cluster topology: Platform Cluster, Runtime Clusters, component placement |
| `L2_Deployment.png` | Deployment system: GitOps flows, Crossplane, environment management |

---

The deployment topology described in this section provides the physical foundation for the
runtime scenarios in Section 6 (Runtime View), the operational procedures in Section 8
(Operational View), and the security model in Section 9 (Cross-cutting Concepts).
