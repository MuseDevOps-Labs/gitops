# 🚀 ZenPharma GitOps

**Cloud-Native Deployment | Kubernetes | Helm | Argo CD | AWS EKS**

\<div align="center">

&#x20; \<img src="[https://raw.githubusercontent.com/MuseDevOps-Labs/gitops/main/images/gitops_architecture.png](https://raw.githubusercontent.com/MuseDevOps-Labs/gitops/main/images/gitops_architecture.png)" alt="ZenPharma GitOps Architecture" width="100%">

&#x20; \<p> \<img src="[https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white)" alt="Argo CD"> \<img src="[https://img.shields.io/badge/Kubernetes-Amazon%20EKS-326CE5?logo=kubernetes&logoColor=white](https://img.shields.io/badge/Kubernetes-Amazon%20EKS-326CE5?logo=kubernetes&logoColor=white)" alt="Kubernetes"> \<img src="[https://img.shields.io/badge/Helm-Charts-0F1689?logo=helm&logoColor=white](https://img.shields.io/badge/Helm-Charts-0F1689?logo=helm&logoColor=white)" alt="Helm"> \<img src="[https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white)" alt="AWS"> \<img src="[https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)" alt="GitHub Actions"> \<img src="[https://img.shields.io/badge/Registry-Amazon%20ECR-orange](https://img.shields.io/badge/Registry-Amazon%20ECR-orange)" alt="Amazon ECR"> \</p>

\</div>

---

## 📌 Overview

ZenPharma GitOps is the Kubernetes deployment and continuous delivery repository for the ZenPharma cloud-native platform.

It uses **GitOps principles**, **Argo CD**, and **Helm** to manage application deployments on Amazon Elastic Kubernetes Service (Amazon EKS).

The repository defines the desired state of the platform. Deployment configuration is version-controlled in Git, and Argo CD monitors the repository to reconcile the Kubernetes cluster with the declared configuration.

### Repository responsibilities

- Argo CD application definitions.
- Reusable Helm charts.
- Environment-specific deployment values.
- Kubernetes application configuration.
- Container image references.
- Declarative deployment management.
- Git-based deployment history and traceability.

---

## 🏗️ GitOps Architecture

The architecture connects application development, CI/CD automation, the container registry, GitOps configuration, and Kubernetes deployment.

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

    EKS["Amazon EKS"]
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

    ECR -.->|"Image Pull"| EKS
```

### GitOps principles

| Principle                  | Description                                                       |
| -------------------------- | ----------------------------------------------------------------- |
| Git as the source of truth | Deployment configuration is stored and version-controlled in Git. |
| Declarative configuration  | Kubernetes resources describe the desired application state.      |
| Automated reconciliation   | Argo CD compares Git configuration with the cluster state.        |
| Reusable deployments       | Helm charts reduce duplicated Kubernetes configuration.           |
| Environment separation     | Development and QA configurations are maintained separately.      |
| Traceability               | Git commits provide a history of deployment changes.              |

---

## 🛠️ Technology Stack

| Category               | Technology                               |
| ---------------------- | ---------------------------------------- |
| Cloud platform         | Amazon Web Services                      |
| Kubernetes             | Amazon EKS                               |
| GitOps controller      | Argo CD                                  |
| Kubernetes packaging   | Helm                                     |
| Container registry     | Amazon ECR                               |
| CI/CD integration      | GitHub Actions                           |
| Infrastructure as Code | Terraform                                |
| Containerization       | Docker                                   |
| Configuration          | YAML                                     |
| Version control        | Git and GitHub                           |
| Ingress                | AWS Load Balancer Controller             |
| Secrets management     | AWS Secrets Manager / Kubernetes Secrets |

---

## 📂 Repository Structure

The repository contains Argo CD application definitions, Helm charts, environment configuration, and Kubernetes deployment resources.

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
│
├── db-init/
│
├── envs/
│   ├── dev/
│   └── qa/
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
├── images/
│   └── gitops_architecture.png
│
├── k8s/
│   └── raw-manifests/
│       └── dev/
│
└── README.md
```

_Note: This is a high-level overview. Check the actual repository for the complete contents of each directory._

---

## 🚀 Application Deployments

ZenPharma is composed of eight backend microservices and one frontend application.

| Application             | Responsibility                   |
| ----------------------- | -------------------------------- |
| `api-gateway`           | Centralized API routing          |
| `auth-service`          | Authentication and authorization |
| `drug-catalog-service`  | Medicine catalogue management    |
| `inventory-service`     | Inventory management             |
| `manufacturing-service` | Manufacturing operations         |
| `notification-service`  | Notification management          |
| `pharma-ui`             | Frontend application             |
| `qc-service`            | Quality control                  |
| `supplier-service`      | Supplier management              |

Each application has its own deployment configuration and can be managed through Argo CD.

---

## ⛵ Helm Charts

Helm provides reusable Kubernetes templates for deploying ZenPharma applications.

Charts can define:

- Kubernetes Deployments.
- Kubernetes Services.
- Container images and tags.
- Replica configuration.
- Resource requests and limits.
- Environment variables.
- Image pull secrets.
- Ingress configuration.
- Readiness and liveness probes.

Environment-specific values are maintained separately from reusable chart templates.

### Validate a Helm chart

```bash
helm lint ./helm-charts/auth-service
```

### Render Kubernetes manifests

