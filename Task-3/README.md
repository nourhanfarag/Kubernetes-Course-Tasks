# Task 3 — Kubernetes MySQL Replication, RBAC and Helm

## Overview

This assignment extends Task 2 by introducing MySQL source/replica replication, read/write separation in FastAPI, Kubernetes authentication and authorization, NetworkPolicies, and Helm-based application deployment.

## Project Status

Work in progress.

- [x] Environment inspection
- [x] Environment preparation
- [x] Docker image builds and smoke tests
- [x] Image distribution across Minikube nodes
- [ ] Client certificates and CSR
- [ ] RBAC and developer kubeconfig
- [ ] Configuration and persistent storage
- [ ] MySQL replication workloads
- [ ] FastAPI workloads and networking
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