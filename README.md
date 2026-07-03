# KartFlow — DevSecOps GitOps Project

A full-stack e-commerce application deployed on AWS EKS using a complete DevSecOps pipeline with GitOps principles.

## What This Project Demonstrates

| Area | Tools Used |
|---|---|
| CI Pipeline | Jenkins, SonarQube, Trivy |
| Containerization | Docker (multi-stage builds) |
| Container Registry | DockerHub |
| Orchestration | Kubernetes (AWS EKS) |
| GitOps / CD | ArgoCD |
| Infrastructure | Terraform (VPC, EKS, Node Groups) |
| Monitoring | Prometheus, Grafana |
| App Stack | Next.js 14, MongoDB, Redux |

## Architecture

```
Developer → GitHub → Jenkins CI
                        ├─ Lint / Test
                        ├─ SonarQube (code quality)
                        ├─ Trivy (security scan)
                        ├─ Docker build & push
                        └─ Update K8s manifest → GitHub

GitHub (manifest change) → ArgoCD → AWS EKS
                                      ├─ kartflow pods (x2, HA)
                                      ├─ MongoDB StatefulSet
                                      ├─ HPA (auto-scaling)
                                      └─ AWS ALB Ingress
```

## Key Improvements in This Version

- **Zero-downtime deployments** via RollingUpdate with `maxUnavailable: 0`
- **High Availability** — minimum 2 replicas with topology spread across nodes
- **Memory-based autoscaling** added alongside CPU in HPA
- **Scale-down protection** — 5-minute stabilization window prevents flapping
- **Dedicated health endpoint** (`/api/health`) for probes instead of `/`
- **Graceful shutdown** via preStop hook
- **Parallel CI stages** (lint + test run simultaneously) saving ~2 min per build
- **SonarQube quality gate** stage added
- **Build cache** — separate deps stage in Dockerfile speeds up rebuilds

## Folder Structure

```
kartflow-devsecops-gitops/
├── src/                    # Next.js application source
├── kubernetes/             # K8s manifests (ArgoCD watches this)
│   ├── 01-namespace.yaml
│   ├── 04-configmap.yaml
│   ├── 05-secrets.yaml
│   ├── 07-mongodb-statefulset.yaml
│   ├── 08-kartflow-deployment.yaml  ← updated by Jenkins
│   ├── 11-hpa.yaml
│   └── ...
├── argocd/                 # ArgoCD Application manifest
├── terraform/              # AWS infrastructure (VPC + EKS)
├── scripts/                # DB migration scripts
├── Dockerfile              # Multi-stage production image
├── Jenkinsfile             # Full CI pipeline
└── .github/workflows/      # GitHub Actions (PR checks)
```

## How to Run Locally

```bash
# Clone the repo
git clone https://github.com/yourusername/kartflow-devsecops-gitops.git
cd kartflow-devsecops-gitops

# Install and run
npm install
npm run dev
# Open http://localhost:3000
```

## Author

**Rohit Sharma** — Site Reliability Engineer
