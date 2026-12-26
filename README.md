# 🚀 ZenPharma Backend

**Cloud-Native Pharmaceutical Management Platform | Microservices | Secure CI/CD | AWS**

<div align="center">

![ZenPharma Backend Architecture](./images/backend_architecture.png)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-AWS%20EKS-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white" alt="Argo CD">
</p>

---

## 📌 Overview

ZenPharma is a cloud-native **Medicine Manufacturing Management System** designed around independently deployable backend microservices.

This repository contains eight backend services responsible for authentication, medicine catalogue management, inventory, supplier operations, manufacturing, quality control, and notifications.

The platform demonstrates how modern backend applications can be developed, containerized, tested, secured, and delivered through automated CI/CD pipelines and Kubernetes GitOps practices.

The backend is designed to integrate with a React frontend, PostgreSQL databases, Amazon Web Services, and an Argo CD-managed Kubernetes environment.

## 🏗️ Backend Architecture

The application follows a microservices architecture in which each service has a dedicated business responsibility and communicates through the API Gateway.

```mermaid
flowchart TB
    Client["Web Client / API Consumer"]

    Gateway["API Gateway<br/>Spring Cloud Gateway :8080"]

    subgraph Services["ZenPharma Backend Microservices"]
        Auth["Auth Service<br/>:8081"]
        Catalog["Drug Catalog Service<br/>:8082"]
        Inventory["Inventory Service<br/>:8083"]
        Supplier["Supplier Service<br/>:8084"]
        Manufacturing["Manufacturing Service<br/>:8085"]
        QC["Quality Control Service<br/>:8086"]
        Notification["Notification Service<br/>Node.js :3000"]
    end

    Auth --> PostgreSQL[("PostgreSQL")]
    Catalog --> PostgreSQL
    Inventory --> PostgreSQL
    Supplier --> PostgreSQL
    Manufacturing --> PostgreSQL

    QC --> H2[("H2 Database")]

    Client --> Gateway

    Gateway --> Auth
    Gateway --> Catalog
    Gateway --> Inventory
    Gateway --> Supplier
    Gateway --> Manufacturing
    Gateway --> QC
    Gateway --> Notification
```

### Architecture principles

- **Independent services:** Business capabilities are separated into dedicated services.
- **API Gateway:** Provides a centralized entry point for backend API requests.
- **Database integration:** PostgreSQL supports the main business services.
- **Service isolation:** Each microservice can be built, tested, and containerized independently.
- **Scalable deployment:** Services are designed for Kubernetes-based deployment.
- **Automated delivery:** GitHub Actions, Amazon ECR, Argo CD, and Helm support the delivery process.

## 🧩 Microservices

The backend consists of eight services.

| Service                 | Responsibility                      | Port | Data Store |
| ----------------------- | ----------------------------------- | ---: | ---------- |
| `api-gateway`           | Centralized API routing             | 8080 | None       |
| `auth-service`          | Authentication and user management  | 8081 | PostgreSQL |
| `drug-catalog-service`  | Medicine catalogue and search       | 8082 | PostgreSQL |
| `inventory-service`     | Inventory and batch tracking        | 8083 | PostgreSQL |
| `supplier-service`      | Suppliers and purchase orders       | 8084 | PostgreSQL |
| `manufacturing-service` | Production and manufacturing orders | 8085 | PostgreSQL |
| `qc-service`            | Quality-control inspections         | 8086 | H2         |
| `notification-service`  | Email and SMS notifications         | 3000 | None       |

Each service has its own source code, configuration, build process, and container image.

## 🛠️ Technology Stack

| Category                  | Technology             |
| ------------------------- | ---------------------- |
| Backend language          | Java 17                |
| Backend framework         | Spring Boot            |
| API Gateway               | Spring Cloud Gateway   |
| Notification service      | Node.js 22             |
| Build automation          | Apache Maven           |
| Database                  | PostgreSQL             |
| Testing database          | H2                     |
| Containerization          | Docker                 |
| Container registry        | Amazon ECR             |
| Orchestration             | Kubernetes             |
| Cloud platform            | AWS                    |
| Kubernetes platform       | Amazon EKS             |
| Infrastructure as Code    | Terraform              |
| CI/CD                     | GitHub Actions         |
| Continuous delivery       | Argo CD                |
| Kubernetes packaging      | Helm                   |
| Image scanning            | Trivy                  |
| Dependency analysis       | OWASP Dependency-Check |
| Code quality              | SonarCloud             |
| Container signing         | Cosign                 |
| Authentication for AWS CI | GitHub OIDC            |

