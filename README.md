# 🚀 Production-Level Three-Tier Blog Application
## CI/CD Deployment on Amazon EKS

A cloud-native three-tier blogging platform built with React, Node.js, and MySQL, containerized with Docker, and deployed on Amazon EKS using Jenkins CI/CD automation.

<p align="center">
  <a href="http://ae629cb36d01f48e2915b2f6a7cadde3-1776321446.ap-south-1.elb.amazonaws.com"><strong>🌐 VIEW LIVE APPLICATION</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Kubernetes-Amazon%20EKS-326CE5?logo=kubernetes" />
  <img src="https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins" />
  <img src="https://img.shields.io/badge/Container-Docker-2496ED?logo=docker" />
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql" />
</p>

---

## 📌 1. Project Overview

This project demonstrates the design, containerization, deployment, and automation of a three-tier blog application using modern DevOps practices and AWS cloud infrastructure.

The application consists of three independent layers:

- **Presentation Layer:** React frontend providing the user interface.
- **Application Layer:** Node.js and Express.js backend providing REST APIs.
- **Database Layer:** MySQL database for application data storage.

The application is deployed on Amazon Elastic Kubernetes Service (EKS). Jenkins automates the CI/CD workflow, while SonarCloud, Trivy, Prometheus, Grafana, and Fluent Bit support code quality, security scanning, monitoring, and log collection.

## 🌐 2. Live Application

**Production Application:**

http://ae629cb36d01f48e2915b2f6a7cadde3-1776321446.ap-south-1.elb.amazonaws.com

The application is exposed through an AWS LoadBalancer and hosted on Amazon EKS.

## 🏗️ 3. System Architecture

```mermaid
flowchart TD
    A[Users / Browser] --> B[AWS LoadBalancer]
    B --> C[React Frontend]
    C --> D[Node.js / Express Backend]
    D --> E[(MySQL Database)]

    F[GitHub] --> G[Jenkins CI/CD]
    G --> H[SonarCloud Analysis]
    H --> I[Quality Gate]
    I --> J[Docker Build]
    J --> K[Trivy Security Scan]
    K --> L[Amazon ECR]
    L --> M[Amazon EKS]

    M --> C
    M --> D
    M --> E

    M --> N[Prometheus]
    N --> O[Grafana]
    M --> P[Fluent Bit]
```

## 🛠️ 4. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins |
| Cloud Platform | Amazon Web Services |
| Container Orchestration | Amazon EKS, Kubernetes |
| Container Registry | Amazon ECR |
| Code Quality | SonarCloud |
| Security Scanning | Trivy |
| Monitoring | Prometheus, Grafana |
| Logging | Fluent Bit |
| Persistent Storage | Amazon EBS |
| Version Control | Git, GitHub |

## ✨ 5. Application Features

- User registration and authentication.
- Login and protected application functionality.
- Create and publish blog posts.
- Browse and read blog posts.
- Individual blog post details.
- Responsive React frontend.
- REST API-based backend.
- MySQL-backed application data.

## ⚙️ 6. CI/CD Pipeline

Jenkins automates the application delivery workflow from source code to Kubernetes deployment.

### Pipeline Stages

1. **Source Code Checkout:** Retrieves application code from GitHub.
2. **Dependency Installation:** Installs frontend and backend dependencies.
3. **Testing:** Executes configured application checks.
4. **Code Quality Analysis:** Performs static code analysis using SonarCloud.
5. **Quality Gate:** Validates the SonarCloud quality result.
6. **Docker Build:** Builds frontend and backend container images.
7. **Security Scanning:** Integrates Trivy image scanning.
8. **Image Registry:** Publishes container images to Amazon ECR.
9. **Kubernetes Deployment:** Deploys updated images to Amazon EKS.
10. **Deployment Verification:** Checks Kubernetes rollout and application availability.

### SonarCloud Integration

SonarCloud is integrated into the Jenkins pipeline for static code analysis and quality evaluation.

**Verified result:** Jenkins Build #31 completed successfully, with SonarCloud analysis successful and Quality Gate status `OK`.

### Trivy Security Scanning

Trivy is integrated into the CI/CD workflow to identify vulnerabilities in container images.

Security scan reports should be reviewed alongside the corresponding Jenkins build evidence.

## ☁️ 7. AWS Infrastructure

The project uses the following AWS services:

| AWS Service | Purpose |
|---|---|
| Amazon EKS | Kubernetes cluster and application orchestration |
| Amazon ECR | Container image storage |
| AWS LoadBalancer | External application access |
| Amazon EBS | Persistent database storage |
| Amazon EC2 | Jenkins CI/CD environment |

**AWS Region:** `ap-south-1`

**EKS Cluster:** `project04-blogapp`

**Kubernetes Namespace:** `blogapp`

## ☸️ 8. Kubernetes Deployment

The application components run as Kubernetes workloads inside the `blogapp` namespace.

### Application Components

- Frontend Deployment
- Backend Deployment
- MySQL StatefulSet
- Kubernetes Services
- PersistentVolumeClaim
- ConfigMaps
- Kubernetes Secrets

