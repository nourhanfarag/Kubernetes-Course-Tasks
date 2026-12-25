# Task 3 — Kubernetes MySQL Replication, RBAC and Helm

## Overview

This assignment extends Task 2 by introducing MySQL source/replica replication, read/write separation in FastAPI, Kubernetes authentication and authorization, NetworkPolicies, and Helm-based application deployment.

## Project Status

Work in progress.

- [x] Environment inspection
- [x] Environment preparation
- [x] Docker image builds and smoke tests
- [x] Image distribution across Minikube nodes
- [x] Client certificates and CSR
- [x] RBAC and developer kubeconfig
- [x] Configuration and persistent storage
- [x] MySQL replication workloads
- [x] FastAPI workloads and networking
- [ ] Helm deployment
- [ ] Integration testing
- [ ] Final documentation

## Environment

| Component | Version / Configuration |
|---|---|
| Operating system | Ubuntu 22.04.5 LTS |
| Docker | 29.10.2 |
| Minikube | 1.39.0 |
| Kubernetes | 1.35.0 |
| Helm | 4.3.3 |
| Container runtime | containerd |
| CNI | Calico |
| Ingress controller | NGINX |
| Nodes | 1 control plane, 2 workers |
| Application namespace | webapp-stack |
| MySQL | 8.4.13 |
| FastAPI | 0.115.6 |

## Container Images

| Image | Purpose |
|---|---|
| webapp-mysql:task3 | GTID-enabled MySQL source and replica instances |
| webapp-api:task3 | FastAPI application with separate read and write database connections |

### Build Images

```bash
docker build -t webapp-mysql:task3 ./mysql
docker build -t webapp-api:task3 ./webapp
```

Run these commands from the Task-3 directory.

### Load Images into Minikube

```bash
minikube -p minikube image load webapp-mysql:task3
minikube -p minikube image load webapp-api:task3
```

### Verify Image Distribution

```bash
for node in minikube minikube-m02 minikube-m03
do
    echo "=== $node ==="
    minikube -p minikube ssh --node "$node" -- \
      "sudo crictl images | grep webapp"
done
```

Both Task 3 images were successfully loaded and verified on all three nodes.

### Image Smoke Tests

- MySQL executable and version verified.
- Replication configuration and initialization files verified.
- Bash initialization script syntax validated.
- FastAPI dependencies verified.
- FastAPI non-root execution verified using UID 10001.
- Application import verified.
- Health endpoint returned HTTP 200.

Live database replication and Kubernetes integration testing will be performed after deployment.

## Data Protection

The existing Task 2 database was backed up before migration. The backup is stored outside the Git repository, and its SHA-256 checksum was verified.

Backup restoration testing remains pending.

Private keys, certificates, kubeconfig files, database backups and real credentials must not be committed to Git.

## Screenshots

### Container Image Verification

![Task 3 images available on all Minikube nodes](screenshots/01-task3-images.png)

## References

- [Official Kubernetes Course Task 3](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-3)
- [Session 3 Learning Resources](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/resource/session-3)

The application and MySQL source implementations are based on the official instructor-provided Task 3 source files.

## Developer Authentication — Kubernetes Client Certificate

### Objective

Create a dedicated Kubernetes developer identity using X.509 client certificate authentication, separate from the existing Minikube administrator identity.

### Developer Identity

| Attribute | Value |
|---|---|
| Username (CN) | dev-user |
| Organization (O) | webapp-devs |
| Authentication method | X.509 client certificate |
| Key algorithm | RSA 2048-bit |
| Certificate signer | kubernetes.io/kube-apiserver-client |
| Certificate issuer | minikubeCA |
| Certificate validity | December 18, 2026 – December 18, 2027 |

### Implementation

1. Generated an RSA private key using OpenSSL.
2. Generated a PKCS#10 Certificate Signing Request with the required username and organization.
3. Verified the CSR signature and public key fingerprint.
4. Created the Kubernetes CertificateSigningRequest manifest.
5. Validated the manifest using a server-side dry run.
6. Submitted and approved the CSR using the Minikube administrator context.
7. Extracted the signed certificate from the Kubernetes API.
8. Verified certificate trust, client authentication purpose, and private key consistency.
9. Successfully authenticated to the Kubernetes API server using the developer credentials.

### Verification Results