## 📂 Repository Structure

```text
backend/
│
├── .github/
│   └── workflows/
│       ├── _java-build.yml
│       └── service-specific-workflows/
│
├── api-gateway/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── auth-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── drug-catalog-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── inventory-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── supplier-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── manufacturing-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── qc-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── notification-service/
│   ├── src/
│   ├── Dockerfile
│   └── package.json
│
├── images/
│   └── backend_architecture.png
│
└── README.md
```

_The structure above is a simplified overview. Individual service directories may contain additional configuration, test, and resource files._

## 🔄 CI/CD Pipeline

GitHub Actions automates the validation and container delivery process.

```mermaid
flowchart TB
    A["Developer Push / Pull Request"]
    B["GitHub Actions"]
    C["Build & Unit Tests"]
    D["Code Quality Analysis"]
    E["Dependency Security Scan"]
    F["Container Vulnerability Scan"]
    G["Docker Image Build"]
    H["Cosign Image Signing"]
    I["Amazon ECR"]
    J["GitOps Repository"]
    K["Argo CD"]
    L["Amazon EKS"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
```

### Pipeline stages

| Stage               | Tool                   | Purpose                          |
| ------------------- | ---------------------- | -------------------------------- |
| Build               | Maven                  | Compile Java applications        |
| Testing             | JUnit / Maven          | Execute automated tests          |
| Code quality        | SonarCloud             | Analyze code quality             |
| Dependency scanning | OWASP Dependency-Check | Identify vulnerable dependencies |
| Container scanning  | Trivy                  | Detect image vulnerabilities     |
| Image publishing    | Amazon ECR             | Store container images           |
| Image signing       | Cosign                 | Sign container images            |
| Deployment          | Argo CD                | Reconcile Kubernetes workloads   |

The CI pipeline is designed to build and validate services before publishing container images.

Image tag updates and environment promotion are managed through the GitOps configuration and its associated workflows.

## 🐳 Docker Containerization

Each backend microservice has its own Dockerfile and can be packaged independently.

Example:

```bash
docker build -t pharma-auth-service:local ./auth-service
```

Run the container:

```bash
docker run --rm -p 8081:8081 pharma-auth-service:local
```

For PostgreSQL-dependent services, configure the required database connection settings before starting the application.

## ☁️ AWS & Kubernetes Deployment

The backend is designed for deployment on Amazon EKS.

The deployment ecosystem includes:

- **Amazon ECR:** Stores service container images.
- **Amazon EKS:** Runs the Kubernetes workloads.
- **AWS IAM:** Provides permissions for cloud resources and CI workflows.
- **GitHub OIDC:** Enables GitHub Actions to assume an authorized AWS IAM role.
- **Argo CD:** Monitors GitOps configuration and reconciles deployments.
- **Helm:** Provides reusable Kubernetes deployment templates.
- **AWS Load Balancer Controller:** Supports application ingress through AWS load balancing.

### GitOps delivery

The backend and GitOps repositories have separate responsibilities:

1. Backend changes are built and validated through GitHub Actions.
2. Container images are published to Amazon ECR when the relevant workflow permits publishing.
3. The GitOps configuration references the intended image version.
4. Argo CD detects changes in the GitOps repository.
5. Helm renders the Kubernetes resources.
6. Argo CD reconciles the desired application state on Amazon EKS.

