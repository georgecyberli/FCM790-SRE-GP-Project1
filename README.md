# ☁️ AWS Microservices Architecture & Automated CI/CD Deployment (Work in Progress)

![Status](https://img.shields.io/badge/status-WIP-orange)
![Phase](https://img.shields.io/badge/phase-3%2F5-blue)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![Docker](https://img.shields.io/badge/Container-Docker-blue)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Automated-brightgreen)
![SRE](https://img.shields.io/badge/SRE-Practices-purple)

**Topics:**  
`aws` `microservices` `docker` `ecs` `fargate` `ci-cd` `devops` `sre` `cloud-computing` `blue-green-deployment` `codepipeline` `codebuild` `codedeploy` `ecr` `load-balancer` `cloudwatch`

---

**Status:** 🚧 Work in Progress (Phase 3 of 5 Completed)  
**Role:** Container Lead & Cloud Infrastructure Contributor  
**Methodology:** Agile Team ("The Big 4"), Site Reliability Engineering (SRE) Practices  

---

## 🎯 Project Overview

This project focuses on modernizing and deploying a **scalable, highly available microservices architecture** (Customers API & Employees API) to the AWS Cloud.  

Working within a **4-person cross-functional team**, the objective is to transition from local development to a fully automated, production-ready cloud environment.

The core goal is to implement a **Blue/Green Deployment strategy** to achieve **zero-downtime updates**, backed by:
- Automated CI/CD pipelines  
- Containerized workloads  
- Secure and scalable networking infrastructure  


## 🛠️ Tech Stack & Tools

### ☁️ Cloud Provider
- Amazon Web Services (AWS)

### 🐳 Compute & Containers
- Docker  
- Amazon ECR  
- Amazon ECS (Fargate)  

### 🌐 Networking & Routing
- Application Load Balancer (ALB)  
- Target Groups  
- VPC Security Groups  

### 🔄 CI/CD & Automation
- AWS CodeCommit  
- AWS CodeBuild  
- AWS CodeDeploy  
- AWS CodePipeline  


## 👨‍💻 My Role & Contributions

As the **Container Lead**, I manage the lifecycle of application containers, from building Docker images to defining compute resources in AWS.

Operating with an **SRE mindset**, my work also extends into networking and infrastructure integration.

### ✅ Key Achievements (To Date)

#### 🚀 Containerization & Orchestration
- Built and pushed **Node.js microservice images** to Amazon ECR  
- Authored **ECS Task Definitions** using Fargate  
- Configured application port mappings (**3000 / 3001**)  

#### 🧠 Cross-Functional Troubleshooting
- Diagnosed deployment failures caused by **health check errors (503)**  
- Identified root cause: **misconfigured firewall blocking ALB traffic**  
- Resolved **Circuit Breaker rollback issues** in Blue/Green deployments  

#### 🔐 Security Engineering
- Rejected exposing unnecessary public ports (**8080 / 8081**)  
- Designed **least-privilege security group** (`gp1-ecs-tasks-sg`)  
- Restricted inbound traffic to **ALB-only access**  

#### 🔄 Blue/Green Deployment Implementation
- Partnered with Platform Lead to create **Green target groups**  
- Enabled **100% automated traffic shifting** using AWS CodeDeploy  
- Validated deployments via `/health` endpoint checks  


## 🚧 Current Status & Next Steps

We have successfully:
- Provisioned infrastructure  
- Verified **manual Blue/Green deployments**  
- Confirmed services are:
  - ✅ Live  
  - 🔐 Secure  
  - 🌐 Properly routed via ALB  


## 🔜 Next Phases (In Progress)

### 🔁 Native AWS CI/CD Integration
Transitioning to a fully automated deployment pipeline:

- **CodeCommit** → Source Control  
- **CodeBuild** → Docker Build & ECR Push  
- **CodeDeploy** → Blue/Green Deployment  
- **CodePipeline** → End-to-End Orchestration  

Goal: **Zero-downtime, fully automated deployments**


### 📊 Observability & Monitoring
- Implementing **Amazon CloudWatch** dashboards  
- Tracking **SRE Four Golden Signals**:
  - Latency  
  - Traffic  
  - Errors  
  - Saturation  


## 📌 Notes
> This project is part of a multi-phase cloud engineering initiative focused on real-world SRE and DevOps practices. Further enhancements and automation are ongoing.