| Test | Result |
|---|---|
| CSR signature validation | Passed |
| CSR approval and issuance | Approved,Issued |
| Certificate trust verification | Passed |
| Private key and certificate matching | Passed |
| Credential file permissions | 600 |
| Authenticated username | dev-user |
| Authenticated groups | webapp-devs, system:authenticated |

### Security Considerations

- Private credentials are stored outside the Git repository.
- Private credential directories use permission 700.
- Private credential files use permission 600.
- The public CSR manifest is retained in the repository for documentation.
- The developer identity does not belong to the system:masters group.
- The administrator kubeconfig remains unchanged.
- Authentication has been verified independently of administrator credentials.
- Application-specific authorization will be configured using RBAC in the next phase.

### Evidence

![Developer certificate approval and issuance](screenshots/02-csr-approved.png)

### Status

Developer certificate authentication is complete. RBAC authorization and the dedicated developer kubeconfig are pending.

## Developer Authorization — Kubernetes RBAC and Kubeconfig

### Objective

Configure a dedicated developer identity with the permissions required to manage the Task 3 application using Kubernetes and Helm, without granting unrestricted administrator access.

### RBAC Architecture

The authenticated `dev-user` identity receives permissions through two independent RBAC bindings.

| Resource | Name | Scope |
|---|---|---|
| Role | `webapp-developer` | `webapp-stack` |
| RoleBinding | `webapp-developer-binding` | `webapp-stack` |
| ClusterRole | `pv-manager` | Cluster-wide |
| ClusterRoleBinding | `pv-manager-binding` | Cluster-wide |

Both bindings reference the individual `dev-user` identity.

### Namespaced Permissions

The `webapp-developer` Role defines the following permissions within the `webapp-stack` namespace:

| API Group | Resources | Permissions |
|---|---|---|
| Core | Pods, Services, ConfigMaps, Secrets, PVCs | All |
| apps | Deployments, ReplicaSets | All |
| networking.k8s.io | NetworkPolicies, Ingresses | All |
| Core | pods/log | get |
| Core | pods/exec, pods/attach, pods/portforward | get, create |
| Core | Events, Endpoints | get, list, watch |

### Cluster-Level Permissions

The `pv-manager` ClusterRole grants all verbs for PersistentVolumes.

PersistentVolumes are cluster-scoped resources and cannot be managed through a namespaced Role alone. These permissions allow the developer to manage the PersistentVolume required by the application Helm chart.

### RBAC Manifests

The authorization configuration is maintained in the following files:

- `rbac/role.yaml`
- `rbac/rolebinding.yaml`
- `rbac/clusterrole.yaml`
- `rbac/clusterrolebinding.yaml`

The manifests were applied using the existing Minikube administrator identity. Both bindings were verified to reference the correct roles and developer identity.

### Dedicated Developer Kubeconfig

A separate kubeconfig was generated using the client certificate and private key issued during the authentication phase.

| Configuration | Value |
|---|---|
| Cluster | `k8s-lab` |
| User | `dev-user` |
| Context | `dev-user@k8s-lab` |
| Default namespace | `webapp-stack` |
| Authentication | X.509 client certificate |
| Credential storage | Embedded |
| File permissions | `600` |

The developer kubeconfig is stored outside the Git repository:

`~/kubernetes-task3-private/kubeconfig/dev-user.kubeconfig`

The existing administrator context remains `minikube`.

Developer commands explicitly select the dedicated kubeconfig:

```bash
DEV_KUBECONFIG="$HOME/kubernetes-task3-private/kubeconfig/dev-user.kubeconfig"

kubectl --kubeconfig="$DEV_KUBECONFIG" get pods
```

### Authorization Verification

Authorization was tested using the actual developer kubeconfig and `kubectl auth can-i`.

| Test Category | Passed | Failed |
|---|---:|---:|
| Positive authorization tests | 20 | 0 |
| Negative authorization tests | 10 | 0 |
| Total | 30 | 0 |

The positive tests confirmed permissions for application management, configuration, networking, storage, logs and container interaction.

The negative tests confirmed that the developer cannot directly perform the tested unauthorized operations, including:

- Listing cluster Nodes.
- Creating Roles, RoleBindings, ClusterRoles or ClusterRoleBindings.
- Creating Deployments in the default namespace.
- Reading Secrets in the kube-system namespace.
- Deleting namespaces.
- Deleting application Events.
- Creating CertificateSigningRequests.

### Functional Verification

Actual read-only Kubernetes commands were executed using the developer identity.