**GitOps repository:** [MuseDevOps-Labs/gitops](https://github.com/MuseDevOps-Labs/gitops)

A successful CI workflow does not by itself guarantee that the application is running in AWS. Infrastructure, credentials, cluster dependencies, and deployment health must also be verified.

## 💻 Local Development

### Prerequisites

Install the following tools:

- Java 17
- Apache Maven 3.9+
- Docker Desktop
- PostgreSQL for services that require it
- Node.js 22 and npm for the notification service
- Git

### Clone the repository

```bash
git clone https://github.com/MuseDevOps-Labs/backend.git

cd backend
```

### Build and test a Java service

Example: Authentication service.

```bash
cd auth-service

mvn clean verify
```

The Maven verification lifecycle compiles the service and executes its configured tests.

### Run PostgreSQL locally

For local development, start a disposable PostgreSQL container:

```bash
docker run -d \
  --name pharma-db \
  -e POSTGRES_DB=pharma \
  -e POSTGRES_USER=pharma \
  -e POSTGRES_PASSWORD=local-only-password \
  -p 5432:5432 \
  postgres:15-alpine
```

### Configure environment variables

Example local configuration:

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/pharma
export SPRING_DATASOURCE_USERNAME=pharma
export SPRING_DATASOURCE_PASSWORD=local-only-password
export DB_PASSWORD=local-only-password
export JWT_SECRET=replace-with-a-local-development-secret
```

Use the variables required by the individual service and its application configuration.

Never commit real credentials, tokens, private keys, or production secrets.

### Run a Java service

From the service directory:

```bash
mvn spring-boot:run
```

### Run the notification service

```bash
cd notification-service

npm ci

npm test

npm start
```

## 🧪 Testing & Code Quality

Testing and quality checks are important parts of the development lifecycle.

The backend uses:

- Maven-based Java builds.
- Automated Java unit and integration tests.
- Jest tests for the Node.js notification service.
- SonarCloud code quality analysis.
- OWASP Dependency-Check for dependency vulnerabilities.
- Trivy for container image security scanning.

Run Java verification:

```bash
mvn clean verify
```

Run notification service tests:

```bash
cd notification-service

npm test
```

Test coverage for individual services can be reviewed through their respective test reports and CI workflow results.

## 🔐 Security

Security is integrated into the application build and delivery process.

### Security controls

- GitHub Actions authentication to AWS using OIDC.
- IAM-based access to AWS resources.
- Dependency vulnerability analysis.
- Container vulnerability scanning with Trivy.
- Container image signing with Cosign.
- Secret values supplied through environment-specific configuration.
- Separation of application configuration and sensitive credentials.

### Security best practices

- Never commit AWS access keys or secret credentials.
- Do not store production database passwords in source code.
- Use least-privilege IAM policies.
- Review container vulnerability reports.
- Protect deployment branches and credentials.
- Use secure secret-management mechanisms for Kubernetes workloads.

## 🌿 Branching Strategy

The repository uses a branch-based development and release workflow.

| Branch       | Purpose                          |
| ------------ | -------------------------------- |
| `feat-*`     | Feature development              |
| `fix-*`      | Bug fixes                        |
| `chore-*`    | Maintenance                      |
| `develop`    | Development and integration      |
| `release/**` | Release preparation and hotfixes |
| `main`       | Stable production branch         |

Pull requests provide a review point before changes are merged into shared branches.

## 🔗 ZenPharma Project Ecosystem

ZenPharma is organized across separate repositories.

| Repository                                                     | Responsibility                                    |
| -------------------------------------------------------------- | ------------------------------------------------- |
| [Frontend](https://github.com/MuseDevOps-Labs/frontend)        | React application and Nginx                       |
| [Backend](https://github.com/MuseDevOps-Labs/backend)          | Eight backend microservices                       |
| [Infrastructure](https://github.com/MuseDevOps-Labs/zen-infra) | Terraform and AWS infrastructure                  |
| [GitOps](https://github.com/MuseDevOps-Labs/gitops)            | Helm charts, Argo CD and Kubernetes configuration |

## 🎯 Project Objectives

This project demonstrates practical engineering experience with:

- Microservices architecture and service separation.
- Java and Spring Boot backend development.
- Node.js application development.
- API Gateway and service routing.
- PostgreSQL database integration.
- Docker containerization.
- Automated testing and code quality.
- DevSecOps and container security.
- CI/CD with GitHub Actions.
- AWS IAM and OIDC authentication.
- Amazon ECR and Amazon EKS.
- Kubernetes and Helm.
- GitOps continuous delivery with Argo CD.
- Infrastructure automation with Terraform.

---

<div align="center">

### ZenPharma

**Building a healthier tomorrow with cloud-native engineering.**

Java · Spring Boot · Node.js · PostgreSQL · Docker · Kubernetes · AWS · Terraform · GitOps

</div>
