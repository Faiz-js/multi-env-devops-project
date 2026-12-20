# Full-Stack Todo Application | DevOps Implementation

A full-stack Todo application built using **ReactJS, ExpressJS, and MySQL**, with a focus on implementing real-world DevOps practices.

This project demonstrates how a full-stack application can be developed, containerized, deployed, and managed across multiple environments — Development, Staging, and Production — using modern DevOps tools and technologies such as **Nginx, Docker, Kubernetes, AWS EC2, and Jenkins**.

The primary goal of this project is to understand and implement an end-to-end application deployment workflow, from local development to production deployment, while maintaining environment-specific configurations and deployment strategies.

---

## 🚀 Project Overview

The application provides a simple Todo management system with a ReactJS frontend, an ExpressJS backend, and MySQL for persistent data storage.

Alongside application development, this project focuses on building a multi-environment deployment architecture that reflects real-world software development and deployment workflows.

### Key Highlights

- Full-stack application development using ReactJS and ExpressJS.
- MySQL integration for persistent data storage.
- Environment-specific configurations for Development, Staging, and Production.
- Containerization of frontend, backend, and database services using Docker.
- Multi-container application orchestration using Docker Compose.
- Nginx configuration for reverse proxy and application traffic routing.
- Kubernetes-based application deployment and orchestration.
- Jenkins-based CI/CD pipeline implementation.
- AWS EC2 infrastructure for application deployment and hosting.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | ReactJS, JavaScript |
| Backend | Node.js, ExpressJS |
| Database | MySQL |
| Reverse Proxy | Nginx |
| Containerization | Docker |
| Container Orchestration | Docker Compose, Kubernetes |
| CI/CD | Jenkins |
| Cloud Infrastructure | AWS EC2 |
| Version Control | Git, GitHub |

---

## 🏗️ Application Architecture

The application follows a three-tier architecture consisting of the frontend, backend, and database.

```mermaid
flowchart TD
    A[User / Browser] --> B[Nginx]
    B --> C[ReactJS Frontend]
    B --> D[ExpressJS Backend]
    D --> E[MySQL]