| Verification | Result |
|---|---|
| List application Deployments | Passed |
| List application Pods | Passed |
| List application Services | Passed |
| List PersistentVolumeClaims | Passed |
| Read the existing PersistentVolume | Passed |
| Attempt to list Nodes | Forbidden — expected |

All existing Task 2 Pods remained Running and Ready, and the existing PV and PVC remained Bound.

### Security Considerations

- The administrator and developer kubeconfigs are maintained separately.
- Private keys, client certificates and the developer kubeconfig are stored outside the Git repository.
- The developer kubeconfig is protected with file permissions of `600`.
- The developer was not assigned the `cluster-admin` role.
- TLS certificate verification remains enabled.
- Both positive and negative authorization tests were performed.
- Cluster-wide PersistentVolume management and namespace-wide Secret access are intentional lab requirements.
- Production environments would require more restrictive storage permissions, admission controls and credential management.
- The authorization tests verify selected direct API permissions and do not constitute a comprehensive privilege-escalation audit.

### Evidence

![Developer RBAC authorization verification](screenshots/03-developer-rbac.png)

### Status

Developer authentication, RBAC authorization and dedicated kubeconfig configuration are complete.

All 30 authorization tests passed. The developer identity is ready for the subsequent application deployment workflow, subject to Helm and application integration verification.

## Application Configuration and Persistent Storage

### Overview

Task 3 introduces separate MySQL read and write endpoints, replication credentials, and independent data directories for three MySQL instances.

The application configuration and storage manifests were prepared and validated locally before Helm integration. No Task 3 application resources were applied during this phase.

### Configuration Manifests

| File | Resource | Purpose |
|---|---|---|
| `manifests/01-webapp-config.yaml` | ConfigMap | Non-sensitive application configuration |
| `manifests/02-mysql-secret.example.yaml` | Secret example | Documents required credential keys |
| `manifests/03-mysql-pv.yaml` | PersistentVolume | Defines node-local persistent storage |
| `manifests/04-mysql-pvc.yaml` | PersistentVolumeClaim | Requests and binds persistent storage |

### Application ConfigMap

The `webapp-config` ConfigMap was updated to support separate database read and write endpoints.

| Configuration key | Value |
|---|---|
| APP_TITLE | hello in MLOPS MENA COMMUNITY |
| APP_ENV | dev |
| MYSQL_WRITE_HOST | mysql-write |
| MYSQL_READ_HOST | mysql-read |
| MYSQL_PORT | 3306 |
| MYSQL_DATABASE | webapp |

The legacy `MYSQL_HOST` key was removed because the Task 3 FastAPI application uses separate read and write database hosts.

The application will consume the ConfigMap through `envFrom`.

### Secret Management

The `mysql-secret` resource requires four credential keys:

| Secret key | Purpose |
|---|---|
| root-password | MySQL administrative authentication |
| app-user | Application database username |
| app-password | Application database authentication |
| replication-password | MySQL replication authentication |

The three existing Task 2 credential values were preserved, and the replication password was added according to the assignment requirements.

Security precautions:

- The public repository contains only an example Secret manifest with placeholder values.
- Actual credentials are stored outside the repository in a private local workspace.
- The private Secret file has permissions `600`.
- Credential values were not printed during validation.
- Git ignore protection was verified for actual Secret filenames.
- Base64 encoding is not treated as encryption.

The example Secret manifest must not be deployed with placeholder values.

### Persistent Storage Configuration

The PersistentVolume and PersistentVolumeClaim definitions were reused from Task 2, as required by the assignment.

| Property | Configuration |
|---|---|
| PersistentVolume | mysql-pv |
| PersistentVolumeClaim | mysql-pvc |
| PVC namespace | webapp-stack |
| Advertised capacity | 2Gi |
| Requested capacity | 2Gi |
| Access mode | ReadWriteOnce |
| Volume mode | Filesystem |
| StorageClass | manual |
| Reclaim policy | Retain |
| Storage type | hostPath |
| Physical storage path | /data/webapp-mysql |
| Storage node | minikube-m02 |

The PVC explicitly references `mysql-pv` through `volumeName`.

### Planned MySQL Directory Isolation

All three MySQL instances will consume the same PVC while mounting independent data directories.

| MySQL instance | Mount configuration | Physical directory |
|---|---|---|
| Source | `subPath: write` | `/data/webapp-mysql/write` |
| Read replica | `subPathExpr: read/$(POD_NAME)` | `/data/webapp-mysql/read/<pod-name>` |