```bash
helm template auth-service ./helm-charts/auth-service \
  -f ./envs/dev/values-auth-service.yaml
```

---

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
    H["Commit GitOps configuration"]
    I["Argo CD detects changes"]
    J["Helm renders Kubernetes manifests"]
    K["Amazon EKS"]
    L["Application reconciliation"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K --> L
```

### Deployment stages

1. Developers push application changes to the backend or frontend repository.
2. GitHub Actions executes the relevant CI/CD workflows.
3. Application images are built and tested.
4. Security and quality checks are performed.
5. Images are published to Amazon ECR when publishing is enabled.
6. The intended image version is referenced in the GitOps configuration.
7. GitOps configuration changes are committed and pushed.
8. Argo CD detects the updated desired state.
9. Helm renders the Kubernetes resources.
10. Argo CD synchronizes the resources with Amazon EKS.
11. Application health and synchronization status are monitored.

**Important:** A successful GitHub Actions workflow does not automatically mean an application is healthy in Kubernetes. Argo CD synchronization status and Kubernetes workload health must also be checked.

---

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

This separation helps maintain consistency between environments and reduces configuration mistakes.

---

## ⚙️ Argo CD

Argo CD is the continuous delivery controller for the GitOps workflow.

It monitors configured Git repositories and compares the declared desired state with the actual Kubernetes resources.

### Key capabilities

- Automated or manual synchronization.
- Application health monitoring.
- Deployment drift detection.
- Git-based rollback.
- Application resource visualization.
- Environment-specific application management.

### Useful Argo CD commands

Check the installed version:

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

Synchronize an application when deployment is intended:

```bash
argocd app sync auth-service-dev
```

---

## ☁️ AWS Infrastructure Integration

The GitOps deployment configuration integrates with AWS services.

| AWS Service            | Purpose                         |
| ---------------------- | ------------------------------- |
| Amazon EKS             | Kubernetes application platform |
| Amazon ECR             | Container image registry        |
| AWS IAM                | Access control and permissions  |
| AWS Secrets Manager    | Sensitive configuration storage |
| Elastic Load Balancing | Application traffic routing     |
| Amazon VPC             | Network isolation               |
| Amazon RDS             | Relational database integration |

Infrastructure provisioning is managed separately through Terraform.

**Infrastructure repository:** [MuseDevOps-Labs/zen-infra](https://github.com/MuseDevOps-Labs/zen-infra)

---

## 🔐 Security

Security is an important part of the deployment lifecycle.

### Security practices

- Use IAM roles and least-privilege permissions.
- Use GitHub OIDC for authorized AWS access.
- Avoid committing passwords, tokens, or credentials.
- Restrict access to sensitive environment configuration.
- Use Kubernetes Secrets or an approved external secrets integration.
- Use private container repositories where appropriate.
- Review container image vulnerability reports.
- Protect important Git branches through pull-request reviews.
- Never store real production secrets in Git.

---

## 💻 Getting Started

### Prerequisites

Install the following tools:

- Git
- AWS CLI
- kubectl
- Helm
- Argo CD CLI
- Authorized AWS account and EKS cluster access

### 1. Clone the repository

```bash
git clone https://github.com/MuseDevOps-Labs/gitops.git

cd gitops
```

### 2. Inspect the repository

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

### 3. Validate a Helm chart

```bash
helm lint ./helm-charts/auth-service
```

### 4. Connect kubectl to Amazon EKS

Replace the cluster name with the actual name of your EKS cluster.

```bash
aws eks update-kubeconfig \
  --region eu-north-1 \
  --name YOUR_EKS_CLUSTER_NAME
```

Check cluster access:

```bash
kubectl get nodes
```

Check namespaces:

```bash
kubectl get namespaces
```

---

## 🔍 Monitoring and Troubleshooting

Useful commands for checking application deployment status.

### List Argo CD applications

```bash
argocd app list
```

### Check Kubernetes deployments

```bash
kubectl get deployments -A
```

### Check pods

```bash
kubectl get pods -A
```

### Check services

```bash
kubectl get services -A
```

### Inspect pod events

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### Describe a specific pod

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

These commands help investigate:

- Image pull errors.
- Failed deployments.
- Configuration problems.
- Unhealthy workloads.
- Kubernetes scheduling issues.
- Application startup failures.

---

## 🌿 Git Workflow

Deployment configuration is maintained in Git.

### 1. Create a feature branch

```bash
git checkout -b feat/update-dev-image
```

### 2. Make configuration changes

Validate the changes:

```bash
git diff --check
git status
```

### 3. Commit changes

```bash
git add .
git commit -m "feat(gitops): update development image"
```

### 4. Push the branch

```bash
git push origin feat/update-dev-image
```

### 5. Open a pull request

Review and merge the configuration changes according to the repository's branch protection and review process.

---

## 🔗 ZenPharma Project Ecosystem

ZenPharma is divided into separate repositories with clearly defined responsibilities.

| Repository                                                     | Responsibility                                                             |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Frontend](https://github.com/MuseDevOps-Labs/frontend)        | React frontend application                                                 |
| [Backend](https://github.com/MuseDevOps-Labs/backend)          | Eight backend microservices                                                |
| [Infrastructure](https://github.com/MuseDevOps-Labs/zen-infra) | Terraform and AWS infrastructure                                           |
| [GitOps](https://github.com/MuseDevOps-Labs/gitops)            | Helm charts, Argo CD applications, and Kubernetes deployment configuration |

---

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
