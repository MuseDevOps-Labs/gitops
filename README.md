# 🚀 ZenPharma GitOps

**Cloud-Native Deployment | Kubernetes | Helm | Argo CD | AWS EKS**

\<div align="center">

<div align="center">

<img src="./images/gitops_architecture.png" alt="ZenPharma GitOps Architecture" width="900">

</div>

\</div>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white)" alt="Argo CD">
&#x20; \<img src="[https://img.shields.io/badge/Kubernetes-Amazon%20EKS-326CE5?logo=kubernetes&logoColor=white](https://img.shields.io/badge/Kubernetes-Amazon%20EKS-326CE5?logo=kubernetes&logoColor=white)" alt="Kubernetes">
&#x20; \<img src="[https://img.shields.io/badge/Helm-Charts-0F1689?logo=helm&logoColor=white](https://img.shields.io/badge/Helm-Charts-0F1689?logo=helm&logoColor=white)" alt="Helm">
&#x20; \<img src="[https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white)" alt="AWS">
&#x20; \<img src="[https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)" alt="GitHub Actions">
&#x20; \<img src="[https://img.shields.io/badge/Registry-Amazon%20ECR-orange](https://img.shields.io/badge/Registry-Amazon%20ECR-orange)" alt="Amazon ECR">
\</p>

---

## 📌 Overview

The ZenPharma GitOps repository manages Kubernetes application deployments using **GitOps principles**, **Argo CD**, and **Helm**.

It defines the desired state of the ZenPharma platform and provides the Kubernetes deployment configuration for its application services.

Instead of manually applying deployment changes to a Kubernetes cluster, configuration changes are committed to Git. Argo CD monitors the repository and reconciles the cluster with the declared desired state.

This repository is responsible for:

- Argo CD application definitions.
- Reusable Helm charts.
- Environment-specific deployment values.
- Kubernetes application configuration.
- Image version references.
- Git-based deployment management.

## 🏗️ GitOps Architecture

The deployment workflow connects the application repositories, container registry, GitOps configuration, Argo CD, and Amazon EKS.

```mermaid
flowchart TB
    Developer["Developer"]

    Backend["Backend Repository"]
    Frontend["Frontend Repository"]

    CI["GitHub Actions CI/CD"]
    ECR["Amazon ECR"]

    GitOps["ZenPharma GitOps Repository"]

    Argo["Argo CD"]
    Helm["Helm Charts"]

    EKS["Amazon EKS Cluster"]

    Apps["ZenPharma Applications"]

    Developer --> Backend
    Developer --> Frontend

    Backend --> CI
    Frontend --> CI

    CI --> ECR
    CI --> GitOps

    GitOps --> Argo
    Argo --> Helm
    Helm --> EKS
    EKS --> Apps

    ECR -. Image Pull .-> EKS
```

### GitOps principles

- **Git as the source of truth:** Deployment configuration is version-controlled.
- **Declarative configuration:** Kubernetes resources describe the desired application state.
- **Automated reconciliation:** Argo CD continuously compares the Git state with the cluster.
- **Reusable deployments:** Helm charts reduce duplicated Kubernetes configuration.
- **Environment separation:** Dev and QA configurations are maintained separately.
- **Traceability:** Git commits provide a history of deployment configuration changes.

## 🛠️ Technology Stack

| Category                  | Technology                               |
| ------------------------- | ---------------------------------------- |
| Cloud platform            | Amazon Web Services                      |
| Kubernetes                | Amazon EKS                               |
| GitOps controller         | Argo CD                                  |
| Kubernetes packaging      | Helm                                     |
| Container registry        | Amazon ECR                               |
| CI/CD integration         | GitHub Actions                           |
| Infrastructure as Code    | Terraform                                |
| Container runtime         | Docker                                   |
| Application configuration | YAML                                     |
| Version control           | Git and GitHub                           |
| Ingress                   | AWS Load Balancer Controller             |
| Secrets integration       | AWS Secrets Manager / Kubernetes Secrets |

## 📂 Repository Structure

The repository is organized around Argo CD applications, Helm charts, environment configuration, and documentation.