The source uses a fixed data directory, while each read replica uses a directory derived from its Pod name.

The PV node affinity restricts the MySQL workloads to `minikube-m02`.

### Validation Results

All prepared manifests passed client-side Kubernetes validation.

The PV and PVC manifests were also compared against their Task 2 equivalents and confirmed to be identical.

Additional automated compatibility checks produced the following results:

| Validation category | Passed | Failed |
|---|---:|---:|
| Namespace compatibility | 2 | 0 |
| Storage compatibility | 8 | 0 |
| Application configuration | 5 | 0 |
| Secret compatibility | 2 | 0 |
| Existing credential preservation | 3 | 0 |
| **Total** | **20** | **0** |

All cross-resource compatibility and credential preservation checks passed.

### Engineering Limitations

- The shared hostPath volume is tied to a single Kubernetes node.
- The architecture provides replication and read scaling but does not provide node-level high availability.
- The advertised 2Gi hostPath capacity does not enforce a filesystem quota.
- Deployment-based read replicas may create new data directories when replacement Pods receive new names.
- Node memory availability must be monitored when running all three MySQL instances.
- The Retain reclaim policy does not replace a database backup.
- Static validation does not establish successful runtime storage mounting or replication.

### Phase Status

Configuration and persistent storage preparation is complete.

The existing Task 2 application and database storage were not modified during this phase. The database backup restoration test remains pending and must be completed before destructive migration.

The prepared manifests will be integrated into the Helm chart during the deployment phase.

## MySQL Workload Architecture — Source and Read Replicas

The MySQL workload architecture separates database write operations from read operations using one writable source and two read replicas.

All MySQL instances use the instructor-provided `webapp-mysql:task3` container image. Their behavior is configured at runtime through environment variables.

### Workload Configuration

| Component | Resource Type | Replicas | Responsibility |
|---|---|---:|---|
| mysql-write | Deployment | 1 | Writable MySQL source |
| mysql-write | ClusterIP Service | — | Routes connections to the source |
| mysql-read | Deployment | 2 | MySQL read replicas |
| mysql-read | ClusterIP Service | — | Routes connections to ready read replicas |

Both Services expose TCP port 3306 within the `webapp-stack` namespace.

The source Deployment uses the Recreate update strategy to avoid overlapping source instances during normal Deployment updates. The replica Deployment uses the default RollingUpdate strategy.

### Prepared Manifests

| File | Responsibility |
|---|---|
| `manifests/05-mysql-write-deployment.yaml` | MySQL source workload |
| `manifests/06-mysql-write-service.yaml` | Source Service discovery |
| `manifests/07-mysql-read-deployment.yaml` | MySQL replica workloads |
| `manifests/08-mysql-read-service.yaml` | Read replica Service discovery |

### Replication Configuration

The instructor-provided MySQL configuration enables GTID-based replication, binary logging and GTID consistency enforcement.

The source initializes the application database, application account, replication account and initial schema.

The read replicas connect to the source through the `mysql-write` Service using GTID auto-positioning. Replication credentials are referenced from the Kubernetes Secret rather than embedded directly in the workload manifests.

Each replica uses the Kubernetes Downward API to obtain its Pod name and IP address. The initialization script uses the Pod IP to calculate a replication server ID.

The replica initialization process enables `super_read_only` to restrict direct client writes.

### Read/Write Traffic Separation

| Operation | Application configuration | Service | Backend |
|---|---|---|---|
| Write | MYSQL_WRITE_HOST | mysql-write | MySQL source |
| Read | MYSQL_READ_HOST | mysql-read | MySQL read replicas |

Service selectors distinguish database roles using the `app: mysql` label combined with either `role: write` or `role: read`.

Kubernetes Services route TCP connections. SQL operation selection is handled by the application, while database write restrictions are enforced by MySQL.

### Persistent Storage

All three MySQL instances reference the same `mysql-pvc` PersistentVolumeClaim, which is associated with the `mysql-pv` PersistentVolume.

The PersistentVolume uses local hostPath storage on `minikube-m02`.

Database files are isolated using separate volume subdirectories:

- Source: `write/`
- Read replicas: `read/$(POD_NAME)`

The source uses a static `subPath`, while read replicas use `subPathExpr` to generate independent directories from their Pod names.

### Configuration Validation

All four MySQL workload manifests passed Kubernetes server-side dry-run validation using the restricted developer kubeconfig.

