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
