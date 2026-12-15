# djstack

A small Django + PostgreSQL + Nginx application used as a hands-on test bed for modern DevOps and platform-engineering practices: containers, Docker Compose, Kubernetes, Helm, GitOps with ArgoCD, Prometheus/Grafana monitoring, and Azure infrastructure managed with Terraform and GitHub Actions.

The application itself is intentionally minimal (a single "Welcome to homepage!" view). The value of the repository is in the delivery tooling around it.

## Contents

- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Configuration](#configuration)
- [Run locally with Docker Compose](#run-locally-with-docker-compose)
- [Deploy to Kubernetes](#deploy-to-kubernetes)
- [Deploy to Azure (CI/CD)](#deploy-to-azure-cicd)
- [Monitoring](#monitoring)
- [Further documentation](#further-documentation)
- [Security notes](#security-notes)

## Architecture

```
Client ──► Nginx (80) ──► Django + Gunicorn (8000) ──► PostgreSQL (5432)
              │                    │
              ├─ /static/ ◄────────┤  shared staticfiles volume
              └─ /media/  ◄────────┘  shared media volume
```

- **Nginx** reverse-proxies requests to Django and serves `/static/` and `/media/` directly.
- **Django** runs under Gunicorn (3 workers). On start-up, `entrypoint.sh` runs migrations and `collectstatic`, then drops privileges to a non-root `django` user.
- **PostgreSQL 15** stores application data.
- **django-prometheus** exposes metrics at `/django-prometheus/metrics`.

## Tech stack

| Area | Tools |
| --- | --- |
| Application | Python 3.12, Django 6.0, Gunicorn, psycopg2 |
| Containers | Docker, Docker Compose |
| Orchestration | Kubernetes (Minikube for local work), Helm |
| GitOps | ArgoCD |
| Monitoring | Prometheus, Grafana (kube-prometheus-stack), django-prometheus |
| Cloud | Azure (Container Registry, Key Vault, Container Instances, managed identity) |
| Infrastructure as code | Terraform (`azurerm` ~> 4.0, remote state in Azure Storage) |
| CI/CD | GitHub Actions (Azure OIDC login, Helm chart releaser) |

## Repository layout

```
.
├── djstack/                 Django project (manage.py, settings, "home" app)
├── Dockerfile               Image for the Django app (python:3.12-slim)
├── entrypoint.sh            Migrate, collectstatic, then start Gunicorn
├── docker-compose.yml       Local stack: db + web + nginx
├── nginx/nginx.conf         Nginx config used by Docker Compose
├── .env.example             Template for local environment variables
├── requirements.txt         Python dependencies (pinned)
├── k8s/                     Plain Kubernetes manifests
│   ├── namespaces.yml       development, staging, production
│   ├── django/              Deployment, Service, ConfigMap, Secret
│   ├── postgres/            Deployment, PVC, Service
│   ├── ingress/             Ingress variants (basic, namespaced, SSL, multi-domain)
│   ├── autoscaling/         HPA and VPA
│   ├── limit-range.yml
│   └── resource-quota.yml
├── helmcharts/djstack/      Helm chart (Django, Nginx, Postgres, Ingress, PVCs,
│                            ServiceMonitor, Grafana dashboard)
├── azure-infra-core/        Terraform: resource group, ACR, Key Vault, managed identity
├── azure-infra-apps/        Terraform: Azure Container Instances deployment
├── .github/workflows/       deploy.yml (Azure GitOps), release-charts.yml (Helm)
└── docs/                    Step-by-step notes (ArgoCD, monitoring, autoscaling, ingress, namespaces)
```

## Configuration

The application reads its configuration from environment variables.

| Variable | Purpose | Default in `settings.py` |
| --- | --- | --- |
| `DJANGO_SECRET_KEY` | Django secret key | insecure development key |
| `DJANGO_DEBUG` | Enables debug mode when `true` | `False` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated allowed hosts | `127.0.0.1` |
| `DB_NAME` | Database name | `mydatabase` |
| `DB_USER` | Database user | `mydatabaseuser` |
| `DB_PASSWORD` | Database password | `mypassword` |
| `DB_HOST` | Database host | `db` |
| `DB_PORT` | Database port | `5432` |

Copy the template and edit it before first use:

```bash
cp .env.example .env
```

## Run locally with Docker Compose

Prerequisites: Docker with the Compose plugin.

1. Create `.env` from the template (see above). Set `DB_HOST=db` so the web container can reach the database service. The template's `localhost` value is only suitable when running Django outside Docker.
2. Start the stack:

   ```bash
   docker compose up --build
   ```

3. Open <http://localhost> to see the app, or <http://localhost/admin/> for the Django admin.
4. Create an admin user if you need one:

   ```bash
   docker compose exec web python manage.py createsuperuser
   ```

5. Stop the stack (add `-v` to also remove the database and static/media volumes):

   ```bash
   docker compose down
   ```

### Run Django without Docker

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cd djstack
python manage.py migrate
python manage.py runserver
```

This needs a reachable PostgreSQL instance configured through the `DB_*` variables.

## Deploy to Kubernetes

The examples below use Minikube; any Kubernetes cluster works.

### Option A: Helm chart

```bash
minikube addons enable ingress
helm install djstack ./helmcharts/djstack --namespace development --create-namespace
```

Customize the release by overriding values from `helmcharts/djstack/values.yaml`, for example:

```bash
helm upgrade --install djstack ./helmcharts/djstack \
  --namespace development \
  --set django.replicas=2 \
  --set django.tag=v1.1.0 \
  --set ingress.host=djstack-app.local
```

Key values:

| Value | Meaning |
| --- | --- |
| `django.image` / `django.tag` | Application image and version |
| `django.replicas` | Number of Django pods |
| `django.config.*` | Non-sensitive settings (debug, DB host, allowed hosts) |
| `django.secret.*` | Secret key and database credentials |
| `postgres.storage`, `media.storage` | PVC sizes |
| `ingress.className`, `ingress.host` | Ingress controller class and hostname |

The chart is also published automatically by the **Release Charts** workflow whenever `helmcharts/**` changes on `main`.

### Option B: Plain manifests

```bash
kubectl apply -f k8s/namespaces.yml
kubectl apply -f k8s/postgres/ -n development
kubectl apply -f k8s/django/ -n development
kubectl apply -f k8s/ingress/django-ingress.yml -n development
```

Optional extras: `k8s/limit-range.yml`, `k8s/resource-quota.yml`, and `k8s/autoscaling/` (HPA scales `django-deployment` between 2 and 10 replicas at 70% CPU / 80% memory; this requires the metrics-server addon).

### GitOps with ArgoCD

`docs/ArgoCD.md` walks through installing ArgoCD on Minikube, installing the CLI, exposing the server, and logging in. Point an ArgoCD Application at this repository's `helmcharts/djstack` path to have the cluster track changes from Git.

## Deploy to Azure (CI/CD)

The **Azure GitOps Pipeline** (`.github/workflows/deploy.yml`) runs on pushes to `main` that touch infrastructure, the Dockerfile, `requirements.txt`, or Python files, and can also be started manually.

1. Log in to Azure using OIDC (no stored passwords).
2. `terraform apply` in `azure-infra-core`: resource group, Azure Container Registry, Key Vault with the Django secret key and database password, and a user-assigned managed identity.
3. Build the Django image and push it, along with a mirrored `postgres:15-alpine`, to the container registry.
4. `terraform apply` in `azure-infra-apps`: deploys a container group running the Django container with a PostgreSQL sidecar. Secrets are read from Key Vault and injected as secure environment variables.

### Required GitHub secrets

| Secret | Purpose |
| --- | --- |
| `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` | OIDC federated login |
| `DJANGO_SECRET_KEY` | Stored in Key Vault by Terraform |
| `POSTGRES_DB_PASSWORD` | Stored in Key Vault by Terraform |

Terraform state is kept in an Azure Storage account (separate state files for the `core` and `apps` layers), which must exist before the first run. Resource names (registry, vault, storage account) are hard-coded in the Terraform files; change them if you deploy to your own subscription, since many of these names must be globally unique.

## Monitoring

Django exposes Prometheus metrics at `/django-prometheus/metrics`. The Helm chart includes a `ServiceMonitor` and a Grafana dashboard ConfigMap for the kube-prometheus-stack. See `docs/Prometheus-Grafana.md` for installing the stack and reaching Grafana:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
```

## Further documentation

| Document | Topic |
| --- | --- |
| [`docs/ArgoCD.md`](docs/ArgoCD.md) | Installing and using ArgoCD |
| [`docs/Prometheus-Grafana.md`](docs/Prometheus-Grafana.md) | Monitoring stack setup |
| [`docs/k8s-autoscaling.md`](docs/k8s-autoscaling.md) | Manual scaling, HPA, VPA |
| [`docs/k8s-ingres-commands.md`](docs/k8s-ingres-commands.md) | Ingress controller and resources |
| [`docs/k8s-namespace-commands.md`](docs/k8s-namespace-commands.md) | Namespace commands |

## Security notes

This project is a learning environment, and several defaults are for convenience only:

- `.env.example`, `values.yaml`, and `k8s/django/django-secret.yml` contain sample credentials. Replace them, and never commit real secrets.
- `DJANGO_DEBUG=True` and `DJANGO_ALLOWED_HOSTS=*` are used in the sample Helm values and the Azure container deployment. Use `DEBUG=False` and explicit hosts in any real environment.
- For production, keep secrets in a secret manager (Azure Key Vault, Kubernetes external secrets, or similar) rather than in values files.
