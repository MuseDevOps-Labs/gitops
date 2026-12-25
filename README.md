# 🚀 ZenPharma — GitOps & Kubernetes Deployment

![ZenPharma GitOps Architecture](images/gitops_architecture.png)

**Declarative Kubernetes Deployments | Argo CD | Helm | AWS EKS**

[![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-orange?logo=argo)](https://argo-cd.readthedocs.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm)](https://helm.sh/)
[![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20ECR-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![YAML](https://img.shields.io/badge/Configuration-YAML-CB171E?logo=yaml)](https://yaml.org/)

---

## 📌 Overview

This repository contains the **GitOps deployment configuration for ZenPharma**, a Medicine Manufacturing Management System built using a microservices architecture.

It serves as the single source of truth for the desired Kubernetes application state, allowing Argo CD to continuously monitor Git, detect configuration changes, and reconcile applications running on Amazon Elastic Kubernetes Service (Amazon EKS).

Instead of manually deploying applications using `kubectl`, the platform uses declarative configuration, reusable Helm charts, and Argo CD continuous delivery.

The repository manages:

- Kubernetes application deployment configurations.
- Shared and reusable Helm charts.
- Environment-specific application values.
- Argo CD Applications and AppProjects.
- Kubernetes namespaces and supporting manifests.
- Database initialization scripts.

## 🏗️ GitOps Architecture

The deployment architecture connects application CI pipelines, Amazon ECR, GitHub, Argo CD, Helm, and Amazon EKS.

```mermaid
flowchart TB
    A["Application Repositories<br/>Frontend & Backend"]
    B["GitHub Actions<br/>CI/CD Pipelines"]
    C["Docker Images"]
    D["Amazon ECR<br/>Container Registry"]
    E["GitOps Repository<br/>Desired Kubernetes State"]
    F["Argo CD<br/>Continuous Reconciliation"]
    G["Shared Helm Chart<br/>Templates + Values"]
    H["Amazon EKS<br/>Kubernetes Cluster"]

    subgraph K["Kubernetes Environments"]
        I["DEV Namespace"]
        J["QA Namespace"]
        L["PROD Namespace"]
    end

    M["ZenPharma Applications<br/>9 Microservices"]

    A --> B
    B --> C
    C --> D
    B -. "Image tag update / promotion" .-> E
    E --> F
    F --> G
    G --> H
    H --> I
    H --> J
    H --> L
    I --> M
```

### Deployment Workflow

1. Developers push application changes to the frontend or backend repositories.
2. GitHub Actions executes CI/CD workflows, including build and security checks.
3. Docker images are built and published to Amazon ECR.
4. The corresponding GitOps Helm values reference the intended image tag.
5. Argo CD monitors the GitOps repository for configuration changes.
6. Argo CD renders the shared Helm chart using environment-specific values.
7. Argo CD reconciles the desired configuration with the actual Kubernetes state.
8. Kubernetes performs rolling updates and maintains the desired application state.

**Git is the source of truth.** Every deployment configuration change can be reviewed, tracked and audited through Git history.

---

## 🛠️ Technology Stack

| Technology                   | Purpose                                     |
| ---------------------------- | ------------------------------------------- |
| AWS EKS                      | Managed Kubernetes platform                 |
| Amazon ECR                   | Container image registry                    |
| Argo CD                      | GitOps continuous delivery                  |
| Helm 3                       | Kubernetes package management               |
| Kubernetes                   | Container orchestration                     |
| GitHub                       | Source control and configuration management |
| GitHub Actions               | CI/CD automation                            |
| YAML                         | Declarative configuration                   |
| PostgreSQL                   | Application database                        |
| AWS Load Balancer Controller | Application Load Balancer integration       |
| External Secrets Operator    | AWS Secrets Manager integration             |

---

## 🧩 Managed Applications

The platform is designed around nine independent microservices.

| Application             | Description                      |
| ----------------------- | -------------------------------- |
| `pharma-ui`             | Frontend application             |
| `api-gateway`           | Central API entry point          |
| `auth-service`          | Authentication and authorization |
| `drug-catalog-service`  | Medicine catalog management      |
| `inventory-service`     | Inventory management             |
| `manufacturing-service` | Manufacturing operations         |
| `notification-service`  | Notification processing          |
| `qc-service`            | Quality control                  |
| `supplier-service`      | Supplier management              |

Each application has its own Helm values configuration, allowing independent image versions, resources, environment variables, health checks and deployment settings.

## 📂 Repository Structure

```text
gitops/
│
├── argocd/
│   ├── apps/
│   │   ├── dev/
│   │   │   ├── pharma-ui-app.yaml
│   │   │   ├── api-gateway-app.yaml
│   │   │   ├── auth-service-app.yaml
│   │   │   ├── catalog-service-app.yaml
│   │   │   ├── inventory-service-app.yaml
│   │   │   ├── manufacturing-service-app.yaml
│   │   │   ├── notification-service-app.yaml
│   │   │   ├── qc-service-app.yaml
│   │   │   └── supplier-service-app.yaml
│   │   │
│   │   ├── qa/
│   │   │   └── pharma-ui-app.yaml
│   │   │
│   │   └── prod/
│   │
│   ├── install/
│   │   ├── argocd-namespace.yaml
│   │   └── argocd-ingress.yaml
│   │
│   └── projects/
│       └── pharma-project.yaml
│
├── db-init/
│   └── 01-schemas.sql
│
├── envs/
│   ├── dev/
│   │   ├── values-pharma-ui.yaml
│   │   ├── values-api-gateway.yaml
│   │   ├── values-auth-service.yaml
│   │   ├── values-catalog-service.yaml
│   │   ├── values-inventory-service.yaml
│   │   ├── values-manufacturing-service.yaml
│   │   ├── values-notification-service.yaml
│   │   ├── values-qc-service.yaml
│   │   └── values-supplier-service.yaml
│   │
│   ├── qa/
│   │   └── values-pharma-ui.yaml
│   │
│   └── prod/
│
├── helm-charts/
│   ├── Chart.yaml
│   ├── values.yaml
│   │
│   └── templates/
│       ├── _helpers.tpl
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       ├── configmap.yaml
│       ├── hpa.yaml
│       └── serviceaccount.yaml
│
├── k8s/
│   ├── namespaces.yaml
│   └── raw-manifests/
│       └── dev/
│
└── README.md
```

_The tree illustrates the intended organization and documented application configuration; optional or historical raw manifests are not necessarily part of the active Argo CD deployment path._

## ⚙️ Shared Helm Chart

ZenPharma uses one reusable Helm chart to deploy multiple applications consistently.

**Chart:** `pharma-service`

Instead of maintaining separate Kubernetes Deployment and Service templates for every microservice, applications share the same templates and customize their configuration through individual values files.

### Helm Templates

| Template              | Responsibility                            |
| --------------------- | ----------------------------------------- |
| `_helpers.tpl`        | Resource names and standard labels        |
| `deployment.yaml`     | Kubernetes application deployments        |
| `service.yaml`        | Internal application networking           |
| `ingress.yaml`        | External HTTP/HTTPS routing               |
| `configmap.yaml`      | Non-sensitive configuration               |
| `hpa.yaml`            | Horizontal Pod Autoscaling                |
| `serviceaccount.yaml` | Kubernetes identities and IAM integration |

### Configuration Management

Each service has its own values file.

Example:

`envs/dev/values-api-gateway.yaml`

```yaml
replicaCount: 1

fullnameOverride: api-gateway

image:
  repository: <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/api-gateway
  tag: <IMAGE_TAG>
  pullPolicy: Always

service:
  type: ClusterIP
  port: 8080
  targetPort: 8080

ingress:
  enabled: true
  className: alb
  path: /api

autoscaling:
  enabled: false

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

The values file controls the application configuration without requiring modifications to the shared Helm templates.

## 🔄 Argo CD Continuous Reconciliation

Argo CD continuously compares the desired application state in Git with the actual state inside Kubernetes.

### Automated Synchronization

The application configurations support:

- **Automated Sync:** Applies changes detected in Git.
- **Self-Healing:** Reconciles manual changes made directly to Kubernetes.
- **Pruning:** Removes resources that are no longer defined in Git.
- **Namespace Management:** Supports automatic namespace creation.
- **Retry Policy:** Retries unsuccessful synchronization operations.
- **Revision History:** Maintains deployment history for auditing and rollback.

### GitOps Deployment Example

Update an application's image tag:

```yaml
image:
  repository: <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/pharma-ui
  tag: sha-<GIT_COMMIT_SHA>
  pullPolicy: Always
```

Commit and push the change:

```bash
git add envs/dev/values-pharma-ui.yaml

git commit -m "deploy: update pharma-ui image"

git push origin main
```

Argo CD detects the Git change and reconciles the application.

No manual image deployment is required.

## 🌍 Environment Strategy

The repository is organized to support three environments.

| Environment | Purpose                     | Configuration status                                       |
| ----------- | --------------------------- | ---------------------------------------------------------- |
| DEV         | Development and integration | Nine application configurations                            |
| QA          | Testing and validation      | Pharma-UI configuration established; expansion in progress |
| PROD        | Production deployment       | Reserved for future configuration                          |

Each environment has separate Helm values and Argo CD Application definitions.

This structure supports controlled application promotion between environments.

Production promotion should use reviewed Git changes and an explicitly controlled deployment process.

## 🔐 Security and Reliability

Security is integrated into the Kubernetes deployment configuration.

### Container Security

The shared Helm chart supports:

- Non-root container execution.
- Read-only root filesystems
