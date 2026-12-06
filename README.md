# Hi, I'm Nilesh Rai 👋

### DevSecOps Engineer | Microsoft Azure | Terraform | Cloud Automation

I am a DevSecOps Engineer with hands-on experience in cloud infrastructure, Infrastructure as Code (IaC), CI/CD automation, and cloud security, primarily working with Microsoft Azure and Terraform.

My focus is on building secure, scalable, and automated cloud infrastructure and application deployment solutions.

📍 Muscat, Oman

---

## 👨‍💻 About Me

- Working with Microsoft Azure and Terraform.
- Developing reusable Terraform modules for Azure infrastructure.
- Creating and maintaining Azure DevOps YAML pipelines.
- Managing source code using Git and GitHub.
- Automating infrastructure and application deployments.
- Implementing security and code quality checks.
- Troubleshooting infrastructure and application deployment issues.
- Working with Dev, QA, and Production environments.

---

## 🛠️ Technical Skills

| Category | Technologies |
|---|---|
| Cloud Platform | Microsoft Azure |
| Infrastructure as Code | Terraform, ARM Templates |
| CI/CD | Azure DevOps YAML Pipelines |
| Version Control | Git, GitHub |
| Terraform Security | TFLint, TFSec |
| Code Quality | SonarQube |
| Cost Estimation | Infracost |
| Application Security | SonarQube |
| Azure Networking | VNet, Subnets, NSG |
| Application Delivery | Application Gateway, WAF, Load Balancer |
| Security Services | Azure Bastion, Key Vault |
| Database | Azure Database for PostgreSQL |
| Database CI/CD | Liquibase |
| Event Streaming | Azure Event Hubs |

---

## 🏗️ Featured Enterprise Project

### Industrial IoT – Petroleum Refinery Monitoring Platform

**Domain:** Petroleum Refinery  
**Platform:** Microsoft Azure  
**Architecture:** Three-Tier Dashboarding and Alerting Application

### Project Overview

The project focuses on monitoring industrial motors and pumps across multiple petroleum refineries in Oman.

Industrial IoT devices collect real-time operational data from motors and pumps and send the telemetry to Azure Event Hubs.

The application processes incoming data and displays equipment health information through dashboards.

An automated alerting system generates notifications whenever predefined thresholds are exceeded, helping refinery operators take preventive action.

### Project Architecture

Industrial IoT Devices → Azure Event Hubs → Application Processing → Dashboard & Alerting

### Azure Infrastructure Components

- Azure Application Gateway
- Web Application Firewall (WAF)
- Frontend Virtual Machines (2)
- Internal Azure Load Balancer
- Backend Virtual Machines (2)
- Azure Database for PostgreSQL Flexible Server
- Private Network Connectivity
- Azure Bastion
- Azure Key Vault

---

## ☁️ Azure Landing Zone & Infrastructure

My infrastructure responsibilities and implementation areas include:

- Designing secure Azure Landing Zone architecture.
- Creating and managing Azure networking resources.
- Implementing frontend, backend, and database network segmentation.
- Configuring Application Gateway and WAF.
- Implementing internal load balancing.
- Configuring private database connectivity.
- Managing secure VM access using Azure Bastion.
- Securing application secrets using Azure Key Vault.

---

## ⚙️ Terraform – Infrastructure as Code

I use Terraform to automate Azure infrastructure provisioning.

### Key Implementation Areas

- Modular Terraform architecture.
- Reusable child modules.
- Separate Dev, QA, and Production configurations.
- Terraform variables and environment-specific configurations.
- Azure Storage remote backend.
- Terraform state management.
- Infrastructure deployment automation.

### Example Repository Structure

```text
terraform-azure-infrastructure/
│
├── modules/
│   ├── resource-group/
│   ├── networking/
│   ├── virtual-machine/
│   ├── application-gateway/
│   ├── load-balancer/
│   ├── postgresql/
│   └── key-vault/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   └── prod/
│
├── README.md
└── .gitignore
```

---

## 🚀 Azure DevOps CI/CD Automation

### Infrastructure Deployment Pipeline

Our infrastructure pipeline includes:

1. Terraform Initialization
2. Terraform Validation
3. TFLint Code Analysis
4. TFSec Security Scanning
5. Terraform Plan
6. Infracost Cost Estimation
7. Manual Approval
8. Terraform Apply

### Application Deployment Pipeline

Separate pipelines are maintained for:

- Frontend application
- Backend application
- Database changes

Pipeline activities:

- SonarQube Code Quality Analysis
- Application Build
- Artifact Publishing
- Dev Deployment
- QA Deployment
- Production Deployment
- Manual Approval Gates

---

## 🔐 DevSecOps & Security Automation

| Tool | Purpose |
|---|---|
| TFLint | Terraform linting |
| TFSec | Terraform security scanning |
| SonarQube | Application code quality |
| Infracost | Infrastructure cost estimation |
| Azure Key Vault | Secrets management |
| Azure Bastion | Secure VM administration |

---

## 🗄️ Database CI/CD – Liquibase

Database schema deployment and version control using Liquibase.

- Database migration scripts.
- Schema change validation.
- Sequential database updates.
- Dev, QA, and Production database deployment workflows.

---

## 📂 GitHub Project Portfolio

### Practical Projects

- Terraform Azure Infrastructure Automation
- Azure DevOps YAML CI/CD Pipelines
- Azure Three-Tier Application Architecture
- Terraform Remote State Management
- Azure Infrastructure Deployment

### Learning Projects

- Azure Landing Zone Automation
- DevSecOps Security Scanning
- Azure Networking and Private Endpoints
- Docker and Kubernetes
- Azure Monitoring and Cost Optimization

---

## 📚 Continuous Learning

Currently improving my knowledge in:

- Advanced Terraform Modules
- Azure Cloud Architecture
- DevSecOps Automation
- Cloud Governance and Security
- Containerization and Kubernetes
- Infrastructure Monitoring

---

## 🤝 Connect With Me

- GitHub: [NILESHRAI724](https://github.com/NILESHRAI724)

---

**Build | Automate | Secure | Deploy**

⭐ Always Learning and Improving Cloud Engineering Skills.