| Validation | Result |
|---|---|
| MySQL source Deployment API validation | Passed |
| MySQL write Service configuration | 8/8 |
| MySQL replica Deployment configuration | 22/22 |
| MySQL read Service configuration | 12/12 |
| MySQL architecture integration | 18/18 |
| Total Phase 6 automated configuration checks | 60/60 |

Integration validation confirmed consistent namespaces, workload roles, replica counts, container images, replication credential references, Service selectors, application hostnames, PVC references and storage isolation.

The validation scripts were executed locally using the system Python interpreter and PyYAML. Actual credentials were not exposed by the validation scripts.

### Engineering Decisions and Limitations

This architecture follows the assignment requirements and is intended for a local Kubernetes learning environment.

- All database instances depend on one worker node and its local storage.
- Automatic source promotion and database failover are not implemented.
- Asynchronous replication can introduce stale reads.
- Basic MySQL health probes do not verify replication thread health.
- Deployment-based replica replacement can leave unused storage directories.
- Replica initialization depends on the availability of required source transaction history.
- Node memory capacity must be reassessed before deployment.
- Encrypted replication transport and explicit workload resource limits are not configured.

### Deployment Status

The MySQL workload manifests have been prepared and validated but have not been applied to the cluster.

The existing Task 2 application and database remain preserved.

Task 3 application resources will be packaged and deployed through Helm in a later phase. Actual replication health, read-only behavior, storage initialization and application connectivity will be verified after deployment.

The Task 2 database backup restoration test remains pending before destructive migration activities.

## FastAPI Application Workloads and Network Security

### Overview

The application layer extends the Task 2 FastAPI workload to support the Task 3 MySQL source and read replica architecture.

The application is designed to run with two FastAPI replicas using the `webapp-api:task3` image. Database read and write operations are routed through independent MySQL Services.

### Application and Networking Manifests

| Manifest | Responsibility |
|---|---|
| `09-webapp-deployment.yaml` | Defines two FastAPI replicas and their configuration dependencies. |
| `10-webapp-service.yaml` | Provides a stable ClusterIP endpoint on port 80, forwarding traffic to container port 8000. |
| `11-webapp-ingress.yaml` | Defines HTTP routing through the NGINX Ingress controller. |
| `12-mysql-networkpolicy.yaml` | Restricts incoming MySQL connections to permitted application and database workloads. |

### Application Configuration

The FastAPI Deployment receives non-sensitive configuration from the `webapp-config` ConfigMap and database credentials from the `mysql-secret` Secret.

The application uses the following database endpoints:

- `MYSQL_WRITE_HOST=mysql-write`
- `MYSQL_READ_HOST=mysql-read`
- `MYSQL_PORT=3306`

Write operations are directed to the MySQL source, while read operations are directed to the read replica Service.

The legacy `MYSQL_HOST` configuration has been removed.

### HTTP Traffic Routing

The intended application request path is:

```text
Browser / HTTP Client
        |
NGINX Ingress Controller
        |
webapp-ingress
        |
webapp-api Service (80)
        |
FastAPI Pods (8000)
        |
        +-- Write requests --> mysql-write:3306
        |
        +-- Read requests ---> mysql-read:3306
```

The application Service and Ingress configurations are reused from Task 2 because their existing routing contracts remain compatible with the Task 3 application.

The FastAPI Deployment uses HTTP readiness and liveness probes against the `/health` endpoint.

### MySQL Network Security

The `mysql-allow-app` NetworkPolicy selects all MySQL Pods in the `webapp-stack` namespace using the `app: mysql` label.

The policy permits incoming TCP connections on port 3306 from:

- FastAPI Pods labeled `app: webapp-api`.
- MySQL Pods labeled `app: mysql`, allowing replication connections.

Both permitted source selectors are restricted to the policy's namespace.

The policy introduces ingress isolation only. It does not introduce egress restrictions or select FastAPI Pods.

Calico provides the cluster's NetworkPolicy enforcement capability.

### Configuration Validation

All four application and networking manifests successfully passed server-side dry-run validation using the restricted `dev-user` identity.

The following static configuration checks were completed:

| Validation | Result |
|---|---|
| FastAPI Deployment | 24/24 passed |
| FastAPI Service | 12/12 passed |
| Ingress | 15/15 passed |
| MySQL NetworkPolicy | 22/22 passed |
| Complete architecture integration | 24/24 passed |
| **Total** | **97/97 passed** |

The architecture integration validation covered all 12 application manifests, including:

