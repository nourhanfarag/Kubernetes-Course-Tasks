# Task 3 | Kubernetes, MySQL Replication & Helm

![Kubernetes](https://img.shields.io/badge/Kubernetes-1.35.0-326CE5?logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-4.3.3-0F1689?logo=helm) ![MySQL](https://img.shields.io/badge/MySQL-8.4.13-4479A1?logo=mysql&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-0.115.6-009688?logo=fastapi&logoColor=white) ![Status](https://img.shields.io/badge/Implementation-Verified-success)

## Overview

An extension of [Task 2](../Task-2/) into a replicated, access-controlled Kubernetes application stack. The project separates database reads and writes, implements GTID-based MySQL replication, restricts database traffic with Calico NetworkPolicies, and manages the application lifecycle through a configurable Helm chart using a dedicated developer identity.

**Final outcome:** five ready application/database Pods, consistent data across three MySQL instances, successful Helm upgrade and rollback, and 42/42 final live acceptance checks passed.

## Architecture

```mermaid
flowchart TD
    U[Browser / HTTP client] --> I[NGINX Ingress]
    subgraph NS[webapp-stack namespace]
        I --> A[webapp-api Service :80]
        A --> F1[FastAPI Pod 1 :8000]
        A --> F2[FastAPI Pod 2 :8000]
        F1 & F2 -->|POST| W[mysql-write Service :3306]
        F1 & F2 -->|GET| R[mysql-read Service :3306]
        subgraph DB[MySQL workloads on minikube-m02]
            W --> S[Writable source]
            R --> R1[Read replica 1]
            R --> R2[Read replica 2]
            S -. GTID replication .-> R1 & R2
            S & R1 & R2 --> P[mysql-pvc / separate data directories]
        end
    end
    P --> V[mysql-pv / 2Gi hostPath]
```

| Component | Configuration |
|---|---|
| Cluster | Minikube, 1 control plane + 2 workers, containerd |
| Application | 2 FastAPI replicas, non-root container execution |
| Database | 1 writable MySQL source + 2 read-only replicas |
| Networking | ClusterIP Services, NGINX Ingress, Calico |
| Storage | 2Gi RWO PV/PVC, Retain policy, node-local hostPath |
| Release | `webapp` · chart `webapp-stack` v0.1.0 · namespace `webapp-stack` |

## Implementation Highlights

- **Containerization:** Built `webapp-api:task3` and `webapp-mysql:task3`, smoke-tested both images and loaded them onto all three Minikube nodes.
- **Read/write separation:** FastAPI routes writes through `MYSQL_WRITE_HOST=mysql-write` and reads through `MYSQL_READ_HOST=mysql-read`. Service selectors isolate the database roles.
- **GTID replication:** Enabled binary logging, GTID consistency and auto-positioning. Both replicas use unique server identities and enforce `read_only` and `super_read_only`.
- **Persistent storage:** All MySQL instances mount `mysql-pvc` on `minikube-m02`, using `subPath: write` for the source and `subPathExpr: read/$(POD_NAME)` for replicas. The source uses a Recreate deployment strategy.
- **Helm packaging:** Converted 12 Kubernetes manifests into configurable templates, parameterizing images, replicas, application configuration and storage. Validated rendering, overrides, missing credentials and server-side API acceptance before deployment.

## Security & Data Protection

| Control | Implementation |
|---|---|
| Authentication | X.509 client certificate for `dev-user`, group `webapp-devs`, approved Kubernetes CSR |
| Authorization | `webapp-developer` Role and RoleBinding; `pv-manager` ClusterRole and ClusterRoleBinding for PV access |
| Network isolation | `mysql-allow-app` permits incoming TCP 3306 from FastAPI and MySQL Pods in the application namespace |
| Credentials | Kubernetes Secret populated from private Helm values; private keys and kubeconfig kept outside Git |
| Migration safety | Task 2 database backed up, checksum verified and restored in isolation before controlled cleanup |

The application was deployed using the developer kubeconfig, without assigning `cluster-admin` or `system:masters` to the developer. Both authorized and unauthorized API operations and database connections were tested.

## Deployment

**Prerequisites:** Ubuntu 22.04, Docker, a three-node Minikube cluster with Calico and NGINX Ingress, Helm, an existing `webapp-stack` namespace, approved developer credentials and the RBAC resources in [`rbac/`](rbac/). The PV requires the `minikube-m02` storage node. For a Task 2 migration, back up and restore-test the database before removing conflicting resources or old data directories.

From `Task-3/`, build and distribute the images:

```bash
docker build -t webapp-mysql:task3 ./mysql
docker build -t webapp-api:task3 ./webapp
minikube -p minikube image load webapp-mysql:task3
minikube -p minikube image load webapp-api:task3
```

Prepare a private values file outside the repository with the four required `secrets` fields (`rootPassword`, `appUser`, `appPassword`, `replicationPassword`). Use credentials compatible with the supplied MySQL initialization image. Do not deploy placeholder credentials or commit private values.

```bash
export KUBECONFIG="$HOME/kubernetes-task3-private/kubeconfig/dev-user.kubeconfig"
export PRIVATE_VALUES="$HOME/kubernetes-task3-private/helm/values-private.yaml"

helm install webapp ./webapp-stack \
  --kube-context dev-user@k8s-lab -n webapp-stack \
  -f "$PRIVATE_VALUES" --wait=legacy --timeout 10m
```

The install command is for a fresh release only. The standalone manifests are reference files; application resources are managed through Helm, not manually applied alongside it.

For local access, run the following in a separate terminal with the administrator kubeconfig:

```bash
kubectl --kubeconfig="$HOME/.kube/config" --context=minikube \
  -n ingress-nginx port-forward --address=127.0.0.1 \
  svc/ingress-nginx-controller 8081:80
```

Open `http://127.0.0.1:8081`. The application exposes `/health`, `/api/info` and `/api/messages`.

## Helm Release Lifecycle

| Revision | Operation | FastAPI replicas | Final status |
|---|---|---:|---|
| 1 | Initial installation | 2 | Superseded |
| 2 | Upgrade | 3 | Superseded |
| 3 | Rollback to revision 1 | 2 | Deployed |

The upgrade added exactly one FastAPI Pod; the rollback removed it. Both original API Pods, all MySQL Pods, PV/PVC identities and the end-to-end test record were preserved.

## Verification Results

| Assessment | Observed result | Evidence |
|---|---|---|
| Developer authorization | 30/30 checks passed | [RBAC](screenshots/03-developer-rbac.png) |
| Persistent storage | 15/15 checks passed | [Storage](screenshots/06-persistent-storage.png) |
| MySQL replication | 47/47 checks passed | [Replication](screenshots/07-mysql-replication.png) |
| Replica write protection | Application and root INSERT rejected on both replicas | [Read-only](screenshots/08-read-only-verification.png) |
| Application database access | 50/50 checks passed | [API read/write](screenshots/10-api-read-write.png) |
| API and Ingress | 29/29 checks passed | [Application](screenshots/09-application-ui.png) |
| NetworkPolicy | 12/12 authorized/unauthorized connectivity checks passed | [Network security](screenshots/11-network-policy.png) |
| Helm upgrade | 23/23 checks passed | [Upgrade](screenshots/12-helm-upgrade.png) |
| Helm rollback | 23/23 checks passed | [Rollback](screenshots/13-helm-rollback.png) |
| Final live acceptance | **42/42 checks passed** | Terminal assessment |
| Repository completeness | **56/56 checks passed** | Terminal assessment |

Final HTTP testing returned 20/20 successful requests, distributed equally across both API Pods in the observed sample. Both MySQL replicas returned the original test message through the API. All three databases contained four matching records and matching executed GTID sets, with both replica threads running and zero reported replication lag at verification time.

## Project Showcase

### Application and running workloads

![Application UI](screenshots/09-application-ui.png)

[Running workloads](screenshots/05-running-workloads.png) · [Container images](screenshots/01-task3-images.png) · [Certificate approval](screenshots/02-csr-approved.png) · [Helm installation](screenshots/04-helm-installation.png)

### MySQL replication and network security

![MySQL replication verification](screenshots/07-mysql-replication.png)

![NetworkPolicy verification](screenshots/11-network-policy.png)

### Release recovery

![Helm rollback and persistent data preservation](screenshots/13-helm-rollback.png)

[View all 13 implementation screenshots](screenshots/)

## Repository Structure

```text
Task-3/
├── webapp/          # FastAPI source and Dockerfile
├── mysql/           # MySQL image, schema and replication initialization
├── rbac/            # CSR and authorization manifests
├── manifests/       # 12 reference Kubernetes manifests
├── webapp-stack/    # Helm chart, values and 12 templates
├── screenshots/     # 13 implementation and verification screenshots
├── .gitignore
└── README.md
```

## Engineering Limitations

This is a local learning architecture, not a production HA database platform. All MySQL instances depend on one node and hostPath storage; automatic failover is not implemented. Asynchronous replication can produce stale reads, and basic health probes do not guarantee replication health. Production deployment would require independent storage failure domains, replication-aware readiness, stronger secret management, TLS and monitoring. Continuous availability during upgrade and rollback was not measured.

## References

- [MLOps MENA Community — Official Task 3](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-3)
- [Session 3 Learning Resources](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/resource/session-3)

The FastAPI and MySQL source implementations are instructor-provided. This project demonstrates their containerization, Kubernetes integration, security configuration, Helm lifecycle management and runtime verification.
