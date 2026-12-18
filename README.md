
# 📝 Notes Application

A full-stack Notes Application built using **React** (Frontend) and **Django** (Backend), containerized using **Docker** and served through **Nginx**.

This project demonstrates containerization, CI/CD automation, Docker Hub integration, Kubernetes deployment, and GitOps using Argo CD.

---

## 🚀 Features

- Create, Read, Update, and Delete notes (CRUD).
- Django backend with API endpoints.
- Docker-based containerization.
- Nginx integration.
- Automated CI pipeline using GitHub Actions.
- Docker image build and push to Docker Hub.
- Kubernetes deployment.
- GitOps-based continuous deployment using Argo CD.

---


## 🏗️ Project Architecture

```mermaid
flowchart TD
    A["Client: React"] -->|"API Requests"| B["Server: Django"]
    B --> C[("Database: SQLite")]
    B -->|"Response"| A

    subgraph CICD["CI/CD Pipeline"]
        D["GitHub Actions / Jenkins"] -->|"Build and Push"| E["Docker Hub"]
        E -->|"Deploy"| F["Argo CD / Kubernetes"]
    end

    subgraph DEPLOY["Deployment"]
        G["Docker"] --> H["Nginx"]
        H --> B
    end
```


---

## ⚙️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript |
| Backend | Python, Django |
| Web Server | Nginx |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions, Jenkins |
| Container Registry | Docker Hub |
| Orchestration | Kubernetes |
| GitOps | Argo CD |
| Version Control | Git, GitHub |

---

## 🔄 CI/CD Pipeline

The project uses GitHub Actions to automate the Continuous Integration process.

### CI Pipeline

1. Developer pushes code to the GitHub repository.
2. GitHub Actions triggers the CI workflow.
3. Docker image is built.
4. Docker Hub authentication is performed using GitHub Secrets.
5. The generated Docker image is pushed to Docker Hub.

### CD Pipeline

1. CI workflow completes successfully.
2. CD workflow gets triggered.
3. Deployment process runs on the configured runner.
4. Docker image is pulled from Docker Hub.
5. The application is deployed.

> Note: The actual CD deployment mechanism depends on the configured workflow. Argo CD deployment requires Kubernetes manifest changes or an image-update mechanism.

---

## ☸️ Kubernetes Deployment

The application is deployed on Kubernetes using deployment and service manifests.

Kubernetes handles:

- Application deployment.
- Container management.
- Service discovery.
- Application scaling.
- Desired-state management.

---

## 🔥 Argo CD Integration

Argo CD is used to implement GitOps-based continuous deployment.

It continuously monitors the Kubernetes manifests stored in the GitHub repository.

### Argo CD Configuration

- **Application Name:** django-notes-app
- **Namespace:** argocd
- **Manifest Directory:** Kubernetes/
- **Sync Policy:** Automated
- **Prune:** Enabled
- **Self-Heal:** Enabled

### Argo CD Dashboard

The following screenshot shows the Argo CD dashboard with the application deployment status.

![Argo CD Dashboard](./argocd-dashboard.png)

---

## 🖥️ Access Argo CD Dashboard

To access the Argo CD dashboard locally, execute:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open your browser:

```text
https://localhost:8080
```

---

## 📋 Prerequisites

Make sure the following tools are installed:

- Git
- Docker
- Docker Compose
- kubectl
- Kubernetes Cluster
- Argo CD

---

## 🛠️ Run Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/Tejas-Shende056/django-notes-app.git
```

### 2. Navigate to project directory

```bash
cd django-notes-app
```

### 3. Build and start containers

```bash
docker compose up --build -d
```

### 4. Access the application

```text
http://localhost:8000
```

### 5. Stop containers

```bash
docker compose down
```

---

## 📁 Project Structure

```text
django-notes-app/
│
├── api/              # Django Backend API
├── mynotes/          # React Frontend
├── Kubernetes/       # K8s Deployment & Service Manifests
├── nginx/            # Nginx Reverse Proxy Config
├── notesapp/         # Django Settings & WSGI/ASGI
├── .github/
│   └── workflows/    # GitHub Actions CI/CD Pipelines
│
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── Procfile
├── requirements.txt
├── README.md
└── argocd-dashboard.png
```

---

## 🔐 Security

- Docker Hub credentials are stored using GitHub Secrets.
- Sensitive information is not hardcoded in workflow files.
- API keys and access tokens are excluded from Git.
- GitHub Actions handles automated pipeline execution.

---

## 🐛 Troubleshooting

| Issue | Solution |
|---|---|
| Docker image not found | Verify Docker Hub repository and image tag. |
| CI workflow fails | Check GitHub Actions logs. |
| Kubernetes pods fail | Check using `kubectl get pods -A`. |
| Argo CD OutOfSync | Review Kubernetes manifests and sync status. |
| Application not accessible | Verify Kubernetes services and ports. |
| Docker container fails | Check logs using `docker logs CONTAINER_NAME`. |

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Tejas Shende**

GitHub: [Tejas-Shende056](https://github.com/Tejas-Shende056)