```text
gitops/
│
├── argocd/
│   └── apps/
│       ├── dev/
│       │   ├── api-gateway-app.yaml
│       │   ├── auth-service-app.yaml
│       │   ├── drug-catalog-service-app.yaml
│       │   ├── inventory-service-app.yaml
│       │   ├── manufacturing-service-app.yaml
│       │   ├── notification-service-app.yaml
│       │   ├── pharma-ui-app.yaml
│       │   ├── qc-service-app.yaml
│       │   └── supplier-service-app.yaml
│       │
│       └── qa/
│           └── environment application definitions
│
├── helm-charts/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── drug-catalog-service/
│   ├── inventory-service/
│   ├── manufacturing-service/
│   ├── notification-service/
│   ├── pharma-ui/
│   ├── qc-service/
│   └── supplier-service/
│
├── envs/
│   ├── dev/
│   │   ├── values-api-gateway.yaml
│   │   ├── values-auth-service.yaml
│   │   ├── values-drug-catalog-service.yaml
│   │   ├── values-inventory-service.yaml
│   │   ├── values-manufacturing-service.yaml
│   │   ├── values-notification-service.yaml
│   │   ├── values-pharma-ui.yaml
│   │   ├── values-qc-service.yaml
│   │   └── values-supplier-service.yaml
│   │
│   └── qa/
│       └── environment-specific values
│
├── images/
│   └── gitops_architecture.png
│
└── README.md
```

_This is a representative overview. Keep the filenames and folders synchronized with the actual repository._

## 🚀 Application Deployments

ZenPharma uses separate Kubernetes applications for its backend services and frontend.

| Application             | Responsibility           |
| ----------------------- | ------------------------ |
| `api-gateway`           | Centralized API routing  |
| `auth-service`          | Authentication           |
| `drug-catalog-service`  | Medicine catalogue       |
| `inventory-service`     | Inventory management     |
| `manufacturing-service` | Manufacturing operations |
| `notification-service`  | Notifications            |
| `pharma-ui`             | Frontend application     |
| `qc-service`            | Quality control          |
| `supplier-service`      | Supplier management      |

Each application has its own deployment configuration and can be managed through Argo CD.

## ⛵ Helm Charts

Helm provides reusable Kubernetes templates for the ZenPharma applications.

Each chart can define:

- Deployment resources.
- Kubernetes Services.
- Container image and tag.
- Replica configuration.
- Resource requests and limits.
- Environment variables.
- Image pull secrets.
- Ingress configuration.
- Health probes.

Environment-specific values are maintained separately from the reusable chart templates.

Example:

```bash
helm lint ./helm-charts/auth-service
```

Render a chart using development values:

```bash
helm template auth-service ./helm-charts/auth-service \
  -f ./envs/dev/values-auth-service.yaml
```

## 🔄 GitOps Deployment Workflow

```mermaid
flowchart TD
    A["Developer changes application code"]
    B["GitHub Actions"]
    C["Build and test"]
    D["Security and quality checks"]
    E["Build and publish container image"]
    F["Amazon ECR"]
    G["Update GitOps image reference"]
    H["GitOps commit"]
    I["Argo CD detects changes"]
    J["Helm renders Kubernetes manifests"]
    K["Amazon EKS"]
    L["Application reconciliation"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K --> L
```

### Deployment stages

1. Developers push application changes to the backend or frontend repository.
2. GitHub Actions runs the relevant CI/CD workflows.
3. Application images are built and published to Amazon ECR when publishing is enabled.
4. The intended image version is referenced in the GitOps configuration.
5. The GitOps change is committed and pushed.
6. Argo CD detects the updated desired state.
7. Helm renders the Kubernetes resources.
8. Argo CD synchronizes the resources with Amazon EKS.
9. Application health and synchronization status can be inspected through Argo CD.

**Important:** A successful GitHub Actions workflow does not automatically mean an application is healthy in Kubernetes. Argo CD sync status and Kubernetes workload health must also be checked.

## 🔁 Environment Management

ZenPharma maintains separate environment configurations.

| Environment | Purpose                                      |
| ----------- | -------------------------------------------- |
| `dev`       | Development and integration testing          |
| `qa`        | Quality assurance and pre-release validation |

Each environment can have its own:

- Container image tags.
- Replica counts.
- Resource limits.
- Environment variables.
- Ingress settings.
- Application configuration.

This separation helps prevent development configuration from being accidentally used as QA configuration.

## ⚙️ Argo CD

Argo CD is the continuous delivery controller for the GitOps workflow.

It monitors the configured Git repositories and compares the declared desired state with the actual Kubernetes resources.

Key capabilities:

- Automated or manual synchronization.
- Application health monitoring.
- Deployment drift detection.
- Git-based rollback.
- Application resource visualization.
- Environment-specific application management.

Useful Argo CD CLI commands:

```bash
argocd version
```

List applications:

```bash
argocd app list
```

Inspect an application:

```bash
argocd app get auth-service-dev
```

Check synchronization and health:

```bash
argocd app get auth-service-dev
```

Synchronize an application when appropriate:

```bash
argocd app sync auth-service-dev
```

## ☁️ AWS Infrastructure Integration

The GitOps deployment configuration integrates with AWS services.

| AWS Service            | Purpose                         |
| ---------------------- | ------------------------------- |
| Amazon EKS             | Kubernetes application platform |
| Amazon ECR             | Container image registry        |
| AWS IAM                | Access control and permissions  |
| AWS Secrets Manager    | Sensitive configuration storage |
| Elastic Load Balancing | Application traffic routing     |
| VPC                    | Network isolation               |
| Amazon RDS             | Relational database integration |

Infrastructure provisioning is managed separately through the Terraform repository.

**Infrastructure repository:** [MuseDevOps-Labs/zen-infra](https://github.com/MuseDevOps-Labs/zen-infra)

## 🔐 Security

Security is an important part of the deployment lifecycle.

### Security practices

- Use IAM roles and least-privilege permissions.
- Use GitHub OIDC for authorized AWS access.
- Avoid committing passwords, tokens, or credentials.
- Restrict access to production configuration.
- Use Kubernetes Secrets or an approved external secrets integration.
- Use private container repositories where appropriate.
- Review container image vulnerability reports.
- Protect important Git branches through pull-request reviews.

Never store real production secrets in Git.

## 💻 Getting Started

### Prerequisites

Install:

- Git
- AWS CLI
- kubectl
- Helm
- Argo CD CLI
- Access to the authorized AWS account and EKS cluster

### Clone the repository

```bash
git clone https://github.com/MuseDevOps-Labs/gitops.git

cd gitops
```

### Inspect the repository

```bash
ls -la
```

Inspect Argo CD applications:

```bash
find argocd/apps -type f
```

Inspect Helm charts:

```bash
find helm-charts -name Chart.yaml
```

Inspect environment values:

```bash
find envs -type f
```

### Validate Helm charts

```bash
helm lint ./helm-charts/auth-service
```

### Connect kubectl to EKS

Replace the region and cluster name with the values for your environment:

```bash
aws eks update-kubeconfig \
  --region eu-north-1 \
  --name YOUR_EKS_CLUSTER_NAME
```

Check cluster access:

```bash
kubectl get nodes
```

Check application namespaces:

```bash
kubectl get namespaces
```

## 🔍 Monitoring and Troubleshooting

Useful commands for checking application deployment status:

List Argo CD applications:

```bash
argocd app list
```

Check Kubernetes workloads:

```bash
kubectl get deployments -A
```

Check pods:

```bash
kubectl get pods -A
```

Check services:

```bash
kubectl get services -A
```

Inspect pod events:

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Inspect a specific pod:

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

These commands help investigate image-pull errors, failed deployments, configuration issues, and unhealthy workloads.

## 🌿 Git Workflow

Deployment configuration is maintained in Git.

Example workflow:

```bash
git checkout -b feat/update-dev-image
```

Make the required configuration changes, then validate them:

```bash
git diff --check
git status
```

Commit the changes:

```bash
git add .
git commit -m "feat(gitops): update development image"
```

Push the branch:

```bash
git push origin feat/update-dev-image
```

Open a pull request and follow the repository's review and merge process.

## 🔗 ZenPharma Project Ecosystem

ZenPharma is divided into separate repositories with clearly defined responsibilities.

| Repository                                                     | Responsibility                                                             |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Frontend](https://github.com/MuseDevOps-Labs/frontend)        | React frontend application                                                 |
| [Backend](https://github.com/MuseDevOps-Labs/backend)          | Eight backend microservices                                                |
| [Infrastructure](https://github.com/MuseDevOps-Labs/zen-infra) | Terraform and AWS infrastructure                                           |
| [**GitOps**](https://github.com/MuseDevOps-Labs/gitops)        | Helm charts, Argo CD applications, and Kubernetes deployment configuration |

## 🎯 Project Objectives

This repository demonstrates practical experience with:

- GitOps principles and declarative deployments.
- Argo CD continuous delivery.
- Kubernetes application management.
- Helm chart development and templating.
- Environment-specific configuration.
- Amazon EKS deployment integration.
- Amazon ECR image management.
- Git-based release and deployment workflows.
- AWS IAM and secure access patterns.
- Kubernetes troubleshooting and application health monitoring.

---

\<div align="center">

### ZenPharma

**Building a healthier tomorrow with cloud-native engineering.**

GitOps · Argo CD · Helm · Kubernetes · Amazon EKS · AWS · Terraform

\</div>
