# Notes Application

  A full-stack web application built with **React** (Frontend) and **Django** (Backend), managed with **Docker** and **Nginx**. This project includes CI/CD pipeline automation for
  seamless deployment.

  ## Workflow

  ```mermaid
  graph TD
      A[Client: React] -->|API Requests| B[Server: Django]
      B -->|Database| C[(SQLite)]
      B -->|Response| A

      subgraph CI/CD Pipeline
      D[GitHub Actions / Jenkins] -->|Build & Push| E[Docker Hub]
      E -->|Deploy| F[ArgoCD / Kubernetes]
      end

      subgraph Deployment
      G[Docker] --> H[Nginx]
      H --> B
      end

  Features

  - Create, Read, Update, and Delete notes.
  - Responsive design.
  - Containerized environment for easy deployment.
  - Automated CI/CD: Automated building, pushing to DockerHub, and deployment via ArgoCD.

  Argo CD Integration

  Argo CD is installed in the argocd namespace and watches the Kubernetes/ folder for manifest changes.

  - Application: django-notes-app — Synced & Healthy
  - Sync policy: Automated (prune + self-heal)
  - Port: Accessible via https://localhost:8080 (via kubectl port-forward svc/argocd-server -n argocd 8080:443)

  Argo CD UI showing synced application (argocd-dashboard.png)

  ▎ Note: The screenshot above shows the Argo CD UI with the application synced and healthy, confirming successful GitOps deployment.

  Prerequisites

  - Docker & Docker Compose installed.

  Setup Instructions

  1. Clone your new repository:
     git clone https://github.com/Tejas-Shende056/django-notes-app.git
  2. Navigate to project folder:
     cd django-notes-app
  3. Build the containers locally:
     docker-compose up --build
  4. Access the app on http://localhost:8000.

  CI/CD Deployment

  This project is configured for CI/CD using Jenkins and GitHub Actions.
  - Pipeline: Automates the build and push process to DockerHub.
  - CD: Deployment is managed via ArgoCD on a Kubernetes cluster.

  License

  MIT

  ---