### Deployment Verification

The following application health checks were verified:

| Component | Verified Status |
|---|---|
| EKS Nodes | 4/4 Ready |
| Frontend Pod | 1/1 Running |
| Backend Pod | 1/1 Running |
| MySQL Pod | 1/1 Running |
| Frontend Deployment | 1/1 Available |
| Backend Deployment | 1/1 Available |
| Public Application | HTTP 200 |

### Kubernetes Health Management

The deployment includes:

- Readiness probes.
- Liveness probes.
- Container resource requests and limits.
- Rolling update deployment strategy.
- Kubernetes service discovery.

These configurations support application health checks and controlled deployment updates.

## 💾 9. Database and Persistent Storage

MySQL provides persistent storage for application data.

The project uses:

- MySQL StatefulSet.
- PersistentVolumeClaim.
- Amazon EBS-backed persistent storage.
- Kubernetes Secret references for database credentials.
- ConfigMap-based database initialization.

**Verified storage configuration:**

- PersistentVolumeClaim capacity: `5Gi`
- Storage class: `gp2`
- PVC status: `Bound`

Database verification included:

- `users` table.
- `posts` table.
- `comments` table.
- Seed data verification.

The database contained one user and four posts during the recorded verification.

## 📊 10. Monitoring and Observability

The monitoring stack uses Prometheus and Grafana.

### Prometheus

Prometheus is used to collect and query monitoring metrics from the infrastructure and application environment.

### Grafana

Grafana provides dashboards for monitoring and visualizing available metrics.

The monitoring environment was deployed and four dashboard panels were verified. Additional CPU and memory dashboard coverage remains a monitoring improvement.

### Fluent Bit

Fluent Bit is deployed as a Kubernetes DaemonSet to collect container and application logs.

Verified collection included frontend and backend logs.

A persistent centralized log-storage backend and complete MySQL log collection remain areas for further improvement.

## 🔐 11. Security and Configuration Management

The project incorporates several security-related practices:

- SonarCloud static code analysis.
- Trivy container image scanning.
- Kubernetes Secrets for sensitive configuration.
- ConfigMaps for application configuration.
- Container image management through Amazon ECR.
- Environment-specific configuration using environment variables.

Further security hardening includes reviewing:

- Kubernetes RBAC permissions.
- NetworkPolicies.
- Container security contexts.
- IAM permissions and least-privilege access.
- Database credential management.
- Image vulnerability remediation.

These controls should be independently verified before claiming a complete security audit.

## 🔄 12. Deployment Rollback Strategy

A rollback strategy is important for recovering from unsuccessful application releases.

The project uses versioned container images and Kubernetes deployment revisions to support recovery.

The rollback workflow includes:

1. Identify the previous stable application image.
2. Select the appropriate previous deployment revision or image tag.
3. Restore the stable version.
4. Monitor the Kubernetes rollout.
5. Verify frontend and backend application health.
6. Confirm public application availability.

Rollback and restoration testing were included in the project verification process.

## 💻 13. Run Locally

### Prerequisites

- Git
- Docker
- Docker Compose

### Step 1: Clone the Repository

```bash
git clone https://github.com/gilllavish25/Production-Level-Three-Tier-Blog-Application-CI-CD-Deployment-on-Amazon-EKS.git

cd Production-Level-Three-Tier-Blog-Application-CI-CD-Deployment-on-Amazon-EKS
```

### Step 2: Configure Environment Variables

Review the example environment files:

- `backend/.env.example`
- `frontend/.env.example`

Configure the required local environment values before starting the application.

### Step 3: Start the Application

```bash
docker compose up --build
```

### Step 4: Stop the Application

```bash
docker compose down
```

## 📁 14. Repository Structure

```text
.
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── middleware/
│   │   ├── routes/
│   │   └── server.js
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   └── pages/
│   ├── Dockerfile
│   └── package.json
│
├── database/
│   └── init.sql
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

## 🎯 15. Project Objectives and Learning Outcomes

This project demonstrates practical experience with:

- Three-tier application architecture.
- Docker containerization.
- Jenkins CI/CD automation.
- SonarCloud integration and Quality Gates.
- Container image security scanning.
- Amazon ECR image management.
- Kubernetes deployments on Amazon EKS.
- Stateful database deployment and persistent storage.
- Kubernetes health probes and rolling updates.
- Prometheus and Grafana monitoring.
- Fluent Bit log collection.
- Deployment verification and rollback practices.
- AWS cloud infrastructure management.


## 👨‍💻 17. Author

**GitHub:** [@gilllavish25](https://github.com/gilllavish25)

**Project Repository:**

[Production-Level Three-Tier Blog Application CI/CD Deployment on Amazon EKS](https://github.com/gilllavish25/Production-Level-Three-Tier-Blog-Application-CI-CD-Deployment-on-Amazon-EKS)

---

<p align="center">

### ⭐ Thank You for Visiting This Project!

**Built with React, Node.js, Docker, Jenkins, Kubernetes and AWS.**

</p>