- Resource identities and namespace consistency.
- Workload replica counts and container images.
- ConfigMap and Secret references.
- Application read and write routing.
- Service selectors and container port mappings.
- MySQL replication source configuration.
- PersistentVolume and PersistentVolumeClaim relationships.
- Independent database storage directories.
- NetworkPolicy compatibility with application and replication traffic.

Across Phases 5–7, a cumulative total of 177 static configuration checks passed, with some overlapping validation coverage.

### Engineering Decisions and Limitations

- The application uses the existing Task 2 Service and Ingress routing configurations.
- FastAPI uses the default RollingUpdate Deployment strategy.
- MySQL protection is implemented using a single ingress NetworkPolicy.
- MySQL-to-MySQL connectivity is permitted to support replication.
- The policy uses label-based workload selection and does not provide authenticated workload identity.
- Egress isolation and transport encryption are outside the current assignment scope.
- The application health endpoint does not independently verify database availability.
- Static validation does not establish actual application availability, replication health or NetworkPolicy enforcement.

### Deployment Status

All 12 application manifests have been prepared and statically validated.

No Task 3 application manifests have been manually applied to the cluster. The existing Task 2 workloads remain preserved.

The next phase will package the application resources into a Helm chart, validate the rendered templates and prepare the environment for controlled deployment.

Actual MySQL replication, application read/write operations, persistent storage behavior, NetworkPolicy enforcement and Helm lifecycle operations remain subject to runtime verification.

The Task 2 database backup restoration test and node memory assessment must be completed before destructive cleanup and Task 3 deployment.

## Helm Chart Implementation and Validation

The Task 3 Kubernetes manifests were converted into a configurable Helm application chart located at `Task-3/webapp-stack/`.

### Chart configuration

| Property | Value |
|---|---|
| Chart name | `webapp-stack` |
| Chart API version | `v2` |
| Chart version | `0.1.0` |
| Application version | `task3` |
| Intended release | `webapp` |
| Intended namespace | `webapp-stack` |
| Kubernetes templates | 12 |

The chart parameterizes application and database image repositories, image tags, pull policies, replica counts, application configuration, replication username and storage capacity.

The original Kubernetes manifests are retained as the reference implementation.

### Default workload topology

- FastAPI: two replicas using `webapp-api:task3`.
- MySQL write source: one replica using `webapp-mysql:task3`.
- MySQL read replicas: two replicas using `webapp-mysql:task3`.
- Persistent storage: 2Gi PV and PVC.
- Database networking: separate read and write Services with TCP port 3306.
- Application networking: ClusterIP Service and NGINX Ingress.
- Network security: ingress NetworkPolicy protecting MySQL workloads.

### Credential management

Public chart values contain empty credential fields. Actual database credentials are supplied through a private values file maintained outside the repository with file permissions `600`.

The Secret template requires all four credentials before successful normal rendering. A template guard rejects unsupported integer source replica counts.

Rendered manifests containing actual credentials are also maintained outside the repository with restricted permissions.

No actual credentials are committed to Git.

### Validation results

| Validation | Result |
|---|---|
| Helm structure validation | 25/25 passed |
| Preliminary rendering tests | 2/2 passed |
| Helm lint | Passed |
| Rendered resource semantic validation | 35/35 passed |
| Configuration override and negative tests | 18/18 passed |
| Kubernetes server-side dry run | 12 resources accepted |

The semantic validation compared all 11 non-Secret rendered resources with their original Kubernetes manifests. The rendered Secret was independently validated against the original private credential configuration.

Configuration override tests verified replica counts, image repositories, image tags, pull policies, storage capacity, release namespace, application environment and replication username.

Negative tests verified rejection of missing credentials and unsupported integer MySQL source replica counts.

All server-side validation was performed using the restricted developer identity.

### Engineering decisions and limitations

- The original manifests remain unchanged.
- Resource names, selectors, storage paths and network restrictions are preserved.
- The chart supports one MySQL write source rather than a multi-primary architecture.
- Private Helm values and Helm release metadata may contain sensitive information; this lab does not implement production-grade external secret management.
- Successful rendering and server-side validation do not guarantee runtime application health.
- Storage and namespace overrides are rendering capabilities and do not guarantee safe migration of existing resources.
- Existing Task 2 resources must be removed through controlled cleanup before installing the Helm release.
- A fresh database backup is required before deleting the original Task 2 database storage.

No Task 3 Helm release has been installed at this stage. Existing Task 2 workloads and storage remain preserved.