# DevBoard: Full-Stack App with a Complete CI/CD & DevSecOps Pipeline

A small task board (React + Go + PostgreSQL) that I used to build a **production-style CI/CD and DevSecOps pipeline from scratch**: code quality checks, secret scanning, dependency scanning, container scanning, SAST, DAST, Docker image publishing, automated deployment, plus Kubernetes manifests.

> The base app is Shubham Londhe's DevBoard teaching app (TrainWithShubham). **The pipeline, security scanning, deployment and Kubernetes setup are my work** (55+ commits on this fork).

---

## The app

```
browser  →  frontend (React + Vite)  →  backend (Go API)  →  PostgreSQL
```

| Part | Tech | What it does |
|---|---|---|
| **Frontend** | React, Vite, Tailwind CSS | The DevBoard dashboard: projects, tasks, task status and search. Forwards every `/api/...` call to the backend |
| **Backend** | Go | REST API that reads and writes projects and tasks in PostgreSQL, with a `/health` check |
| **Database** | PostgreSQL 16 | Loads the schema and example data automatically on first start (`init/postgres/`) |

---

## What I built: the CI/CD & DevSecOps pipeline

Every push to `master` runs one orchestrated GitHub Actions workflow (`devsecops.yml`) that calls reusable workflows:

```mermaid
flowchart LR
    A[Push to master] --> B[Code quality]
    A --> C[Secret scanning]
    A --> D[Dependency scanning]
    A --> E[Dockerfile lint + image scan]
    A --> F[SonarQube SAST]
    B & C & D & E & F --> G[Build & push images to Docker Hub]
    G --> H[Deploy with Docker Compose<br/>self-hosted runner on EC2]
    H --> I[OWASP ZAP DAST scan<br/>against the live app]
```

| Stage | Workflow | Tools |
|---|---|---|
| Code quality | `code-quality.yml` | npm tests + ESLint (frontend), `gofmt` + `go vet` (backend) |
| Secret scanning | `secret-scanning.yml` | Gitleaks, Betterleaks, results uploaded as SARIF |
| Dependency scanning | `dependency-scan.yml` | `govulncheck` (Go), npm dependency audit, report saved as an artifact |
| Container security | `docker-scans.yml` | Hadolint (Dockerfile lint), Trivy image scan, for frontend and backend |
| SAST | `sonar-scan.yml` | SonarQube (self-hosted on AWS EC2) |
| Publish | `docker-push.yml` | Builds and pushes both images to Docker Hub |
| Deploy | `deploye.yml` | Self-hosted runner pulls the images and starts the stack with Docker Compose |
| DAST | `dast.yml` | OWASP ZAP full scan against the deployed app |

The build only goes to Docker Hub after **all** checks pass, and deployment only runs after the push succeeds.

**Jenkins pipeline.** The repo also includes a `Jenkinsfile` with the same flow on Jenkins, triggered by a GitHub webhook: Checkout → Docker Hub login → Build backend & frontend → Test → Push to Docker Hub → Deploy.

**Kubernetes (`k8s/`).** Manifests to run the stack on a cluster:

- Namespace, ConfigMap and Secrets
- PostgreSQL StatefulSet, Service and init script
- Backend and frontend Deployments and Services
- HorizontalPodAutoscaler for the frontend (1–5 replicas)
- RBAC: service account, an admin role, and a limited "intern" role with its binding

---

## Run it locally

You only need **Docker** (with Docker Compose). Node, Go and PostgreSQL all run inside containers.

### Option 1: Docker Compose (recommended)

```bash
git clone https://github.com/NumanKhan0103/devboard.git
cd devboard
cp .env.example .env
docker compose up --build
```

Then open:

| What | Where |
|---|---|
| App | http://localhost:8080 |
| Backend health check | http://localhost:8081/health |
| PostgreSQL | `localhost:5432` (user / password / db: `devboard`) |

Stop it with `docker compose down`. Ports and passwords can be changed in `.env`.

### Option 2: `make` (Linux, macOS or WSL)

```bash
make up      # creates .env if missing, builds and starts everything
make logs    # follow the logs
make smoke   # quick check that frontend, backend and database work
make reset   # wipe the database and start fresh
make down    # stop everything
```

### Option 3: Manually with Docker (to see how the pieces connect)

<details>
<summary>Show the step-by-step commands</summary>

```bash
# 1. A shared network so containers can find each other by name
docker network create devboard-net

# 2. Build the two images
docker build -t devboard-frontend ./frontend
docker build -t devboard-backend ./backend

# 3. Database (named "postgres", the backend looks for this name)
docker run -d --name postgres --network devboard-net \
  -e POSTGRES_USER=devboard -e POSTGRES_PASSWORD=devboard -e POSTGRES_DB=devboard \
  -v "$PWD/init/postgres":/docker-entrypoint-initdb.d:ro \
  -p 5432:5432 postgres:16-alpine

# 4. Backend (named "backend", the frontend looks for this name)
docker run -d --name backend --network devboard-net \
  -e PORT=8080 \
  -e POSTGRES_URL="postgres://devboard:devboard@postgres:5432/devboard?sslmode=disable" \
  -p 8081:8080 devboard-backend

# 5. Frontend (serves on 4173 inside the container)
docker run -d --name frontend --network devboard-net -p 8080:4173 devboard-frontend

# Open http://localhost:8080. If the first load errors, the backend is still starting: refresh.

# Clean up
docker rm -f frontend backend postgres
docker network rm devboard-net
```

</details>

### Option 4: Kubernetes

With a cluster ready (for example kind or minikube) and the images available in Docker Hub:

```bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/
kubectl get pods -A | grep devboard
```

---

## Use the pipeline on your own fork

Add these in **Settings → Secrets and variables → Actions**:

| Name | Type | Used for |
|---|---|---|
| `DOCKERHUB_USERNAME` | Variable | Docker Hub login and image names |
| `DOCKERHUB_TOKEN` | Secret | Docker Hub access token |
| `SONAR_HOST_URL` | Secret | Your SonarQube server URL |
| `SONAR_TOKEN` | Secret | SonarQube user token |
| `EC2_HOST` | Secret | Address of the deployed app, used by the ZAP scan |

You also need a **self-hosted GitHub Actions runner** on the server you deploy to (for example an EC2 instance with Docker installed).

**SonarQube on EC2 (self-hosted):**

```bash
docker run -itd --name SonarQube-Server -p 9000:9000 sonarqube:community
```

Open port `9000` in the EC2 security group, browse to `http://<EC2_IP>:9000`, log in with `admin` / `admin` (you'll be asked to change it), then generate a token under **My Account → Security** and save it as `SONAR_TOKEN`.

---

## Project structure

```
.
├── .github/workflows/   CI/CD + DevSecOps pipeline (reusable workflows)
├── Jenkinsfile          Same pipeline for Jenkins
├── k8s/                 Kubernetes manifests (deployments, services, HPA, RBAC, secrets)
├── docker-compose.yml   Runs frontend + backend + postgres together
├── Makefile             Short commands (make up, make down, ...)
├── .env.example         Settings template (copy to .env)
├── frontend/            React app (Vite + Tailwind)
├── backend/             Go API (main.go, tests, Dockerfile)
└── init/postgres/       Schema + example data, loaded on first start
```

---

**Author of the pipeline:** Said Numan Bacha · [LinkedIn](https://www.linkedin.com/in/said-numan) · [GitHub](https://github.com/NumanKhan0103)
